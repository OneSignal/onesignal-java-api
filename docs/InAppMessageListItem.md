

# InAppMessageListItem

Summary of an in-app message returned by the list endpoint.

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



