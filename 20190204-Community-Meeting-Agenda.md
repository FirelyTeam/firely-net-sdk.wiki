Time: 19:00-20:00 UTC (20:00-21:00 CET, 14:00-15:00 EST, 06:00-07:00 AEDT)
Location: Join Zoom Meeting https://zoom.us/j/573322038

## Agenda
* Action items
* R4 progress
* How to start working on isolating poco-dependent code.
* Special enum value to use when parsing an unknown enum value
* New FHIR Http client (https://github.com/ewoutkramer/fhir-net-api/pull/727)
* Moving API repo to FirelyTeam on github

## Action items
* Brian will cherrypick relevant things from the R4 PR into DSTU2
* For the 1.2 release, we will have to figure out whether we need finer-grained control over the "syntactic" 
* Marco is going to change the FHIR .NET API pipeline to build and test Vonk for each update of the API.
* Brian will pull WebApi into a separate repository.
* Ewout to set up a targeted meeting to discuss these different interfaces for WebApi 
* Ewout to schedule a meeting to show proposed changes to the internals of the validator [DELAYED until further notice]
* Brian will double check/rerun the C# class generator for the definitive spec if necessary.
* Ewout will start discussion on support for .NET 4
* Ewout will create a ticket to discuss using a static default for PermissiveParsing. [Keep to true in 1.x and switch to false in 2.x?]

