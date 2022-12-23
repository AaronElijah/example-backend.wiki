1. Merge release branch into main
```bash
git checkout release/2022.12-01
gh pr merge -r -d
```

2. Notice a new [action](https://github.com/AaronElijah/example-backend/actions/workflows/main.yml) is made.

3. This creates a new git tag which is pushed. 

4. Furthermore a client library is generated and published - it has the same version as the git tag created in (3).
