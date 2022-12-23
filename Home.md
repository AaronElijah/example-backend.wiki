Welcome to the example-backend wiki!

This repo was created to give developers a playground to safely mess around with commitizen and other tools used for versioning the source code.

You should try to break this repo! I encourage all the developers to attempt to find flaws in the flow. Deliberate mistakes are encouraged.

Below is a guide which will walk you through the process, in excruciating detail, of how to get a feature from a feature branch to `main` - and generate client libraries and get automatic versioning.



### Feature branches



### Develop releases on client library



### Automatic versioning


### Production 

1. Merge release branch into main
```bash
git checkout release/2022.12-01
gh pr merge -r -d
```

2. Notice a new [action](https://github.com/AaronElijah/example-backend/actions/workflows/main.yml) is made.

3. This creates a new git tag which is pushed. 

4. Furthermore a client library is generated and published - it has the same version as the git tag created in (3).


