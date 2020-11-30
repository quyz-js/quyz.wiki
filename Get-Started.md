### Setup
To install and set up petzl, run:

```console
npm init petzl
```
This will install petzl as a `devDependency` and set the `test` script to run petzl, for example (ignore version number):

```json
{
    "name": "my-package",
    "scripts": {
        "test": "petzl"
    },
    "devDependencies": {
        "petzl": "^1.0.0"
    }
}
```
Alternatively, you can manually install petzl:

```console
npm install --save-dev petzl
```

Be sure to set your test script to petzl, per the `package.json` above.