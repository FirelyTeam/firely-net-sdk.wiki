## Removed methods from classes

- In class `FhirEvaluationContext` the constructor `FhirEvaluationContext(Resource resource)` has been removed. You can still use the other constructor `public FhirEvaluationContext(ITypedElement resource)` by first converting the `resource` to a TypedElement (`resource.ToTypedElement()`) and then call the constructor of `FhirEvaluationContext`.
- In class `ResourceIdentity` the static function `ResourceIdentity Core(FHIRAllTypes type)` has been removed. 