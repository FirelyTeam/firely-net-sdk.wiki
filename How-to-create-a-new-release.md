
The following steps explain how to create a release. These steps are done by members of the Firely company.
* Pull the lastest changes on `develop[-stu3 | r4]`
* Create a branch `release/x.y.z[-beta1-9]-[stu3 | r4]`
* Change version information in the `fhir-net-api.props`
* Commit this change locally with the message "bumped version to x.y.z[-beta1-9]"
* Tag the commit with the following tagname: `vx.y.z[-beta1-9]-[stu3 | r4]` and push to origin
* This will trigger the buildserver to build, test, pack the API. You will get an email to approve to release and push it to NuGet.org
* Merge release branch into `master`
* Merge release branch into `develop`
* Change version information in the `fhir-net-api.props` to `x.y+1.z-alpha`
* Commit the above change with message "Start new development phase: version x.y+1.z-alpha" 
* _Optional:_ delete the release branch 

Repeat the above process for r4.

Create release notes on docs.simplifier.net and the release page of Github (https://github.com/FirelyTeam/fhir-net-api/releases)
