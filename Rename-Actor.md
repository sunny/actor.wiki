If you application already uses a class called “Actor”, you can build your own
by changing the gem’s require statement:

```rb
gem "service_actor", require: "service_actor/base"
```

And building your own class to inherit from:

```rb
class ApplicationActor
  include ServiceActor::Base
end
```