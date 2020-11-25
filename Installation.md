To install petzl, run:

```sh
npm i -D petzel
```

If you want to use `npm test | npm t`, in your `package.json`:
Replace `test/main.js` with the path of the entry point of your tests.

```json
{
	"name": "my-package",
	"scripts": {
		"test": "npx node test/main.js"
	},
	"devDependencies": {
		"petzl": "^1.0.0"
	}
}
```

For TypeScript, replace `node` with `ts-node`:

```json
{
	"name": "my-typescript-package",
	"scripts": {
		"test": "npx ts-node test/main.ts"
	},
	"devDependencies": {
	        "petzl": "^1.0.0"
	}
}
```

You can also run `node test/foo.js` from the command line on any file that contains petzl tests.

