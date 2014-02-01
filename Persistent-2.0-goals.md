Greg and I (Michael) have been discussing some possible improvements to Persistent for a 2.0 release off and on for a few months now. The goal of this page is to consolidate our goals and start discussing how to achieve them.

# Better primary key support

This comes down to two major areas:

1. Currently, the `KeyBackend` type is (1) confusing, and (2) not very type safe, in that the type system doesn't enforce things like a SQL key always holding an `Int64`. We'd like to solve that.
2. Support for composite keys. This was [already added by @gbwey](https://github.com/yesodweb/persistent/pull/174), but probably needs a little more work.

Michael's recommendation: `Key` should become an associated type (synonym or data, I'm not sure yet). Depending on the exact case, this can take a few different representations. In a pure SQL setup, this would be a wrapper around an `Int64`. In a composite key setup, it might be a `[PersistValue]`. Mongo would use a `ByteString`.

We will ideally keep the ability to have datatypes which are backend agnostic to allow a library to define data types used by both SQL and Mongo backends, like yesod-auth's HashDB currently does. However, if that use case turns out to greatly restrict our options, we can consider a different route.

# Simplified monad stack handling

An issue I (Michael) have run into is complications with complex monad stacks. This is unfortunate, since all current backends could essentially drop their specialized monads and just expect a `Connection` value to be passed in to all functions. (This isn't true right now due to how the mongoDB package works, but that could be fixed upstream.)

Ideally, I'd like all functions to have core signatures such as:

    getImpl :: Key entity -> backend -> IO (Maybe entity)

And then have a monadic interface which is essentially just a `ReaderT` provided for convenience.

## Drop MonadResource and MonadLogger constraints for SQL

Strongly related, we really don't need these constraints. A logger function can be passed in when creating a connection pool, and we can almost always use a bracket pattern instead of ResourceT. For the cases where we really do need specialized resource management, we should use [the new Resource monad](http://hackage.haskell.org/package/resourcet-0.4.10/docs/Control-Monad-Trans-Resource.html#g:11).

# Maybe: remove unneeded newtype wrappers

Lots of client code ends up specifying `SqlPersistT` as a required concrete type, but this can be overly restrictive for users. We really just need some kind of a reader environment providing access to the backend type I referred to above. We can use Edward Kmett's `Has` typeclass trick in theory:

```haskell
class PersistStoreBackend backend => HasPersistBackend env backend | env -> backend where
    persistBackend :: env -> backend
    -- or be lensy
    persistBackend :: Functor f -> (backend -> f backend) -> env -> f env

get :: (PersistStoreBackend backend, HasPersistBackend env backend, MonadReader env m, PersistEntity entity, MonadIO m)
    => Key entity
    -> m (Maybe entity)
```


# Triggers

Code that executes on database changes.

Ideally triggers would be a transformer layer, but an easier route may be to register them in IO (TCache does this).

Thoughts on this are still raw, and this may not get implemented for 2.0

What if you wanted to have an audit log of changes? Right now you would need to create [separate functions](http://devblog.soostone.com/posts/2013-05-10-snaplet-actionlog.html) such as loggedInsert. But then you need to have control over every insert and change it to loggedInsert. Loggging database changes could be handled in the background, even by a separate process via a queue. There are different types of triggers.

* can be handled by database triggers
* application triggers: the database doesn't have enough information to handle them

If the database can handle a trigger, one still might want a trigger to be generated like a migration so that triggers can be verified and possibly made portable across databases. There is a library with support for writing postgres triggers in a persistent schema.

Another thing to think about is if this concept ties in to the concept of auto-updating the client-side when data changes. If triggers exist only in an application, then we run into trouble if there is a second application that writes to the database. For example, it is easy enough to automatically send an e-mail from  our Haskell application when a model changes. If we have multiple writers then we need our Haskell application to be automatically notified when the model changes.

So the simple way to deal with triggers that can't be performed by the database is to put all triggers in a single application and tie them to the writes done by that application. The correct but hard way is to have the application triggers respond to changes in the database. In some cases both approaches may be needed: an application may want to ignore changes performed by other applications (allow admin access for data editing).

# Change handling of UTCTime in PostgreSQL

The current behavior is based on a misreading of the PostgreSQL docs. In particular, we originally understood `TIMESTAMP WITH TIME ZONE` to maintain both the timestamp *and* the timezone, which made `ZonedTime` the more appropriate encoding. As it turns out, PostgreSQL does *not* maintain timezone information, and `WITH TIME ZONE` simply means "store as UTC."

Resolution: switch over to using `WITH TIME ZONE` for all UTCTime fields. We need to determine if some kind of attribute should be required during transition time to allow users to update their database manually.