# # ProgramEntryDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **mixed** |  | [optional]
**name** | **mixed** |  |
**type** | **mixed** | EVENT starts races and is numbered; INTERVAL (shown as Break), PRIZE_GIVING, CLOSE_OF_DAY and PRACTICE are not races and are not numbered. |
**session** | **mixed** | For multi-day events this refers to the day number, where the first day is day 1. | [optional]
**event_reference_number** | **mixed** | The numeric reference of the event for display purposes. | [optional]
**active** | **mixed** | To remove the entry from the program it can be set as disabled. | [optional]
**seq** | **mixed** | The sequence of this event within the overall event program. | [optional]
**date_time** | **mixed** |  | [optional]
**next** | [**\Idealogic\RegistrationAPI\Model\ProgramEntryDTO**](ProgramEntryDTO.md) | The next related event in the program, i.e. for multi-round races. | [optional]
**prev** | [**\Idealogic\RegistrationAPI\Model\ProgramEntryDTO**](ProgramEntryDTO.md) | The previous related event in the program, i.e. for multi-round races. | [optional]
**event** | [**\Idealogic\RegistrationAPI\Model\EventDTO**](EventDTO.md) | The Event this ProgramEntry item is related to. | [optional]
**program_session** | [**\Idealogic\RegistrationAPI\Model\ProgramEntrySession**](ProgramEntrySession.md) | The session the item is in, or null. On a write only id is read, and the session must belong to the item&#39;s event. Omitted on a full or partial update keeps the stored session; null takes the item out of its session. | [optional]
**races** | **mixed** | The races the item starts, with category, race type code and entries; several races here start together and are judged separately. Filled on GET; empty on an item that is not a race. Ignored on write. | [optional] [readonly]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
