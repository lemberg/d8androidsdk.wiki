### How to perform requests which are not binded to entities?

`DrupalArrayEntity` - container, implementing collection interface. Can manage drupal and non-drupal entities, providing them with all `DrupalEntity` methods like post, push, pull, delete.

`DrupalEntityContainer` - wrapper object, able to contain drupal or non-drupal entities providing them with all DrupalEntity methods like post, push, pull, delete.

**Note**: in case of raw content item types deserialization issues may occur.

You shouldn’t store instances of this class (or subclasses) as serializable fields: objects, containing subclasses of this entity container won’t be able to deserialize them correctly.

### How to implement global authentication?

Implement `ILoginManager` interface and pass to `DrupalClient` constructor.

### How to cancel request?

You can use drupal client instance to cancel all pending requests

```java
DrupalClient drupalClient = ...
drupalClient.cancelAll();
```

Or cancel requests by tag/listener

```java
DrupalClient drupalClient = ...
drupalClient.cancelAllRequestsForListener(OnResponseListener, tag);
```

Also it is possible to cancel requests related to specific entity

```java
drupalEntity.cancellAllRequests().
```

### How to track active requests count?

```java
DrupalClient drupalClient = ...
drupalClient.setProgressListener(new DrupalClient.RequestProgressListener() {
	@Override
	public void onRequestStarted(DrupalClient theClient, int activeRequests) {
		if (activeRequests > 0) {
			// show progress
		}
	}

	@Override
	public void onRequestFinished(DrupalClient theClient, int activeRequests) {
		if (activeRequests == 0) {
			// hide progress
		}
	}
});
```