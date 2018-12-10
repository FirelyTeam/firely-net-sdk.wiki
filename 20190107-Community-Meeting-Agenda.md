Time: 10:00-11:00 UTC (11:00-12:00 CET, 05:00-06:00 EST, 21:00-22:00 AEDT)
Location: Join Zoom Meeting https://zoom.us/j/573322038

## Agenda
* Action items
* R4 progress
* Special enum value to use when parsing an unknown enum value
* New FHIR Http client (https://github.com/ewoutkramer/fhir-net-api/pull/727)
* How to start working on isolating poco-dependent code.

## Action items
* Marco is going to change the FHIR .NET API pipeline to build and test Vonk for each update of the API.
* Brian will pull WebApi into a separate repository.
* Ewout to set up a targeted meeting to discuss these different interfaces for WebApi 
* Brian will help on creating a section in the API docs on dealing with newer data for normative parts of the POCO's. (member may get removed, added, enums expanded upon etc.).
* Ewout will add a label to the GitHub project to earmark issues that require a breaking change.
* Ewout to schedule a meeting to show proposed changes to the internals of the validator
* Marco to deal with PR802 next week
* Brian will cherrypick relevant things from the R4 PR into DSTU2
* Ewout will check which branch Michel is working on to upgrade to snapshot generator.
