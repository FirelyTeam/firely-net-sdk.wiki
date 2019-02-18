Time: 10:00-11:00 UTC (11:00-12:00 CET, 05:00-06:00 EST, 21:00-22:00 AEDT)
Location: Join Zoom Meeting https://zoom.us/j/573322038

## Minutes
### Action items
* _Figure out whether how to have finer-grained control over the "syntactic" checks_: Seems to be more difficult then we thought. Will be discussed later in this meeting and it will be part of 1.3 and not 1.2.
* Marco created a Azure Pipeline which is triggered by every new alpha package of the FHIR .NET API. It will then download the lastest development version of Vonk and restore it with the new alpha package of the API. After that, we check whether Vonk is still building and whether all the unittest still succeed. With this pipeline we test the API indirectly with an extra set of unittests. 
* In a week or so, Brian will pull the WebApi into a separate repository. And delete the WebApi out of the source of the .FHIR NET API.
* Other action items are owned by Ewout and the status will be discussed in the next Community meeting.

### R4 final bits
### George: Progress on isolating poco-dependent code.
### Special enum value to use when parsing an unknown enum value
### New FHIR Http client (https://github.com/ewoutkramer/fhir-net-api/pull/727)
### If lstratman on call: discuss support for .NET 4.x
### FhirPath Normative/FP Engine progress
### Figure out whether how to have finer-grained control over the "syntactic" checks

## Action items
* For the 1.3 release, we will have to figure out whether we need finer-grained control over the "syntactic"
* Brian will pull WebApi into a separate repository.
* Ewout to set up a targeted meeting to discuss these different interfaces for WebApi
* Ewout to schedule a meeting to show proposed changes to the internals of the validator [DELAYED until further notice]

