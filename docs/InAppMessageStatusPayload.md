

# InAppMessageStatusPayload


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**status** | [**StatusEnum**](#StatusEnum) | The in-app message&#39;s new status: &#x60;disabled&#x60; after pausing. &#x60;active&#x60;, &#x60;scheduled&#x60;, or &#x60;complete&#x60; after resuming, depending on its schedule. |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| SCHEDULED | &quot;scheduled&quot; |
| ACTIVE | &quot;active&quot; |
| COMPLETE | &quot;complete&quot; |
| DISABLED | &quot;disabled&quot; |



