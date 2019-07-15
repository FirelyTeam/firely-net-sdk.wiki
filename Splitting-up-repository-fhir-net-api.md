### ## # Goal: adding an extra new Git repository (`fhir-net-common`) containing Fhir agnostic projects:
- Hl7.Fhir.ElementModel
- Hl7.Fhir.Support
- Hl7.Fhir.Serialization
- Hl7.FhirPath

**Solution**: using submodules:
Git repository fhir-net-api will only contain the following projects:
- Hl7.Fhir.Core
- Hl7.Fhir.Specification
- Git Submodule to fhir-net-common

In this solution you can still use project references instead of package references. A checkout of `fhir-net-api` have still all the source code at one place (a requirement for DevOps). 

Consequences:
- Creating a PR with changes in both repos will result in a PR for both repos. So a separate PR for each repo. 
- 


