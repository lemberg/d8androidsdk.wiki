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