

# InAppMessageDetail

Full in-app message returned by View in-app message.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | UUID of the in-app message. |  [optional] |
|**appId** | **String** | UUID of the app that owns the in-app message. |  [optional] |
|**name** | **String** | Name shown in the dashboard. |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) | &#x60;scheduled&#x60; (enabled, before &#x60;start_time&#x60;), &#x60;active&#x60;, &#x60;complete&#x60; (past &#x60;end_time&#x60;), or &#x60;disabled&#x60; (paused or saved as a draft). |  [optional] |
|**enabled** | **Boolean** | &#x60;false&#x60; while the in-app message is paused or saved as a draft. |  [optional] |
|**isActive** | **Boolean** | &#x60;true&#x60; when the in-app message is enabled and inside its schedule. |  [optional] |
|**startTime** | **String** | When the in-app message becomes eligible to display. |  [optional] |
|**endTime** | **String** | When the in-app message stops displaying. &#x60;null&#x60; means no end. |  [optional] |
|**createdAt** | **String** | When the in-app message was created. |  [optional] |
|**createdSource** | [**CreatedSourceEnum**](#CreatedSourceEnum) | &#x60;api&#x60; for in-app messages created through this API, otherwise &#x60;dashboard&#x60;. |  [optional] |
|**labelIds** | **List&lt;String&gt;** | Dashboard labels on the in-app message. Can be &#x60;null&#x60;. Read-only. |  [optional] |
|**displayDuration** | **Integer** | Seconds the in-app message stays on screen. &#x60;0&#x60; keeps it until dismissed. |  [optional] |
|**redisplayDelay** | **Integer** | Seconds between showings to the same user. &#x60;null&#x60; with a &#x60;null&#x60; &#x60;redisplay_limit&#x60; means the in-app message shows once. |  [optional] |
|**redisplayLimit** | **Integer** | Maximum re-showings per user. &#x60;2147483647&#x60; means unlimited. |  [optional] |
|**includedSegmentIds** | **List&lt;String&gt;** | UUIDs of the Segments the in-app message is shown to. |  [optional] |
|**excludedSegmentIds** | **List&lt;String&gt;** | UUIDs of the Segments the in-app message is never shown to. |  [optional] |
|**triggers** | [**List&lt;InAppMessageTriggerSet&gt;**](InAppMessageTriggerSet.md) | Trigger sets. The in-app message shows when any set fires. An empty array means the in-app message shows on app open. |  [optional] |
|**html** | **String** | The in-app message&#39;s HTML. For an in-app message with language variants, the HTML of its default language. For an in-app message built with the Block Editor, the rendered HTML of its default language. |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| SCHEDULED | &quot;scheduled&quot; |
| ACTIVE | &quot;active&quot; |
| COMPLETE | &quot;complete&quot; |
| DISABLED | &quot;disabled&quot; |



## Enum: CreatedSourceEnum

| Name | Value |
|---- | -----|
| API | &quot;api&quot; |
| DASHBOARD | &quot;dashboard&quot; |



