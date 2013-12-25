Greg and I (Michael) have been discussing some possible improvements to Persistent for a 2.0 release off and on for a few months now. The goal of this page is to consolidate our goals and start discussing how to achieve them.

# Better primary key support

This comes down to two major areas:

1. Currently, the `KeyBackend` type is (1) confusing, and (2) not very type safe, in that the type system doesn't enforce things like a SQL key always holding an `Int64`. We'd like to solve that.
2. Support for composite keys. This was [already added by @gbwey](https://github.com/yesodweb/persistent/pull/174), but probably needs a little more work.

Michael's recommendation: `Key` should become an associated type (synonym or data, I'm not sure yet). Depending on the exact case, this can take a few different representations. In a pure SQL setup, this would be a wrapper around an `Int64`. In a composite key setup, it might be a `[PersistValue]`. Mongo would use a `ByteString`.

We will ideally keep the ability to have datatypes which are backend agnostic to allow a library to define data types used by both SQL and Mongo backends, like yesod-auth's HashDB currently does. However, if that use case turns out to greatly restrict our options, we can consider a different route.