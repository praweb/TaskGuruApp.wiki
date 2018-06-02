Expo is great. But still, there are reasons to move away from Expo. So this wiki will explain how to do it successfully.


Step 1: Eject from Expo

`npm run eject` . This will create android and ios folders for you and detach the building from expo. 

Questions during ejection:

```

? How would you like to eject from create-react-native-app? React Native: I'd like a regular React Native project.
We have a couple of questions to ask you about how you'd like to name your app:
? What should your app appear as on a user's home screen? TaskGuru <Name of you app>
? What should your Android Studio and Xcode projects be called? TaskGuruApp <Generally name >
Writing your selections to app.json...
Wrote to app.json, please update it manually in the future.
Scanning folders for symlinks in /Users/prasannagaddam/code/project/TaskGuruApp/node_modules (13ms)
Generating the iOS folder.
Generating the Android folder.
Successfully copied template native code.
Updating your yarn scripts in package.json...
Your package.json is up to date!
Adding entry point...
Added new entry points!
```

Step 2: General failure seen after detaching:  `Failed to load the bundle` (You dont have to se

`watchman watch-del-all`

`rm -rf node_modules & yarn install`

`npm start -- --reset -cache`