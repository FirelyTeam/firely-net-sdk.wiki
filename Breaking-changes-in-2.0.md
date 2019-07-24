(we'll include them as we go, also supply migration instructions please)

## Obsolete members removed
* `Hl7.Fhir.Introspection.XmlSerializationHint` has been removed. Migration: Replace with `Hl7.Fhir.Support.Serialization.XmlRepresentation`
* `PartialDateTime.FromDateTime(DateTime)` overload has been removed. Migration: Replace with the overload taking `DateTimeOffset`.

## Other breaking changes
* Removed some default parameters for `Validate()` and `TryValidate()` on class `DotNetAttributeValidation`. Migration: explicitly supply `default` for these parameters.
* `ITypedElement` will now use `Hl7.Fhir.Model.Primitives.PartialDate` for FHIR primitive 'date' instead of `Hl7.Fhir.Model.Primitives.PartialDateTime`.
