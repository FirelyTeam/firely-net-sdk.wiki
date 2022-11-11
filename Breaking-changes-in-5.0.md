## Changes in classes
- The protected constructor of abstract class `BaseFhirClient` requires a `ModelInspector` and `fhirVersion`. The nullable parameter `IStructureDefinitionSummaryProvider` has been removed.
- The static methods `BundleToEntryRequest.ToEntryRequest` and `BundleToEntryRequest.ToEntryRequestAsync` require a `ModelInspector` and `fhirVersion`
- The static method `TypedEntryResponseToBundle.ToBundleEntry` requires a `ModelInspector`.
- The class `FhirClient` is not a partial class anymore.
- The default parameter `IStructureDefinitionSummaryProvider provider` of all the constructors of `FhirClient` have been removed.
- Obsolete members of `FhirClient` have been removed (use the `FhirClient.Settings` property or the settings argument in the constructor instead):
  - `VerifyFhirVersion`
  - `PreferredFormat` 
  - `UseFormatParam` 
  - `Timeout`
  - `ReturnFullResource`
  - `PreferredReturn`
  - `PreferredParameterHandling`
  - `PreferCompressedResponses` 
  - `CompressRequestBody`
  - `ParserSettings`
  - `OnBeforeRequest`: add a `HttpClientEventHandler` or another `HttpMessageHandler` to the constructor to use this functionality
  - `OnAfterResponseRequest`: add a `HttpClientEventHandler` or another `HttpMessageHandler` to the constructor to use this functionality
- Obsolete class `LegacyFhirClient` has been removed.
- The constructor of classes `BaseFhirParser` and `BaseFhirSerializer` requires a `ModelInspector`.
- The protected methods `BaseFhirParser.MakeElementStack` are not static anymore.
 


## Validator behavior
- The `ConstraintBestPractices` setting in `ValidationSettings` with values of `Ignore`, `Enable`, and `Disable` has been replaced by `ConstraintBestPracticesSeverity` with values of `Warning` and `Error`. This means that constraints marked as "best practice" in the spec aren't being ignored by default anymore, but now result in a warning when they are not met.
- A new setting has been added called 'ConstraintsToIgnore' which is a string array, including the keys of the constraints for the validator to ignore. By default the following constraints are ignored: `dom-6` and `rng-2`. The user can obviously overwrite this list.

## Model
The FhirAttribite `IsModifier` has been added to Poco elements according to the FHIR specification. `_summary=true` is now depedent on `IsModifier` or `InSummary`.
The attribute `InSummary=true` is removed for the following pocos elements:
- `CarePlan.activity.detail.status`
- `ConceptMap.group.element.target.equivalence`
- `Group.characteristic.exclude`
- `List.entry.deleted`
- `MedicationRequest.substitution.allowed`
For more information, see PR https://github.com/FirelyTeam/firely-net-sdk/pull/1810.

## Classes moved to Common assembly

The following classes/interfaces have been moved to the common assembly `Hl7.Fhir.Support.Poco`:
- FhirOperationException
- ITerminologyService
- ResourceReferenceExtensions
- SearchParamsExtensions
- TokenExtensions
- IArtifactSource
