# Initial Setup
It is recommended to follow the [gradle](https://github.com/devrawr/commands/wiki/gradle) or [maven](https://github.com/devrawr/commands/wiki/maven) build tool guide.

# Creating a default, basic redis connection
```kotlin
Redis.create(
    hostname = "127.0.0.1", // 127.0.0.1 is the default value, this is the hostname redis is located on.
    port = 6379 // 6379 is the default value, this is the port where redis is located on the designated host.
)
```

As you can see, this is very easy to instantiate, no hassle whatsoever.

# Creating a redis connection with custom encoder/decoder
```kotlin
Redis.create(
    hostname = "127.0.0.1", // 127.0.0.1 is the default value, this is the hostname redis is located on.
    port = 6379, // 6379 is the default value, this is the port where redis is located on the designated host.
    decoder = DefaultRedisDecoder, // DefaultRedisDecoder is the default value for this method, but you can change this to whatever you want.
    encoder = DefaultRedisEncoder // DefaultRedisEncoder is the default value for this method, but you can change this to whatever you want.
)
```

As you can see, this is a bit more complicated, but still not hard to understand. We're just simply setting the new encoder/decoder, but, you might think to yourself, do I really have to set my own encoder/decoder everytime I make a new connection pool, the answer is: No. Look at the following example.

```kotlin
Redis
    .encoder<DefaultRedisEncoder> // DefaultRedisEncoder is the default encoder for this method, but you can change this to whatever you want.
    .decoder<DefaultRedisDecoder> // DefaultRedisDecoder is the default decoder for this method, but you can change this to whatever you want.
    .create(
        hostname = "127.0.0.1", // 127.0.0.1 is the default value, this is the hostname redis is located on.
        port = 6379 // 6379 is the default value, this is the port where redis is located on the designated host.
    )
```