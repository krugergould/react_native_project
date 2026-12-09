# react_native_project

A single-screen React Native demo of the core `Button` component: default, custom color, disabled, and two buttons side by side.

**Honest note:** this is a bootcamp (NuCamp-style) exercise. `App.js` is the standard `Button` example from the React Native documentation, kept here as a learning record, not an original app.

## What it demonstrates

- `SafeAreaView`, `View`, `Text`, `StyleSheet` layout basics
- `Button` props: `title`, `onPress`, `color`, `disabled`
- `Alert.alert` as a press handler

## How to run

This repository contains only `App.js` (no `package.json`), so drop it into a fresh project:

```
npx create-expo-app AwesomeProject   # or: npx react-native init AwesomeProject
cd AwesomeProject
# replace the generated App.js with this repository's App.js
npx expo start                        # or: npx react-native run-android / run-ios
```

Not verified: I did not run it on a device or simulator.
