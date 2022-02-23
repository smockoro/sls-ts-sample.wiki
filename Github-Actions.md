# Use [`actions/setup-node`](https://github.com/actions/setup-node) in subdirectory

By default, `actions/setup-node` expects `pakcages.json` etc. to exist in the root directory.

In this case, Actions will fail if `packages.json` exists in the subdirectory.

This time, the phenomenon occurs because of the following configuration.

```
./ ← Expect packages.json to exist in this hierarchy if not settings.
 |- lambda
 |   |- packages.json ← This time packages.json exists under lambda.
 |   `...
 |
 `- tf
```

In this case, subdirectories can be recognized by adding the following settings to `actions/setup-node`.

```yaml
    steps:
    - uses: actions/checkout@v2
    - name: Use Node.js ${{ matrix.node-version }}
      uses: actions/setup-node@v2
      with:
        node-version: ${{ matrix.node-version }}
        cache: 'npm'
        cache-dependency-path: lambda/package-lock.json # ← add this line.
    - run: npm ci
```

#### Reference
- [Node.js CI Github Action - Monorepo modifications to node.js.yaml](https://naomiaro.hashnode.dev/nodejs-ci-github-action)
- [Diff All](https://github.com/smockoro/sls-ts-sample/pull/1)

# Change the directory to be executed at the time of `run` command

By default, commands are executed in root directory.

If you change working directory and execute commands, update setting in below.

```yaml
    - run: npm ci
      working-directory: ./lambda # ← set working-directory
    - run: npm run build --if-present
      working-directory: ./lambda # ← set working-directory
```

#### Reference
- [I want to change the working directory in GitHub Actions](https://blog.takuchalle.dev/post/2020/02/20/github_actions_change_directory)
- [Diff All](https://github.com/smockoro/sls-ts-sample/pull/1)