

# CreateInAppMessageInput

The in-app message definition.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**name** | **String** | Name shown in the dashboard. |  |
|**displayDuration** | **Integer** | Seconds the in-app message stays on screen. &#x60;0&#x60; keeps it until dismissed. |  |
|**html** | **String** | The full HTML document to display. Limited to 20 distinct &#x60;data-onesignal-unique-label&#x60; values. |  |
|**startTime** | **String** | When the in-app message becomes eligible to display, in ISO 8601 format. Defaults to now. |  [optional] |
|**endTime** | **String** | When the in-app message stops displaying, in ISO 8601 format. Must not be before &#x60;start_time&#x60;. Defaults to no end. |  [optional] |
|**triggers** | [**List&lt;InAppMessageTriggerSet&gt;**](InAppMessageTriggerSet.md) | Trigger sets that decide when the in-app message shows. Maximum 30. Omit or send &#x60;[]&#x60; to show on app open. |  [optional] |
|**redisplayDelay** | **Integer** | Seconds between showings to the same user. Send together with &#x60;redisplay_limit&#x60;. |  [optional] |
|**redisplayLimit** | **Integer** | Maximum re-showings per user. Send together with &#x60;redisplay_delay&#x60;. &#x60;2147483647&#x60; means unlimited. |  [optional] |
|**includedSegmentIds** | **List&lt;String&gt;** | UUIDs of the Segments the in-app message is shown to. Every ID must be a Segment of this app. |  [optional] |
|**excludedSegmentIds** | **List&lt;String&gt;** | UUIDs of the Segments the in-app message is never shown to. |  [optional] |



