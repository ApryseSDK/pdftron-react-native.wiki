*Note*: TypeScript migration will appear in Pdftron React Native version 3.0.0. The following wiki is for developers to use when working on versions >3.0.0.

## TL;DR

1. [Coding](#coding): JavaScript files have been migrated to TypeScript.
    - If you see red squiggly lines while coding, these are type errors. Please resolve them, or if necessary ignore them with `// @ts-ignore`.
2. [Testing](#testing): Run `npm start` in the outer repo's `example` folder and proceed with testing. In addition to starting Metro like normal, this step will auto-generate JavaScript files.
3. [Pull requests](#making-a-pull-request): Pull requests will now be made to `dev` branch. 

## Coding

In order to provide TypeScript support for users, our JavaScript files have been migrated to TypeScript. 

Note:
- TypeScript is a superset of JavaScript. If you know JavaScript, you already essentially know TypeScript and do not have to relearn a whole new set of syntax or behavior, just type syntax.
- The files use the same names as before. For example, adding a prop to `DocumentView.js` will now be done in `DocumentView.tsx`. 
- There is one new file (`AnnotOptions.ts`) which is used to store useful, reusable object types. 
- While coding, you may notice red squiggly lines and warnings/errors while coding. These are TypeScript type checking errors, not syntax errors. Think of them like red squiggly lines in a document editor. It is good to correct them if you can for better type coverage. Otherwise, ignore them by commenting `// @ts-ignore`.
- This migration only applies to JavaScript files; development in native files can be done just like before.

The subsections below outline the updated steps for coding using TypeScript support. You can also find full, detailed examples in the updated [Add an API guides for Android](https://www.pdftron.com/documentation/android/get-started/react-native/add-an-api) and [iOS](https://www.pdftron.com/documentation/ios/get-started/react-native/add-an-api/).
- [Config constants](#adding-config-constants)
- [AnnotOptions type or interface](#adding-an-annotoptions-type-or-interface)
- [DocumentView prop](#adding-a-documentview-prop)
- [DocumentView event listener](#adding-a-documentview-event-listener)
- [DocumentView method](#adding-a-documentview-method)
- [PdftronFlutter method](#adding-an-rnpdftron-method)
- [PDFViewCtrl](#editing-pdfviewctrl)

### Adding Config constants
1. Open the `src/Config/Config.ts` file.
2. Add your constant(s) to the `Config` object.
3. If you created a whole new `Config` category (like `Buttons` or `Tools`), scroll down to the `Config` module and add `export type NewCategory = ValueOf<typeof Config.NewCategory>;`
    - The expression above creates a type alias that represents “any of the Config.NewCategory constants”. Most likely, this is your desired use case; if it isn’t, you may need to research different syntax.

### Adding an AnnotOptions type or interface
`AnnotOptions` is used to store reusable object types. These types can be useful in `DocumentView` methods and event listeners.
1. Open the `src/AnnotOptions/AnnotOptions.ts` file.
2. Add a new type or interface to represent the object.
    - Whether you use type or interface depends on your intended use. A key difference is that interfaces are extendable while types are not; otherwise they are similar (see [Differences between type aliases and interfaces](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#differences-between-type-aliases-and-interfaces)). One rule of thumb is to use interfaces unless you need a type alias-specific feature.
3. Import your new type/interface in other files using `import * as AnnotOptions from "../AnnotOptions/AnnotOptions";`
4. Use your new type/interface like this: `AnnotOptions.myNewType`.

### Adding a DocumentView prop (excluding event listeners)
1. Open the `src/DocumentView/DocumentView.tsx` file.
2. Add your prop to the `propTypes` object.
    - If the prop type is “a Config.* constant”, use the `oneOf<>()` helper method.
    - If the prop type is “an array of Config.* constants”, use the `arrayOf<>()` helper method.
    - Otherwise, you can use the standard `PropTypes` types. 
    - Documentation for our helper methods is provided in `DocumentView.tsx` itself.

### Adding a DocumentView event listener
1. Open the `src/DocumentView/DocumentView.tsx` file.
2. Add your event listener to the `propTypes` object and use the `func<>()` helper method. 
    - To represent objects that may show up more than once, like annotations or rects, use `AnnotOptions`.
    - Documentation for our helper methods are provided in `DocumentView.tsx` itself.
3. Add an `if/else` case for your event listener to `DocumentView.onChange` method.

### Adding a DocumentView method
1. Open the `src/DocumentView/DocumentView.tsx` file.
2. Add your method to the `DocumentView` class.
    - The return type should always look like `Promise<void | T>` where `T` is the expected return type upon success. If your method returns void, use `Promise<void>`.
    - To represent objects that may show up more than once, like annotations or rects, use `AnnotOptions`.

### Adding an RNPdftron method
1. Open the `index.ts` file.
2. Add the method to the `Pdftron` interface.

### Editing PDFViewCtrl
1. Open the `src/PDFViewCtrl/PDFViewCtrl.tsx` file.
2. Follow the same steps as for `DocumentView`.

## Testing
1. In the outer repo's `example` folder, run `npm start`, `npm run android`, or `npm run ios`. 
- These commands have the same effects that they did prior to TypeScript migration (for example, `npm start` will start Metro as usual), but they will also run a "pre" script that generates JavaScript files from the TypeScript ones. 
- Alternatively, you can go to the inner repo and run `tsc` (or `npx tsc` if you have not installed `tsc` globally) to generate the JavaScript files (this will not start Metro nor run the app).
2. Proceed with testing in `App.js`.
- If you would like to observe the effects of TypeScript support from the user's perspective, see [Usage Example](#usage-example).

## Making a Pull Request
1. Create a branch from `dev`.
2. Update the source code.
3. Commit and push the changes with descriptive messages.
4. Create a pull request to `dev`. 

Explanation: Using `dev` branch accommodates our new build process, which allows generated JS files to be gitignore'd in PRs so they aren't included in diffs. Once a PR is approved, changes made to `dev` will automatically be applied to `master`, and the JS files will be regenerated for users.

## Other

### Q: What if I created a branch from master before the TypeScript update? Will there be lots of conflicts if I update from master after the TypeScript update?
A: It is unlikely that you will face lots of conflicts. There may be a few in the `DocumentView` file because some of its structure has changed. The most likely conflict is because the `propTypes` object has been moved from inside `DocumentView` class to outside. If you encounter this conflict, make note of what prop you have added, accept the move, and re-add the prop after the move. 

## Usage Example
You can copy the code snippet below into an `App.tsx` to test the tooling for the new library. Note that this file cannot be used to build an app unless a TypeScript project is created:

```tsx
import React, { Component } from 'react';
import {
  Platform,
  StyleSheet,
  Text,
  View,
  PermissionsAndroid,
  BackHandler,
  NativeModules,
  Alert,
  Button
} from 'react-native';

import { AnnotOptions, Config, DocumentView, RNPdftron} from 'react-native-pdftron';

type Props = {};
type State = {permissionGranted: boolean};
let _viewer : DocumentView | null;

export default class App extends Component<Props, State> {

  constructor(props: Props) {
    super(props);

    // Uses the platform to determine if storage permisions have been automatically granted.
    // The result of this check is placed in the component's state.
    this.state = {
      permissionGranted: Platform.OS === 'ios' ? true : false
    };

    RNPdftron.initialize("Insert commercial license key here after purchase");
    RNPdftron.enableJavaScript(true);
  }

  // Uses the platform to determine if storage permissions need to be requested.
  componentDidMount() {
    if (Platform.OS === 'android') {
      this.requestStoragePermission();
    }
  }

  // Requests storage permissions for Android and updates the component's state using 
  // the result.
  async requestStoragePermission() {
    try {
      const granted = await PermissionsAndroid.request(
        PermissionsAndroid.PERMISSIONS.WRITE_EXTERNAL_STORAGE
      );
      if (granted === PermissionsAndroid.RESULTS.GRANTED) {
        this.setState({
          permissionGranted: true
        });
        console.log("Storage permission granted");
      } else {
        this.setState({
          permissionGranted: false
        });
        console.log("Storage permission denied");
      }
    } catch (err) {
      console.warn(err);
    }
  }

  onLeadingNavButtonPressed = () => {
    if (_viewer != null) {
      _viewer.getPageNumberFromScreenPoint(0, 5894).then((page : number | void) => {
        if (typeof page === "number") {
          console.log("Page associated with coordinates: ", page);
        }
      });
    }
  }

  onDocumentLoaded = (path: string) => {
    if (_viewer != null) {
      _viewer.importAnnotationCommand( 
      "<?xml version=\"1.0\" encoding=\"UTF-8\"?>\n" +
      "    <xfdf xmlns=\"http://ns.adobe.com/xfdf/\" xml:space=\"preserve\">\n" +
      "      <add>\n" +
      "        <square style=\"solid\" width=\"5\" color=\"#E44234\" opacity=\"1\" creationdate=\"D:20200619203211Z\" flags=\"print\" date=\"D:20200619203211Z\" name=\"c684da06-12d2-4ccd-9361-0a1bf2e089e3\" page=\"1\" rect=\"113.312,277.056,235.43,350.173\" title=\"\" />\n" +
      "      </add>\n" +
      "      <modify />\n" +
      "      <delete />\n" +
      "      <pdf-info import-version=\"3\" version=\"2\" xmlns=\"http://www.pdftron.com/pdfinfo\" />\n" +
      "    </xfdf>"
      ).catch((e) => console.warn(e));
    }
  }

  onAnnotationMenuPress = (event: {annotationMenu:string, annotations: Array<AnnotOptions.Annotation>}) => {
    console.log("Menu item pressed: ", event.annotationMenu);
    event.annotations.forEach((annot) => {
      console.log("Annotation changed with Annotation Menu: ");
      console.log("Rect:\n", annot.pageRect, "\n", annot.screenRect);
    });
  }

  onAnnotationSelected = (event: {annotations: Array<AnnotOptions.Annotation>}) => {
    event.annotations.forEach((annot) => {
      console.log("Selected Annotation:\n");

      if (_viewer != null && typeof annot.screenRect === "object") {
        _viewer.getAnnotationListAt(annot.screenRect.x1, annot.screenRect.y1, annot.screenRect.x2, annot.screenRect.y2)
        .then((annotations) => {
          if (Array.isArray(annotations)) {
            annotations.forEach((annotation: AnnotOptions.Annotation) => {
              console.log("Annotation from list: ",annotation);
            })
          }
        });

        _viewer.getAnnotationAtPoint(annot.screenRect.x1, annot.screenRect.y1, 57, 12)
        .then((anno) => {
          if (typeof anno === "object") {
            console.log("Annotation at Point: ", anno);
          }
        });

      }
    });
  }

  onAnnotationChanged = (event: {action: string, annotations: Array<AnnotOptions.Annotation>}) => {
    event.annotations.forEach((annot) => {
      console.log("Changed Annotation: ", annot);
      console.log("Action: ", event.action);
    });
  }

  onExportAnnotationCommand = (event: {action: string, xfdfCommand: string, annotations: Array<AnnotOptions.Annotation>}) => {
    event.annotations.forEach((annot) => {
      console.log("Exported Annotation: ", annot);
      console.log("Action: ", event.action);
    })
  }

  onBehaviourActivated = (event: {action: Config.Actions, data: AnnotOptions.LinkPressData | AnnotOptions.StickyNoteData}) => {
    console.log("Action is ", event.action);
    console.log("Data is ", event.data);
    
  }

  onPageChanged = (event: {previousPageNumber: number, pageNumber: number}) => {
    console.log('Previous page:', event.previousPageNumber, 'current page:', event.pageNumber);
  }

  onToolChanged = (event: {previousTool: Config.Tools | "unknown tool", tool: Config.Tools | "unknown tool"}) => {
    console.log('Previous tool: ', event.previousTool, " current tool: ", event.tool);
  }

  // A callback for when button 1 is pressed
  buttonFunction1 = async () => {
    if (_viewer != null) {
      let ret = await _viewer.gotoPreviousPage();
      console.log("Return value: ", ret);
    }
  }

  // A callback for when button 2 is pressed
  buttonFunction2 = async () => {
    if (_viewer != null) {
      let ret = await _viewer.gotoNextPage();
      console.log("Return value: ", ret);
    }
  }

  render() {
    // If the component's state indicates that storage permissions have not been granted, 
    // a view is loaded prompting users to grant these permissions.
    if (!this.state.permissionGranted) {
      return (
        <View style={styles.container}>
          <Text>
            Storage permission required.
          </Text>
        </View>
      )
    }

    const path = "https://pdftron.s3.amazonaws.com/downloads/pl/PDFTRON_mobile_about.pdf";

    const toolbar = {
      [Config.CustomToolbarKey.Id]: 'toolbar',
      [Config.CustomToolbarKey.Name]: 'Custom Toolbar',
      [Config.CustomToolbarKey.Icon] : Config.ToolbarIcons.Draw,
      [Config.CustomToolbarKey.Items]: [
        Config.Tools.annotationCreateFreeHand,
        Config.Tools.annotationCreateArrow,
        Config.Tools.annotationCreateFreeText,
        Config.Tools.annotationCreateLine,
        Config.Tools.annotationEraserTool,
        Config.Buttons.undo,
        Config.Buttons.redo
      ],
    };

    return (
      <View style={styles.container}>
        <DocumentView
          ref={(ref) => _viewer = ref}
          document={path}
          showLeadingNavButton={true}
          onLeadingNavButtonPressed={this.onLeadingNavButtonPressed}
          onDocumentLoaded={this.onDocumentLoaded}
          // overrideAnnotationMenuBehavior={[Config.AnnotationMenu.flatten]}
          // onAnnotationMenuPress={this.onAnnotationMenuPress}
          onAnnotationChanged={this.onAnnotationChanged}
          onAnnotationsSelected={this.onAnnotationSelected}
          onExportAnnotationCommand={this.onExportAnnotationCommand}
          // overrideBehavior={[Config.Actions.linkPress, Config.Actions.stickyNoteShowPopUp]}
          // onBehaviorActivated={this.onBehaviourActivated}
          // onPageChanged={this.onPageChanged}
          // onToolChanged={this.onToolChanged}
          disabledElements={[Config.Buttons.saveCopyButton]}
          annotationToolbars={[toolbar]}
        />
        <View style={styles.buttonView}>
          <Button title="1" onPress={this.buttonFunction1}/>
          <Button title="2" onPress={this.buttonFunction2}/>
        </View>
      </View>
    );
  }
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  buttonView : {
    flexDirection: 'row',
    height: 50,
    justifyContent: 'space-between'
  }
});
```
