Version 3.0.1 of the PDFTron React Native library introduces a new system for API documentation. This guides explains how to:
1. [Create and edit documentation](#create-and-edit-documentation)
3. [Locally build the documentation website](#locally-build-the-website)
3. [Customize the website template](#customizing-the-website-template)
4. [Publish documentation](#uploading-files-to-the-pdftron-website)

## Create and edit documentation

### JSDoc

From now on API documentation will be included as comments in the source code. These comments will be converted into HTML files by [JSDoc](https://jsdoc.app) and the [DocStrap template](https://github.com/akwanpdf/docstrap/tree/pdftron-react-native). These HTML files are then periodically added to the PDFTron website.

#### JSDoc comments and tags

JSDoc detects comments that start with `/**` and end with `*/`. They must be located directly above the symbol that they describe. 

JSDoc comments use special tags to describe the code. These tags help JSDoc generate a more meaningful website. PDFTron React Native library uses standard JSDoc tags as well as [custom tags](#custom-tags).

Some of the standard tags used include:

| <div style="width:300px">Name</div> | Description |
|----------------------------------- | -----------------------------------|
[__`@class`__](https://jsdoc.app/tags-class.html) | Indicates that a symbol is a class.
[__`@classdesc <classDescription>`__](https://jsdoc.app/tags-classdesc.html) | Defines the description for classes. Used alongside the `@class` tag.
[__`@desc <description>`__](https://jsdoc.app/tags-description.html) | Defines the description for symbols that are not classes.
[__`@method`__](https://jsdoc.app/tags-function.html) | Denotes a method within a class.
[__`@param {<type>} <paramName>`__](https://jsdoc.app/tags-param.html) | Denotes a method's argument and the argument's type.
[__`@returns {<type>} <paramName>`__](https://jsdoc.app/tags-returns.html) | Denotes a method's return value and the return value's type.
[__`@event`__](https://jsdoc.app/tags-event.html) | Indicates that an event prop. 
[__`{@link <pathOrURL> <linkText>}`__](https://jsdoc.app/tags-inline-link.html) | Creates links within comments. These links can either be to other sections of the same file or to URLs. If you want to create a link to an event use `<Class>.event:<eventName>` as the path.
[__`@example <example>`__](https://jsdoc.app/tags-example.html) | Defines code examples within the comments.
[__`@member`__](https://jsdoc.app/tags-member.html) | Used for child symbols that have a parent symbol. If a more specific tag is applicable, such as `@class` or `@method`, use that tag instead.
[__`@memberof <parentName>`__](https://jsdoc.app/tags-memberof.html) | As of version 3.0.0, `DocumentView` and `PDFViewCtrl` props are no longer declared directly within the component class. This tag tells JSDoc that the props are in fact a part of the component.
[__`@default <value>`__](https://jsdoc.app/tags-default.html) | States the default value of a prop.
[__`@type {<type>}`__](https://jsdoc.app/tags-type.html) | States a prop's type.
[__`@ignore`__](https://jsdoc.app/tags-ignore.html) | Tells JSDoc not to include the symbol and its comments in the HTML website.
[__`@deprecated <message>`__](https://jsdoc.app/tags-deprecated.html) | Marks the symbol as being deprecated.

#### Old vs. New Documentation

Previously, API documentation was stored in API.md and written in MarkDown. Now, this library's API documentation is written in the source files using JSDoc comments. 

The code for the old and new documentation look similar. The key difference is that JSDoc comments uses tags to structure information.

Here are two examples to compare.

#### `initialToolbar`

Old Documentation:

````md
#### initialToolbar
one of the [`Config.DefaultToolbars`](./src/Config/Config.js) constants or the `id` of a custom toolbar object, optional, defaults to none

Defines which [`annotationToolbar`](#annotationToolbars) should be selected when the document is opened.

```js
<DocumentView
    initialToolbar={Config.DefaultToolbars.Draw}
/>
```
````

New Documentation:

```ts
/**
 * @memberof DocumentView
 * @category Toolbar Customization
 * @type {Config.DefaultToolbars|string}
 * @optional
 * @default Defaults to none.
 * @desc Type can be one of the {@link Config.DefaultToolbars} constants
 * or the `id` of a custom toolbar object.
 * 
 * Defines which {@link DocumentView.annotationToolbars annotationToolbar}
 * should be selected when the document is opened.
 * @example
 * <DocumentView
 *   initialToolbar={Config.DefaultToolbars.Draw}
 * />
 */
```

#### `getField`

Old Documentation:

````md
#### getField
Get type and value information of a field using its name.

Parameters:

Name | Type | Description
--- | --- | ---
fieldName | string | name of the field

Returns a Promise.

Promise Parameters:

Name | Type | Description
--- | --- | ---
field | object | an object with information key `fieldName`, `fieldValue` (undefined for fields with no values) and `fieldType`(one of button, checkbox, radio, text, choice, signature and unknown), or undefined if such field does not exist

```js
this._viewer.getField('someFieldName').then((field) => {
  if (field !== undefined) {
    console.log('field name:', field.fieldName);
    console.log('field value:', field.fieldValue);
    console.log('field type:', field.fieldType);
  }
});
```
````

New Documentation:
```ts
/** 
 * @method
 * @category Annotations
 * @desc Get type and value information of a field using its name.
 * @param {string} fieldName name of the field
 * @returns {Promise<void | object>} field - an object with information keys: 
 * `fieldName`, `fieldValue` (undefined for fields with no values) and 
 * `fieldType`(one of button, checkbox, radio, text, choice,  signature and unknown), 
 * or undefined if such field does not exist
 * 
 * @example
 * this._viewer.getField('someFieldName').then((field) => {
 *   if (field !== undefined) {
 *     console.log('field name:', field.fieldName);
 *     console.log('field value:', field.fieldValue);
 *     console.log('field type:', field.fieldType);
 *   }
 * });
 */
```

### ESLint 

As of version 3.0.1, PDFTron React Native now uses [ESLint](http://eslint.org) to set the maximum line length to be 100 characters. In addition, ESLint can detect and automatically fix syntax errors, problematic code patterns and other styling issues.

#### Configuring ESLint

ESLint analyses the project using two files:

- [__`.eslintrc.json`__](https://eslint.org/docs/user-guide/configuring/configuration-files#configuration-file-formats) Defines the [environment](https://eslint.org/docs/user-guide/configuring/language-options#specifying-environments), [parser options](https://eslint.org/docs/user-guide/configuring/language-options#specifying-parser-options) and [rules](https://eslint.org/docs/user-guide/configuring/rules) that ESLint will adhere to. 

- [__`.eslintignore`__](https://eslint.org/docs/user-guide/configuring/ignoring-code#the-eslintignore-file) This file works exactly like a `.gitignore` file and tells ESLint all the files and folders that it should not scan.

#### Using ESLint

ESLint can either:

- Manually scan all files in the project by running the command `npx eslint .`. To scan an individual file, run the command `npx eslint <path>`.  Note that the CLI can only analyse what has been saved to the file. To fix detected problems, you can run `npx eslint --fix`.

- Automatically scan files if ESLint is integrated in your editor. For VSCode, you can install the [ESLint Extension](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint). With this method, you will not have to save your files for ESLint to recognize potential issues. If a error is detected, you can them hover over the problematic lines and perform a quick fix. Check [here](https://eslint.org/docs/user-guide/integrations) to see if ESLint can be integrated into your editor.

## Locally build the website

Once you have finished adding JSDoc comments, you can locally build the website:

1. Navigate to the outer repo `example` folder.
2. Run `npm start`. This will generate JS files and the documentation website.
3. Navigate to the inner repo and open `docs/index.html` to view the homepage in your browser.

Alternatively, you can run the following commands in the inner repo:
- __`npm run build-js-and-docs`__ Builds the website with the default theme, which allows users to search for APIs using [Algolia](https://www.algolia.com).
- __`npm run build-js-and-docs-vanilla-theme`__ Builds the website with an alternative theme, which offers very basic search functionality.

## Customizing the website template

### What is the template?

The library uses JSDoc comments to generate documentation. The default documentation is plain, so the library recruits [DocStrap](https://github.com/docstrap/docstrap), a Bootstrap-based template that makes the documentation look and feel better.

In particular, the library uses a [forked version of DocStrap](https://github.com/akwanpdf/docstrap/tree/pdftron-react-native) that is designed specifically for the PDFTron React Native docs. The fork provides some extra features, like organizing methods into categories and collapsing the side nav. These features are implemented as [configurations](#configurations) and [custom tags](#custom-tags). 

### Configurations

Configurations can be used directly in PDFTron React Native's `conf.json`. 

For the full list of configurations, see [Configuring the Template](https://github.com/akwanpdf/docstrap/tree/pdftron-react-native#configuring-the-template). 

To add a new configuration:
1. Create a branch from the [fork](https://github.com/akwanpdf/docstrap/tree/pdftron-react-native).
2. In the template's `template-algolia/publish.js` and `template-vanilla/publish.js` files, add the configuration to the `navOption` object.
3. In the rest of the template, proceed with implementing the configuration and its effects.
4. Make PR. Once merged it can be used in PDFTron React Native's `conf.json`.

### Custom tags

The forked template supports several custom tags that are not standard JSDoc tags.

If you are using a custom tag, make sure to add it to `conf.json`:
```
    "tags": {
        "allowUnknownTags": ["category"]
    }
```

The current list of custom tags are:

- __`@category <categoryName>`__ Assigns a category to the symbol. Symbols of the same category will be grouped together. Their category name is less influential than whether they are a method, member (prop), or event; methods of the same category will be displayed separately from events of the same category. To work, the following settings must be applied in `conf.json`:
    ```
        "templates": {
            "sort"                  : "category",
            "categories"            : true
        }
    ```

- __`@hidesource`__ The template generates links to specific lines in source files. The `@hidesource` tag hides these links where they are not needed, such as when the file is very short.

- __`@optional`__ Indicates that a component prop is optional.

## Uploading files to the PDFTron website

To upload documentation to the website, run a script that will apply changes to the [PDFTron API docs repo](https://github.com/XodoDocs/pdftron-api-docs). Note: updates to API documentation will no longer be pushed to the [PDFTron website repo](https://github.com/XodoDocs/pdftron-dev-site). 

### Running the script

1. Go to the root of the PDFTron React Native repo and enter `BRANCH=<branch_name> npm run upload-docs` into your terminal. 
    * The variable `BRANCH` allows you to specify the branch that the commit should be pushed to. 
    * If no value is passed, the default branch name will be `"react-native-<version_number>"`. 
    * If the branch given does not exist in the repo, the script will create one. 
2. You will then be prompted to tell whether you want to clone the repo from either a HTTPS or SSH URL. The former will require you to input your GitHub username and [personal access token](https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token).
3. From there, the script will:
    * Clone the repo.
    * Generate the website template and copy the files in `docs` over to `pdftron-api-docs/src/api/react-native`.
    * Create a commit and push to the remote repo. Once the branch is ready to be released, a PR to [`master`](https://github.com/XodoDocs/pdftron-api-docs) should be created.
    * Delete the local repo.