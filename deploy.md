# Deploy to github-pages

Source: https://blog.stranianelli.com/svelte-et-github-english/

By default when you set up a github page it will show the content from the README. 
To show the app, create a new branch on the app repository named `gh-page`. 
The separate branch also allows us to use a specific npm package **gh-pages**.

![screenshot: branches on vscode](./images/screen-vscode-branch.png)

And change to the branch.

Create a svelte app, run and build the app:

```bash
npm run dev
```

```bash
npm build
```
Now we will have a folder an compiled files:

![screenshot: vscode build-folder](./images/screen-vscode-build-folder.png)


After this install the npm package

```bash
npm install --save--dev gh-pages
```

## We have to do some changes 

- package.json

```json
 "scripts": {
    "deploy": "node ./gh-pages.js"
  }
```

- create new file `gh-page.js` inside public folder

```js
// gh-pages.js
let ghpages = require('gh-pages');

ghpages.publish(
	'public', // path to public directory
	{
		branch: 'gh-pages',
		repo: 'https://github.com/henrietteBaum/svelte-page.git',
		user: {
			name: 'henrietteBaum', // update to use your name
			email: 'henriette@example.com' // Update to use your email
		},
		dotfiles: true
	},
	() => {
		console.log('Deploy Complete!');
	}
);

```
- change path inside index.html, set a dot before the slashes for path:

```html
	<title>Svelte app</title>

	<link rel='icon' type='image/png' href='./favicon.png'>
	<link rel='stylesheet' href='./global.css'>
	<link rel='stylesheet' href='./build/bundle.css'>

	<script defer src='./build/bundle.js'></script>

```

- inside .gitignore comment out the public folder:

```bash
/node_modules/
#/public/build/

.DS_Store
```
- create an empty file `.nojekyll` inside the public folder.



Finaly run

```bash
npm run build
```

Add and commit to the gh-pages branch.

Now run

```bash
npm run deploy
```

##  Result

On VSCode your explorer with the gh-pages branch should look like this:

![screenshot: vscode gh-pages branch](./images//screen-vscode-gh-pages-branch.png)

On GitHub it will it takes a few minutes until the page is shown

![screenshot: github- settings page](./images/screen-gh-page.png) 

