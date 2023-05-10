This gem is heavily influenced by
[Interactor](https://github.com/collectiveidea/interactor) ♥.

## Differences

Some key differences make Actor unique:

- Requires documenting arguments with `input` and `output`.
- Defaults to raising errors on failures: actor uses `call` and `result`
  instead of `call!` and `call`. This way, the _default_ is to raise an error
  and failures are not hidden away because you forgot to use `!`.
- Allows defaults, type checking, requirements and conditions on inputs.
- Delegates methods on the context: `foo` vs `context.foo`, `self.foo =` vs
  `context.foo = `, `fail!` vs `context.fail!`.
- Shorter setup syntax: inherit from `< Actor` vs having to `include Interactor`
  and `include Interactor::Organizer`.
- Organizers allow lambdas, instance methods, being called multiple times,
  and having conditions.
- Allows early success with conditions inside “organizers”.
- No `before` & `after` hooks, prefer using `play`.
- ~Does not [hide errors when an actor fails inside another
  actor](https://github.com/collectiveidea/interactor/issues/170)~ (finally fixed in Interactor).

## Migrating from Interactor

Actor accepts using Interactor classes when using `play` for a smooth migration. You can use both gems at the same time in your application.