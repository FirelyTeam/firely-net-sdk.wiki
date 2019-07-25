(we'll include them as we go, also supply migration instructions please)

## Obsolete members removed
* `Hl7.Fhir.Introspection.XmlSerializationHint` has been removed. Migration: Replace with `Hl7.Fhir.Support.Serialization.XmlRepresentation`
* `PartialDateTime.FromDateTime(DateTime)` overload has been removed. Migration: Replace with the overload taking `DateTimeOffset`.

## Changes to the FhirPath engine
The FhirPath engine is upgraded to support FhirPath normative. This causes some incompatibilities:
* There is now a `date` and `dateTime` type in FhirPath, and the literals have been enhanced to make the distinction clear. In many cases this causes partial date literals (without a time) to be interpreted as `date` not `dateTime`. You may fix this by explicitly suffixing a partial dateTime with a 'T' (so `2015-04T` is a `dateTime`, and `2015-04` is a `date`).
* Using double quotes for identifiers has been obsoleted and replaced by single backticks. Though the engine will accept both you should replace your FP statements accordingly.
* The implementation of `Equals()` and `==` in `PartialDateTime`, `PatialTime` and `PartialDate` now determines exact equality, e.g. even +Z and +00:00 as not considered the same anymore.  New and updated `IsEqualTo()` and `IsEquivalentTo()` methods have been introduced to implement equality/equivalence as defined in the CQL and FhirPath specification.

## Other breaking changes
* Removed some default parameters for `Validate()` and `TryValidate()` on class `DotNetAttributeValidation`. Migration: explicitly supply `default` for these parameters.
* `ITypedElement` will now use `Hl7.Fhir.Model.Primitives.PartialDate` for FHIR primitive 'date' instead of `Hl7.Fhir.Model.Primitives.PartialDateTime`.
* `PartialDateTime` no longer has a `ToUniversalTime()` method, since there is no reasonable default behaviour for this function when the partial does not have a timezone offset specified. Instead, use `ToDateTimeOffset()`, which will enable the caller to pass in a default offset to use for the conversion. Then call ToUniversalTime().
