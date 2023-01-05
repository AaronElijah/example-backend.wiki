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

To create a feature client library, push up a git tag with the name specification 
```
{major}.{minor}.{patch}-{alpha signifier}.{branch signifier}.{patch version within branch}
```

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
