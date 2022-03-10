# Initial Setup
It is recommended to follow the [gradle](https://github.com/devrawr/commands/wiki/gradle) or [maven](https://github.com/devrawr/commands/wiki/maven) build tool guide. It is als recommended to read upon the [connections](https://github.com/devrawr/rekt/wiki/connections) guide.

# hset
## We can, for example, set a basic string using the following:

```kt
redis.hset("hash", "key", "value")
```

This will set the "key" field in the "hash" hash table to "value".

## Instead of providing the hash and the key separately, we can also do:
```kt
redis.hset("hash/key", "value")
```

This will do __exactly__ the same as the other method, but REKT will automatically split the string into a hash and a key!

#hget
In kotlin, we have reified types. This allows us to do cool stuff like the following:
```kt
val string: String = redis.hget<String>("hash/key") // or obviously, "hash", "key".
```

#hgetAll
We can also get all elements inside of a hash, using hgetAll, for example:
```kt
val list: List<String> = redis.hgetAll<String>("hash")
```