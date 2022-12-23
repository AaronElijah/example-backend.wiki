Welcome to the example-backend wiki!

This repo was created to give developers a playground to safely mess around with commitizen and other tools used for versioning the source code.

You should try to break this repo! I encourage all the developers to attempt to find flaws in the flow. Deliberate mistakes are encouraged.

Below is a guide which will walk you through the process, in excruciating detail, of how to get a feature from a feature branch to `main` - and generate client libraries and get automatic versioning.



### Feature branches

1. Clone this repo and create a new feature branch with a stub file
```bash
gh repo clone AaronElijah/example-backend
cd example-backend
touch new_file_made_by_me.txt
git checkout -b my-new-feature-branch
git commit -a -m "feat: adding my new branch"
git push -u origin my-new-feature-branch
```

2. Create a new PR for this feature branch.
```bash
gh pr create
```

Make sure that the branch is pointing towards `develop`

3. So far, nothing that you're not already familiar with. However, what if you want to make a review app for this branch and want a downstream service to consume a client library which would fit this PR.

To create a feature client library, push up a git tag with the name specification "*.*.*".

The convention for feature client libraries is that they are alpha releases. Hence use
```
<latestproductionsemanticversion>-a.<featurebranchnamewithnodelimiters>.0
```
For example, based on the branch above, the git tag below would be ideal
```
2.1.0-a.mynewfeaturebranch.0
```

These other examples may not be good examples
```
2.1.0-mynewfeaturebranch.0  # lacks the alpha local version specifier, what if you want to bulk delete all alpha git tags?
2.1.0-a.0                   # this could conflict with the other developers
2.1.0-a.mynewfeaturebranch  # this lacks the local patch version, what if you want to push up a second client library for the feature branch? Could you tell them apart or know which one is more recent?
```

To generate a git tag for a local feature branch, 
```bash
git tag 2.1.0-a.mynewfeaturebranch.0
```

4. Let's say you make some changes and now amend your commit on the feature branch. Uh oh! Now the git tag `2.1.0-a.mynewfeaturebranch.0` points to a commit that no longer exists (you just changed the commit SHA when you amended it locally and pushed it up).

You can still generate a second tag

```bash
git tag 2.1.0-a.mynewfeaturebranch.1
```


### Develop releases on client library

1. Merge in a feature branch in `develop`. Notice that you don't have to do anything and a client library is already generated. See [action](https://github.com/AaronElijah/example-backend/actions/workflows/develop.yml)


### Automatic versioning

1. Create a release branch
```bash
git checkout develop
git checkout -b release/2022.12-01
```

2. Push this branch upstream
```bash
git push -u origin release/2022.12-01
```

3. This will trigger an [action](https://github.com/AaronElijah/example-backend/actions/workflows/release-branch.yml). Commitizen will automatically bump the version files and update the changelog. A bump commit will be generated with the aforementioned changes.

Note that technically a git tag will be created for that commit. However, it is not pushed during the action and hence is lost after the action ends. This is by design as the commit SHAs change on the merge into `main` - meaning that even if we did push the git tag, it would make no difference after the merge occurs.


### Production 

1. Merge release branch into main
```bash
git checkout release/2022.12-01
gh pr merge -r -d
```

2. Notice a new [action](https://github.com/AaronElijah/example-backend/actions/workflows/main.yml) is made.

3. This creates a new git tag which is pushed. 

4. Furthermore a client library is generated and published - it has the same version as the git tag created in (3).


