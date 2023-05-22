The following steps explain how to create a release. These steps are done by members of the Firely company.

### Update the release notes
The release notes are generated automatically during the release process. You can add some extra general information about the release in the file `release-notes.md`. That file will be later merged to the final release notes. 
Create a branch and edit this file `release-notes.md` and create a pull request to have this file updated in the repository. This part can also be executed during a sprint.

### Create release
1. Make sure that all the needed pull request are pulled.
2. Make sure that your GIT repository is up to date on your local system.
3. Create a new release branch: `release\x.y.z`, where `x.y.z` would be the new version
4. Update the `VersionPrefix` in the file `src/firely-net-sdk.props` (you can do this by creating a pull request on the branch `release\x.y.z`). 
5. When the build server is happy, the next step would be to actually trigger a new release by setting a tag on the last commit on the branch `release\x.y.z`.
6. So, create a new tag `vx.y.z` on this commit and push it to GitHub. This will trigger the release pipeline.
7. The Azure Devops pipeline will ask an extra approval for the last stage: pushing the packages to NuGet. Make sure all things are okay, and press the approval button to finalize the release.
8. The Azure Devops pipeline created a draft release [here](https://github.com/FirelyTeam/firely-net-sdk/releases). Check the contents of these release notes and when they are correct, press the publish button. This action will trigger also the publication of these notes in Slack and Zulip.


### Start new develop phase
1. Merge the above branch (`release\x.y.z`) into the branch `main` and into the branch `develop`.
2. Update the `VersionPrefix` in the file `src/firely-net-sdk.props` to `x.y.z+1` (you can do this by creating a pull request on the branch `develop`).

