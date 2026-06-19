# Android

#### I. Setting up Android Studio project <a href="#i-thiet-lap-android-studio-project" id="i-thiet-lap-android-studio-project"></a>

_**Step 1:**_ Download portsipSDK[ here](https://www.portsip.com/download-portsip-voip-sdk/) .

_**Step 2**_**&#x20;:** Unzip the downloaded .zip file, copy the fileAndroid project`AndroidSample/SIPSample_AndroidStudio/SIPSample/libs/portsipvoipsdk.jar`folder`app/libs`

<figure><img src="https://docs.etelecom.vn/~gitbook/image?url=https%3A%2F%2F4211996220-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F9CUTEBoYNqJaZqxNp3Eh%252Fuploads%252FeK6Zt7DKESBpwXOMtHNn%252Fimage.png%3Falt%3Dmedia%26token%3Df7348a3c-23e3-4613-8297-14c03f5f82b6&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=85ed9174&#x26;sv=1" alt="" width="563"><figcaption></figcaption></figure>

_**Step 3**_**&#x20;:** Compile Libs: Right click on the file`portsipvoipsdk.jar`and select`Add as Library...`

_**Step 4**_**&#x20;:** Declare the necessary permissions in the file`AndroidManifest.xml`

```
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.app">

  <uses-permission android:name="android.permission.INTERNET" />
  <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
  <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
  <uses-permission android:name="android.permission.CHANGE_WIFI_STATE" />
  <uses-permission android:name="android.permission.CHANGE_NETWORK_STATE" />
  <!-- Các permission liên quan đến internet. -->
  
  <uses-permission android:name="android.permission.WAKE_LOCK" />
  <!-- Cho phép ứng dụng có thể unlock điện thoại khi có cuộc gọi đến. -->
  <uses-permission android:name="android.permission.USE_FULL_SCREEN_INTENT" />
  <!-- Cho phép ứng dụng có thể mở giao diện fullscreen khi nhận thông báo cuộc gọi đến 
  lúc điện thoại đang ở trạng thái không active (khoá màn hình, kill app, không ở
  màn hình ứng dụng) -->
  <uses-permission android:name="android.permission.DISABLE_KEYGUARD" />
  <!-- Cho phép người dùng có thể thao tác khi máy đã ở trạng thái lock 
  (bấm chấp nhận/từ chối cuộc gọi). -->
  <uses-permission android:name="android.permission.RECORD_AUDIO" />
  <!-- Cho phép sử dụng microphone. -->
  <uses-permission android:name="android.permission.CAMERA" />
  <!-- Cho phép sử dụng camera. -->
  <uses-permission android:name="android.permission.VIBRATE" />
  <!-- Cho phép ứng dụng điều khiển điện thoại rung khi có cuộc gọi đến. -->

</manifest>
```

**Reference** : [https://www.portsip.com/docs/sdk/manual/portsip-voip-sdk-user-manual-android.pdf](https://www.portsip.com/docs/sdk/manual/portsip-voip-sdk-user-manual-android.pdf)

The examples from section II onwards apply to two files: **MainActivity.kt** and **PortsipService.kt**

#### II. Initialize SDK <a href="#ii-khoi-tao-sdk" id="ii-khoi-tao-sdk"></a>

**In file`PortsipService.kt`**

* Declare global variable `val portsipSDK: PortSipSdk = PortSipSdk()`. Used to call PortsipSDK APIs.
* Class `PortsipService` phải implement interface: `**OnPortSIPEvent` .\*\*

```
fun initialSDK() {
    portsipSDK.setOnPortSIPEvent(this)
    portsipSDK.CreateCallManager(application)
    
    portsipSDK.initialize(
      PortSipEnumDefine.ENUM_TRANSPORT_TCP, "0.0.0.0", 10002,
      PortSipEnumDefine.ENUM_LOG_LEVEL_NONE, "", 8, "PortSIP SDK for Android",
      0, 0, "", "", false, "")
    
    // những cấu hình liên quan đến Audio
    portsipSDK.addAudioCodec(PortSipEnumDefine.ENUM_AUDIOCODEC_OPUS)
    portsipSDK.addAudioCodec(PortSipEnumDefine.ENUM_AUDIOCODEC_G729)
    portsipSDK.addAudioCodec(PortSipEnumDefine.ENUM_AUDIOCODEC_PCMA)
    portsipSDK.addAudioCodec(PortSipEnumDefine.ENUM_AUDIOCODEC_PCMU)

    // những cấu hình liên quan đến Video
    portsipSDK.addVideoCodec(PortSipEnumDefine.ENUM_VIDEOCODEC_H264)
    portsipSDK.addVideoCodec(PortSipEnumDefine.ENUM_VIDEOCODEC_VP8)
    portsipSDK.addAudioCodec(PortSipEnumDefine.ENUM_VIDEOCODEC_VP9)
    portsipSDK.setVideoBitrate(-1, 512)
    portsipSDK.setVideoFrameRate(-1, 20)
    portsipSDK.setVideoResolution(480, 640)
    portsipSDK.setVideoNackStatus(true)
        
    // có thể đặt InstanceId là 1 constant bất kì.
    portsipSDK.setInstanceId("PORTSIP_INSTANCE_ID")
    
    portsipSDK.setLicenseKey("PORTSIP_UC_LICENSE")

}
```

This function should be called together with extension login.

#### III. Extension login <a href="#iii-dang-nhap-may-nhanh-extension" id="iii-dang-nhap-may-nhanh-extension"></a>

First, in the file _**`MainActivity.kt`**_, we have to launch it `PortsipService`first.

```
// cần lưu các data về extension (số máy nhánh, password, domain tenant, ...) vào storage của máy.
// sử dụng SharedPreferences
// Vì khi kill app, các data sẽ bị mất nên phải lưu xuống storage những thông tin này.

// Giải thích:
// số máy nhánh: (ví dụ: 1234, 5678, ...)
// password máy nhánh: (ví dụ: abcDefg123, xzyqerTT11, ...)
// domain tenant: (ví dụ: voip.example.com, ...)

val sharedPref = getSharedPreferences("CallManager", MODE_PRIVATE) ?: return 0
    with(sharedPref.edit()) {
      putString(getString(R.string.call_manager_ps_extension), số máy nhánh)
      putString(getString(R.string.call_manager_ps_password), password)
      putString(getString(R.string.call_manager_ps_domain), domain tenant)
      apply()
    }

Intent(this, PortsipService::class.java).also { intent ->
  startService(intent)
}
```

In the file _**`PortsipService.kt`**_, after `startService`step 1 `onStartCommand`is `PortsipService`run, the extension login can be called at this time, implemented as the following example

```
override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
  registerPortsip()
  return super.onStartCommand(intent, flags, startId)
}

fun registerPortsip() {
  
  val sharedPref = getSharedPreferences("CallManager", MODE_PRIVATE)
  val psExtension = sharedPref.getString(getString(R.string.call_manager_ps_extension), "")
  val psPassword = sharedPref.getString(getString(R.string.call_manager_ps_password), "")
  val psDomain = sharedPref.getString(getString(R.string.call_manager_ps_domain), "")
  val pushMessage = sharedPref.getString(getString(R.string.call_manager_push_message), "") ?: ""

  // addSipMessageHeader dùng cho việc nhận cuộc gọi khi ứng dụng đang không active
  // ví dụ: tắt màn hình, kill app, ...
  // sẽ trình bày chi tiết ở mục VI.
  if (pushMessage.isNotEmpty()) {
    portsipSDK.clearAddedSipMessageHeaders()
    portsipSDK.addSipMessageHeader(-1, "REGISTER", 1, "x-p-push", pushMessage)
  }

  portsipSDK.removeUser()
  var code = portsipSDK.setUser(
    psExtension, psExtension, psExtension, psPassword, psDomain, "sip-zcc.cmctelecom.vn", 5063,
    "", 0, "", 0)
  
  if (code != PortSipErrorcode.ECoreErrorNone) {
    return
  }
  
  portsipSDK.unRegisterServer()
  code = portsipSDK.registerServer(90, 0)
  
}
```

There should be a variable `portsipRegistered`to save the status of whether the portip has been registered successfully or not. If the registration is successful, just call the API `refreshRegistration()`, no need to go through the 2 steps `initialSDK()`above `registerPortsip()`.

```
portsipSDK.refreshRegistration(0)
```

If you want to re-register from the beginning, you must **initialize the SDK** again as in **section II** .

**There are 2 events that will occur when logging in to an extension:**

```
// Đăng nhập máy nhánh thành công
fun onRegisterSuccess(reason: String?, code: Int, sipMessage: String?) {}

// Đăng nhập máy nhánh thất bại
fun onRegisterFailure(reason: String?, code: Int, sipMessage: String?) {}
```

#### IV. Log out of extension <a href="#iv-dang-xuat-may-nhanh-extension" id="iv-dang-xuat-may-nhanh-extension"></a>

In fil&#x65;_**`PortsipService.kt`**_

```
portsipSDK.removeUser()
portsipSDK.unRegisterServer()
```

#### V. Making an outgoing call <a href="#v-thuc-hien-cuoc-goi-outgoing-call" id="v-thuc-hien-cuoc-goi-outgoing-call"></a>

In file`PortsipService.kt`

* _**To make a call**_ :

```
_sessionID = portsipSDK.call(callee: String, sendSdp: Boolean, videoCall: Boolean)
// _sessionID là 1 biến global, khi một cuộc gọi bất kì được tạo ra thì sẽ có 1 session, biến _sessionID này sẽ lưu lại id của session đó.

// callee là số điện thoại user muốn gọi đến.
// sendSdp: có truyền lên Session Description Protocol hay không. Thường sẽ để bằng true
// videoCall: có thực hiện video call hay không.
```

* _**When the call recipient accepts the call:**_

Event `onInviteAnswered()`occurs.

```
fun onInviteAnswered(
  sessionId: Long,
  callerDisplayName: String,
  caller: String,
  calleeDisplayName: String,
  callee: String,
  audioCodecNames: String,
  videoCodecNames: String,
  existsAudio: Boolean,
  existsVideo: Boolean,
  sipMessage: String
) {}
```

When the call recipient rejects the call/the call is not answered/or for some reason the call is unsuccessful:

event `onInviteFailure()`occurs

```
fun onInviteFailure(sessionId: Long, reason: String?, code: Int, sipMessage: String?) {}
```

Actively end the call:

```
portsipSDK.hangUp(sessionID: Long)
```

#### VI. Receive call (incoming call) <a href="#vi-nhan-cuoc-goi-incoming-call" id="vi-nhan-cuoc-goi-incoming-call"></a>

Mobile Push (push notification voip) needs to be applied so that the application can receive calls in inactive cases:

* User not on application screen
* Lock screen
* Kill app

**6.1. Set up mobile push**

To use mobile push, you need to declare your Android application with the portsip system through the following steps:

* Get 2 information: 1 Server Key and 1 Sender ID on Firebase of Project.
* `applicationId`located in the `build.gradle (Module: android.app)`example file: vn.cmctelecom.app
* Send this information to CMC Telecom 3 to create additional Mobile Push.

**6.2. Reality**

* _**When there is a call to the extension**_ :

Event `onInviteIncoming()`occurs.

```
onInviteIncoming(
  sessionId: Long,
  callerDisplayName: String,
  caller: String,
  calleeDisplayName: String,
  callee: String,
  audioCodecs: String,
  videoCodecs: String,
  existsAudio: Boolean,
  existsVideo: Boolean,
  sipMessage: String
) {
// do something...
// Ví dụ:
// start 1 Activity hiển thị thông tin cuộc gọi đến
}
```

* Create a service called `FirebaseService`, and declare it in`AndroidManifest.xml`

FirebaseService.ktCopy

```
class FirebaseService : FirebaseMessagingService() {

  companion object {
    const val ACTION_REFRESH_PUSH_TOKEN = "REFRESH_PUSH_TOKEN"
    const val ACTION_PROCESS_PUSH_PBX = "PROCESS_PUSH_PBX"
    const val PUSH_TOKEN = "PUSH_TOKEN"
  }

  override fun onCreate() {
    super.onCreate()
  }

  // Khi CMC Telecom bắn 1 notification về việc có cuộc gọi đến máy nhánh của bạn.
  override fun onMessageReceived(remoteMessage: RemoteMessage) {
    // trong biến data này sẽ gồm thông tin về caller, callee, có video call hay không, ...
    val data: Map<String, String> = remoteMessage.data

    if ***app đang ở trạng thái unactive (kill app, screen off, ...)*** {

      Intent(this, PortsipService::class.java).also { intent ->
        intent.action = ACTION_PROCESS_PUSH_PBX
        startService(intent)
      }

    }
  }

  // Khi token của Firebase được reset
  override fun onNewToken(newToken: String) {
    Intent(this, PortsipService::class.java).also { intent ->
      intent.action = ACTION_REFRESH_PUSH_TOKEN
      intent.putExtra(PUSH_TOKEN, newToken)
      startService(intent)
    }
  }

}
```

AndroidManifest.xmlCopy

```
<service android:name=".FirebaseService" android:exported="false">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT"/>
    </intent-filter>
</service>
```

* `build.gradle(Project: android)`, add the following classpath:

```
buildscript {
    dependencies {
        classpath 'com.google.gms:google-services:4.3.8'
    }
}
```

* `build.gradle(Module: android.app)`, add dependencies as follows:

```
apply plugin: 'com.google.gms.google-services'

dependencies {
  implementation platform('com.google.firebase:firebase-bom:28.1.0')
  implementation 'com.google.firebase:firebase-messaging'
}
```

_**Create notification channel:**_ to use for notification of incoming calls. _We should call this function at the same time as logging in to the extension._

```
fun initNotification() {
  notiManager = getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager

  val callChannel = NotificationChannel(BACKGROUND_INCOMING_CALL_CHANNEL_ID, "Cuộc gọi đến", NotificationManager.IMPORTANCE_HIGH)
  callChannel.lockscreenVisibility = Notification.VISIBILITY_PUBLIC
  
  notiManager?.createNotificationChannel(callChannel)  
}
```

When `onStartCommand`the operation `PortsipService`is run, it is detailed in section III.

```
override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
  if (intent != null) {
    // có thêm 2 tình huống cần xử lý bên dưới đây (bên cạnh tình huống đã được trình bày ở mục III.)
    // 1. Khi token của Firebase được refresh
    // 2. Khi kill app, hoặc tắt màn hình điện thoại, cuộc gọi đến sẽ được bắn qua Firebase.
  }
    
  return super.onStartCommand(intent, flags, startId)
}
```

* When the Firebase token is refreshed:

```
if (intent.action == FirebaseService.ACTION_REFRESH_PUSH_TOKEN) {
  firebasePushToken = intent.getStringExtra(FirebaseService.PUSH_TOKEN) ?: ""
  refreshPushToken(true)
  portsipSDK.refreshRegistration(0)
}
```

* When you kill the app, or turn off the phone screen, incoming calls will be fired through Firebase and will be processed here:

```
if (intent.action == FirebaseService.ACTION_PROCESS_PUSH_PBX) {

    // Đăng nhập máy nhánh lại, vì khi kill app thì trạng thái đăng nhập sẽ mất đi.
    registerPortsip()
    // Sau đó, hiển thị popup notification thông báo cuộc gọi đến.
    showPendingCallNotification()

}
```

* When starting the application, the first time we start `PortsipService`, we have to listen for the Firebase token and then log in to the extension.

```
if (intent?.action == null || intent.action!!.isEmpty()) {
  FirebaseMessaging.getInstance().token.addOnCompleteListener(OnCompleteListener { task ->
    if (!task.isSuccessful) {
      Log.w("FIREBASE", "Fetching FCM registration token failed", task.exception)
      return@OnCompleteListener
    }

    // Get new FCM registration token
    firebasePushToken = task.result ?: ""
    refreshPushToken(true)
    // Trường hợp Firebase init chậm, xảy ra sau khi đăng nhập máy nhánh thành công, ta sẽ cần refreshRegistration lại.
    portsipSDK.refreshRegistration(0)
  })

  registerPortsip()
}
```

* The function `refreshPushToken`can be implemented as follows:

```
fun refreshPushToken(willPush: Boolean) {
  if (firebasePushToken.isNotEmpty()) {
    portsipSDK.clearAddedSipMessageHeaders()
    val pushMessage = "device-os=android;device-uid=$firebasePushToken;allow-call-push=$willPush;allow-message-push=$willPush;app-id=$packageName"
    portsipSDK.addSipMessageHeader(-1, "REGISTER", 1, "x-p-push", pushMessage)

    // lưu pushMessage vào storage của máy
    val sharedPref = getSharedPreferences("CallManager", MODE_PRIVATE)
    with(sharedPref.edit()) {
      putString(getString(R.string.call_manager_push_message), pushMessage)
      apply()
    }
  }
}
```

* The function `showPendingNotification`can be implemented as follows:

```
fun showPendingCallNotification() {
    
  // Cần phải có 1 Activity để hiển thị view Cuộc gọi đến 
  // khi user bấm vào notification hoặc khi màn hình tắt.
  val fullScreenIntent = Intent(this, IncomingActivity::class.java)
  fullScreenIntent.flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK

  val fullScreenPendingIntent = PendingIntent.getActivity(this, 0, fullScreenIntent, PendingIntent.FLAG_UPDATE_CURRENT)
  
  val notification = Notification.Builder(this, BACKGROUND_INCOMING_CALL_CHANNEL_ID)
    .setSmallIcon(R.drawable.ic_notification)
    .setColor(Color.argb(1, 47, 204, 112))
    .setContentTitle("Cuộc gọi đến từ")
    .setContentText(Html.fromHtml("<strong>${CallManager.callerParsed}</strong>", Html.FROM_HTML_MODE_LEGACY))
    .setOngoing(true)
    .setShowWhen(true)
    .setContentIntent(fullScreenPendingIntent)
    .setFullScreenIntent(fullScreenPendingIntent, true)
    .build()
  
  notiManager?.notify(BACKGROUND_INCOMING_CALL_NOTIFICATION, notification)
  
}
```

Some actions the user can perform when receiving a call: Accept (pick up the phone), Reject, Hang up (after accepting), etc...

```
//1. Chấp nhận cuộc gọi
portsipSDK.answerCall(sessionId: Long, videoCall: Boolean) {}

//2. Từ chối cuộc gọi
// code nên có giá trị là 486
portsipSDK.rejectCall(sessionId: Long, code: Int) {}

//3. Ngắt máy sau khi cuộc gọi đã được chấp nhận và đang diễn ra
portsipSDK.hangUp(sessionId: Long) {}
```

#### VII. Video call <a href="#vii-cuoc-goi-video" id="vii-cuoc-goi-video"></a>

There needs to be an _Activity_ that represents the Video call, for example:

```
class VideoCallActivity: Activity(), View.OnClickListener {
  // video của user
  var localVideo
  // video của người đang đàm thoại với user
  var remoteVideo

  // khi cuộc gọi video được bắt đầu (1 trong caller hoặc callee chấp nhận cuộc gọi từ người còn lại)
  override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
  
    // phần giao diện của Activity này, được hiện thực trong file video_call_view.xml
    setContentView(R.layout.video_call_view)

    
    localVideo = findViewById(R.id.local_video_view)
    remoteVideo = findViewById(R.id.remote_video_view)

    portsipSDK.setRemoteVideoWindow(sessionId: Long, remoteVideo)
    portsipSDK.displayLocalVideo(true, true, localVideo)
    
    // nếu user tắt cam thì tham số send bằng false, ngược lại thì bằng true
    portsipSDK.sendVideo(sessionId: Long, send: Boolean)
  }

  // khi cuộc gọi kết thúc, Activity bị dismiss thì cần release các video này ra.
  override fun onDestroy() {
    super.onDestroy()

    portsipSDK.displayLocalVideo(false, false, null)
    localVideo.release()

    portsipSDK.setRemoteVideoWindow(sessionId: Long, null)
    remoteVideo.release()
  }
}
```

You should use the _portsipSDK_ variable in the file `PortsipService.kt`to avoid creating multiple instances of a variable, which will cause many unwanted bugs.

The interface of the above Activity can be implemented in a file `video_call_view.xml`as shown in the following example:

```
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:tools="http://schemas.android.com/tools"
        android:orientation="vertical"
        android:background="#EEEEEE"
        android:layout_width="match_parent"
        android:layout_height="match_parent">

  <!-- Remote Video: video của người đang đàm thoại với user -->
  <LinearLayout
            android:id="@+id/remote_video_view_wrapper"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:gravity="center"
            android:background="#333"
            android:orientation="vertical">

        <com.portsip.PortSIPVideoRenderer
                android:id="@+id/remote_video_view"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"/>
  </LinearLayout>

  <!-- Local Video: video của user -->
  <LinearLayout
            android:id="@+id/local_video_view_wrapper"
            android:layout_width="120dp"
            android:layout_height="166dp"
            android:layout_alignParentTop="true"
            android:layout_marginTop="70dp"
            android:layout_alignParentEnd="true"
            android:layout_marginEnd="22dp"
            android:clipChildren="true"
            android:background="@drawable/transparent_rounded_corner">

        <com.portsip.PortSIPVideoRenderer
                android:id="@+id/local_video_view"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"/>
  </LinearLayout>

</FrameLayout>
```

_**Make and receive calls**_ :

```
// 1. Gọi ra, với videoCall bằng true
portsipSDK.call(callee: String, true, videoCall: Boolean)

// 2. Nhận cuộc gọi đến
onInviteIncoming(
  sessionId: Long,
  callerDisplayName: String,
  caller: String,
  calleeDisplayName: String,
  callee: String,
  audioCodecs: String,
  videoCodecs: String,
  existsAudio: Boolean,
  existsVideo: Boolean,
  sipMessage: String
) {
// existsVideo để cho biết cuộc gọi hiện tại có phải là videoCall hay không.
}
```
