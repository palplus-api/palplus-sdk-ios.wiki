# Pal+ SDK

## Prerequisite

 * iOS >= 7.0
 * Cocoapods

## Installation

 * Configure SDK dependencies in `Podfile`
  
    ```
    pod "palplus-sdk-ios", :git => "https://github.com/palplus-api/palplus-sdk-ios.git", :tag => "x.y.z" 
    ```
 
 * install pod dependency with `pod install`

 * Initialization

   In your `UIApplicationDelegate` class, init the PalPlus SDK with    

   ```
   - (BOOL)application:(UIApplication *)application 
               didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
       [PPSdk setup];
       return YES;
   }
   ```

## Usage

  * Prepare board ID
    You can obtain your target forum board id from https://palplus.me/space/
    e.g. the board id of Selfie board is the last component of the URL: `94be6940-c24b-11e4-84a2-031799f6bc4f` for https://palplus.me/space/global/board/94be6940-c24b-11e4-84a2-031799f6bc4f 

  * Open board

  ```
  if ([[PPSdk forum] canOpenBoard:BOARD_ID]) {
    [[PPSdk forum] openBoard:BOARD_ID];
  } else {
    NSLog(@"please install pal+ first");
  }
  ```

  * Post article

  ```
  if ([[PPSdk forum] canCreateArticle:BOARD_ID]) {
    UIIMage* image = ... //optional local image
    NSString* title = @"hello"; //optional title of article
    [[PPSdk forum] createArticle:BOARD_ID withTitle:title withImage:image];
  } else {
    NSLog(@"please install pal+ first");
  }
  ```

## Demo

* `git clone https://github.com/palplus-api/palplus-sdk-ios.git demo`
* enter the directory `demo/Example`
* run `pod install`
* open example project workspace named `demo/Example/palplus-sdk-ios.xcworkspace` in XCode
