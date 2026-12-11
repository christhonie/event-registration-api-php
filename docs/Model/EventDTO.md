# # EventDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional]
**name** | **mixed** |  |
**venue** | **mixed** |  | [optional]
**address** | **mixed** |  | [optional]
**city** | **mixed** |  | [optional]
**postal_code** | **mixed** |  | [optional]
**province** | **mixed** |  | [optional]
**country** | **mixed** |  | [optional]
**latitude** | **float** |  | [optional]
**longitude** | **float** |  | [optional]
**place_id** | **mixed** | Google place id the venue was filled from by the address search (GET /api/address/places/{placeId}). The Basics page shows a Verified address mark while it is set. Saving a change to an address field without a new place id clears it; the coordinates and the map picture are kept. Contract for a partial update: send placeId only with the venue fields of a place just chosen in the address search, never as a value echoed from the event as read. A placeId in a PATCH vouches for the address fields it comes with, even when it is the place already stored, so those fields keep the Verified mark; a form that sends back the stored placeId with fields typed by hand would keep the mark on an address Google never gave. Send null to clear it. A full update (PUT) carries the stored place along and keeps it only while no address field changes. | [optional]
**map_zoom** | **mixed** | Google map zoom of the event&#39;s map picture, 0 (the world) to 21 (a building). Saving a venue with coordinates draws the picture at this zoom, served at GET /api/public/events/{id}/map.png; with none set, the default zoom. Outside 0 to 21 the save is refused with 400 and error.mapZoomInvalid. | [optional]
**contact_email** | **mixed** |  | [optional]
**contact_name** | **mixed** |  | [optional]
**contact_url** | **mixed** |  | [optional]
**timezone** | **mixed** |  |
**start_date_time** | **\DateTime** |  |
**end_date_time** | **\DateTime** |  |
**all_day** | **bool** |  |
**ticket_url** | **mixed** |  | [optional]
**csa_membership_required** | **mixed** | Should CSA Membership checking be enabled for this event? If set it overrides the value set in the Series. |
**csa_license_required** | **mixed** | Should CSA License checking be enabled for this event? If set it overrides the value set in the Series. |
**csa_strict_registration** | **mixed** | Set to TRUE if CSA membership and license checking cannot be skipped during registration. If set it overrides the value set in the Series. |
**csa_day_license_disallow** | **mixed** | Set to TRUE to disapply CSA day licenses for this event. If set it overrides the value set in the Series. |
**csa_event_id** | **mixed** | CSA&#39;s own identifier for this event, sent with CSA membership and licence checks and required to issue a day licence. Event-level only: no Series value and no global fallback. Null when not configured. | [optional]
**allow_uci_license** | **mixed** | Accept a UCI (international) licence in place of a CSA licence. Event default; a category may override it. Omitted on a full update keeps the stored value; omitted on create means false. | [optional]
**auto_assign_numbers_on_registration** | **mixed** | Assign a race number to a participant as their registration completes. Needs a number type: turning it on without one is refused with 400. Omitted on a full update keeps the stored value; omitted on create means false. | [optional]
**sessions_enabled** | **mixed** | Split the programme into sessions on each day (E19). Turning it on puts every programme item in no session into the event&#39;s first session, which is created on the event&#39;s first day if the event has none. Omitted on a full update keeps the stored value; omitted on create means false. | [optional]
**team_entry** | **mixed** | Whether the event takes team entries (E15 Team entry). A registration is a team entry only while this is on and the registration process asks the team name and team category questions. Turning it on is refused while the event does not take its entries through this system; turning it off is always accepted. Omitted on a full update keeps the stored value; omitted on create means false. | [optional]
**team_list_slot** | **mixed** | Which of the event&#39;s custom lists, 1, 2 or 3, holds the team names (E15 Team entry). Any other value is refused with 400. Null when none is chosen. Omitted on a full update keeps the stored value; sent as null, it is cleared. | [optional]
**resolved_day_license_product** | [**\Idealogic\RegistrationAPI\Model\ProductDTO**](ProductDTO.md) | The day-licence product registration bills: the event&#39;s own productDayLicense, else the series&#39;. Filled on GET /events/{id} only; null elsewhere. Read-only: change it on the event or the series. | [optional] [readonly]
**age_calculation_date** | **mixed** | The date every age for this event is calculated on, e.g. 31 December of the race year under CSA rules. Null keeps each path&#39;s historical rule: today for category eligibility, 31 December of the event&#39;s start year for stored ages and import matching. | [optional]
**product_mode** | **mixed** | Determines how category products will be handled. If set it overrides the value set in the Series. |
**custom_list1_required** | **bool** |  |
**custom_list2_required** | **bool** |  |
**custom_list3_required** | **bool** |  |
**custom_list1_name** | **mixed** |  | [optional]
**custom_list2_name** | **mixed** |  | [optional]
**custom_list3_name** | **mixed** |  | [optional]
**preferred_timing_identifier** | **mixed** | Identifier the timing-system export / result-import round-trip uses for this event. Default PERSON_ID for new events. Read by the E08 upload screen to seed the participantIdMode dropdown. Optional on the wire — entity initializer + DB default ensure a non-null value at rest. | [optional]
**preferred_timing_identifier_locked_at** | **mixed** | When the first timing export locked preferredTimingIdentifier. Once set, an update that changes the identifier is refused with 409; POST /api/events/{id}/timing-identifier/override changes it with a reason and keeps the lock and this date. Set only by the export; ignored on write. | [optional] [readonly]
**published_at** | **mixed** | When the event becomes public. Null: a draft. Omitted on a full update keeps the stored value; sent as null clears it. | [optional]
**registration_opens_at** | **mixed** | When entries are first accepted. Null: registration is not open, or not offered through this system. Not later than the event end. Omitted on a full update keeps the stored value; sent as null clears it. | [optional]
**registration_closes_at** | **mixed** | When public registration ends. Null: it runs until the hard close. Not before registration opens, not after the hard close or the event end. Omitted on a full update keeps the stored value; sent as null clears it. | [optional]
**registration_hard_closes_at** | **mixed** | After this not even an override can enter. Null: the event start. May fall after the event start, for entries taken on the day, but not after the event end. Omitted on a full update keeps the stored value; sent as null clears it. | [optional]
**lifecycle_stage** | **mixed** | Where the event stands, worked out by the service from the lifecycle dates and the event start and end: DRAFT, PUBLISHED, OPEN, CLOSED (by override only until the hard close), IN_PROGRESS, COMPLETED. Read-only; ignored on write. | [optional] [readonly]
**source_registration_system** | [**\Idealogic\RegistrationAPI\Model\RegistrationSystemDTO**](RegistrationSystemDTO.md) | External registration system this event&#39;s participants were sourced from (US #769). Defaults the result-import source-system selector; scopes EXTERNAL_PERSON_UID resolution. | [optional]
**timing_provider** | **mixed** | The company or system that times the event (E16). Optional: send null to clear it (on a partial update, only when named). | [optional]
**number_type** | [**\Idealogic\RegistrationAPI\Model\NumberTypeDTO**](NumberTypeDTO.md) |  | [optional]
**tag_type** | [**\Idealogic\RegistrationAPI\Model\TagTypeDTO**](TagTypeDTO.md) |  | [optional]
**series** | [**\Idealogic\RegistrationAPI\Model\SeriesDTO**](SeriesDTO.md) |  | [optional]
**sanctioning_organisation** | [**\Idealogic\RegistrationAPI\Model\OrganisationDTO**](OrganisationDTO.md) |  |
**organiser** | [**\Idealogic\RegistrationAPI\Model\OrganisationDTO**](OrganisationDTO.md) |  |
**service_provider** | [**\Idealogic\RegistrationAPI\Model\OrganisationDTO**](OrganisationDTO.md) | The company that provides services to the event, such as registration or timing, and whose fee agreement applies to its income. Optional, with no default. Send it with an id to set it, or null to clear it (on a partial update, only when named); an id that names no organisation is refused with 400. Read back with its id and name. | [optional]
**product_default** | [**\Idealogic\RegistrationAPI\Model\ProductDTO**](ProductDTO.md) | The default Product to apply when entering for the event. If set it overrides the value set in the Series. | [optional]
**product_non_affiliated** | [**\Idealogic\RegistrationAPI\Model\ProductDTO**](ProductDTO.md) | The product an entry is priced on when no affiliation verified it. The default for the event&#39;s categories; a category&#39;s own takes precedence. Read back with its id and name. | [optional]
**product_number_add** | [**\Idealogic\RegistrationAPI\Model\ProductDTO**](ProductDTO.md) | The product to use when adding an additional number. If set it overrides the value set in the Series. | [optional]
**product_number_first** | [**\Idealogic\RegistrationAPI\Model\ProductDTO**](ProductDTO.md) | The product to use when adding the first number. If set it overrides the value set in the Series. | [optional]
**product_tag_add** | [**\Idealogic\RegistrationAPI\Model\ProductDTO**](ProductDTO.md) | The product to use when adding an additional tag. If set it overrides the value set in the Series. | [optional]
**product_tag_first** | [**\Idealogic\RegistrationAPI\Model\ProductDTO**](ProductDTO.md) | The product to use when adding the first tag. If set it overrides the value set in the Series. | [optional]
**product_day_license** | [**\Idealogic\RegistrationAPI\Model\ProductDTO**](ProductDTO.md) | The product billed for a CSA day licence. If set it overrides the value set in the Series. | [optional]
**custom_list1** | [**\Idealogic\RegistrationAPI\Model\CustomListDTO**](CustomListDTO.md) | Custom code list 1 - Codes from this list can be used for participant list_1 entries. | [optional]
**custom_list2** | [**\Idealogic\RegistrationAPI\Model\CustomListDTO**](CustomListDTO.md) | Custom code list 2 - Codes from this list can be used for participant list_2 entries. | [optional]
**custom_list3** | [**\Idealogic\RegistrationAPI\Model\CustomListDTO**](CustomListDTO.md) | Custom code list 3 - Codes from this list can be used for participant list_3 entries. | [optional]
**enrol_process** | [**\Idealogic\RegistrationAPI\Model\ProcessDefinitionDTO**](ProcessDefinitionDTO.md) |  | [optional]
**categories** | **mixed** | Categories used by the event. | [optional]
**event_race_types** | **mixed** |  | [optional]
**participant_count** | **mixed** | Active participants entered for this event. Derived per request; ignored on write. | [optional] [readonly]
**open_follow_ups** | **mixed** | Post-event work still open. Filled only for status&#x3D;recent; ignored on write. | [optional] [readonly]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
