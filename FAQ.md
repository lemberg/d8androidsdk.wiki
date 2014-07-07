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