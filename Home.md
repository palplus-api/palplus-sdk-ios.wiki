# Pal+ SDK

## Prerequisite

 * iOS >= 7.0
 * Cocoapods
 * iOS Device with Pal+ app installed (SDK integration not work in simulator)

## Installation

 * Configure SDK dependencies in `Podfile`
  
    ```
    pod "palplus-sdk-ios", :git => "https://github.com/palplus-api/palplus-sdk-ios.git", :tag => "x.y.z" 
    ```
 
 * install pod dependency with `pod install`

 * SDK Initialization

   * With full feature (including Forum & Messenger integration)

      In your `UIApplicationDelegate`, initialize the PalPlus SDK with `[PPSdk setup:_YOUR_APP_KEY_]`. You have to go to Pal+ developer console to register for an **app key** for you app to use Messenger API. Please refer to [Register App Key](RegisterAppKey) for details.
   ```
   - (BOOL)application:(UIApplication *)application 
               didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
       NSString* appKey = @"_YOUR_APP_KEY_";
       [PPSdk setup:appKey];
       return YES;
   }
   ```

   * With Forum API only

      In your UIApplicationDelegate, initialize the PalPlus SDK with `[PPSdk setup:nil]`


## Messenger API Usage

####  App startup Connection

In order to use Messenger API, the user has to connect your app with their Pal+ profile. You can extend your activities with `MessengerBaseActivity`, which provides basic integration lifecycle methods. Call `connect()` method to ask for user's authorization.

```
class SampleConnectionActivity extends MessengerBaseActivity {
  protected void onBaseCreate(final Bundle savedInstanceState) {
    findViewById(R.id.connectButton).setOnClickListener(new OnClickListener() {
      @Override
      public void onClick(final View v) {
        connect();
      }
    });
  }
}
```

After the user accepts your app's request to connect Pal+, `onSessionOpen()` will be called.

```
class SampleConnectionActivity extends MessengerBaseActivity {

  public void onSessionOpen() {
     // will be called when user authorized your app 
     // access to one's account and friends info using PalPlus.getMessenger()
  }

  public void onSessionClose() {
     // will be called when user disconnected your app from Pal+
     // your should redirect user back to the connect screen
  }

}
```

If you are somehow unable to extend `MessengerBaseActivity`, you can implement your own using `MessengerActivityHelper`. Please refer to the source of `MessengerBaseActivity`. Sources can be downloaded at [Latest Release](https://github.com/palplus-api/palplus-sdk-android/releases) named palplus-android-sdk-x.y.z-sources.jar.

We also provide a `MessengerConnectButton` with the look and feel of Pal+ for you to use in your app.

#### Request profile

`requestMe()` returns the nickname and icon of the connected user

```
  PalPlus.getMessenger().requestMe(new MessengerCallback<PpUser>() {
      public void done(PpUser user, MessengerException e) {
          myView.setText(user.getNickname());
      }
  });
```

> `PalPlus.getMessenger().requestMe()` should be called after `onSessionOpen()` is called


#### Request friends

`requestFriends()` returns a list of friends for the connected user with their nicknames and icons

```
 PalPlus.getMessenger()
        .requestFriends(null, 50, new MessengerCallback<PpFriendsResult>() {
      public void done(PpFriendsResult result, MessengerException e) {
         //show result in UI
         this.lastResult = result;
      }
  });
```

To retrieve additional friends, you should pass the result from last request as the first argument of `requestFriends()`

```
 PalPlus.getMessenger()
        .requestFriends(this.lastResult, 50, ...);
```

#### Send custom Message

`sendMessage()` is used to send a custom message to the friends of the connected user. Below is a simple example to send the text "hello" to a specific user.

```
String friendUid = ppFriend.getUid();
PpMessage message = new PpMessageBuilder()
                        .setNotification("hello notice")
                        .setText("hello")
                        .build();
PalPlus.getMessenger().sendMessage(friendUid, message,
   new MessengerCallback<PpSendMessageResult>() {
      // notify user of the result 
   });
```

#### Send custom Message with actions

The custom message is composed of 1 mandatory `notification` and 4 optional parts, including: 

1. text: maximum length is 512
1. image: a web URL, maximum width and height is 250
1. action link: clickable link text, will bring user to your app if installed, Google Play otherwise
1. action button: same as above, will show your app icon defined in Pal+ developer console

![pp message](https://github.com/palplus-api/palplus-sdk-android/blob/master/wiki/ppmessage.png)

Both action link and buttons support additional parameters, which will be passed back to your app when user clicks on them. 

```
// a sample action pass `coin=100&user=john` back to app after user click on message. 

PpMessageActionParams actionParams = 
    new PpMessageActionParams().withExecuteParam("coin=100&user=john");

PpMessage message = new PpMessageBuilder()
                        .setNotification("hello notice")
                        .setAppButton("Open daily gift", actionParams);
                        .build();
PalPlus.getMessenger().sendMessage(friendUid, message, callback)
```

In order for users to open your app after clicking on the message button, you have to define a component in `AndroidManifest.xml` to receive an `Intent` triggered by Pal+

```
<activity android:name=".SampleActivity">
   <intent-filter>
      <action android:name="android.intent.action.VIEW"/>
      <category android:name="android.intent.category.DEFAULT"/>
      <category android:name="android.intent.category.BROWSABLE"/>

      <!-- android:scheme is ('palplus-sdk-' + _YOUR_APP_KEY_) -->
      <data android:host="open"
            android:scheme="palplus-sdk-494c81669a4d3cccb906"/>
   </intent-filter>
</activity>
```

> Note that `android:host` is always `open`, `android:scheme` is composed with your app key in Pal+ developer console

#### Common Messenger API integration error
 
 * error: `invalid app signature`

   Please check if you filled in the correct application signature in Pal+ developer console as in [Register App Key](RegisterAppKey)

 * error: `invalid app key`

   Please check if you use correct **app key** when initializing PalPlus with `PalPlus.init()`


## Forum API Usage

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
    UIImage* image = ... //optional local image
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
