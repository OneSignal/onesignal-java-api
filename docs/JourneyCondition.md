

# JourneyCondition

A branch condition. The kind field selects which other fields apply.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**kind** | [**KindEnum**](#KindEnum) | Condition kind. Selects which other fields apply. |  |
|**includedSegmentIds** | **List&lt;String&gt;** | segment_membership conditions: Segment UUIDs the user must belong to. |  [optional] |
|**excludedSegmentIds** | **List&lt;String&gt;** | segment_membership conditions: Segment UUIDs the user must not belong to. |  [optional] |
|**action** | [**ActionEnum**](#ActionEnum) | on_notification_action conditions: the notification action to branch on. The sending node&#39;s channel must support it. New or changed conditions can&#39;t use not_received, not_clicked, or not_opened. Older Journeys may still store and return them. |  [optional] |
|**sendingNodeId** | **String** | on_notification_action conditions: id of the sending node this action refers to. Returned on reads; accepted on write. |  [optional] |
|**clientNodeId** | **String** | on_notification_action conditions: write-only alternative to sending_node_id. References the sending node by its client_node_id. |  [optional] |
|**name** | **String** | event_trigger conditions: event name, up to 255 characters. |  [optional] |
|**attributes** | **List&lt;List&lt;JourneyEventAttribute&gt;&gt;** | Event attribute matchers, as a list of condition groups. Send a single group whose conditions are AND&#39;d together. More than one group is rejected. |  [optional] |
|**entryEventMatchAttributes** | **List&lt;Object&gt;** | event_trigger conditions: match incoming event properties against the journey&#39;s entry event. Only valid on event-triggered journeys. Each item must have entry_event_key and incoming_event_key, and both values must be non-empty strings. |  [optional] |



## Enum: KindEnum

| Name | Value |
|---- | -----|
| SEGMENT_MEMBERSHIP | &quot;segment_membership&quot; |
| ON_NOTIFICATION_ACTION | &quot;on_notification_action&quot; |
| EVENT_TRIGGER | &quot;event_trigger&quot; |



## Enum: ActionEnum

| Name | Value |
|---- | -----|
| RECEIVED | &quot;received&quot; |
| CLICKED | &quot;clicked&quot; |
| OPENED | &quot;opened&quot; |
| SENT | &quot;sent&quot; |
| FAILED | &quot;failed&quot; |
| UNSUBSCRIBED | &quot;unsubscribed&quot; |
| REPORTED_AS_SPAM | &quot;reported_as_spam&quot; |
| HARD_BOUNCED | &quot;hard_bounced&quot; |
| SUPPRESSED | &quot;suppressed&quot; |
| REPLIED | &quot;replied&quot; |
| NOT_RECEIVED | &quot;not_received&quot; |
| NOT_CLICKED | &quot;not_clicked&quot; |
| NOT_OPENED | &quot;not_opened&quot; |



