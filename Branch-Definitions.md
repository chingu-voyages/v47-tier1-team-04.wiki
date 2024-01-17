## Branch Definitions
 There are a lot of branches in this repository so this is the best place to come find out what each one is for and why it exists.

### Static Named Branches
 These are our branches that will remain throughout the entire Voyage. They represent our project throughout various states and will each have their own deployment.
#### `documentation`
 Houses all of the documentation for the project primarily the `docs` folder. 
 - A deployment of `documentation` can be found on GitHub Pages at [https://chingu-voyages.github.io/v47-tier1-team-04/](https://chingu-voyages.github.io/v47-tier1-team-04/)
 - Requires 1 approval to merge pull request into
#### `production`
 The production branch is where we push code that has passed all quality checks and is in production working to the public.
 - A deployment of `production` is found on Netlify at [https://v47-tier1-team-04.netlify.app/](https://v47-tier1-team-04.netlify.app/).
 - Requires 5 approvals to merge pull request into
#### `development`
 This branch is a representation of the code that is on deck to be deployed the following week. It has passed all quality checks but is awaiting all changes from the rest of the Sprint objectives to move forward into `production`.
 - A deployment of `development` is found on Netlify at [https://v47-tier1-team-04-dev.netlify.app/](https://v47-tier1-team-04-dev.netlify.app/).
 - Requires 3 approvals to merge pull request into
#### `beta`
 The default branch for our repository. This branch represents code that has passed through the `alpha` stage of testing. Thorough testing of the application should be occurring while the code is within this branch. This should happen before a pull request is made into `development`.
 - A deployment of `beta` is found on Netlify at [https://v47-tier1-team-04-beta.netlify.app/](https://v47-tier1-team-04-beta.netlify.app/).
 - Requires 2 approvals to merge pull request into
#### `alpha`
 This branch is where code will be taken to be tested against all other code. All proposed code should enter this staging area first to be compared against other code. This staging area is a filter for catching merge conflicts and to spot bugs that may arise from resolution.
 - A deployment of `alpha` is found on Netlify at [https://v47-tier1-team-04-dev-alpha.netlify.app/](https://v47-tier1-team-04-dev-alpha.netlify.app/).
 - Requires 1 approval to merge pull request into

***

### Dynamic Named Branches
These are branches that are named by the person creating them and will vary but it is a best practice to follow a pattern that the group agrees to.
#### Primary Branches
Primary Branches are added by the Product Owner at the time of creating an issue. Each issue created within GitHub is assigned an `issue-number`. This issue could also be any number of types, whether it be an `epic`, `task`, `bug`, `user-story`, or `security` concern.  which is used in the naming convention as well. Finally there is a `description` which the Product Owner will write to very briefly describe the reason for opening this branch.
 - `<issue-number>/<type-of-issue>/<description>` (eg `68/epic/crud`)
 - Represent code that is pending a pull request into `alpha`
#### Secondary Branches
 Secondary Branches are created by a developer when assigned a task. They should only be created when a primary branch for the issue already exists. For example we need to [Create a Folder Structure in Issue #37](https://github.com/chingu-voyages/v47-tier1-team-04/issues/37). Every developer should make check out the primary branch locally by typing `git checkout 37/task/folder-structure`. Hint: The branch that is associated with an issue (`bug`, `epic`, `task`, or `user-story`) can always be found underneath the `development` tab of the sidebar of an issue.
![image](https://github.com/chingu-voyages/v47-tier1-team-04/assets/33106391/fb7e6710-0c32-4c4d-b5a4-562a62d753e8)
- Once on the primary branch, the developer should create a new branch following an agreed-upon pattern such as: `git switch -c 37/feat/folder-structure/mnichols08`.
- After changes are made and up to the developer's standards they should be pushed up to GitHub.
- Once on GitHub a Pull Request should be made for the code from this `Secondary Branch` to be merged with the `Primary Branch`.
- Finally when this has been accepted into the `Primary Branch`, a developer or Product Owner can then make a pull request to merge the `Primary Branch` with `alpha` for additional testing and comparison.


##### Deployment
A deployment is the act of building our web application on the web. Up until now, some of you may have only built a static website. In this project, we are hopefully going to build a dynamic website. Unfortunately if we opt to build a static website we will be limited to GitHub Pages on deploying our application and it only supports one build at a time. GitHub Pages is more versatile than Netlify as it supports a static build and Netlify does not (out of the box). However we are also only able to deploy a single branch at any given time to GitHub Pages, so it would be tough to justify having all of these branches. Honestly leveraging these branches and having separate testing environments is just a highly profitable item for when it comes to adding value to the project, so I highly encourage us to take this route.

