For alnmost a decade now, we have two models for working with FHIR data in our SDK: 
* Using POCOs - The most popular option, just plain C# classes with tons of utility functions provided by us.
* Using the ElementMode - Flexible, and the only option if you want to use FhirPath or the validator.

ElementNode gave us the flexibility to work with incorrect data, or with custom resources, and for years we considered it the "master" model to use. Hence we used it for all advanced functionality like the validator and FhirPath. Simplifier and Firely Server also use it extensively.

