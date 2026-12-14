# testing-action-check

Shared GitHub Actions for ioBroker testing workflows: Check and lint step

## Inputs

| Input                    | Description                                                                                                                                                                                          | Required?  |         Default          |
|--------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|:------------------------:|
| `node-version`           | Node.js version to use in tests. Should be LTS.                                                                                                                                                      | ✔          |            -             |
| `install-command`        | Overwrite the default install command. When changing this, `package-cache` may need to be disabled.                                                                                                  | ❌          |        `'npm ci'`        |
| `package-cache`          | For which package manager dependencies should be cached. Set to `'false'` or `''` to disable caching. More documentation [here](https://github.com/actions/setup-node#caching-global-packages-data). | ❌          |         `'npm'`          |
| `type-checking`          | Set to `'true'` when the adapter should be type-checked                                                                                                                                              | ❌          |        `'false'`         |
| `type-checking-command`  | Overwrite the default type checking command                                                                                                                                                          | ❌          |    `'npm run check'`     |
| `lint`                   | Set to `'true'` when the adapter has a linter configured                                                                                                                                             | ❌          |        `'false'`         |
| `lint-command`           | Overwrite the default lint command                                                                                                                                                                   | ❌          |     `'npm run lint'`     |
| `test-command`           | Overwrite the default test command. Define to `false` if no `test:package` tests should be run                                                                                                       | ❌          | `'npm run test:package'` |

## Usage

```yml
# ... rest of your workflow ...

jobs:
  check-and-lint:
    runs-on: ubuntu-latest

    steps:
      - uses: ioBroker/testing-action-check@v2
        with:
          node-version: "22.x" # This should be LTS (currently supported: 22.x, 24.x)
          # type-checking: 'true' # optional
          # lint: 'true' # optional

  # ... other jobs
```

Workflows that still reference `ioBroker/testing-action-check@v1` use exactly the same inputs.

The action uses Node.js 24 based actions (`actions/checkout@v7`, `actions/setup-node@v7`). Self-hosted runners must be at least version 2.327.1.

## Changelog

### **WORK IN PROGRESS**
- (GermanBluefox) Updated `actions/checkout` and `actions/setup-node` to v7
- (GermanBluefox) `package-cache: 'false'` now also disables the automatic caching of `actions/setup-node`
- (GermanBluefox) Updated the usage example to Node.js 22.x

### 2.0.1 (2026-06-19) 
- (@mcm1957) Dependencies have been updated
