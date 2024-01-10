## Branch Heirarchy
1. The `main` branch is the production branch. It will always contain the user-facing code and is scheduled to be pushed at the end of each Sprint.
1. The `development` branch represents all working code that passes through the workflow just before reaching production. It should only accept pull requests from parent branches created specifically for issues created by the Product Owner. 
1. Each issue that warrants it's own branch will be given a parent branch name. (i.e `22/documentation/insights`)
1. Each parent branch should only accept pull requests from direct descendents. 

## Forking The Repository
While it may be tempting to [fork](https://github.com/chingu-voyages/v47-tier1-team-04/fork) our repository locally and then clone, it is important to remember by doing so you will detach your local repository with the actual project itself. While it is possible to maintain your local version, I recommend simply cloning our repository to your machine and creating branches. (Not to mention we would not be able to simply switch to your branch to view your codebase). Just keep this in mind if forking the repository instead of cloning it. A huge benefit of forking over cloning is that you can build your own version of this app in your free time or with others.

## Cloning The Repository
It is assumed that you are familiar with how to navigate to the `terminal` on your local machine. Once there, follow these commands to determine you have Git installed.
1. `git --version` You should see a git version. If not, please install Git. Reach out immediately if you need help.
1. Navigate to the directory you wish to clone your project inside of (it will name the folder for you and download it within whatever folder you type the clone command into)
1. `git status` Confirm that you are not in a git repository already. Hint: you want to see a error `fatal: not a git repository (or any of the parent directories)`
1. `git clone https://github.com/chingu-voyages/v47-tier1-team-04.git` Download the repository to your local machine
1. `cd v47-tier1-team-04` change directory into the local repository folder
1. `git status` - Confirm that it worked you should read a happy message below: 
```
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

### Viewing The Project
It is yet to be determined which method we will take to launch a development server or any such thing. It is likely that a simple command like `npm run dev` will fire up a development server.

### Branch Naming Convention
Branches will be named in a format `TBD` by developers in Discussion [#14](https://github.com/chingu-voyages/v47-tier1-team-04/discussions/14) but above is a general idea of a way to do so.

#### Creating a Branch
Branches should be created if there is an issue to be resolved. If the issue is an objective of this sprint than a parent branch should already be created for you. If one hasn't been then please reach out to the Product Owner. To view a list of all open branches use this [link](https://github.com/chingu-voyages/v47-tier1-team-04/branches) or navigate to all branches in GitHub. Issues warranting a branch will be named in the format `issue-number/type-of-change/description`

Developers propsing changes to code should always do so by first switching to the most relevant branch first.
For example, if I wanted to add my username to the `CONTRIBUTORS.md` file, I would first switch to the appropriate parent branch. In this case:
1. `git checkout 22/documentation/insights` Once on this branch we want to create our own branch using a naming convention that everybody agrees upon such as: `22/feature/documentation-contributors/<githubusername>` I would want to use the `git switch` command with option `-c` to create and switch simeutanously
1. `git switch -c 22/feature/documentation-contributors/change-me-to-your-username` You should see a success message such as `Switched to a new branch '22/feature/documentation-contributors/change-me-to-your-username'`
1. Navigate to the `docs` folder and open up the `CONTRUBUTORS.md` file. 
1. Use Markdown to create a link to the online profile you would like to share along with your name or username. For example:
1. `[my-github-username](https://github.com/my-github-username)`
1. Add to the `CONTRIBUTORS.md` file and save your changes.
1. Stage your changes by using the `git add` command.
1. `git add .` the period represents every change observed at this time.
1. Commit to changes with a short but descriptive commit message.
1. `git commit -m 'adds my name to contributors file'` Remember to add and close your message with quotations!
1. Once you are happy with your addition, you want to push them up to GitHub
1. `git push` You will get an error for doing this, but luckily the terminal gives you the exact prompt to type into the terminal to fix. Do just that.
1. `git push --set-upstream origin 22/feature/documentation-contributors/change-me-to-your-username` This will allow all other developers to see this code on GitHub and everyone else can now switch to this branch and view this code locally if they choose.

### Pull Requests
1. Once the code is ready a pull request must be made against the `parent branch` In this case I will navigate to our [GitHub Voyage Repository](https://github.com/chingu-voyages/v47-tier1-team-04) and click on [Pull Requests](https://github.com/chingu-voyages/v47-tier1-team-04/pulls)
1. After navigating here click on `New Pull Request`
1. In this case choose `22/documentation/insights` as the base repository and compare them against the recently created branch `22/feature/documentation-contributors/change-me-to-your-username` 
![image](https://github.com/chingu-voyages/v47-tier1-team-04/assets/33106391/350ded2d-d095-4b17-87bd-547b2f5ac40c)
1. Please follow this pattern when making any pull request. Any questions feel free to ask.

### Other Considerations
This is a living document so please allow for this to adopt over time as the project evolves.