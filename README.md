# EventRegistrationClient

Administrative services for managing events and members

For more information, please visit [http://www.idealogic.co.za](http://www.idealogic.co.za).

## Installation & Usage

### Requirements

PHP 7.4 and later.
Should also work with PHP 8.0.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/GIT_USER_ID/GIT_REPO_ID.git"
    }
  ],
  "require": {
    "GIT_USER_ID/GIT_REPO_ID": "*@dev"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
<?php
require_once('/path/to/EventRegistrationClient/vendor/autoload.php');
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



// Configure API key authorization: apiKey
$config = Idealogic\RegistrationAPI\Configuration::getDefaultConfiguration()->setApiKey('X-API-KEY', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Idealogic\RegistrationAPI\Configuration::getDefaultConfiguration()->setApiKeyPrefix('X-API-KEY', 'Bearer');

// Configure Bearer (JWT) authorization: jwt
$config = Idealogic\RegistrationAPI\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Idealogic\RegistrationAPI\Api\AffiliationOrderResourceApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$affiliation_order_report_dto = new \Idealogic\RegistrationAPI\Model\AffiliationOrderReportDTO(); // \Idealogic\RegistrationAPI\Model\AffiliationOrderReportDTO

try {
    $result = $apiInstance->reportAffiliationOrder($affiliation_order_report_dto);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AffiliationOrderResourceApi->reportAffiliationOrder: ', $e->getMessage(), PHP_EOL;
}

```

## API Endpoints

All URIs are relative to *http://localhost*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AffiliationOrderResourceApi* | [**reportAffiliationOrder**](docs/Api/AffiliationOrderResourceApi.md#reportaffiliationorder) | **POST** /api/affiliations/order | Report an affiliation order&#39;s state
*MembershipResourceExApi* | [**addMembership**](docs/Api/MembershipResourceExApi.md#addmembership) | **POST** /api/memberships/add | 
*MembershipResourceExApi* | [**enrolMemberships**](docs/Api/MembershipResourceExApi.md#enrolmemberships) | **POST** /api/memberships/enrol | 
*MembershipResourceExApi* | [**getImportResults1**](docs/Api/MembershipResourceExApi.md#getimportresults1) | **GET** /api/memberships/import/{jobId} | 
*MembershipResourceExApi* | [**getLinkedMembers**](docs/Api/MembershipResourceExApi.md#getlinkedmembers) | **GET** /api/memberships/linkedStatus/{externalUserId} | 
*MembershipResourceExApi* | [**getMemberStatusByLatestPeriodForMembershipType**](docs/Api/MembershipResourceExApi.md#getmemberstatusbylatestperiodformembershiptype) | **GET** /api/memberships/status/latestPeriod | 
*MembershipResourceExApi* | [**getMembershipAttachment**](docs/Api/MembershipResourceExApi.md#getmembershipattachment) | **GET** /api/memberships/attachment/{uuid} | 
*MembershipResourceExApi* | [**getMyLinkedMembers**](docs/Api/MembershipResourceExApi.md#getmylinkedmembers) | **GET** /api/memberships/my-linked-status | 
*MembershipResourceExApi* | [**importMemberships**](docs/Api/MembershipResourceExApi.md#importmemberships) | **PUT** /api/memberships/import | 
*MembershipResourceExApi* | [**updateMembershipOrder**](docs/Api/MembershipResourceExApi.md#updatemembershiporder) | **POST** /api/memberships/order | 
*OrderResourceExApi* | [**getParticipantOrder**](docs/Api/OrderResourceExApi.md#getparticipantorder) | **GET** /api/orders/create-cart/participants/{id} | 
*OrderResourceExApi* | [**patchParticipantOrder**](docs/Api/OrderResourceExApi.md#patchparticipantorder) | **PATCH** /api/orders/participant/{id} | 
*OrderResourceExApi* | [**updateParticipantOrder**](docs/Api/OrderResourceExApi.md#updateparticipantorder) | **PUT** /api/orders/participant/{id} | 
*OrganisationResourceApi* | [**createOrganisation**](docs/Api/OrganisationResourceApi.md#createorganisation) | **POST** /api/organisations | 
*OrganisationResourceApi* | [**deleteOrganisation**](docs/Api/OrganisationResourceApi.md#deleteorganisation) | **DELETE** /api/organisations/{id} | 
*OrganisationResourceApi* | [**getAllOrganisations**](docs/Api/OrganisationResourceApi.md#getallorganisations) | **GET** /api/organisations | 
*OrganisationResourceApi* | [**getOrganisation**](docs/Api/OrganisationResourceApi.md#getorganisation) | **GET** /api/organisations/{id} | 
*OrganisationResourceApi* | [**partialUpdateOrganisation**](docs/Api/OrganisationResourceApi.md#partialupdateorganisation) | **PATCH** /api/organisations/{id} | 
*OrganisationResourceApi* | [**updateOrganisation**](docs/Api/OrganisationResourceApi.md#updateorganisation) | **PUT** /api/organisations/{id} | 
*PersonResourceApi* | [**createPerson**](docs/Api/PersonResourceApi.md#createperson) | **POST** /api/people | 
*PersonResourceApi* | [**deletePerson**](docs/Api/PersonResourceApi.md#deleteperson) | **DELETE** /api/people/{id} | 
*PersonResourceApi* | [**findByID**](docs/Api/PersonResourceApi.md#findbyid) | **GET** /api/people/findById | 
*PersonResourceApi* | [**findByIdDetails**](docs/Api/PersonResourceApi.md#findbyiddetails) | **POST** /api/people/idsearch | 
*PersonResourceApi* | [**findByUserKeyOrCreate**](docs/Api/PersonResourceApi.md#findbyuserkeyorcreate) | **GET** /api/people/findByUserKeyOrCreate | 
*PersonResourceApi* | [**getAllLinkedOrgUsersByPrincipal**](docs/Api/PersonResourceApi.md#getalllinkedorgusersbyprincipal) | **GET** /api/people/linked-to-principal | 
*PersonResourceApi* | [**getAllPeople**](docs/Api/PersonResourceApi.md#getallpeople) | **GET** /api/people | 
*PersonResourceApi* | [**getMemberView**](docs/Api/PersonResourceApi.md#getmemberview) | **GET** /api/people/{id}/member-view | 
*PersonResourceApi* | [**getPerson**](docs/Api/PersonResourceApi.md#getperson) | **GET** /api/people/{id} | 
*PersonResourceApi* | [**match**](docs/Api/PersonResourceApi.md#match) | **GET** /api/people/match | 
*PersonResourceApi* | [**memberSearch**](docs/Api/PersonResourceApi.md#membersearch) | **POST** /api/people/member-search | 
*PersonResourceApi* | [**partialUpdatePerson**](docs/Api/PersonResourceApi.md#partialupdateperson) | **PATCH** /api/people/{id} | 
*PersonResourceApi* | [**queryPerson**](docs/Api/PersonResourceApi.md#queryperson) | **GET** /api/people/query | 
*PersonResourceApi* | [**updatePerson**](docs/Api/PersonResourceApi.md#updateperson) | **PUT** /api/people/{id} | 

## Models

- [AcceptOnAccountRequestDTO](docs/Model/AcceptOnAccountRequestDTO.md)
- [AccessUpgradeRequest](docs/Model/AccessUpgradeRequest.md)
- [AccessUpgradeResponse](docs/Model/AccessUpgradeResponse.md)
- [AddressSearchStatusDTO](docs/Model/AddressSearchStatusDTO.md)
- [AddressSuggestionDTO](docs/Model/AddressSuggestionDTO.md)
- [Adjustment](docs/Model/Adjustment.md)
- [Adjustments](docs/Model/Adjustments.md)
- [AffiliateCriteriaDTO](docs/Model/AffiliateCriteriaDTO.md)
- [AffiliateDetailDTO](docs/Model/AffiliateDetailDTO.md)
- [AffiliateDirectoryEntryDTO](docs/Model/AffiliateDirectoryEntryDTO.md)
- [AffiliatePeriodDTO](docs/Model/AffiliatePeriodDTO.md)
- [AffiliatePeriodSummaryDTO](docs/Model/AffiliatePeriodSummaryDTO.md)
- [AffiliateTypeDTO](docs/Model/AffiliateTypeDTO.md)
- [AffiliationDTO](docs/Model/AffiliationDTO.md)
- [AffiliationDetailDTO](docs/Model/AffiliationDetailDTO.md)
- [AffiliationFormDTO](docs/Model/AffiliationFormDTO.md)
- [AffiliationHandledByDTO](docs/Model/AffiliationHandledByDTO.md)
- [AffiliationLineProductDTO](docs/Model/AffiliationLineProductDTO.md)
- [AffiliationOrderLineDTO](docs/Model/AffiliationOrderLineDTO.md)
- [AffiliationOrderRefDTO](docs/Model/AffiliationOrderRefDTO.md)
- [AffiliationOrderReportDTO](docs/Model/AffiliationOrderReportDTO.md)
- [AffiliationReasonDTO](docs/Model/AffiliationReasonDTO.md)
- [AffiliationRowDTO](docs/Model/AffiliationRowDTO.md)
- [AffiliationStandingDTO](docs/Model/AffiliationStandingDTO.md)
- [AffiliationStatusChangeDTO](docs/Model/AffiliationStatusChangeDTO.md)
- [AffiliationTotalsDTO](docs/Model/AffiliationTotalsDTO.md)
- [AgeBand](docs/Model/AgeBand.md)
- [Ages](docs/Model/Ages.md)
- [AssignableNumbersDTO](docs/Model/AssignableNumbersDTO.md)
- [Attribution](docs/Model/Attribution.md)
- [AutoAssignResultDTO](docs/Model/AutoAssignResultDTO.md)
- [BankingDetailsDTO](docs/Model/BankingDetailsDTO.md)
- [BarcodeDTO](docs/Model/BarcodeDTO.md)
- [Basics](docs/Model/Basics.md)
- [BillingAddressDTO](docs/Model/BillingAddressDTO.md)
- [BillingDetailsDTO](docs/Model/BillingDetailsDTO.md)
- [BulkNumberIdsRequest](docs/Model/BulkNumberIdsRequest.md)
- [BulkRaceNumberActionResponseDTO](docs/Model/BulkRaceNumberActionResponseDTO.md)
- [BulkResultImportResponseDTO](docs/Model/BulkResultImportResponseDTO.md)
- [CandidateEntityDTO](docs/Model/CandidateEntityDTO.md)
- [Categories](docs/Model/Categories.md)
- [Category](docs/Model/Category.md)
- [CategoryByEvent](docs/Model/CategoryByEvent.md)
- [CategoryCell](docs/Model/CategoryCell.md)
- [CategoryChangePreviewDTO](docs/Model/CategoryChangePreviewDTO.md)
- [CategoryChangeRequestDTO](docs/Model/CategoryChangeRequestDTO.md)
- [CategoryChangeResultDTO](docs/Model/CategoryChangeResultDTO.md)
- [CategoryDTO](docs/Model/CategoryDTO.md)
- [CategoryEntriesDTO](docs/Model/CategoryEntriesDTO.md)
- [CategoryFillDTO](docs/Model/CategoryFillDTO.md)
- [CategoryImpactDTO](docs/Model/CategoryImpactDTO.md)
- [CategoryImpactParticipant](docs/Model/CategoryImpactParticipant.md)
- [CategoryInUseProblem](docs/Model/CategoryInUseProblem.md)
- [CategoryResult](docs/Model/CategoryResult.md)
- [CategoryRow](docs/Model/CategoryRow.md)
- [CategoryUsageDTO](docs/Model/CategoryUsageDTO.md)
- [CategoryUsageItem](docs/Model/CategoryUsageItem.md)
- [CategoryUsageReason](docs/Model/CategoryUsageReason.md)
- [CellMappingUpdateDTO](docs/Model/CellMappingUpdateDTO.md)
- [Change](docs/Model/Change.md)
- [ChargeInvoiceDTO](docs/Model/ChargeInvoiceDTO.md)
- [ChargeInvoiceRequestDTO](docs/Model/ChargeInvoiceRequestDTO.md)
- [ChargeType](docs/Model/ChargeType.md)
- [ChecklistItemDTO](docs/Model/ChecklistItemDTO.md)
- [CloseBatchResponseDTO](docs/Model/CloseBatchResponseDTO.md)
- [ColumnMappingCandidateDTO](docs/Model/ColumnMappingCandidateDTO.md)
- [ColumnMappingTemplateDTO](docs/Model/ColumnMappingTemplateDTO.md)
- [ColumnMappingUpdateDTO](docs/Model/ColumnMappingUpdateDTO.md)
- [CommunicationLogDTO](docs/Model/CommunicationLogDTO.md)
- [ConfigurationSummaryDTO](docs/Model/ConfigurationSummaryDTO.md)
- [ConflictSample](docs/Model/ConflictSample.md)
- [ContributionDTO](docs/Model/ContributionDTO.md)
- [CountedAmountDTO](docs/Model/CountedAmountDTO.md)
- [CountryDTO](docs/Model/CountryDTO.md)
- [Counts](docs/Model/Counts.md)
- [CourseDTO](docs/Model/CourseDTO.md)
- [CourseInUseProblem](docs/Model/CourseInUseProblem.md)
- [CourseRemovalDTO](docs/Model/CourseRemovalDTO.md)
- [CourseTypeDTO](docs/Model/CourseTypeDTO.md)
- [CreateOperationalBatchRequest](docs/Model/CreateOperationalBatchRequest.md)
- [CsaCheckRequest](docs/Model/CsaCheckRequest.md)
- [CsaCheckResponse](docs/Model/CsaCheckResponse.md)
- [CsaDayLicenseRequest](docs/Model/CsaDayLicenseRequest.md)
- [CsaDayLicenseResponse](docs/Model/CsaDayLicenseResponse.md)
- [CsaMembershipResponse](docs/Model/CsaMembershipResponse.md)
- [CustomList](docs/Model/CustomList.md)
- [CustomListColumn](docs/Model/CustomListColumn.md)
- [CustomListDTO](docs/Model/CustomListDTO.md)
- [CustomListValue](docs/Model/CustomListValue.md)
- [CustomListValueDTO](docs/Model/CustomListValueDTO.md)
- [DataShare](docs/Model/DataShare.md)
- [Day](docs/Model/Day.md)
- [DeliveryResult](docs/Model/DeliveryResult.md)
- [DetachedPeer](docs/Model/DetachedPeer.md)
- [DisciplineDTO](docs/Model/DisciplineDTO.md)
- [DnfRow](docs/Model/DnfRow.md)
- [EmailAttachment](docs/Model/EmailAttachment.md)
- [EmailMessage](docs/Model/EmailMessage.md)
- [EmailRecipient](docs/Model/EmailRecipient.md)
- [EmailTemplateDTO](docs/Model/EmailTemplateDTO.md)
- [EmbeddedLinkedPersonDTO](docs/Model/EmbeddedLinkedPersonDTO.md)
- [EnabledToggleRequestDTO](docs/Model/EnabledToggleRequestDTO.md)
- [EndRequest](docs/Model/EndRequest.md)
- [Entries](docs/Model/Entries.md)
- [Entry](docs/Model/Entry.md)
- [EventCategoryDTO](docs/Model/EventCategoryDTO.md)
- [EventChargeDTO](docs/Model/EventChargeDTO.md)
- [EventChargeMultiplierDTO](docs/Model/EventChargeMultiplierDTO.md)
- [EventChargeRequestDTO](docs/Model/EventChargeRequestDTO.md)
- [EventChargeReversalDTO](docs/Model/EventChargeReversalDTO.md)
- [EventChargesDTO](docs/Model/EventChargesDTO.md)
- [EventChecklistDTO](docs/Model/EventChecklistDTO.md)
- [EventChecklistSection](docs/Model/EventChecklistSection.md)
- [EventChecklistStage](docs/Model/EventChecklistStage.md)
- [EventContributionDTO](docs/Model/EventContributionDTO.md)
- [EventCopyPreview](docs/Model/EventCopyPreview.md)
- [EventCopySource](docs/Model/EventCopySource.md)
- [EventDTO](docs/Model/EventDTO.md)
- [EventDraftCreated](docs/Model/EventDraftCreated.md)
- [EventDraftDTO](docs/Model/EventDraftDTO.md)
- [EventExpenseDTO](docs/Model/EventExpenseDTO.md)
- [EventExpenseRequestDTO](docs/Model/EventExpenseRequestDTO.md)
- [EventExpenseReversalDTO](docs/Model/EventExpenseReversalDTO.md)
- [EventExpensesDTO](docs/Model/EventExpensesDTO.md)
- [EventLinkedStatusDTO](docs/Model/EventLinkedStatusDTO.md)
- [EventParticipantAddResponseDTO](docs/Model/EventParticipantAddResponseDTO.md)
- [EventParticipantCandidateDTO](docs/Model/EventParticipantCandidateDTO.md)
- [EventParticipantDTO](docs/Model/EventParticipantDTO.md)
- [EventParticipantImportResultDTO](docs/Model/EventParticipantImportResultDTO.md)
- [EventParticipantRaceDTO](docs/Model/EventParticipantRaceDTO.md)
- [EventParticipantRegistrationDTO](docs/Model/EventParticipantRegistrationDTO.md)
- [EventParticipantRosterDTO](docs/Model/EventParticipantRosterDTO.md)
- [EventParticipantRosterEntryDTO](docs/Model/EventParticipantRosterEntryDTO.md)
- [EventParticipantStatsDTO](docs/Model/EventParticipantStatsDTO.md)
- [EventProfitDTO](docs/Model/EventProfitDTO.md)
- [EventRaceNumberAssignmentDTO](docs/Model/EventRaceNumberAssignmentDTO.md)
- [EventRaceTypeDTO](docs/Model/EventRaceTypeDTO.md)
- [EventRef](docs/Model/EventRef.md)
- [EventResultSetDTO](docs/Model/EventResultSetDTO.md)
- [EventRow](docs/Model/EventRow.md)
- [EventsEntered](docs/Model/EventsEntered.md)
- [ExpenseCategoryDTO](docs/Model/ExpenseCategoryDTO.md)
- [Fallback](docs/Model/Fallback.md)
- [FieldComparison](docs/Model/FieldComparison.md)
- [FindingDTO](docs/Model/FindingDTO.md)
- [FingerprintFindingsDTO](docs/Model/FingerprintFindingsDTO.md)
- [FollowUpDTO](docs/Model/FollowUpDTO.md)
- [FormAnswerOptionDTO](docs/Model/FormAnswerOptionDTO.md)
- [FormDTO](docs/Model/FormDTO.md)
- [FormPersonDTO](docs/Model/FormPersonDTO.md)
- [FormRefusalProblem](docs/Model/FormRefusalProblem.md)
- [FrameworkStatusDTO](docs/Model/FrameworkStatusDTO.md)
- [GatewayPaymentDTO](docs/Model/GatewayPaymentDTO.md)
- [GatewayRefundDTO](docs/Model/GatewayRefundDTO.md)
- [GenderRow](docs/Model/GenderRow.md)
- [Genders](docs/Model/Genders.md)
- [GlAccountDTO](docs/Model/GlAccountDTO.md)
- [GlRecordDTO](docs/Model/GlRecordDTO.md)
- [GlTransactionDTO](docs/Model/GlTransactionDTO.md)
- [GroupRow](docs/Model/GroupRow.md)
- [GroupTable](docs/Model/GroupTable.md)
- [Held](docs/Model/Held.md)
- [IdentifierModeMismatch](docs/Model/IdentifierModeMismatch.md)
- [IdentifierModeMismatchWarning](docs/Model/IdentifierModeMismatchWarning.md)
- [ImportCellMappingDTO](docs/Model/ImportCellMappingDTO.md)
- [ImportColumnMappingDTO](docs/Model/ImportColumnMappingDTO.md)
- [ImportIssue](docs/Model/ImportIssue.md)
- [ImportJobDTO](docs/Model/ImportJobDTO.md)
- [ImportResultsRequest](docs/Model/ImportResultsRequest.md)
- [ImportRowResultDTO](docs/Model/ImportRowResultDTO.md)
- [ImportWarningDTO](docs/Model/ImportWarningDTO.md)
- [Income](docs/Model/Income.md)
- [Invoice](docs/Model/Invoice.md)
- [InvoicePayment](docs/Model/InvoicePayment.md)
- [InvoicedCharges](docs/Model/InvoicedCharges.md)
- [Issue](docs/Model/Issue.md)
- [Kpi](docs/Model/Kpi.md)
- [LatestPeriodMembershipStatusResponseDTO](docs/Model/LatestPeriodMembershipStatusResponseDTO.md)
- [Leaderboard](docs/Model/Leaderboard.md)
- [LeaderboardCategory](docs/Model/LeaderboardCategory.md)
- [LeaderboardFailureDTO](docs/Model/LeaderboardFailureDTO.md)
- [LeaderboardStandingDTO](docs/Model/LeaderboardStandingDTO.md)
- [LeaderboardStandingRowDTO](docs/Model/LeaderboardStandingRowDTO.md)
- [LeaderboardStandingsDTO](docs/Model/LeaderboardStandingsDTO.md)
- [LeaderboardSummaryDTO](docs/Model/LeaderboardSummaryDTO.md)
- [Leaderboards](docs/Model/Leaderboards.md)
- [LeaseHolderDTO](docs/Model/LeaseHolderDTO.md)
- [Line](docs/Model/Line.md)
- [LinkByTokenRequest](docs/Model/LinkByTokenRequest.md)
- [LinkByTokenResponse](docs/Model/LinkByTokenResponse.md)
- [LinkedOrgDTO](docs/Model/LinkedOrgDTO.md)
- [LinkedPersonDTO](docs/Model/LinkedPersonDTO.md)
- [LookupRequest](docs/Model/LookupRequest.md)
- [MaskedSuggestion](docs/Model/MaskedSuggestion.md)
- [MemberSearchRequestDTO](docs/Model/MemberSearchRequestDTO.md)
- [MemberViewDTO](docs/Model/MemberViewDTO.md)
- [MembershipAddRequestDTO](docs/Model/MembershipAddRequestDTO.md)
- [MembershipAddResponseDTO](docs/Model/MembershipAddResponseDTO.md)
- [MembershipCriteriaDTO](docs/Model/MembershipCriteriaDTO.md)
- [MembershipDTO](docs/Model/MembershipDTO.md)
- [MembershipEnrolRequestDTO](docs/Model/MembershipEnrolRequestDTO.md)
- [MembershipHistoryDTO](docs/Model/MembershipHistoryDTO.md)
- [MembershipImportResultDTO](docs/Model/MembershipImportResultDTO.md)
- [MembershipOrderLineItemDTO](docs/Model/MembershipOrderLineItemDTO.md)
- [MembershipOrderUpdateRequestDTO](docs/Model/MembershipOrderUpdateRequestDTO.md)
- [MembershipOrderUpdateResponseDTO](docs/Model/MembershipOrderUpdateResponseDTO.md)
- [MembershipPeriodDTO](docs/Model/MembershipPeriodDTO.md)
- [MembershipStatusDTO](docs/Model/MembershipStatusDTO.md)
- [MembershipTypeDTO](docs/Model/MembershipTypeDTO.md)
- [MergeCandidateRef](docs/Model/MergeCandidateRef.md)
- [MergeConfirmationRequiredProblem](docs/Model/MergeConfirmationRequiredProblem.md)
- [MissingServletRequestPartExceptionRequest](docs/Model/MissingServletRequestPartExceptionRequest.md)
- [NonDataLines](docs/Model/NonDataLines.md)
- [NonDataRows](docs/Model/NonDataRows.md)
- [NotTiedToEvent](docs/Model/NotTiedToEvent.md)
- [NumberChange](docs/Model/NumberChange.md)
- [NumberChangeDTO](docs/Model/NumberChangeDTO.md)
- [NumberReassignmentPreviewDTO](docs/Model/NumberReassignmentPreviewDTO.md)
- [NumberReassignmentRequestDTO](docs/Model/NumberReassignmentRequestDTO.md)
- [NumberReassignmentResponseDTO](docs/Model/NumberReassignmentResponseDTO.md)
- [NumberTypeDTO](docs/Model/NumberTypeDTO.md)
- [OfferedListDTO](docs/Model/OfferedListDTO.md)
- [OfferedListValueDTO](docs/Model/OfferedListValueDTO.md)
- [OpenAffiliatePeriodsDTO](docs/Model/OpenAffiliatePeriodsDTO.md)
- [OperationalBatchDTO](docs/Model/OperationalBatchDTO.md)
- [OperationalBatchMemberDTO](docs/Model/OperationalBatchMemberDTO.md)
- [OrderDTO](docs/Model/OrderDTO.md)
- [OrderLineItemDTO](docs/Model/OrderLineItemDTO.md)
- [OrgPermissionDTO](docs/Model/OrgPermissionDTO.md)
- [OrgUserDTO](docs/Model/OrgUserDTO.md)
- [Organisation](docs/Model/Organisation.md)
- [OrganisationAffiliationsDTO](docs/Model/OrganisationAffiliationsDTO.md)
- [OrganisationDTO](docs/Model/OrganisationDTO.md)
- [OrganisationSetDTO](docs/Model/OrganisationSetDTO.md)
- [OrganisationsOverrideRequestDTO](docs/Model/OrganisationsOverrideRequestDTO.md)
- [OrganiserSettlementDTO](docs/Model/OrganiserSettlementDTO.md)
- [OrganiserSettlementRequestDTO](docs/Model/OrganiserSettlementRequestDTO.md)
- [OrganiserSettlementReversalDTO](docs/Model/OrganiserSettlementReversalDTO.md)
- [OrganiserSettlementsDTO](docs/Model/OrganiserSettlementsDTO.md)
- [OtherLines](docs/Model/OtherLines.md)
- [OwnNameDTO](docs/Model/OwnNameDTO.md)
- [Pageable](docs/Model/Pageable.md)
- [PaidOver](docs/Model/PaidOver.md)
- [ParticipantOrderDTO](docs/Model/ParticipantOrderDTO.md)
- [PaymentConfirmationDTO](docs/Model/PaymentConfirmationDTO.md)
- [PaymentDTO](docs/Model/PaymentDTO.md)
- [PaymentFailureDTO](docs/Model/PaymentFailureDTO.md)
- [PaymentMethod](docs/Model/PaymentMethod.md)
- [PaymentProcessorDTO](docs/Model/PaymentProcessorDTO.md)
- [PaymentRecordDTO](docs/Model/PaymentRecordDTO.md)
- [PaymentRequestDTO](docs/Model/PaymentRequestDTO.md)
- [PaymentResponseDTO](docs/Model/PaymentResponseDTO.md)
- [PerCategoryRow](docs/Model/PerCategoryRow.md)
- [PersonDTO](docs/Model/PersonDTO.md)
- [PersonIdentityDTO](docs/Model/PersonIdentityDTO.md)
- [PersonMatchDTO](docs/Model/PersonMatchDTO.md)
- [PersonMatchInput](docs/Model/PersonMatchInput.md)
- [PersonMergeCandidateApproveRequestDTO](docs/Model/PersonMergeCandidateApproveRequestDTO.md)
- [PersonMergeCandidateDTO](docs/Model/PersonMergeCandidateDTO.md)
- [PersonMergeCandidateDetailDTO](docs/Model/PersonMergeCandidateDetailDTO.md)
- [PersonMergeCandidatePersonDTO](docs/Model/PersonMergeCandidatePersonDTO.md)
- [PersonMergeCandidateRejectDTO](docs/Model/PersonMergeCandidateRejectDTO.md)
- [PersonMergeEligibilityDTO](docs/Model/PersonMergeEligibilityDTO.md)
- [PersonMergeLogDTO](docs/Model/PersonMergeLogDTO.md)
- [PersonMergeRequestDTO](docs/Model/PersonMergeRequestDTO.md)
- [PersonMergeResultDTO](docs/Model/PersonMergeResultDTO.md)
- [PersonNameDTO](docs/Model/PersonNameDTO.md)
- [PersonSummaryDTO](docs/Model/PersonSummaryDTO.md)
- [PlacementImpact](docs/Model/PlacementImpact.md)
- [PlatformAccessDTO](docs/Model/PlatformAccessDTO.md)
- [Position](docs/Model/Position.md)
- [Previous](docs/Model/Previous.md)
- [PrintManifestEntryDTO](docs/Model/PrintManifestEntryDTO.md)
- [ProblemDetail](docs/Model/ProblemDetail.md)
- [ProcessDataDTO](docs/Model/ProcessDataDTO.md)
- [ProcessDefinitionDTO](docs/Model/ProcessDefinitionDTO.md)
- [ProcessInstanceDTO](docs/Model/ProcessInstanceDTO.md)
- [ProcessStepDTO](docs/Model/ProcessStepDTO.md)
- [ProcessStepOptionDTO](docs/Model/ProcessStepOptionDTO.md)
- [ProcessorBalanceDTO](docs/Model/ProcessorBalanceDTO.md)
- [ProcessorFeeRateDTO](docs/Model/ProcessorFeeRateDTO.md)
- [ProcessorReceiptDTO](docs/Model/ProcessorReceiptDTO.md)
- [ProcessorTransferDTO](docs/Model/ProcessorTransferDTO.md)
- [ProcessorTransferRequestDTO](docs/Model/ProcessorTransferRequestDTO.md)
- [ProcessorTransferReversalDTO](docs/Model/ProcessorTransferReversalDTO.md)
- [Product](docs/Model/Product.md)
- [ProductDTO](docs/Model/ProductDTO.md)
- [ProgramEntryDTO](docs/Model/ProgramEntryDTO.md)
- [ProgramEntryRaceDTO](docs/Model/ProgramEntryRaceDTO.md)
- [ProgramEntrySession](docs/Model/ProgramEntrySession.md)
- [ProgramSessionDTO](docs/Model/ProgramSessionDTO.md)
- [Programme](docs/Model/Programme.md)
- [ProgrammeDTO](docs/Model/ProgrammeDTO.md)
- [ProgrammeSaveDTO](docs/Model/ProgrammeSaveDTO.md)
- [ProgrammeSaveItem](docs/Model/ProgrammeSaveItem.md)
- [ProgrammeSaveSession](docs/Model/ProgrammeSaveSession.md)
- [ProgressiveMatchRequest](docs/Model/ProgressiveMatchRequest.md)
- [ProgressiveMatchResponse](docs/Model/ProgressiveMatchResponse.md)
- [PublicEventResultsDTO](docs/Model/PublicEventResultsDTO.md)
- [PublicLeaderboardDTO](docs/Model/PublicLeaderboardDTO.md)
- [PublicLeaderboardEventDTO](docs/Model/PublicLeaderboardEventDTO.md)
- [PublicRaceResultsDTO](docs/Model/PublicRaceResultsDTO.md)
- [PublicResultDTO](docs/Model/PublicResultDTO.md)
- [PublicSeriesLeaderboardsDTO](docs/Model/PublicSeriesLeaderboardsDTO.md)
- [PublicStandingDTO](docs/Model/PublicStandingDTO.md)
- [PublicStandingRowDTO](docs/Model/PublicStandingRowDTO.md)
- [RaceDTO](docs/Model/RaceDTO.md)
- [RaceGroupDTO](docs/Model/RaceGroupDTO.md)
- [RaceGroupingDTO](docs/Model/RaceGroupingDTO.md)
- [RaceNumberBarcodeDTO](docs/Model/RaceNumberBarcodeDTO.md)
- [RaceNumberDTO](docs/Model/RaceNumberDTO.md)
- [RaceNumberLookupEntryDTO](docs/Model/RaceNumberLookupEntryDTO.md)
- [RaceNumberLookupResultDTO](docs/Model/RaceNumberLookupResultDTO.md)
- [RaceNumberReturnResponseDTO](docs/Model/RaceNumberReturnResponseDTO.md)
- [RaceNumberStateLogDTO](docs/Model/RaceNumberStateLogDTO.md)
- [RaceNumberStockBreakdownRowDTO](docs/Model/RaceNumberStockBreakdownRowDTO.md)
- [RaceOnCourse](docs/Model/RaceOnCourse.md)
- [RaceProblemDTO](docs/Model/RaceProblemDTO.md)
- [RaceProblemRace](docs/Model/RaceProblemRace.md)
- [RaceRef](docs/Model/RaceRef.md)
- [RaceRemovalDTO](docs/Model/RaceRemovalDTO.md)
- [RaceResultDTO](docs/Model/RaceResultDTO.md)
- [RaceResultMetaDTO](docs/Model/RaceResultMetaDTO.md)
- [RaceSetCourseDTO](docs/Model/RaceSetCourseDTO.md)
- [RaceSetLapsDTO](docs/Model/RaceSetLapsDTO.md)
- [RaceTypeConfigDTO](docs/Model/RaceTypeConfigDTO.md)
- [RaceTypeDTO](docs/Model/RaceTypeDTO.md)
- [RaceTypeImpact](docs/Model/RaceTypeImpact.md)
- [Races](docs/Model/Races.md)
- [RacesSetDTO](docs/Model/RacesSetDTO.md)
- [ReactorInfoDTO](docs/Model/ReactorInfoDTO.md)
- [RecalculationResponse](docs/Model/RecalculationResponse.md)
- [ReconDTO](docs/Model/ReconDTO.md)
- [RecordDTO](docs/Model/RecordDTO.md)
- [RecordPersonDTO](docs/Model/RecordPersonDTO.md)
- [RecordRefDTO](docs/Model/RecordRefDTO.md)
- [RefundDTO](docs/Model/RefundDTO.md)
- [RefundLineChangeDTO](docs/Model/RefundLineChangeDTO.md)
- [RefundLineDTO](docs/Model/RefundLineDTO.md)
- [RefundRequestDTO](docs/Model/RefundRequestDTO.md)
- [RegisterOrganisationDTO](docs/Model/RegisterOrganisationDTO.md)
- [RegisteredOrganisationDTO](docs/Model/RegisteredOrganisationDTO.md)
- [Registration](docs/Model/Registration.md)
- [RegistrationSystemDTO](docs/Model/RegistrationSystemDTO.md)
- [RegistrationsByDayDTO](docs/Model/RegistrationsByDayDTO.md)
- [RepresentativeDTO](docs/Model/RepresentativeDTO.md)
- [RepresentativeLinkDTO](docs/Model/RepresentativeLinkDTO.md)
- [RepresentedOrganisationDTO](docs/Model/RepresentedOrganisationDTO.md)
- [ResolutionFailureRate](docs/Model/ResolutionFailureRate.md)
- [ResolvedServiceFeeDTO](docs/Model/ResolvedServiceFeeDTO.md)
- [ResultImportSummaryDTO](docs/Model/ResultImportSummaryDTO.md)
- [ResultMetaTypeDTO](docs/Model/ResultMetaTypeDTO.md)
- [ResultOptions](docs/Model/ResultOptions.md)
- [ResultProgressDTO](docs/Model/ResultProgressDTO.md)
- [ResultRow](docs/Model/ResultRow.md)
- [ResultRowDTO](docs/Model/ResultRowDTO.md)
- [ResultSearchMatchDTO](docs/Model/ResultSearchMatchDTO.md)
- [ResultSetDTO](docs/Model/ResultSetDTO.md)
- [ResultSetDetailsDTO](docs/Model/ResultSetDetailsDTO.md)
- [ResultSetTransitionDTO](docs/Model/ResultSetTransitionDTO.md)
- [ReturnRow](docs/Model/ReturnRow.md)
- [Returns](docs/Model/Returns.md)
- [RoundDTO](docs/Model/RoundDTO.md)
- [RoundTypeDTO](docs/Model/RoundTypeDTO.md)
- [RowFailureMetadata](docs/Model/RowFailureMetadata.md)
- [RowFinding](docs/Model/RowFinding.md)
- [ScanRequest](docs/Model/ScanRequest.md)
- [Season](docs/Model/Season.md)
- [Series](docs/Model/Series.md)
- [SeriesCategoriesAddDTO](docs/Model/SeriesCategoriesAddDTO.md)
- [SeriesCategoryRefusal](docs/Model/SeriesCategoryRefusal.md)
- [SeriesContributionDTO](docs/Model/SeriesContributionDTO.md)
- [SeriesCreate](docs/Model/SeriesCreate.md)
- [SeriesDTO](docs/Model/SeriesDTO.md)
- [SeriesDeleteReason](docs/Model/SeriesDeleteReason.md)
- [SeriesExpensesDTO](docs/Model/SeriesExpensesDTO.md)
- [SeriesInUseProblem](docs/Model/SeriesInUseProblem.md)
- [SeriesOverview](docs/Model/SeriesOverview.md)
- [SeriesParticipationDTO](docs/Model/SeriesParticipationDTO.md)
- [SeriesProduct](docs/Model/SeriesProduct.md)
- [SeriesProfitDTO](docs/Model/SeriesProfitDTO.md)
- [SeriesRef](docs/Model/SeriesRef.md)
- [SeriesSettings](docs/Model/SeriesSettings.md)
- [SeriesTemplateChoice](docs/Model/SeriesTemplateChoice.md)
- [ServiceFeeAbsorptionDTO](docs/Model/ServiceFeeAbsorptionDTO.md)
- [ServiceFeeChangeDTO](docs/Model/ServiceFeeChangeDTO.md)
- [ServiceFeeCustomerDTO](docs/Model/ServiceFeeCustomerDTO.md)
- [ServiceFeeDTO](docs/Model/ServiceFeeDTO.md)
- [SettlementBalanceDTO](docs/Model/SettlementBalanceDTO.md)
- [SettlementDTO](docs/Model/SettlementDTO.md)
- [SettlementStatementDTO](docs/Model/SettlementStatementDTO.md)
- [SettlementStatementRequestDTO](docs/Model/SettlementStatementRequestDTO.md)
- [SettlementStatementSummaryDTO](docs/Model/SettlementStatementSummaryDTO.md)
- [SharedStartDTO](docs/Model/SharedStartDTO.md)
- [SignalDTO](docs/Model/SignalDTO.md)
- [SignalDetailDTO](docs/Model/SignalDetailDTO.md)
- [SignalReactorDeliveryDTO](docs/Model/SignalReactorDeliveryDTO.md)
- [SignalStatsDTO](docs/Model/SignalStatsDTO.md)
- [Skipped](docs/Model/Skipped.md)
- [SourceSystemDTO](docs/Model/SourceSystemDTO.md)
- [StartGroupDTO](docs/Model/StartGroupDTO.md)
- [StartGroupParticipantDTO](docs/Model/StartGroupParticipantDTO.md)
- [StartGroupParticipantResultDTO](docs/Model/StartGroupParticipantResultDTO.md)
- [StartGroupRef](docs/Model/StartGroupRef.md)
- [StartListRepairDTO](docs/Model/StartListRepairDTO.md)
- [Statement](docs/Model/Statement.md)
- [StockTakeScanRequest](docs/Model/StockTakeScanRequest.md)
- [SubtypeMismatchDTO](docs/Model/SubtypeMismatchDTO.md)
- [Summary](docs/Model/Summary.md)
- [TagBarcodeDTO](docs/Model/TagBarcodeDTO.md)
- [TagDTO](docs/Model/TagDTO.md)
- [TagTypeDTO](docs/Model/TagTypeDTO.md)
- [TeamListRequestDTO](docs/Model/TeamListRequestDTO.md)
- [TemplateMapping](docs/Model/TemplateMapping.md)
- [TenantGlanceDTO](docs/Model/TenantGlanceDTO.md)
- [TestDTO](docs/Model/TestDTO.md)
- [Timing](docs/Model/Timing.md)
- [TimingIdentifierOverrideDTO](docs/Model/TimingIdentifierOverrideDTO.md)
- [Total](docs/Model/Total.md)
- [Totals](docs/Model/Totals.md)
- [TristateFlagDTO](docs/Model/TristateFlagDTO.md)
- [UnfitNumber](docs/Model/UnfitNumber.md)
- [UnfitNumberWarning](docs/Model/UnfitNumberWarning.md)
- [UnfitReportDTO](docs/Model/UnfitReportDTO.md)
- [UninvoicedChargesDTO](docs/Model/UninvoicedChargesDTO.md)
- [UninvoicedOrganiserDTO](docs/Model/UninvoicedOrganiserDTO.md)
- [UnresolvedEp](docs/Model/UnresolvedEp.md)
- [UserAccessibleOrgDTO](docs/Model/UserAccessibleOrgDTO.md)
- [ValidVariablesResponse](docs/Model/ValidVariablesResponse.md)
- [VenuePlaceDTO](docs/Model/VenuePlaceDTO.md)
- [WordpressPaymentCallbackDTO](docs/Model/WordpressPaymentCallbackDTO.md)

## Authorization

Authentication schemes defined for the API:
### jwt

- **Type**: Bearer authentication (JWT)

### apiKey

- **Type**: API key
- **API key parameter name**: X-API-KEY
- **Location**: HTTP header


## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author

development@idealogic.co.za

## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `2.4.43-SNAPSHOT`
    - Package version: `2.4.0`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`
