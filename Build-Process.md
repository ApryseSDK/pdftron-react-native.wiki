## Disclaimer
You do NOT need to read this wiki to contribute to this repo. You only need to read this wiki if you want to understand the build process in detail.

To just learn how to make PR and code in TypeScript, see [Developing after TypeScript migration](https://github.com/PDFTron/pdftron-react-native/wiki/Developing-after-TypeScript-migration).

## Why we need an automated build process
We have now added TypeScript support to the library and have implemented this feature by transitioning our JavaScript files to TypeScript. Therefore all development on library will now be done in TypeScript. If you are unfamiliar with the language, the [official TypeScript docs](https://www.typescriptlang.org/docs/) will allow you to explore the language and all of its benefits. 

When developing in TypeScript, our files must be converted back to JavaScript for our library to still work. To ensure that this conversion is done after every update, we have created an automated build process.

## How it works

When code is pushed or merged into branch "A", GitHub Actions will run a script that:
1. automatically applies all changes in branch "A" to branch "B", and
2. transpiles all TypeScript files to JavaScript into a newly created `lib` folder. This folder will then be forcefully pushed into branch "B". 

## How does this affect development

In order for this update to have no effect on customers, `master` must remain as the branch from which customers pull their code. This means that development for the library must be moved to a new `dev` branch. 

In other words, `dev` will be "A" and `master` will be "B".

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
Property: `on.push.branches`

Here you will specify which branch must be pushed to so that the workflow will be initiated. At the time of the official release of TypeScript support for this library, this property is set to `dev`.

### Building the JavaScript files
Property: `jobs.build.steps.run`
Step name: "Build JavaScript files"

This property is comprised of two commands: `npm i` and `npm run start`. The first command installs the node dependencies needed to build the files and should not be altered. The second command looks for the command specified under the following section of [`package.json`](https://github.com/PDFTron/pdftron-react-native/blob/master/package.json):

```json
{
  "scripts": {
    "start": "tsc" 
  },
}
```

If you need to edit the second command, it should be done from [here](https://github.com/PDFTron/pdftron-react-native/blob/master/package.json).

### Folder containing the JavaScript files
Property: `jobs.build.steps.run`
Step name: "Force add JS files to override .gitignore"

The repository is designed so that all built JavaScript files are stored in a `./lib` folder. This folder is ignored by Git, so that you can freely run your code locally.

The fourth step of the process forcefully adds the `./lib` folder into the build branch. To change this location:
* set the new path in the "outDir" field of the `tsconfig.json` 
* place this path under the "Build" section of [`.gitignore`](https://github.com/PDFTron/pdftron-react-native/blob/master/.gitignore)
* in the YAML file, replace `./lib` in `git add --force ./lib` with the new path

### Commit Message
Property: `jobs.build.steps.run`
Step name: "Commit files"

This is the fifth step of the process and can be modified by replacing the string in: `git commit -m "Updating JS files" -a` with whatever message you desire. If you are wondering, the two other commands configure a bot who will make the commit on our behalf.

### Choosing a Build Branch
Property: `jobs.build.steps.with.branch`
Step name: "Push changes"

The final part of the build process is to forcefully push the JavaScript files to a remote branch. This branch is set by editing the last line of the following code snippet:
```yaml
        with:
          force: true
          github_token: ${{ secrets.GITHUB_TOKEN }}
          branch: master
```

### Extra Help
If you ever forget what is in this wiki, there are comments in the YAML file that summarize the above section.

### Further Reading

If you desire to have full understanding of the file, [here](https://docs.github.com/en/actions/reference/workflow-syntax-for-github-actions) is the list of syntax that GitHub Actions uses and [here](https://git-scm.com/docs) is documentation on Git commands. 
