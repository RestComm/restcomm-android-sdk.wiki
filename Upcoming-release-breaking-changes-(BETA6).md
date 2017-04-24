_This is not finalized yet; it will be when BETA6 is released_

Sometimes we discover a big issue in the API that needs to fixed. Since we 're still not GA, let's keep for each BETA release a list of breaking changes, so that SDK users can check in order to fix incompatibilities when they migrate to new API.

* `public boolean RCDevice.sendMessage(String message, Map<String, String> parameters)` changed to `public MessageStatus sendMessage(String message, Map<String, String> parameters)` so that the caller can receive both the status and the jobId. Using the jobId they will be able to correlate the sendMessage request with its response.
* `void RCDeviceListener.onMessageSent(RCDevice device, int statusCode, String statusText)` changed to `void RCDeviceListener.onMessageSent(RCDevice device, int statusCode, String statusText, String jobId)`. jobId will be the same with the one returned by sendMessage call that sent this message

