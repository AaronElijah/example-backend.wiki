Welcome to the example-backend wiki!

This repo was created to give developers a playground to safely mess around with commitizen and other tools used for versioning the source code.

You should try to break this repo! I encourage all the developers to attempt to find flaws in the flow. Deliberate mistakes are encouraged.

Below is a guide which will walk you through the process, in excruciating detail, of how to get a feature from a feature branch to `main` - and generate client libraries and get automatic versioning.



### Feature branches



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


