

# InAppMessageTriggerCondition


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | UUID of the condition. Returned in responses. Optional in requests. |  [optional] |
|**kind** | [**KindEnum**](#KindEnum) | &#x60;custom&#x60; compares a trigger your app sets through the SDK. &#x60;session_time&#x60; is seconds since the current session started. &#x60;min_time_since&#x60; is seconds since the last in-app message was shown. |  |
|**property** | **String** | The trigger key your app sets through the SDK. Required for &#x60;custom&#x60;. Omit for the time kinds. |  [optional] |
|**operator** | [**OperatorEnum**](#OperatorEnum) | How the trigger value is compared with &#x60;value&#x60;. |  |
|**value** | **Object** | A string for &#x60;custom&#x60;. An integer from &#x60;1&#x60; to &#x60;2147483647&#x60; for &#x60;session_time&#x60; and &#x60;min_time_since&#x60;. Not required for &#x60;custom&#x60; with &#x60;exists&#x60; or &#x60;not_exists&#x60;. |  [optional] |



## Enum: KindEnum

| Name | Value |
|---- | -----|
| CUSTOM | &quot;custom&quot; |
| SESSION_TIME | &quot;session_time&quot; |
| MIN_TIME_SINCE | &quot;min_time_since&quot; |



## Enum: OperatorEnum

| Name | Value |
|---- | -----|
| GREATER | &quot;greater&quot; |
| LESS | &quot;less&quot; |
| GREATER_OR_EQUAL | &quot;greater_or_equal&quot; |
| LESS_OR_EQUAL | &quot;less_or_equal&quot; |
| EQUAL | &quot;equal&quot; |
| NOT_EQUAL | &quot;not_equal&quot; |
| EXISTS | &quot;exists&quot; |
| NOT_EXISTS | &quot;not_exists&quot; |



