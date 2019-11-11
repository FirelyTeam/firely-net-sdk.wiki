# Agenda
* Tasks from last meeting (20191028)
* Technical correction
* Project boards
* Open issues 

# Minutes

## Present
* Kenneth Myhra
* Christiaan Knaap
* Marco Visser

## Tasks from last meeting (20191028)
* Kenneth: Discuss changes to terminology service interface
  * We discusssed the new approach Kenneth made
  * The methods have now the Parameters class as a parameter. Nice solution but we are dependent on the Poco classes, which is maybe not so good for the new Validator that has no reference to Pocos anymore.
  * Better would be to have a terminology service interface with `ITypedElement` or `ISourceNode` and then make also a Poco variant of it.
  * Marco will send a snippet with some code of a `ISourceNode` implementation of `Parameters` class.

## Technical correction (TC)
* Published now by Graham
* Brian is going to check to impact of this correction. But he is not on the call, so we do not know the results on that point. Maybe Brian is coming to the DevDays as well next week, and we can discuss it as well. 
* In the meantime Marco had a discussion with Michel about this TC, and we came up with 2 issues ([#1144](https://github.com/FirelyTeam/fhir-net-api/issues/1144) and [#1144](https://github.com/FirelyTeam/fhir-net-api/issues/1144)). We will plan to solve them after DevDays, so beginning of December.

## Open issues
* We discussed the new open issues and added some comments to the issues

## Remaining task