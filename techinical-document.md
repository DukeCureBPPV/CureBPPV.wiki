# Technical Documentation for CureBPPV

## React Native

This app is developed with React Native, which is a framework that enables React apps written in Javascript to be run on iOS and Android (and web) at the sametime with little modification of code.

### Javascript and NPM

The code is mostly written in Javascript, and managed by the NPM, where the `package.json` file specifics the info and dependencies of the app. Note that NPM uses _recursive dependency_ (different from the flat dependency model of Java), and there is something called _peer dependency_ for plugin-like modules.

### React and Redux

React is a frontend web framework that represents HTML DOM elements as components containing data, and renders components efficiently and consistently. For example, a variable shows on a web page in multiple places and we want to update this variable and show the updated one for all occurrences. Instead of manually changing occurrences one by one, we only have to specify how the state maps to the GUI elements, and then React will rerender everything in an efficient manner. Redux is a light-weight library usually used to help state management in React.

### Depedencies and Native Modules

The React Native core library contains the most common GUI elements, so we need other react native libraries, such as video and svg.

Specifically, we created this _Native Module_ (see React Native online documentation) called `react-native-device-motion` locally in the repo (different from the same name module on github). This kind of Native Module to bridge Objective-C and Java code to the Javascript code. This one is created to receive device rotation data from sensor and emit events to the Javascript runtime.

Note that React Native is a young library and its version updates frequently. Some of the third party libraries may require certain versions of React Native, so you have to 1) update versions carefully, and update react-native only when all these dependencies have been updated for the new version, or 2) get rid of a dependency by writing a native module on your own.

### Test and Distribute the App
Refer to React Native online documentation and our Wiki by Yilin.

## The App

### React Navigation

The basic navigation structure relies on the `react-navigation` library and its state is managed by React Native as in folder `app/navigation`. Swipe is disabled.

### App Structure

The app contains the following pages: 1) password, 2) home screen with video and the choice of left or right, 3) an instructions page on how the app is going to guide the user, 4) an illustration page with the body positions, 5) a preparation page for calibrating the orientation, 6) 7) 8) three treatment step pages, and 9) the ending page.

### 3D Rotation in 2D Graphics

The three treatment step pages are constructed from one `step-template.js`. THe core feature of the treatment is to represent 3D rotations using 2D graphics. We chose the 2D representation because it is easier for both the programmer and the user. The input orientation (rotation) data is in the form of a quaternion, and we apply the rotation with the correct transformation to the `(x, y)` location, and the 2D rotation angle of the water drop shape. Refer to the Wiki for details.
