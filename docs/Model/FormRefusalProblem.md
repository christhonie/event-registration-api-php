# # FormRefusalProblem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **mixed** |  | [optional]
**title** | **mixed** |  |
**status** | **mixed** |  |
**detail** | **mixed** | Why the step was refused, written for the person registering. |
**instance** | **mixed** |  | [optional]
**message** | **mixed** | The translation key of the refusal, error.http.409. |
**path** | **mixed** | The request path. |
**error_code** | **mixed** | Present when the refusal has a code in the service&#39;s error register: TEAM-NO-LIST when the event is not fully set up for a question, or TEAM-NO-CATEGORY when no category takes the whole team, which the person registering can put right. The detail then gives the code to quote to the organiser. | [optional]
**process_state** | **mixed** | Present when the registration was refused because it has already been completed or was cancelled: its state, DONE or CANCEL. | [optional]
**order_id** | **mixed** | Present with processState when the refused registration has an order, so the client can still send the person registering to pay it. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
