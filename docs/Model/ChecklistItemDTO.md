# # ChecklistItemDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **mixed** | Stable code of the item, for example TERMS. A task is ticked by this code. | [optional]
**kind** | **mixed** | RULE: EMS checks it, and it clears by itself. TASK: the operator ticks it. | [optional]
**label** | **mixed** | The label, in the operator&#39;s words. | [optional]
**sub** | **mixed** | The line under the label, such as the figure a rule read; absent when there is none. | [optional]
**done** | **mixed** | A rule item with no findings, or a ticked task item. | [optional]
**blocked** | **mixed** | Open, and held back by an error elsewhere in its stage (the go-live switch). | [optional]
**severity** | **mixed** | The worst severity among the findings; absent when there are none. | [optional]
**findings** | **mixed** | What the rule found: each with severity, message, and the page and place that fix it. Empty for a task. | [optional]
**screen** | **mixed** | The event screen outside the Configuration tab that fixes it; absent when the findings say where. | [optional]
**ticked_by** | **mixed** | Who ticked the task, as stored: the operator&#39;s sign-in subject or an API key&#39;s label; absent while it is not ticked. | [optional]
**ticked_by_display_name** | **mixed** | The name of the person who ticked the task, from their account, or the API key&#39;s label; absent while it is not ticked, or when the stored subject belongs to no account. | [optional]
**ticked_at** | **mixed** | When the task was ticked; absent while it is not ticked. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
