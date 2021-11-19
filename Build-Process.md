## Disclaimer
You do NOT need to read this wiki to contribute to this repo. You only need to read this wiki if you want to understand the build process in detail.

To learn how to make PRs and code in TypeScript, see [the internal contributing guide](https://github.com/PDFTron/pdftron-react-native/wiki/Contribution-Guide-(Internal)).

## Why we need an automated build process
We have now added TypeScript support to the library by transitioning the JavaScript source files to TypeScript. Therefore all development on library is now done in TypeScript. If you are unfamiliar with the language, the [official TypeScript docs](https://www.typescriptlang.org/docs/) will allow you to explore the language and all of its benefits. 

When developing in TypeScript, the files must be converted back to JavaScript for the library to still work. To ensure that this conversion is done after every update, we have created an automated build process.

## How it works

When you open/push to/reopen any PR to `master`, GitHub Actions will automatically run a script that updates all the JavaScript files in the `lib` folder. GitHub Actions will forcefully push these changes as a new commit to your PR. The commit will not impact the TypeScript source code.

## How does this affect development

For developers of the base repo, this process will have no effect on development (aside from additional commits on the PR).

However, for developers who want to make a PR from their fork into the base repo, the script will fail due to safety reasons:
1. when the event is triggered, [GitHub runs the workflow within the context of the base repo](https://docs.github.com/en/actions/learn-github-actions/events-that-trigger-workflows#pull-request-events-for-forked-repositories) instead of the forked one. 
2. if the base repo is public, workflows from forks cannot get write access (more info on workflow permissions [here](https://docs.github.com/en/actions/security-guides/automatic-token-authentication#modifying-the-permissions-for-the-github_token)).

To circumvent this, developers who want to merge updates in from forked repos must either update the JS files on their branch and forcibly commit them (by default the generated JavaScript are gitignored), or transfer their work to a branch within the base repo.

## Editing the Process

The script can be edited either:
* locally by going to `./.github/workflows/jsBuilder.yml` or 
* remotely by:
  * opening the [Actions tab](https://github.com/PDFTron/pdftron-react-native/actions)
  * expanding the menu on a workflow run 
  * clicking on the "View workflow file" option
  * clicking the edit button which is to the far left of the header entitled: "Workflow file for this run"

Once you are viewing the YAML file, there are only a few properties that you may have to edit: 

### Workflow's Name
Property: `name`

A workflow's name give insight into its purpose and allows developers to differentiate between it and other workflows.

### Event that triggers the workflow
Property: `on.pull_request.branches`

Specifies which branch a PR must be made to so that the workflow will be initiated. This branch is currently `master`.

### Building the JavaScript files
Property: `jobs.build.steps.run`
Step name: "Build JavaScript files"

This property runs the command `npm run start` which performs the commands specified under the following section of the [`package.json`](https://github.com/PDFTron/pdftron-react-native/blob/master/package.json):

```json
{
  "scripts": {
    "start": "tsc" 
  },
}
```

In this case, `npm run start` will generate the JavaScript files. 
* If you need to edit the `start` command, it should be done from the [`package.json`](https://github.com/PDFTron/pdftron-react-native/blob/master/package.json). 
* If you want to rename the `start` command, both the [`package.json`](https://github.com/PDFTron/pdftron-react-native/blob/master/package.json) and [GitHub Action](https://github.com/PDFTron/pdftron-react-native/blob/master/.github/workflows/jsBuilder.yml) need to be updated.

### Folder containing the JavaScript files
Property: `jobs.build.steps.run`
Step name: "Force add JS files to override .gitignore"

The repository is designed so that all built JavaScript files are stored in a `./lib` folder. This folder is ignored by Git, so that while coding and testing, you can freely run your code locally.

To generate JS files in the PR, this step forcefully adds the `./lib` folder to the branch being merged in. To change this location:
* set the new path in the "outDir" field of the `tsconfig.json` 
* in the [`package.json`](https://github.com/PDFTron/pdftron-react-native/blob/master/package.json) replace `lib` in the line `"main": "./lib/index.js"` with the new path
* place this path under the "Build" section of [`.gitignore`](https://github.com/PDFTron/pdftron-react-native/blob/master/.gitignore)
* in the YAML file, replace `./lib` in `git add --force ./lib` with the new path
* remove the `lib` folder from the `master` branch

### Commit Message
Property: `jobs.build.steps.run`
Step name: "Commit files"

This step configures a bot who will make the commit. The commit message can be modified by replacing the string in: `git commit -m "Updating JS files" -a`. 

### Choosing a Build Branch
Property: `jobs.build.steps.with.branch`
Step name: "Push changes"

The final part of the build process is to push the JavaScript files to the remote branch which contains the changes in the PR. 
```yaml
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          branch: ${{ github.event.pull_request.head.ref }}
```

### Extra Help
If you ever forget what is in this wiki, there are comments in the YAML file that summarize the above section.

### Further Reading

If you desire to have full understanding of the file, [here](https://docs.github.com/en/actions/reference/workflow-syntax-for-github-actions) is the list of syntax that GitHub Actions uses and [here](https://git-scm.com/docs) is documentation on Git commands. 