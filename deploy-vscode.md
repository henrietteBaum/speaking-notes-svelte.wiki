# create and deploy in VSCode

First create your Svelte-App and initalize a repository in VSCode.
![screenshot: vscode initialize repository](./images/screen-vscode-initialize-repo.png)

Stage and commit all changes, then you can just use the button **Publish Brunch** inside VSCode, if your IDE is allready registert to GitHub.

After this create a new branch named `gh-pages`. You can do this with VSCode-tools or GitLens.

![screenshot: new branch in vscode-explorer](./images/vscode-new-branch.png)

New branch:


And publish brunch, on GitHub -> Settings -> Page you will see the new page.

![screenshot: create new branch inside vscode](./images/vscode-new-branch-created.png)



## Edit app-files

Add `scripts` to package.json:

```bash
"scripts": {
    "deploy": "node ./gh-pages.js"
  }
```

and export:

```jsx
"scripts": {
    "deploy": "node ./scripts/gh-pages.js"
  },
```

Create a ghpage.js file:

```jsx
var ghpages = require('gh-pages');

ghpages.publish(
	'public', // path to public directory
	{
		branch: 'gh-pages',
		repo: '<https://github.com/henrietteBaum/svelte-testpage.git> // Update to point to your repository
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

The `.gitignore` file should not exclude the `public` directory, comment it out .

```bash
# /public/build/
```

Create an empty file named `.nojekyll` inside the public folder.

Run the build-command again:

```bash
npm run build
```

The public-folder now contains a new folder `build`:

![screenshot: public- and build- folder in vscode](./images/screen-vscode-build-folder.png)

Upload the compiled code to GitHub, on command line or inside VSCode

```bash
git add .
git commit -m "commit description"
git push origin gh-pages
```

After loading the repository:

```bash
npm run deploy
```