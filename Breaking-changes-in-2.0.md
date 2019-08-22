(we'll include them as we go, also supply migration instructions please)

## Obsolete members removed
* TODO: `Hl7.Fhir.Introspection.XmlSerializationHint` has been removed. Migration: Replace with `Hl7.Fhir.Support.Serialization.XmlRepresentation`
* `PartialDateTime.FromDateTime(DateTime)` has been removed. Replace with a call to `FromDateTimeOffset()`.
* TODO: `Hl7.Fhir.Model.Date.ToDateTime()` has been removed. Replace with a call to `ToDateTimeOffset()`.
* The functions in namespace `Hl7.Fhir.XPath` (Hl7.Fhir.Specificaion assembly) have been dropped. They have been in disuse since DSTU1 and have not been maintained.

## Changes to the FhirPath engine
The FhirPath engine is upgraded to support FhirPath normative. This causes some incompatibilities:
* A new `date` type has been introduced, and the literals have been enhanced to make the distinction clear. In many cases this causes partial date literals (without a time) to be interpreted as `date` not `dateTime`. You may fix this by explicitly suffixing a partial dateTime with a 'T' (so `2015-04T` is a `dateTime`, and `2015-04` is a `date`).
* Using double quotes for identifiers has been obsoleted and replaced by single backticks. Though the engine will accept both you should replace your FP statements accordingly.
* The `today()` functions now returns a `date` instead of a `dateTime()`.
* `ElementNode.ForPrimitive()` is now more strict: it will only accept values that can be represented as a primitive
value in the `Value` property of `ITypedElement`.

## Other breaking changes
* Removed some default parameters for `Validate()` and `TryValidate()` on class `DotNetAttributeValidation`. Migration: explicitly supply `default` for these parameters.
* `ITypedElement` will now use `Hl7.Fhir.Model.Primitives.PartialDate` for FHIR primitive 'date' instead of `Hl7.Fhir.Model.Primitives.PartialDateTime`.
* `PartialDateTime` no longer has a `ToUniversalTime()` method, since there is no reasonable default behaviour for this function when the partial does not have a timezone offset specified. Instead, use `ToDateTimeOffset()`, which will enable the caller to pass in a default offset to use for the conversion. Then call ToUniversalTime().
* `ElementModel.Add()` allows adding a child to a node, without specifying the actual type of the child, since this can be derived from the type information present in the StructureDefinition. This was even true for choice types, where we would try to derive the desired FHIR type from the .NET primitive value passed in as the value for the child.  Not only was this ambiguous (there's no way to derive that a `string` should have been turned into a `FHIR.uri` for example), but also tied the implementation of ElementNode to FHIR - this would work incorrectly for non-FHIR models. Therefore, this functionality has been removed and you will now get an exception IF the element has a choice of types and you have not indicated the actual type to the `Add()`.
* To stay aligned with the `Quantity` type defined in CQL, The `Hl7.Fhir.Mode.Primitives.Quantity` class no longer allows you to have a system other than UCUM.

## Changes to the FHIR type/metadata system
* The `Hl7.Fhir.FhirPath.TypeInfo` class has been removed and split up.  Functionality dealing with the *names* of "System" primitive types and the mapping to C# have been moved to `Hl7.Fhir.Language.TypeSpecifier`. Functionality dealing with mapping instance data has been moved to `Hl7.Model.System.Any`.
* The `Hl7.Fhir.Support.Model.Primitives.Primitives` class has been removed and its methods moved to `Hl7.Fhir.Language.TypeSpecifier`. Since `Primitives` was the only class that was present in the `Hl7.Fhir.Support.Model` namespace, this namespace is now gone, and you will have to update your `using` statements accordingly.
* The custom types need to support FhirPath and CQL in `Hl7.Fhir.Model.Primitives` have been moved to `Hl7.Fhir.Model.System`, since they were not necessarily primitives.
* The `Hl7.Fhir.Model.Primitives` namespace now includes structs for the CQL types `String`, `Boolean` and `Decimal`. Importing both the standard `System` namespace from .NET and this namespace, will cause references to the `System` type to become ambiguous. Either explicitly qualify the references, or change the references to the built-in type keywords `string`, `bool` and `decimal`.
