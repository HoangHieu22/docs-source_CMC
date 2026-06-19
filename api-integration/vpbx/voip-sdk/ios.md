# iOS

### I. Setting up XCode project <a href="#i-thiet-lap-xcode-project" id="i-thiet-lap-xcode-project"></a>

_**Step 1:**_ Download portsipSDK[ here](https://www.portsip.com/download-portsip-voip-sdk/)

_**Step 2:**_ Declare permission to use Microphone, Camera (for video calling) in the file`Info.plist`

<figure><img src="https://docs.etelecom.vn/~gitbook/image?url=https%3A%2F%2F4211996220-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F9CUTEBoYNqJaZqxNp3Eh%252Fuploads%252FS5OQMv4NNZ7lnbhroklV%252Fimage.png%3Falt%3Dmedia%26token%3D30ac9a0a-c3f7-4381-94ca-a6f1f18c5bab&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f6c83d1d&#x26;sv=1" alt=""><figcaption></figcaption></figure>

_**Step 3:**_ Add **these libraries** and frameworks to **TARGETS → App Name in XCode**

* The VideoToolbox, MetalKit, GLKit, libresolv.tbd, libc++.tbd libraries are supported by XCode, just click the "+" sign and search for the library name and add it.
* `PortSIPVoIPSDK.framework`located in the folder `iOSSample`extracted from the file `.zip`downloaded in step 1.

<figure><img src="https://docs.etelecom.vn/~gitbook/image?url=https%3A%2F%2Fi.imgur.com%2FbpfVyaC.png&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=1b8dfec3&#x26;sv=1" alt=""><figcaption></figcaption></figure>

Note **TARGETS** not _PROJECT_

_**Step 4:**_ In`Build Settings`→`Linking`→`Other Linker Flags`: add value`-ObjC`

<figure><img src="https://docs.etelecom.vn/~gitbook/image?url=https%3A%2F%2Fi.imgur.com%2FHTkxsp5.png&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=dd2149b1&#x26;sv=1" alt=""><figcaption></figcaption></figure>

_**Reference**_ :[ https://www.portsip.com/docs/sdk/manual/portsip-voip-sdk-user-manual-ios.pdf](https://www.portsip.com/docs/sdk/manual/portsip-voip-sdk-user-manual-ios.pdf)

The examples from section II onwards are all applied in just one file: **AppDelegate.swift**

### II. Initialize SDK <a href="#ii-khoi-tao-sdk" id="ii-khoi-tao-sdk"></a>

_**Step 1**_ : Declare global variable`let portsipSDK: PortSIPSDK! = PortSIPSDK()`. Used to call PortsipSDK APIs.

_**Step 2:**_ Open the file`Runner-Bridging-Header.h`, import this line`#import <PortSIPVoIPSDK/PortSIPVoIPSDK.h>`

_**Step 3:**_ Must implement interface:`**PortSIPEventDelegate`.\*\* in Class`AppDelegate`

```
func initPortsipSDK() {

  portsipSDK.unInitialize()

  portsipSDK.delegate = self
  portsipSDK.enableCallKit(true)

  portsipSDK.initialize(
    TRANSPORT_TCP, localIP: "0.0.0.0", localSIPPort: Int32(10002), loglevel: PORTSIP_LOG_NONE, logPath: "",
    maxLine: 8, agent: "PortSIP SDK for IOS", audioDeviceLayer: 0, videoDeviceLayer: 0,
    tlsCertificatesRootPath: "", tlsCipherList: "", verifyTLSCertificate: false)

  // những cấu hình liên quan đến Audio
  portsipSDK.addAudioCodec(AUDIOCODEC_OPUS)
  portsipSDK.addAudioCodec(AUDIOCODEC_G729)
  portsipSDK.addAudioCodec(AUDIOCODEC_PCMA)
  portsipSDK.addAudioCodec(AUDIOCODEC_PCMU)
  portsipSDK.setAudioSamples(20, maxPtime: 60)

  // những cấu hình liên quan đến Video
  portsipSDK.addVideoCodec(VIDEO_CODEC_H264)
  portsipSDK.addVideoCodec(VIDEO_CODEC_H263_1998)
  portsipSDK.addVideoCodec(VIDEO_CODEC_VP8)
  portsipSDK.addVideoCodec(VIDEO_CODEC_VP9)
  portsipSDK.setVideoBitrate(-1, bitrateKbps: 512)
  portsipSDK.setVideoFrameRate(-1, frameRate: 20)
  portsipSDK.setVideoResolution(480, height: 640)
  portsipSDK.setVideoNackStatus(true)

  portsipSDK.setInstanceId(UIDevice.current.identifierForVendor?.uuidString)

  portsipSDK.setLicenseKey("PORTSIP_UC_LICENSE")
  
}
```

This function should be called together with extension login.

### III. Extension login <a href="#iii-dang-nhap-may-nhanh-extension" id="iii-dang-nhap-may-nhanh-extension"></a>

```
// Giải thích:
// username: extension_number (ví dụ: 1234, 5678, ...)
// password: extension_password (ví dụ: abcDefg123, xzyqerTT11, ...)
// domain: tenant_domain (ví dụ: voip.example.com, ...)

func registerPortsip(username: String, password: String, domain: String) {
  
  portsipSDK.removeUser()
  var code = portsipSDK.setUser(
    username, displayName: username, authName: username, password: password, userDomain: domain,
    sipServer: "sip-zcc.cmctelecom.vn", sipServerPort: Int32(5063),
    stunServer: "", stunServerPort: 0, outboundServer: "", outboundServerPort: 0)
  
  if code != 0 {
    return
  }
  
  portsipSDK.unRegisterServer()
  code = portsipSDK.registerServer(90, retryTimes: 0)
  
}
```

There should be a variable `portsipRegistered`to save the status of whether the portip has been registered successfully or not. If the registration is successful, just call the API `refreshRegistration()`, no need to go through the 2 steps `initPortsipSDK()`above `registerPortsip()`.

```
portsipSDK.refreshRegistration(0)
```

If you want to re-register from the beginning, you must **initialize the SDK** again as in **section II** .

⇒ When login is successful: event `onRegisterSuccess()`occurs.

⇒ Conversely, when it fails, the event `onRegisterFailure()`occurs.

### IV. Log out of extension <a href="#iv-dang-xuat-may-nhanh-extension" id="iv-dang-xuat-may-nhanh-extension"></a>

```
portsipSDK.removeUser()
portsipSDK.unRegisterServer()
portsipSDK.unInitialize()
```

### V. Making an outgoing call <a href="#v-thuc-hien-cuoc-goi-outgoing-call" id="v-thuc-hien-cuoc-goi-outgoing-call"></a>

_**To make a call:**_

```
_sessionID = portsipSDK.call(callee: String, sendSdp: Bool, videoCall: Bool)
// _sessionID là 1 biến global, khi một cuộc gọi bất kì được tạo ra thì sẽ có 1 session, biến _sessionID này sẽ lưu lại id của session đó.

// callee là số điện thoại user muốn gọi đến.
// sendSdp: có truyền lên Session Description Protocol hay không. Thường sẽ để bằng true
// videoCall: có thực hiện video call hay không.
```

_**When the call recipient accepts the call:**_

event `onInviteAnswered()`occurs

```
func onInviteAnswered(
  _ sessionId: Int,
  callerDisplayName: UnsafeMutablePointer<Int8>!,
  caller: UnsafeMutablePointer<Int8>!,
  calleeDisplayName: UnsafeMutablePointer<Int8>!,
  callee: UnsafeMutablePointer<Int8>!,
  audioCodecs: UnsafeMutablePointer<Int8>!,
  videoCodecs: UnsafeMutablePointer<Int8>!,
  existsAudio: Bool,
  existsVideo: Bool,
  sipMessage: UnsafeMutablePointer<Int8>!
) {}
```

_**When the call recipient rejects the call/the call is not answered/or for some reason the call is unsuccessful:**_

event `onInviteFailure()`occurs

```
func onInviteFailure(
  _ sessionId: Int,
  reason: UnsafeMutablePointer<Int8>!,
  code: Int32,
  sipMessage: UnsafeMutablePointer<Int8>!
) {}-
```

_**Actively end the call:**_

```
portsipSDK.hangUp(sessionId: Int)
```

### VI. Receive call (incoming call) <a href="#vi-nhan-cuoc-goi-incoming-call" id="vi-nhan-cuoc-goi-incoming-call"></a>

Portsip Mobile Push needs to be applied so that the application can receive calls in inactive cases:

* User not on application screen
* Lock screen
* Kill app

#### 6.1. Set up mobile push <a href="#id-6-1-thiet-lap-mobile-push" id="id-6-1-thiet-lap-mobile-push"></a>

To use mobile push, you need to declare your iOS application to the portsip system through the following steps:

* Generate certificate for VoIP Push and APN Push for iOS app
* Create 1 `Apple Certificate file`and `Apple Private key file (no password)`(2 files `.pem`)
* Send these 2 files to CMC Telecom to create more Mobile Push

See details at: [https://www.portsip.com/ios-mobile-push-portsip-pbx](https://www.portsip.com/ios-mobile-push-portsip-pbx/) sections **4,5 and 9**

#### 6.2. Reality <a href="#id-6-2-hien-thuc" id="id-6-2-hien-thuc"></a>

_**When there is a call to the extension:**_

Event `onInviteIncoming()`occurs.

```
func onInviteIncoming(
  _ sessionId: Int,
  callerDisplayName: UnsafeMutablePointer<Int8>!,
  caller: UnsafeMutablePointer<Int8>!,
  calleeDisplayName: UnsafeMutablePointer<Int8>!,
  callee: UnsafeMutablePointer<Int8>!,
  audioCodecs: UnsafeMutablePointer<Int8>!,
  videoCodecs: UnsafeMutablePointer<Int8>!,
  existsAudio: Bool,
  existsVideo: Bool,
  sipMessage: UnsafeMutablePointer<Int8>!
) {
}
```

_**To receive calls**_ : need to use Portsip Mobile Push, iOS services like CallKit, ForceBackground, PushKit.

* Contact CMC Telecom to create more Mobile Push
* Enable these features on XCode:

<figure><img src="https://docs.etelecom.vn/~gitbook/image?url=https%3A%2F%2Fi.imgur.com%2FIH0QC9H.png&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=4a35a936&#x26;sv=1" alt=""><figcaption></figcaption></figure>

Reference about CallKit: [https://developer.apple.com/documentation/callkit(opens new window)](https://developer.apple.com/documentation/callkit)

Declare the following global variables:

* `voipRegistry: PKPushRegistry! = PKPushRegistry(queue: DispatchQueue.main)`. Used to declare receiving notifications from Portsip Mobile Push.
* `_VoIPPushToken: String = ""`. Token used to receive VoIP notifications.
* `_APNsPushToken: String = ""`. Token used to receive general notifications.
* `_cxProvider: CXProvider!`. Used to display incoming call popup
* `_cxCallController: CXCallController = CXCallController()`. Used to manipulate CallKit calls such as hanging up, answering, ...

The class `AppDelegate`implements the following interfaces: `UIApplicationDelegate`, `PKPushRegistryDelegate`,`CXProviderDelegate`

class `AppDelegate`imports the following services: `PushKit`, `UserNotifications`,`CallKit`

There must be at least 2 functions `application()`in the file.`AppDelegate.swift`

* 1 default application function. Here, enable CallKit (to be able to receive calls, make and receive calls in background mode), PushNotification (to use Portsip Mobile Push), ForceBackground (to let the app run in background mode)

```
func application(
  _ application: UIApplication,
  didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
) -> Bool {
  UserDefaults.standard.register(defaults: ["CallKit": true])
  UserDefaults.standard.register(defaults: ["PushNotification": true])
  UserDefaults.standard.register(defaults: ["ForceBackground": true])
}
```

* 1 application function used to get device token used for receiving notifications

```
func application(
  _ application: UIApplication,
  didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data
) {

  let tokenParts = deviceToken.map { data in String(format: "%02.2hhx", data) }
  _APNsPushToken = tokenParts.joined()

  updatePushStatusToSipServer() **// khai báo Header dùng để gọi API Register với Portsip. Sẽ nói ở bước 9.**

}
```

There must be at least 2 functions `pushRegistry()`in the file.`AppDelegate.swift`

* 1 pushRegistry function used to get token used for receiving VoIP notifications

```
func pushRegistry(_: PKPushRegistry, didUpdate pushCredentials: PKPushCredentials, for _: PKPushType) {

  let tokenParts = pushCredentials.token.map { data in String(format: "%02.2hhx", data) }
  _VoIPPushToken = tokenParts.joined()
  
  updatePushStatusToSipServer() **// khai báo Header dùng để gọi API Register với Portsip. Sẽ nói ở bước 9.**

}
```

* 1 pushRegistry function is used to receive VoIP notifications from Portsip Mobile Push. When a call comes in, portsip will send a notification to the user's device.

```
func pushRegistry(_: PKPushRegistry, didReceiveIncomingPushWith payload: PKPushPayload, for _: PKPushType) {

  **// Nếu không muốn nhận notification VoIP khi app đang active thì check điều kiện này.**
  if UIApplication.shared.applicationState == .active {
    return
  }
  processPushMessageFromPortPBX(payload.dictionaryPayload, completion: {}) **// Dùng CallKit để thông báo cuộc gọi đến. Sẽ nói ở bước 10.**

}
```

Declare Header with \_VoIPPushToken and \_APNsPushToken before calling API `Register`or `RefreshRegistration`portsipSDK (section II step 1).

```
func updatePushStatusToSipServer() {

  if _VoIPPushToken.isEmpty || _APNsPushToken.isEmpty {
    return
  }
  
  **portsipSDK.clearAddedSipMessageHeaders()**

  let bundleIdentifier: String = Bundle.main.bundleIdentifier!
  let token = "\(_VoIPPushToken)|\(_APNsPushToken)"
  let pushMessage = "device-os=ios;device-uid=\(token);allow-call-push=true;allow-message-push=true;app-id=\(bundleIdentifier)"

  **portsipSDK.addSipMessageHeader(-1, methodName: "REGISTER", msgType: 1, headerName: "x-p-push", headerValue: pushMessage)**

}
```

Using CallKit to announce incoming calls, it can be implemented as follows:

```
func processPushMessageFromPortPBX(_ dictionaryPayload: [AnyHashable: Any], completion: () -> Void) {
  /* dictionaryPayload JSON Format
   Payload: {
   "message_id" = "96854b5d-9d0b-4644-af6d-8d97798d9c5b";
   "msg_content" = "Received a call.";
   "msg_title" = "Received a new call";
   "msg_type" = "call";// im message is "im"
   "x-push-id" = "pvqxCpo-j485AYo9J1cP5A..";
   "send_from" = "102";
   "send_to" = "sip:105@portsip.com";
   }
   */
  
  let parsedObject = dictionaryPayload
  let pushId = dictionaryPayload["x-push-id"]
  
  // _callUUID là 1 biến global để dùng trong việc thông báo cuộc gọi đến bằng CallKit
  if pushId != nil {
    let uuidStr = pushId as! String
    _callUUID = UUID(uuidString: uuidStr)
  }
  if _callUUID == nil {
    return
  }
  
  let handle = CXHandle(type: .generic, value: _callerParsed)
  let update = CXCallUpdate()
  update.remoteHandle = handle
  update.supportsDTMF = false
  update.hasVideo = false
  update.supportsGrouping = false
  update.supportsUngrouping = false
  update.supportsHolding = false
    
  let infoDic = Bundle.main.infoDictionary!
  let localizedName = infoDic["CFBundleName"] as! String
    
  let providerConfiguration = CXProviderConfiguration(localizedName: localizedName)
  providerConfiguration.supportsVideo = true
  providerConfiguration.maximumCallsPerCallGroup = 1
  providerConfiguration.supportedHandleTypes = [.phoneNumber]
    
  _cxProvider = CXProvider(configuration: providerConfiguration)
  _cxProvider.setDelegate(self, queue: DispatchQueue.main)
    
  _cxProvider.reportNewIncomingCall(with: _callUUID, update: update, completion: {})

}
```

Some actions that users can perform when receiving a call from CallKit: Accept (pick up the phone), Reject, Hang up (after accepting), ...

```
// 1. Khi người dùng bấm vào nút Chấp nhận cuộc gọi ✅
func provider(_ provider: CXProvider, perform action: CXAnswerCallAction) {
  
  if portsipSDK.answerCall(sessionId: Int, videoCall: Bool) {
    action.fulfill()
  } else {
    action.fail()
  }

}

// 2. Khi người dùng bấm từ chối/kết thúc cuộc gọi ❌
func provider(_ provider: CXProvider, perform action: CXEndCallAction) {
  
  if (_sessionID <= 0) { 
    action.fulfill()
    return
  }
  
  var _result = false
  if (***cuộc gọi đã được chấp nhận và đang diễn ra***) {
    _result = portsipSDK.hangUp(sessionId: Int)
  } else {
    // code nên có giá trị là 486
    _result = portsipSDK.rejectCall(sessionId: Int, code: Int)
  }
  
  if (_result) {
    action.fulfill()
  } else {
    action.fail()
  }
}

// 3. Khi cuộc gọi bắt đầu, startAudio để mở microphone và speaker.
func provider(_: CXProvider, didActivate _: AVAudioSession) {
  portsipSDK.startAudio()
}

// 4. Khi cuộc gọi kết thúc, stopAudio để tắt microphone và speaker.
func provider(_: CXProvider, didDeactivate _: AVAudioSession) {
  portsipSDK.stopAudio()
}
```

When the call ends, to turn off the CallKit calling _**screen**_ :

```
func reportClosedCall() {
  
  if _callUUID != nil {
    let endCallAction = CXEndCallAction(call: _callUUID)
    
    let transaction = CXTransaction(action: endCallAction)
    
    _cxCallController = CXCallController()
    
    _cxCallController.request(transaction) { error in
      if let error = error {
        print("Error requesting transaction: \(error)")
      } else {
        print("Requested transaction successfully")
      }
    }
  }
  
}
```

When the user turns off the app, turns off the phone screen or kills the app, it is necessary to keep portsipSDK awake, so that the app is always ready to receive incoming calls.

```
func applicationDidEnterBackground(_: UIApplication) {
  portsipSDK.startKeepAwake()
}

// Khi người dùng mở app lại thì ngưng việc giữ cho portsipSDK awake đi.
func applicationWillEnterForeground(_: UIApplication) {
  portsipSDK.stopKeepAwake()
}
```

#### VII. Video call <a href="#vii-cuoc-goi-video" id="vii-cuoc-goi-video"></a>

First, we create a swift file (for example: VideoCallViewController.swift) that inherits `UIViewController`. This file will be linked to the one `ViewController`created through the steps `2 và 3`.

```
class VideoCallViewController : UIViewController {
  // do something...
}
```

Open file `Main.storyboard`as`Interface Builder`

<figure><img src="https://docs.etelecom.vn/~gitbook/image?url=https%3A%2F%2Fi.imgur.com%2FO8bMZVN.png&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=b4d96150&#x26;sv=1" alt=""><figcaption></figcaption></figure>

Create a ViewController (eg: VideoCallViewController). Click the "+" sign on the top-right corner of the xCode screen ⇒ search for "View Controller" ⇒ Double Click or Enter.

<figure><img src="https://docs.etelecom.vn/~gitbook/image?url=https%3A%2F%2Fi.imgur.com%2FRREQOjd.png&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=d3845117&#x26;sv=1" alt=""><figcaption></figcaption></figure>

⇒ We will have a ViewController like this:

<figure><img src="https://docs.etelecom.vn/~gitbook/image?url=https%3A%2F%2Fi.imgur.com%2FX6qFex9.png&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=ae0e26a9&#x26;sv=1" alt=""><figcaption></figcaption></figure>

On this screen, on the `Custom Class`right side, we find and select the VideoCallViewController class created in step `1`.

<figure><img src="https://docs.etelecom.vn/~gitbook/image?url=https%3A%2F%2Fi.imgur.com%2Fy5uogL4.png&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=5dce0015&#x26;sv=1" alt=""><figcaption></figcaption></figure>

Then, in the section `Identity`, we `Storyboard ID`can optionally set an ID for this ViewController, and check the checkbox `Use Storyboard ID`below.

⇒ Try Open file `Main.storyboard`as `Source Code`, we will see the following code:

<figure><img src="https://docs.etelecom.vn/~gitbook/image?url=https%3A%2F%2Fi.imgur.com%2FjewveS8.png&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=6296b338&#x26;sv=1" alt=""><figcaption></figcaption></figure>

In this ViewController, we build the necessary components (1 area to contain RemoteVideo - video from the customer, 1 area to contain LocalVideo - your own video, 1 button to End Call, buttons such as Turn On/Off Speakerphone, switch front and rear Camera, ...)

* Create 2 connection outlets, used to attach videos to 2 areas RemoteVideo and LocalVideo. How to attach will be presented in the next step.
* In the demo code below, there is only 1 area to contain RemoteVideo, 1 area to contain LocalVideo, 1 button to End Call.

<figure><img src="https://docs.etelecom.vn/~gitbook/image?url=https%3A%2F%2Fi.imgur.com%2FvA7KFzh.png&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=11a7873b&#x26;sv=1" alt=""><figcaption></figcaption></figure>

In the file `VideoCallViewController.swift`(created in step 1), declare the following variables:

```
// dùng để gán portsipSDK ở AppDelegate.swift vào VideoCallViewController.swift => dùng để gọi API Portsip.
var portSIPSDK: PortSIPSDK!

// dùng để gán sessionId ở AppDelegate.swift vào VideoCallViewController.swift => khi gắn video vào vùng RemoteVideo thì cần có sessionId.
var sessionId: Int = 0
```

In file `AppDelegate.swift`:

* Declare more variables `var videoCallView: VideoCallViewController!`.
* When the extension login is successful, an event `onRegisterSuccess()`occurs, in this event, initialize the values ​​for VideoCallView:

```
func onRegisterSuccess(
  _ reason: UnsafeMutablePointer<Int8>!,
  statusCode: Int32,
  sipMessage: UnsafeMutablePointer<Int8>!
) {
  
  let storyboard = UIStoryboard(name: "Main", bundle: nil)
  videoCallView = storyboard?.instantiateViewController(withIdentifier: "VideoCallViewController") as! VideoCallViewController

  // giao diện cuộc gọi video sẽ có dạng full màn hình.
  videoCallView.modalPresentationStyle = .fullScreen

  // gán portsipSDK của AppDelegate vào portsipSDK của VideoCallViewController => 2 biến này phải bằng nhau thì gọi các api của Portsip mới không bị lỗi.
  videoCallView.portsipSDK = portsipSDK
  
}
```

Make a video call, call the function `call()`with parameter `videoCall`= true

```
_sessionID = portsipSDK.call(phoneNumber, sendSdp: true, videoCall: true)
// _sessionID là 1 biến global, khi một cuộc gọi bất kì được tạo ra thì sẽ có 1 session, biến _sessionID này sẽ lưu lại id của session đó.

// phoneNumber là số điện thoại user muốn gọi đến.
// sendSdp: có truyền lên Session Description Protocol hay không.
// videoCall: có thực hiện video call hay không.
```

⇒ When the called person picks up the phone: the event `onInviteAnswered()`occurs.

```
func onInviteAnswered(
  _ sessionId: Int,
  callerDisplayName: UnsafeMutablePointer<Int8>!,
  caller: UnsafeMutablePointer<Int8>!,
  calleeDisplayName: UnsafeMutablePointer<Int8>!,
  callee: UnsafeMutablePointer<Int8>!,
  audioCodecs: UnsafeMutablePointer<Int8>!,
  videoCodecs: UnsafeMutablePointer<Int8>!,
  existsAudio: Bool,
  existsVideo: Bool,
  sipMessage: UnsafeMutablePointer<Int8>!
) {
  // gán sessionId của videoCallView
  videoCallView.sessionId = sessionId

  // TODO: mở view VideoCallViewController lên. 
  // Có nhiều cách để mở một UIViewController lên, trong ví dụ này, ta dùng cách 1 UIViewController mở 1 UIViewController khác lên bằng hàm present()

  // RootViewController là ViewController có ID được gán vào attribute initialViewController ở thẻ document trong Main.storyboard (xem hình bên dưới)
  let rootController = window?.rootViewController as? RootViewController
  
  rootController.present(videoCallView, animated: true, completion: nil)
}
```

<figure><img src="https://docs.etelecom.vn/~gitbook/image?url=https%3A%2F%2Fi.imgur.com%2FpKXYbGW.png&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=30056d26&#x26;sv=1" alt=""><figcaption></figcaption></figure>

In file `VideoCallViewController.swift`:

* Declare 2 more variables

```
// Đây là 2 outlet ta tạo ra ở bước 4
@IBOutlet var remoteVideo: PortSIPVideoRenderView!
@IBOutlet var localVideo: PortSIPVideoRenderView!
```

* When the view is initialized for the first time, we must call the initVideoRender() function for remoteVideo and localVideo.

```
override func viewDidLoad() {
  localVideo.initVideoRender()
  remoteVideo.initVideoRender()
}
```

* Once the view is displayed, assign the videos to localVideo and remoteVideo.

```
override func viewDidAppear(_ animated: Bool) {
  // localVideo - video của chính bạn
  portsipSDK.setLocalVideoWindow(localVideo)
  portsipSDK.displayLocalVideo(true, mirror: true)

  // remoteVideo - video của khách hàng
  portsipSDK.setRemoteVideoWindow(sessionId, remoteVideoWindow: remoteVideo)
}
```

* When the End Call button is clicked:

```
@IBAction func hangup(_ sender: Any) {
  // Tắt view videoCall đi.
  dismiss(animated: true, completion: nil)

  portsipSDK.hangUp(sessionId)
}
```

* When the view is closed, remove the current video from localVideo and remoteVideo.

```
override func viewDidDisappear(_ animated: Bool) {
  portsipSDK.setLocalVideoWindow(nil)
  portsipSDK.displayLocalVideo(false, mirror: false)

  portsipSDK.setRemoteVideoWindow(sessionId, remoteVideoWindow: nil)
}
```

When a call comes in, the event `onInviteIncoming()`occurs

```
func onInviteIncoming(
  _ sessionId: Int,
  callerDisplayName: UnsafeMutablePointer<Int8>!,
  caller: UnsafeMutablePointer<Int8>!,
  calleeDisplayName: UnsafeMutablePointer<Int8>!,
  callee: UnsafeMutablePointer<Int8>!,
  audioCodecs: UnsafeMutablePointer<Int8>!,
  videoCodecs: UnsafeMutablePointer<Int8>!,
  existsAudio: Bool,
  existsVideo: Bool,
  sipMessage: UnsafeMutablePointer<Int8>!
) {
  // existsVideo để cho biết cuộc gọi hiện tại có phải là videoCall hay không.
}
```

⇒ When you pick up the phone:

```
let code = portsipSDK.answerCall(_sessionID, videoCall: isVideoCall)
  
if code != 0 {
  return
}

if (isVideoCall) {
  // tương tự như khi thực hiện cuộc gọi ra.
  videoCallView.sessionId = _sessionID
  let rootController = window?.rootViewController as? RootViewController
  
  rootController.present(videoCallView, animated: true, completion: nil)
}
```
