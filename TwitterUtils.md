# TwitterUtils

> Last updated: 2026-04-09

`com.steve1316.automation_library.utils.TwitterUtils`

**Type:** Open class (designed to be subclassed)
**Source:** [`TwitterUtils.kt`](https://github.com/steve1316/android-cv-automation-library/blob/main/app/src/main/java/com/steve1316/automation_library/utils/TwitterUtils.kt)

---

## Overview

`TwitterUtils` provides integration with the Twitter API v1.1, enabling your bot to search for and post tweets. It uses the [Twitter4J](https://twitter4j.org/) library (v4.1.2).

## Configuration

| Property | Type | Description |
|---|---|---|
| `twitterAPIKey` | `String` | Twitter API consumer key |
| `twitterAPIKeySecret` | `String` | Twitter API consumer key secret |
| `twitterAccessToken` | `String` | Twitter access token |
| `twitterAccessTokenSecret` | `String` | Twitter access token secret |

## Public Methods

### `connect()`

Authenticates with the Twitter API v1.1. Logs success or throws an exception on failure.

### `testConnection()`

Tests the connection by searching for "Hello World".

**Returns:** `String` — one of:
- `"Test successfully completed."` — works and returned results.
- `"Connection was successful but test search came up empty."` — authenticated but no results.
- `"Cannot connect to Twitter API v1.1 due to keys and access tokens being incorrect."` — auth failed.

## Subclassing


```kotlin
class MyTwitterBot : TwitterUtils() {
    fun searchForTweets(query: String): List<Status> {
        val result = oldTwitterClient.search().search(Query.of(query))
        return result.tweets
    }

    fun postTweet(text: String) {
        oldTwitterClient.tweets().updateStatus(text)
    }
}
```


## Network Policy

> [!WARNING]
> `TwitterUtils` sets `StrictMode.ThreadPolicy` to `permitAll()` during `testConnection()` to allow network I/O on the main thread. For production use, make Twitter API calls from a background thread.
