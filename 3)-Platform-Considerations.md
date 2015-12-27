## Supported Platforms

- Standalone
- IOS
- Android (x86 and Arm)
- Windows Store (x86 and Arm)
- WebGL

## TLS / SSL / WSS

You may want to use a TLS / SSL connection. Due to limitations in mono, this is currently not supported in the editor, on standalone, or in windows store apps. If you attempt an wss connection, your connection will be automatically downgraded.

## IOS SSL

For SSL in iOS you need to include 2 framework level libraries inside XCode.

- Publish your iOS project to XCode
- Click on the main project in the left-side menu
- Click on Build Phases in the center-main tab strip
- Click on the Link Binary with Libraries accordion option
- Add 'Security.Framework'
- Add 'libicucore.tbd'