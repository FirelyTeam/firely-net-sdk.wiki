Time: 19:00-20:00 UTC (20:00-21:00 CET, 14:00-15:00 EST, 06:00-07:00 AEDT)
Location: Join Zoom Meeting https://zoom.us/j/573322038

## Agenda
* Action items
* R4 progress - POCO R4, Snapshot generator R4 (- choice types), Validator R4, FhirPath pre-normative R4  1.2
* 1.2 beta - in principle next week.   1.1.2 final is now out.
* FhirPath Normative in 1.3 in about 6 weeks.  Also working on the engine FP performance.
* For the 1.2 release, we will have to figure out whether we need finer-grained control over the "syntactic" 

enum 
{
   emptyValue,
   xmlorder,
   jsonarray   //   bla: 4     bla: { 4 }
}

versus PermissiveParsing

default: probably strict by default, but you can switch validations off. We conclude that -at least as server writers- we cannot determine for our customers what is the right behaviour - so this should be configurable.

* How to start working on isolating poco-dependent code.

DSTU2   STU3    R4

Core, Specification  x 3

Support, FhirPath, Serialization, ElementModel  - shared code

[summary of George stuff here]

* Moving API repo to FirelyTeam on github

In a few weeks (about a month) we'll start forwarding ewoutkramer -> firelyteam.  Github has functions to forward all links until eternity (currently).



* Special enum value to use when parsing an unknown enum value
* New FHIR Http client (https://github.com/ewoutkramer/fhir-net-api/pull/727)



## Action items
* Brian will cherrypick relevant things from the R4 PR into DSTU2  - DONE in the R4 project by Marco & Ewout
* Marco is going to change the FHIR .NET API pipeline to build and test Vonk for each update of the API.
* Brendon is planning on doing the same.
* Brian will pull WebApi into a separate repository.
* Ewout to set up a targeted meeting to discuss these different interfaces for WebApi 
* Ewout will start discussion on support for .NET 4
* Ewout to schedule a meeting to show proposed changes to the internals of the validator [DELAYED until further notice]
