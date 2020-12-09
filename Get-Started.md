### Setup
To install and set up quyz, run:

```console
npm init quyz
```
This will install quyz as a `devDependency` and set the `test` script to run quyz, for example (ignore version number):

```json
{
    "name": "my-package",
    "scripts": {
        "test": "quyz"
    },
    "devDependencies": {
        "quyz": "^1.0.0"
    }
}
```
Alternatively, you can manually install quyz:

```console
npm install --save-dev quyz
```

Be sure to set your test script to quyz, per the `package.json` above.