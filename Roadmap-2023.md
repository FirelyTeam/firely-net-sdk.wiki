See here the roadmap for the Firely .NET SDK for the year 2023:

### ✔️ 1. Update SDK to FHIR version R5 (5.0.0) 
Update the R5 bits to the latest publication (in 5.1). Note that the biggest change will be the extension packages - this might mean we need to copy these into our `specification.zip`. 

Milestone: https://github.com/FirelyTeam/firely-net-sdk/milestone/11

### ✔️ 2. Implement FhirPath functions
A most wanted function is the `memberOf` function

Milestone: https://github.com/FirelyTeam/firely-net-sdk/milestone/12

### ✔️ 3. Solve the _Firely Favorites_ issues

###  4. Improvements to terminology
- validate and skipping terminology validation of specific valuesets

### 5. New Validator improvements
- ✔️ VONK-4614: Support for validation of urn:ietf:bcp:13 codes
- ✔️ VONK-4618: Validator should report an error if Coding.system references a ValueSet and not a CodeSystem
- VONK-4619: Validator should report error if Extension.url is not an absolute url 
- ✔️ VONK-4620: Validator should report error if canonical url is not an absolute url
- VONK-4621: Validator should report error about invalid oid
- VONK-4622: Validator should reject invalid resource id in R4

### 6. Sunset the old validator (repo https://github.com/FirelyTeam/Hl7.Fhir.Validation.Legacy)
- Finish off the wrapper
- Finalize the validator API
- Finalize the compiler API

### 7. Align the new validator with the Java Validator
- improvements required by the new StructureDefinition features and Extensions
- VONK-3912: https://firely.atlassian.net/browse/VONK-3912
- Align Binding validation with the Java validator
- the manifest in fhirtest repo.