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

