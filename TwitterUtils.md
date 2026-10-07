# TwitterUtils

> Applies to library **v2.8.1**. Last reviewed 2026-10-06.

`com.steve1316.automation_library.utils.TwitterUtils`

**Type:** `open class TwitterUtils(test: Boolean = false)`, designed to be subclassed
**Source:** [`TwitterUtils.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/TwitterUtils.kt)

---

## Overview

`TwitterUtils` is a thin base class around a [Twitter4J](https://twitter4j.org/) 4.1.2 client for the **Twitter API v1.1**. It handles authentication and a connection test. Everything else (searching, posting) is done in your subclass through the `protected` client.

The library itself never uses it. It was written for bots that search tweets for in-game codes or room IDs.

> [!CAUTION]
> X (formerly Twitter) heavily restricted API v1.1 access in 2023. Many developer accounts can no longer use v1.1 search at all. Verify that your account's access level includes the endpoints you need before building on this class.

## Credentials

Set these before calling `connect()`. They are `open var`, so a subclass can also override them.

| Property | Description |
|---|---|
| `twitterAPIKey` | API key (consumer key) |
| `twitterAPIKeySecret` | API key secret (consumer secret) |
| `twitterAccessToken` | Access token |
| `twitterAccessTokenSecret` | Access token secret |

## Methods

### `connect()`

Does nothing when the class was constructed with `test = true`. Otherwise it calls `testConnection()` and throws `Exception(<result message>)` unless the result is `"Test successfully completed."`. That includes the case where authentication worked but the test search came back empty.

### `testConnection()`

Builds the client, then searches for `"Hello World"`.

**Returns:** `String`

| Result | Meaning |
|---|---|
| `"Test successfully completed."` | Authenticated and the search returned results |
| `"Connection was successful but test search came up empty."` | Meant for an empty search. The check uses `QueryResult.count`, which in Twitter4J reflects the requested page size rather than the number of tweets returned, so an empty search usually still reports success. |
| `"Cannot connect to Twitter API v1.1 due to keys and access tokens being incorrect."` | Any exception, including missing v1.1 access |

> [!WARNING]
> `testConnection()` calls `StrictMode.setThreadPolicy(permitAll())` on the calling thread so it can do network I/O there, and never restores it. Call it from a background thread, not the main thread, and expect that thread's StrictMode checks to stay off afterwards.

## Subclassing

The client is `protected lateinit var oldTwitterClient: TwitterV1`. It is created by `testConnection()`, so call `connect()` (or `testConnection()`) first.

```kotlin
class RoomCodeFinder : TwitterUtils() {
    init {
        twitterAPIKey = "..."
        twitterAPIKeySecret = "..."
        twitterAccessToken = "..."
        twitterAccessTokenSecret = "..."
    }

    fun latestTweets(query: String): List<String> {
        connect()
        val result = oldTwitterClient.search().search(Query.of(query))
        return result.tweets.map { it.text }
    }
}
```

Log lines from this class use the tag `[AUTO_LIB]TwitterRoomFinder`.
