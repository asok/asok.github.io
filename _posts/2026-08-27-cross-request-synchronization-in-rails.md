---
layout: post
title:  "Cross-request synchronization in Rails with Redis"
date:   2026-08-27 12:00:00 +0200
categories: rails
---

# The problem

Sometimes one request starts a piece of work and another request needs to wait
until that work is finished. The requests may be handled by different Rails
processes, so a mutex or a condition variable stored in memory will not help.

Redis lists are a convenient way to coordinate this because Redis is shared by
all application processes and provides a blocking pop operation.

# The implementation

```ruby
module CompletionLatch
  KEY_EXPIRE_SECONDS = 60
  TIMEOUT_SECONDS    = 20

  def self.key(id)
    "completion_latch:#{id}"
  end

  def self.start(id)
    Redis.current.rpush(key(id), "started")
    Redis.current.expire(key(id), KEY_EXPIRE_SECONDS)
  end

  def self.done(id)
    Redis.current.rpush(key(id), "done")
  end

  def self.block_until_done(id)
    DonePredicate.new(key(id)).call
  end

  class DonePredicate
    def initialize(key) = @key = key
      
    def call
      value = Redis.current.rpop(@key)

      consume(value)
    end

    protected

    def consume(value)
      case value
      when nil,
           "done"
        true
      when "started"
        _, value = Redis.current.brpop(@key, timeout: TIMEOUT_SECONDS)

        if value.nil?
          false
        else
          consume(value)
        end
      else
        raise "Unsupported value #{value}"
      end
    end
  end
end
```

One process calls `CompletionLatch.start` with a unique id. This id should later be
used to call `CompletionLatch.done` and `CompletionLatch.block_until_done` methods.

# A concrete example

One action `#refresh` can enqueue a job for decoding the VIN.
Another job `#show` will block until the job finishes or will timeout
after 20s.

```ruby
class VinDecoderJob < ApplicationJob
  def perform(vehicle)
    vin_data = VinDecoder.lookup(vehicle.vin)
    
    vehicle.update!(vin_data: vin_data)
    
    CompletionLatch.done(lookup_id)
  end
end
```

```ruby
class VehiclesController < ApplicationController
  def refresh
    lookup_id = SecureRandom.uuid

    CompletionLatch.start(lookup_id)

    vehicle.update!(vin_lookup_id: lookup_id)

    VinDecoderJob.perform_later(vehicle)

    render json: vehicle
  end

  def show
    if CompletionLatch.block_until_done(vehicle.vin_lookup_id)
      render json: vehicle.reload
    else
      response.set_header("Retry-After", "2")
      
      head :accepted
    end
  end

  def vehicle = @vehicle ||= current_user.vehicles.find(params[:id])
end
```

So here there are 3 processes:

* A that calls `CompletionLatch.start`
* B that calls `CompletionLatch.block_until_done`
* C that calls `CompletionLatch.done`

Process B upon calling `CompletionLatch.block_until_done` will block until process C calls `CompletionLatch.done`.
If process C will not finish within the specified timeout then `::block_until_done` will return `false`.
