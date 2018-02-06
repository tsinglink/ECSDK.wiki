**目录**

* [文件上传](https://github.com/tsinglink/tsinglink.github.io/wiki/ECSDKDemo%E5%BC%80%E5%8F%91%E6%8C%87%E5%BC%95/_edit#%E6%96%87%E4%BB%B6%E4%B8%8A%E4%BC%A0)
* [短消息](https://github.com/tsinglink/tsinglink.github.io/wiki/ECSDKDemo%E5%BC%80%E5%8F%91%E6%8C%87%E5%BC%95/_edit#%E7%9F%AD%E6%B6%88%E6%81%AF)

     [(1) 发送消息](https://github.com/tsinglink/tsinglink.github.io/wiki/ECSDKDemo%E5%BC%80%E5%8F%91%E6%8C%87%E5%BC%95/_edit#-1---%E5%8F%91%E9%80%81%E6%B6%88%E6%81%AF)

     [(2) 展示消息](https://github.com/tsinglink/tsinglink.github.io/wiki/ECSDKDemo%E5%BC%80%E5%8F%91%E6%8C%87%E5%BC%95/_edit#-2--%E5%B1%95%E7%A4%BA%E6%B6%88%E6%81%AF)
* [视频](https://github.com/tsinglink/tsinglink.github.io/wiki/ECSDKDemo%E5%BC%80%E5%8F%91%E6%8C%87%E5%BC%95/_edit#%E8%A7%86%E9%A2%91)
* [发送GPS](https://github.com/tsinglink/tsinglink.github.io/wiki/ECSDKDemo%E5%BC%80%E5%8F%91%E6%8C%87%E5%BC%95/_edit#%E5%8F%91%E9%80%81gps)
* [对讲](https://github.com/tsinglink/tsinglink.github.io/wiki/ECSDKDemo%E5%BC%80%E5%8F%91%E6%8C%87%E5%BC%95/_edit#%E5%AF%B9%E8%AE%B2)

     [- 主动发起对讲](https://github.com/tsinglink/tsinglink.github.io/wiki/ECSDKDemo%E5%BC%80%E5%8F%91%E6%8C%87%E5%BC%95/_edit#%E4%B8%BB%E5%8A%A8%E5%8F%91%E8%B5%B7%E5%AF%B9%E8%AE%B2)

     [- 被动接收到对讲申请](https://github.com/tsinglink/tsinglink.github.io/wiki/ECSDKDemo%E5%BC%80%E5%8F%91%E6%8C%87%E5%BC%95/_edit#%E8%A2%AB%E5%8A%A8%E6%8E%A5%E6%94%B6%E5%88%B0%E5%AF%B9%E8%AE%B2%E7%94%B3%E8%AF%B7)

     [- 对讲建立和结束](https://github.com/tsinglink/tsinglink.github.io/wiki/ECSDKDemo%E5%BC%80%E5%8F%91%E6%8C%87%E5%BC%95/_edit#%E5%AF%B9%E8%AE%B2%E5%BB%BA%E7%AB%8B%E5%92%8C%E7%BB%93%E6%9D%9F)


##  文件上传
文件上传的方法和属性封装在FileUploader类，里面的方法有void start(final UploadProgress progress)来启动上传，void stop()停止上传；int getProgress()获取当前上传的进度（百分比）。

文件上传可同时上传多个文件，通过以下代码实现：
```java
  String[] paths = getIntent().getStringArrayExtra("paths");
        if (paths == null) paths = new String[0];
        for (int i =0;i<paths.length;i++){
            // 第一个参数为sdk对象，第二个为文件路径，其余为可变参数，表示上传原因。这些原因可以在调度台查询并显示。
            FileUploader e = new FileUploader(MainActivity21.sdk, paths[i], "原因1", "原因2", "原因3");
            this.paths.add(e);
        }
```

* 接口UploadProgress，里面定义的方法有：
```java
   public static interface UploadProgress{
        void onProgress(FileUploader uploader, int percent); // 上传进度更新
        void onError(FileUploader uploader, Exception e);  // 上传出错
    }
```
你可以通过以下代码实现该接口。
```java
   @Override
    public void onProgress(final FileUploader uploader, int percent) {
        // 表示上传进度更改。
        // 注意这里是子线程，post到主线程更新界面。
        runOnUiThread(new Runnable() {
            @Override
            public void run() {
                recyclerView.getAdapter().notifyItemChanged(paths.indexOf(uploader));
                //这里的上传文件列表是使用recyclerView展示，实现更新列表单项
            }
        });
    }

    @Override
    public void onError(FileUploader uploader, Exception e) {   // 表示上传过程中出错。
        Log.i(TAG, "文件：" + uploader.path + "上传出错..");
        Log.w(TAG, e);

    }
```
* 启动上传：
```java
  for (FileUploader uploader :
                this.paths) {
            uploader.start(this); //这里的this是指UploadProgress接口的对象
        }
```
* 获取上传数据的百分比
```java
    ProgressBar progress;
    progress = (ProgressBar) itemView.findViewById(R.id.progress);
    progress.setProgress(uploader.getProgress()); //设置进度条的进度为上传数据的进度
   
    if (uploader.getProgress() >= 100){
                 //上传完成
                 ...
                }
```

 * 终止上传：
```java
  uploader.stop();
```



## 短消息

相关短消息界面在IMActivity类中，该界面有两项功能消息展示和发送消息。在这两项功能里，都涉及到两种不同的消息，一种是用户消息，即一对一的对话消息；另一种是群组消息，即多人聊天的消息。

另外消息可被解析成不同的类型，如下：

```java
  //消息体被解析各种IM类型
    public static final int IM_TYPE_TXT = 0;      //文本消息类型
    public static final int IM_TYPE_PICTURE_DESC = 1;  //图片消息类型
    public static final int IM_TYPE_VIDEO_DESC = 2;    //视频消息类型
    public static final int IM_TYPE_VOICE_DESC = 3;    //声音消息类型
    public static final int IM_TYPE_LOCATION = 4;      //位置消息类型
    public static final int IM_TYPE_FILE = 5;          //文件消息类型
```
### ( 1 )  发送消息

#### 用户消息

如果要发送用户消息，调用sdk.sendUserMessage函数,函数定义如下:

```java
    /**
     * 发送用户消息
     *
     * @param peer_index 对方的索引
     * @param msg        消息内容,参考IM消息的格式说明
     * @param index      发送成功后的消息的索引
     * @param time       发送时间后服务器返回的utc时间
     * @return			 0表示成功,其它表示错误码.
     */
    public int sendUserMessage(final int peer_index, final String msg, final int[] index, final int[] time) 
```

发生成功后,一般需要将发生出去的消息存储在本地并显示,这时候可创建一个User_Message对象并存储.代码如下:

```java
final EC.User_Message um = new EC.User_Message();
um.szBody = msg;	// 消息体内容
um.nTime = time[0];	// 消息时间
um.nIndex = idx[0];	// 消息索引
um.nSenderIndex = TheApp.sMySelfIndex;	// 发送人.填用户自己
um.nReceiverIndex = userInfo.nIndex;	// 接收人,即对方的索引
// 存储到本地,并显示.
...
```

#### 群组消息

如果要发送群组消息，调用sdk.sendGroupMessage函数,函数定义如下:

```java
 /**
     * 发送群组消息
     *
     * @param group    群组的索引
     * @param at_index @的某个用户的索引
     * @param msg      消息内容
     * @param index    发送成功后的消息的索引
     * @param time     发送时间，utc
     * @return
     */
    public int sendGroupMessage(final int group, final int at_index, final String msg, final int[] index, final int[] time)
```
同样，发生成功后,一般需要将发生出去的消息存储在本地并显示,这时候可创建一个Group_Message对象并存储.代码如下:
```java
 final EC.Group_Message um = new EC.Group_Message();
um.szBody = msg; //消息体内容
um.nTime = time[0];  //消息时间
um.nIndex = idx[0];  //消息索引
um.nUserIndex = TheApp.sMySelfIndex;  // 发送人.填用户自己
um.nGroupIndex = groupInfo.nIndex;    //群组索引                          
```
### ( 2 ) 展示消息

我们需要从服务器查询到消息,然后再展示到界面上,所以展示消息分为两步:

- 查询消息
- 显示消息

查询用户消息的函数为sdk.queryUserMesage,其定义如下:

```java
    /**
     * 查询用户消息。
     * @param userIdx       要查询的用户的索引。0表示查询所有用户的消息
     * @param fromIdx       要查询的用户消息的起始索引，服务器将会返回这个索引（包含）以后的用户消息。
     * @param max           要查询的最大数量。
     * @return              用户消息数组。
     * @throws ECResponseErrorException	如果查询出错,会抛出该异常.
     */
    public EC.User_Message[] queryUserMesage(int userIdx, int fromIdx, int max)
```

查询群组消息的函数为sdk.queryGroupMesage,其定义如下:

```java
 /**
     * 查询群组消息。
     * @param groupIndex        要查询的群组的索引。0表示查询所有群组的消息
     * @param fromIdx           要查询的消息的起始索引，服务器将会返回这个索引（包含）以后的群组消息。
     * @param max               要查询的最大数量。
     * @return                  群组消息数组。
     * @throws ECResponseErrorException
     */
    public EC.Group_Message[] queryGroupMesage(int groupIndex, int fromIdx, int max) throws ECResponseErrorException
```

查询消息的示例代码如下:

```java
// 查询用户消息
do {	// 循环查询,直到消息查询结束.
  // 每次至多查询100条.
  EC.User_Message[] userMessages = sdk.queryUserMesage(userInfo.nIndex, fromIdx, 100);
  // 保存查询到的消息到SparseArray
  for (int i = 0; i < userMessages.length; i++) {
    TheApp.UserMsgs.put(userMessages[i].nIndex, userMessages[i]);
  }
  // 返回的结果不足100条,说明消息已经查询结束.
  if (userMessages.length < 100) {
    break;
  }
  // 从最后一条消息开始查起,但不包含.
  fromIdx = userMessages[99].nIndex + 1;
} while (true);
```

```java
// 查询群组消息
do {
    // 实际应用中应该有个数据库,可将收到的消息都存下来.不用每次都获取,只需要每次上线的时候,从最后一个往后查,这样把离线的这段时间的消息查询到即可.
     EC.Group_Message[] group_messages = sdk.queryGroupMesage(0, fromIdx, 100);
     for(int i =0;i<group_messages.length;i++) {
     Log.d(TAG, String.format("group_messages:%d,sender:%d,group:%d, body:%s", group_messages[i].nIndex, group_messages[i].nUserIndex,group_messages[i].nGroupIndex, group_messages[i].szBody));
     TheApp.GroupMsgs.put(group_messages[i].nIndex, group_messages[i]);
          }
     if (group_messages.length < 100){
            break;
             }
      // 从最后一条消息开始查起,但不包含.
      fromIdx = group_messages[99].nIndex + 1;
      }while (true);
...
```



查询到消息后,我们需要把消息存储在本地并显示出来,比如可以用一个ListView来展示消息.这里以展示用户消息为例,示例代码如下:

```java
@Override
public View getView(int position, View convertView, ViewGroup parent) {
  ...
  EC.User_Message um = (EC.User_Message) getItem(position);
  // 如果nSenderIndex是对方的index,表示是对方发给我的消息,否则表示我发给对方的消息.
  txt.setText(um.nSenderIndex == userInfo.nIndex ? userInfo.szName + "发给我\t":"我发给" + userInfo.szName + "\t");
  // 解析消息体,参考IM消息的格式说明
  ArrayList<CharSequence> fragments = new ArrayList<>();
  // 这个函数解析消息体内的内容,并赋值给fragments参数.
  int imType = getIMType(um.szBody, fragments);
  switch (imType){
    case IM_TYPE_TXT:
      txt.append("文字消息:[");
      txt.append(fragments.get(0));
      txt.append("]");
      break;
    case IM_TYPE_FILE:
      txt.append("文件:[");
      txt.append(fragments.get(0));
      txt.append("]");
      break;
    case IM_TYPE_LOCATION: {
      txt.append("位置:[");

      CharSequence text = fragments.get(2);
      CharSequence lng = fragments.get(0);
      CharSequence lat = fragments.get(1);

      txt.append(lng);
      txt.append(",");
      txt.append(lat);
      txt.append("-");

      txt.append(text);
      txt.append("]");
    }
      break;
    case IM_TYPE_VIDEO_DESC:
      txt.append("视频:[");
      txt.append(fragments.get(0));
      txt.append("]");
      break;
    case IM_TYPE_VOICE_DESC:
      txt.append("语音:[");
      txt.append(fragments.get(0));
      txt.append("]");
      break;
    case IM_TYPE_PICTURE_DESC:
      txt.append("图片:[");
      txt.append(fragments.get(0));
      txt.append("]");
      break;
  }
  return view;
}
```

展示群组消息时,需要注意一点,就是可能会有多个发送人.因此对每一条消息,要去从消息列表里面获取到发送人.如下所示:

```java
// 遍历用户列表,找到发送者.
EC.User_Info ui = TheApp.Users.get(um.nUserIndex);
if (ui != null){
  txt.setText(ui.szName);
}
```



## 视频

视频功能一般步骤：

### 1. 启动摄像头服务

```Java
// 1 启动摄像头服务；
Intent camera = new Intent(this, BackgroundCameraService.class);
// 表示是否自动推送，如果否，那并不启动推送。关于媒体推送请参考《媒体推送过程》
camera.putExtra(VideoParam.KEY_BOOLEAN_AUTO_STREAM, true);
// 启动的摄像头索引。0表示后置，1表示前置。
camera.putExtra(VideoParam.KEY_INT_CAMERA_ID, 1);
startService(camera);
```
### 2.  打开预览窗口

```Java
// 2 开启摄像头预览
Intent intent = new Intent(this, CameraActivity.class);
startActivity(intent);
```
  有关摄像头使用的界面在CameraActivity中，摄像头的一些操作都封装在BackgroundCameraService中，服务中定义了CameraBinder类中，你可以直接通过调用该类中一些方法来实现相应操作：
```java
        /**
         * 在texture上面显示摄像头预览画面
         * @param texture   Texture对象
         * @param listener  提供摄像头参数更改的回调,在回调里面可以动态更改摄像头相关参数,比如预览的宽、高
         */
        public void showOnTexture(SurfaceTexture texture, CameraThread.OnChangeParamListener listener)
```
示例代码:

   ```java
      binder.showOnTexture(tv.getSurfaceTexture(), new CameraThread.OnChangeParamListener() {      // 在这里可以自定义摄像头参数。比如预览的宽、高
          @Override
          public void onPreChangeCameraParam(CameraThread thread, Camera.Parameters params) {
       //Camera.Parameters params 系统的摄像头API的参数
              // 通过VideoParam设置一些SDK需要的参数。
              thread.getVideoParam().putParam(VideoParam.KEY_INT_SCREEN_ROTATION, getWindowManager().getDefaultDisplay().getRotation());
              // 通过params设置一些摄像头的内置参数
              params.setPreviewSize(640, 480);
          }
      });
   ```
 摄像头的预览使用了TextureView，关于TextureView的使用可参考本例或其他有关资料。

### 3. 摄像头的使用功能

#### 功能1:  切换
通过post一个ToggleCameraEvent对象即可可自由切换前后摄像头:

```java
MainActivity21.bus.post(new ToggleCameraEvent());
```

#### 功能2:  抓拍
```java
 File folder = new File(Environment.getExternalStoragePublicDirectory(DIRECTORY_PICTURES).getPath() + "/ec_sdk_demo");
        folder.mkdirs();
picturePath =  folder + "/" + System.currentTimeMillis() + ".jpg";
 binder.takePicture(picturePath);//必须在摄像头打开的情况下才能抓拍
```

#### 功能3:  录像
##### 启动录像

通过注册MP4Recorder对象来启动录像

```java 
mp4Recorder = new MP4Recorder(MainActivity21.bus, MainActivity21.sdk, recordPath);
//注册录像处理器
binder.registerVideoProcessor(mp4Recorder);
```
##### 终止录像

通过反注册MP4Recorder对象来终止录像

```java
  binder.unRegisterVideoProcessor(mp4Recorder);  //停止录像
  mp4Recorder = null;  //注意使录像文件对象为空
```

#### 功能4:  叠加GPS

通过post AddVideoOverlay.LatLng对象来叠加GPS信息:

```java
 MainActivity21.bus.post(new AddVideoOverlay.LatLng(31.2540,118.2930));//31.2540纬度，118.2930经度，只要设定经纬度，就可在摄像头图像上叠加相应的GPS信息 
```
#### 功能5:  使能文字叠加
库里功能都封装好了,通过设置全局的Preference值来启动或关闭:
```java
PreferenceManager.getDefaultSharedPreferences(CameraActivity.this).edit().putBoolean(TEXT_OVERLAY_ENABLE, isChecked).apply(); //关键代码
```
### 4.  退出

即停止摄像头服务

```java
stopService(new Intent(this, BackgroundCameraService.class));
```

## 发送GPS

调用ECSdk里的void writeGPSData(double lng, double lat, double bearing, double speed, double alt)方法（参数：经度，纬度，方位，速度，高度）
```java
 // 这里模拟发送一个固定的GPS数据。
        sdk.writeGPSData(118.01242, 31.0324, 0.0, 0.0, 0.0);
```

## 对讲

一个对讲的过程,称之为一个会话.会话ID表示唯一的一个对讲过程.
```java
 /**
     * 这里抽象出一个类，表示用户的额外信息。SDK里面并不提供这些信息，这只是上层应用做的抽象。
     */
    public static class UserInfoEx {
        // 下面变量某个为true，表示当前用户正在主叫或被叫
        public boolean asCaller, asCallee;
        /**
         * 会话ID.一个对讲会话对应着一个dialog_idx.如果正在对讲则为非0,并且上面两个值其中一个为true
         */
        public int dialog_idx;
        /**
         * 下面变量为true，表示当前用户正在群组中讲话.
         */
        public boolean speakingInGroup;
    }
```

### 主动发起对讲

通过requestTalk函数来发起对讲.

```java
    /**
     * 请求对讲
     *
     * @param nUserIndex   对方的索引
     * @param nDialogIndex 如果成功，表示会话ID，接下来收到的会话通知都会带着这个ID。
     * @return	0表示成功,否则为错误码
     */
    public int requestTalk(final int nUserIndex, final int[] nDialogIndex)
```

发起对讲成功后,被叫用户会收到对讲申请,具体见下一小节.

###  被动接收到对讲申请

被动接收到对讲申请时,会收到TalkRequest事件.

```java
@Subscribe
public void onReceivedTalkInvite(final TalkRequest call) 
```

TalkRequest类的成员变量有：

```java
    public boolean bCaller;    //是否是主叫
    public int dialog_index;   //对讲唯一索引
    public boolean videoCall;  //是否是视频通话

    public int peerIndex;   //主叫用户的索引
    public String IP;   //分发服务的IP
    public int Port;    //分发服务的Port
    public int UDPPort; //如果用UDP协议连接时使用的端口。如果没有该属性，则说明UDP和TCP的端口号相同。

    public String Token1;    //客户端用来获取流的令牌  自己用
    public String Token2;   //对方用
    public int video_dlg_index; //视频通话的唯一索引   
```
类中还定义了yes和no方法分别处理接收对讲和拒绝对讲两种情况.

```java
/**
     * 表示接通对讲
     * @param callback  接通结果回调.
     */
public void yes(final Call.TalkEstablishedCallback callback) 
```

Call.TalkEstablishedCallback定义如下:

```java
public interface TalkEstablishedCallback {
  /**
         * 对讲过程建立或者出错.
         * @param error     0表示对讲过程建立成功,否则表示错误码
         */
  void onTalkEstablished(int error);
}
```

接受到对讲申请的处理，一般如下

- 从用户列表中查找主叫用户,并在页面上提醒显示

```java
EC.User_Info ui = TheApp.Users.get(call.peerIndex);
EC.User_Info ui = TheApp.Users.get(call.peerIndex);
final String name = ui == null ? call.peerIndex + "":ui.szName;
String text = "收到了" + name + "的对话请求。\n";
```
- 接听或者挂断对讲会话

  ```java
  //接收对讲请求
  call.yes(new Call.TalkEstablishedCallback() {
    //实现接口里的方法
    @Override
    public void onTalkEstablished(final int error) {
      binding.logInfo.post(new Runnable() {
        @Override
        public void run() {
          // 在页面上显示当前对讲的状态
          binding.logInfo.append("响应" + name + "的通话请求，结果：" + error);
          binding.logInfo.append(error == 0 ? "成功" : DisplayFilter.translate(error));
        }
      });
    }
  });
  mDialogIndex[0] = call.dialog_index; //记录当前对话索引
  ```

  ```java
  call.no();  //直接拒绝对讲
  ```

当接听对讲会话时,对讲建立;当挂断对讲会话时,对讲结束.

### 对讲建立和结束

- 语音通道建立,这时候会收到TalkBegin事件,可以在这里更新对讲双方的对讲状态.示例代码如下:

```java
     public void onTalkBegin(TalkBegin tb) {
        if (tb.dialogIdx == mDialogIndex[0])
            binding.logInfo.append("对讲已开始\n");
       //dialogIdx="" caller="" callee="" 
        int dialogIdx = tb.dialogIdx; 对讲索引
        int caller = tb.caller;    主叫用户
        int callee = tb.callee;    被叫用户
        
        // 更新对讲状态       被叫
        MainActivity21.UserInfoEx uie = mUserInfoEx.get(caller); //从SparseArray获取为key为主叫用户的额外信息
        if (uie == null) uie = new MainActivity21.UserInfoEx();  //判断uie是否存在，不存在则新建，存在就修改
        uie.asCallee = true;  
        uie.asCaller = false;  
        uie.dialog_idx = dialogIdx;
        mUserInfoEx.put(callee, uie); 
         
        // 更新对讲状态       主叫
        uie = mUserInfoEx.get(caller);
        if (uie == null) uie = new MainActivity21.UserInfoEx();
        uie.asCallee = false;
        uie.asCaller = true;
        uie.dialog_idx = dialogIdx;
        mUserInfoEx.put(callee, uie); //使用SparseArray来保存主叫用户关于对讲的额外信息

        binding.recycler.getAdapter().notifyDataSetChanged();
    }
```

- 挂断对讲 调用stopTalk函数即可挂断对讲.挂断后,对讲结束.

  ```java
  /**
       * 终止对讲
       */
  public synchronized void stopTalk() 
  ```
- 对讲结束,这时候会收到onTalkRemoved事件,在这里也要更新对讲双方的对讲状态.不再赘述。
