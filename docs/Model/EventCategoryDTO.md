# # EventCategoryDTO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **mixed** |  | [optional]
**name** | **mixed** |  |
**min_age** | **mixed** | Effective minimum allowed age — cascaded from seriesCategory or sourceCategory if not set locally. Set null on write to clear the local override and re-inherit. | [optional]
**max_age** | **mixed** | Effective maximum allowed age — cascaded from seriesCategory or sourceCategory if not set locally. Set null on write to clear the local override and re-inherit. | [optional]
**gender** | **mixed** | Effective gender restriction — cascaded from seriesCategory or sourceCategory if not set locally. Set null on write to clear the local override and re-inherit. | [optional]
**entry_category** | **mixed** | Effective entry-allowed flag — cascaded from seriesCategory if not set locally. Null means no inherited policy. | [optional]
**race_category** | **mixed** | Effective race-allowed flag — cascaded from seriesCategory if not set locally. Null means no inherited policy. | [optional]
**source_category** | [**\Idealogic\RegistrationAPI\Model\CategoryDTO**](CategoryDTO.md) | Effective sourceCategory — the organisational Category template. On an event-level row this cascades from seriesCategory.sourceCategory if not set locally. The parentage rule forbids setting both sourceCategory and seriesCategory on the same event-level row. | [optional]
**product** | [**\Idealogic\RegistrationAPI\Model\ProductDTO**](ProductDTO.md) | Effective product — cascaded from seriesCategory if not set locally. Used when creating an entry based on this category. | [optional]
**product_non_affiliated** | [**\Idealogic\RegistrationAPI\Model\ProductDTO**](ProductDTO.md) | The product an entry in this category is priced on when no affiliation verified it. Takes precedence over the event&#39;s. Not cascaded from seriesCategory. Read back with its id and name. | [optional]
**series_category** | [**\Idealogic\RegistrationAPI\Model\EventCategoryDTO**](EventCategoryDTO.md) | If this is an Event category, this is the underlying Series category it is based on. | [optional]
**feeder_categories** | **mixed** | Event Categories that feed into this event. Only applicable for race categories (raceCategory &#x3D; true) and where sourceCategories are not set (thus ad-hoc EventCategories). | [optional]
**series** | [**\Idealogic\RegistrationAPI\Model\SeriesDTO**](SeriesDTO.md) |  | [optional]
**event** | [**\Idealogic\RegistrationAPI\Model\EventDTO**](EventDTO.md) |  | [optional]
**target_categories** | **mixed** | Race categories that draw from this category (the reverse of feederCategories), with id and name, so the Categories page can list what this category feeds. Read-only: change it on the race category&#39;s feederCategories. | [optional] [readonly]
**csa_membership_required** | **mixed** | Category override of the event&#39;s CSA membership requirement. Null: the category follows the event. | [optional]
**csa_license_required** | **mixed** | Category override of the event&#39;s CSA licence requirement. Null: the category follows the event. | [optional]
**allow_uci_license** | **mixed** | Category override of whether a UCI licence is accepted. Null: the category follows the event. | [optional]
**default_number_sub_type** | [**\Idealogic\RegistrationAPI\Model\NumberTypeDTO**](NumberTypeDTO.md) | Effective primary number sub-type for automatic assignment, cascaded from the series category if not set locally. Null: numbers come from the event&#39;s number type with no sub-type filter. Set null on write to clear the local value and re-inherit. | [optional]
**default_number_sub_type2** | [**\Idealogic\RegistrationAPI\Model\NumberTypeDTO**](NumberTypeDTO.md) | Effective secondary number sub-type, cascaded from the series category if not set locally. Set null on write to clear the local value and re-inherit. | [optional]
**default_number_sub_type_local** | [**\Idealogic\RegistrationAPI\Model\NumberTypeDTO**](NumberTypeDTO.md) | Raw primary sub-type column (null &#x3D; inherited). | [optional] [readonly]
**default_number_sub_type_origin** | **mixed** | Where the effective primary sub-type came from. | [optional] [readonly]
**default_number_sub_type2_local** | [**\Idealogic\RegistrationAPI\Model\NumberTypeDTO**](NumberTypeDTO.md) | Raw secondary sub-type column (null &#x3D; inherited). | [optional] [readonly]
**default_number_sub_type2_origin** | **mixed** | Where the effective secondary sub-type came from. | [optional] [readonly]
**participant_count** | **mixed** | Active participants in this category. Filled on the category list and single read; ignored on write. | [optional] [readonly]
**name_local** | **mixed** | Raw name column (null &#x3D; inherited from seriesCategory or sourceCategory). | [optional] [readonly]
**name_origin** | **mixed** | Where the effective name value came from. | [optional] [readonly]
**min_age_local** | **mixed** | Raw minAge column (null &#x3D; inherited). | [optional] [readonly]
**min_age_origin** | **mixed** | Where the effective minAge value came from. | [optional] [readonly]
**max_age_local** | **mixed** | Raw maxAge column (null &#x3D; inherited). | [optional] [readonly]
**max_age_origin** | **mixed** | Where the effective maxAge value came from. | [optional] [readonly]
**gender_local** | **mixed** | Raw gender column (null &#x3D; inherited; distinct from UNKNOWN which is a legitimate value). | [optional] [readonly]
**gender_origin** | **mixed** | Where the effective gender value came from. | [optional] [readonly]
**entry_category_local** | **mixed** | Raw entryCategory column (null &#x3D; no inherited policy). | [optional] [readonly]
**entry_category_origin** | **mixed** | Where the effective entryCategory policy came from. | [optional] [readonly]
**race_category_local** | **mixed** | Raw raceCategory column (null &#x3D; no inherited policy). | [optional] [readonly]
**race_category_origin** | **mixed** | Where the effective raceCategory policy came from. | [optional] [readonly]
**source_category_local** | [**\Idealogic\RegistrationAPI\Model\CategoryDTO**](CategoryDTO.md) | Raw sourceCategory FK (null &#x3D; inherited from seriesCategory; never both set on an event-level row). | [optional] [readonly]
**source_category_origin** | **mixed** | Where the effective sourceCategory came from. | [optional] [readonly]
**product_local** | [**\Idealogic\RegistrationAPI\Model\ProductDTO**](ProductDTO.md) | Raw product FK (null &#x3D; inherited from seriesCategory). | [optional] [readonly]
**product_origin** | **mixed** | Where the effective product came from. | [optional] [readonly]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
