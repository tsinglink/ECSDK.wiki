**前言**

  在对**应急指挥系统**进行开发前，首先弄清楚几个概念:

  - **用户**   即系统内的成员，事先由管理员分配。用户拥有唯一的ID，具体定义参见[用户](#用户)。

  - **用户账号或者登录 ID** 指登录时,输入的账号

  - **用户 ID** 指服务器端用户唯一的 ID.这个 ID 在登录成功后会返回给客户端. `用户 ID` 可能跟`登录 ID` 一样(单服务器部署情况下),也可能不一样(多服务器部署情况下).

  - **部门**   即用户所属组织，每个用户必所属一个部门，部门之下可能有子部门，部门也是由管理员分配得来的。具体定义参见[部门](#部门)。

  - **群组**   相当于一个讨论组，用户可创建、删除一个群组，并且给群组添加、删除成员。具体参见[群组](#群组)。

  - **集群**   相当于一个临时的语音聊天室，具体参见 [集群](#集群)。
  
  - **监控点** 一个独立的监控设备（摄像头），该设备可接入到应急指挥系统，这样其他用户就可以预览设备的视频、查看其位置等等。

    开发过程中若遇到问题可参考[常见问题](#常见问题)文档，或联系我们。

**目录**

[TOC]



## 接口返回值定义规范
因为ECSdk主要向平台端进行远程交互，所以接口可能会执行不成功。成功与否，可通过错误码（[返回码说明](#返回码说明)）来进行判断。获取错误码主要有两种途径：
- 通过返回值获取
  
    返回类型为int的接口，可通过返回值来判断，返回0表示成功，其它为错误,示例如下：
```java
final int r = sdk.requestTalk(info.nIndex, talkInfo.mDialogIndex);
if (r != 0) {
    // 请求对讲失败，错误码： r
    return;
}
// 请求对讲成功。
```
- 通过异常获取

    返回类型非int的接口，可通过`ECSdk.ECResponseErrorException`异常来获取到错误码,示例如下：
```java
try {
    myInfo = sdk.register();
    
} catch (final ECSdk.ECResponseErrorException e) {
    e.printStackTrace();
    runOnUiThread(new Runnable() {
        @Override
        public void run() {
            binding.logInfo.append("登录失败，错误码：" + DisplayFilter.translate(e.getErrorCode()) + "\n");
        }
    });
} catch (InterruptedException e) {
    e.printStackTrace();
} catch (ExecutionException e) {
    e.printStackTrace();
} finally {
}
```

## 登录与注销

### 初始化

可通过init21函数创建一个ECSDK实例。
```java
/**
 * 获取SDK实例。全局应该只有一个该实例。<p>该接口需要在主线程调用
 *
 * @param context      app context
 * @param bus          event bus实例，可通过EventBus接收一些服务器发送的事件，SDK内部的状态等。
 * @param address      服务器地址
 * @param port         服务器端口
 * @param epid         企业ID
 * @param user         用户名
 * @param puid         设备ID
 * @param pwd          密码
 * @param version      版本号码   一般填APP自己的版本号。此版本号可在应急平台上查看
 * @param fixAddress   是否透过网闸登录服务器
 * @param channelCount 通道数量.
 * @return sdk实例
 */
public synchronized static ECSdk init21(Context context, Bus bus, String address, int port, String epid, String user, String puid, String pwd, String version, boolean fixAddress, int channelCount) {
    ...
}
```
### 登录
调用`sdk.register()`进行登录。
```java
/**
 * 登录平台
 *
 * @return 登录用户的信息。
 */
public MyInfo register() throws ECResponseErrorException, ExecutionException, InterruptedException 
```
若登录成功则返回MyInfo类型的数据（即当前登录用户的信息，具体参见[用户](#用户)），从而可获取到用户对应的ID与部门ID，若不成功，则抛出异常信息。
成功登录后，一般需要查询用户列表，进而进行一系列其他操作。

### 注销
```java
/**
 * 注销
 */
public void unRegister() 
```

### 反初始化​
```java
/**
 * 释放SDK实例。当该函数调后后，SDK对象（即本函数参数）不再有效，不应再使用，如果必要，再使用init21 初始化新的实例。
 *
 * @param sdk
 */
public synchronized static void release(ECSdk sdk) 
```


## 获取其他用户或者监控点的位置信息

- 订阅用户的GPS信息

​    依据获取到的用户信息，订阅用户（除本用户外）的GPS，这样就可以收到这些用户的GPS的推送了

```java
    /**
     * 订阅用户的GPS
     * @param ids   用户 ID 的列表.
     */
    public void subscribeUserGPS(final ArrayList<String> ids)
```

- 订阅监控点GPS

  ```java
  // 获取本部门下所有摄像头设备
   EC.DEVICE_INFO[] infos = sdk.queryDepartmentDevices(myInfo.departmentIdx);
   ArrayList<String> puids = new ArrayList<String>();
   for (EC.DEVICE_INFO di : infos) {
          puids.add(di.szPUID);
           }
    sdk.subscribeCameraGPS(puids); // 订阅这些摄像头的GPS，这样就可以收到这些摄像头的GPS的推送了。
  ```

- 订阅成功后，服务器会推送订阅用户或者订阅监控点的GPS信息，如下所示：

```java
if (event.mID.equals(TSEvent.E_GS_GPSDataUpdate)) {
    double lon = Float.parseFloat(event.mDesc.getAttribute("Longitude"));
    double lat = Float.parseFloat(event.mDesc.getAttribute("Latitude"));
    Log.d(TAG, String.format("摄像头:%s的经纬度：%.04f,%.04f", event.mSrc.mSrcID, lon, lat));
} else if (event.mID.equals(TSEvent.E_EC_GPSDataUpdate)) {
    int user_index = Integer.parseInt(event.mDesc.getAttribute("User_Index"));
    double lat = Float.parseFloat(event.mDesc.getAttribute("Latitude"));
    double lon = Float.parseFloat(event.mDesc.getAttribute("Longitude"));
    Log.d(TAG, String.format("用户:%d的经纬度：%.04f,%.04f", user_index, lon, lat));
}
```

 ##  用户与部门

 * ### 用户

     本项目中关于用户的定义如下：

     ```java
    public static class User_Info {
        public String szUserID;     //用户的唯一ID
        public String szName;       //用户名称
        public int nOnline;         //是否在线.1 表示在线,0 表示不在线.
        public String szTerminalType;   // 该用户所用终端的类型.
        public String szDepartmentID;   // 该用户所在部门的 ID
        public int nPriority;           // 用户的级别.
        public String szPhone;          // 用户手机号码
        public int nChannel;            // 用户所拥有的摄像头数量(通道数)
    }
    ```
     另外对当前登录用户的定义：

```java
    public static class MyInfo {
        /**
         * 用户
         */
        public final String userId;
        /**
         * 用户所在部门的索引
         */
        public final String departmentIdx;
  }
```

### 部门

#### 部门的定义

  ```java
public static class Department_Info {
    public String szID;         //部门的唯一ID
    public String szName;       //部门名
    public String szParentID;   //所属父部门的ID
}
  ```
通过下面的方法来查询部门和用户：

- 查询部门

```java
/**
 * 获取部门列表
 * <p> 每个用户属于一个行政部门，这里可获取到所有的部门。
 * @return 部门数组
 */
public EC.Department_Info[] queryDepartments() {
    ...
}
```

- 查询（本/所有）部门的用户

  系统通过当前登录用户的部门ID，使用`sdk.queryDepartmentUsers(myInfo.departmentIdx) `来获取本部门下的所有用户信息【**注**：`sdk.queryDepartmentUsers("")`可获取所有部门下的用户】，并且依照这些用户信息的不同，来进行不同的显示。

```java
/**
 * 查询部门下的用户。
 *
 * @param department 要查询的某个部门的ID，传空表示查询所有部门下的用户,即全部用户
 * @return
 * @throws ExecutionException
 * @throws ECResponseErrorException
 */
public EC.User_Info[] queryDepartmentUsers(final String department) throws ECResponseErrorException {
    ...
}
```

## 对讲

对讲,指的是用户对用户之间发起的通话, 类似于手机拨号通话. 一个对讲包括拨号,接通,通话,挂断几个步骤,这些步骤统称为一个会话. 在 SDK 里面,使用回话 ID(`dialog_idx` )作为对讲会话, 一个 `dialog_idx`表示唯一的一个对讲会话.

dialog_idx 的定义:

```java
/**
* 会话ID.一个对讲会话对应着一个dialog_idx.
*/
public String dialog_idx = "";
```

对讲按照身份的不同,分为主叫和被叫两种类型.

### 主叫发起对讲

通过requestTalk函数来发起对讲.

```java
/**
 * 请求对讲
 *
 * @param nUserIndex   对方的索引
 * @param nDialogIndex 如果成功，表示会话ID，接下来收到的会话通知都会带着这个ID。
 * @return 0表示成功, 否则为错误码
 */
public int requestTalk(final String nUserIndex, final String[] nDialogIndex)
```

发起对讲成功后,被叫用户会收到对讲申请,见下一小节.

### 被叫接收到对讲申请

被动接收到对讲申请时,会收到TalkRequest事件.

```java
@Subscribe
public void onReceivedTalkInvite(final TalkRequest call) 
```

TalkRequest类的成员变量有：

```java
public boolean bCaller;    //是否是主叫
public String dialog_index;	// 会话ID.
public boolean videoCall;   // 是否为视频对讲

public String peerIndex;   //主叫用户的索引
public String IP;   //分发服务的IP
public int Port;    //分发服务的Port
public int UDPPort; //如果用UDP协议连接时使用的端口。如果没有该属性，则说明UDP和TCP的端口号相同。
public String Token1;    //客户端用来获取流的令牌  自己用
public String Token2;   //对方用   
```

还定义了yes和no方法分别处理接收对讲和拒绝对讲两种情况.

#### 接听

```java
/**
     * 表示接通对讲
     * @param callback  接通结果回调.
     */
public void yes(final Call.TalkEstablishedCallback callback) 
```

其参数TalkEstablishedCallback定义如下:

```java
public interface TalkEstablishedCallback {
  /**
         * 对讲过程建立或者出错.
         * @param error     0表示对讲过程建立成功,否则表示错误码
         */
  void onTalkEstablished(int error);
}
```

#### 拒绝(挂断)

```java
public void no()
```

接受到对讲申请后，一般如下处理:

- 从用户列表中查找主叫用户,并在页面上提醒显示

```java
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

#### 对讲建立

当被叫接通后,语音通道建立.这时候SDK会收到TalkBegin事件.该事件内含对讲双方的信息和回话 ID.其定义如下:

```java
public class TalkBegin {
    public final String  dialogIdx;
    public final String  caller;
    public final String  callee;
}
```

这个事件会同时发送到对讲主叫方和被叫方, 根据此事件,可以更新对讲双方的对讲状态.示例代码如下:

```java
@Subscribe
public void onTalkBegin(TalkBegin tb) {
    if (tb.dialogIdx.equals(mDialogIndex[0])) {     // 表示收到的事件,属于当前会话的.
        binding.logInfo.append("对讲已开始\n");
    }
    String dialogIdx = tb.dialogIdx;
    String caller = tb.caller;
    String callee = tb.callee;

    // 从用户列表中找到用户, 更新其对讲状态       被叫
    MainActivity21.UserInfoEx uie = mUserInfoEx.get(callee);
    if (uie == null) uie = new MainActivity21.UserInfoEx();
    uie.asCallee = true;
    uie.asCaller = false;
    uie.dialog_idx = dialogIdx;
    mUserInfoEx.put(callee, uie);

    // 从用户列表中找到用户, 更新其对讲状态       主叫
    uie = mUserInfoEx.get(caller);
    if (uie == null) uie = new MainActivity21.UserInfoEx();
    uie.asCallee = false;
    uie.asCaller = true;
    uie.dialog_idx = dialogIdx;
    mUserInfoEx.put(caller, uie);

    binding.recycler.getAdapter().notifyDataSetChanged();
}
```

#### 挂断对讲

调用stopTalk函数即可挂断对讲.挂断后,对讲结束.

```java
/**
   * 挂断对讲
  */
public synchronized void stopTalk() 
```

当一方挂断对讲后,对讲结束,另一方会收到onTalkRemoved事件,在这里也要更新对讲双方的对讲状态.请参考 demo 里面实现,不再赘述。

## 视频对讲

视频对讲也属于普通对讲. 其功能与对讲功能类似, 可以说:

> 视频对讲=对讲+视频

### 主叫请求视频对讲

demo 里面主叫请求视频对讲的代码如下:

```java
mDialogID = sdk.requestVideoTalkUntilAccepted(userId);
if (!TextUtils.isEmpty(mDialogID)) {
    // 对方已经接听,打开播放视频界面,播放对方的视频。
    // 注意UI操作放到主线程进行。
    // ...
    fragment = PlayFragment.newVideoTalkInstance(CameraActivity.this, mDialogID);
    getSupportFragmentManager().beginTransaction().add(R.id.video_player_holder, fragment).commit();
    // ...
} else {
    // 被叫未接听。
}
```

播放视频的详细说明见[播放视频](#播放视频)

### 被叫收到主叫请求

视频对讲的被叫,同(语音)对讲的被叫处理逻辑一样,被动接收到视频对讲申请时,也会收到`TalkRequest`,根据其`videoCall`字段来判断是对讲还是视频对讲.
如果是视频对讲,接听时,需要打开自己的摄像头,同时请求对方的视频.
demo 里面通过启动 `CameraActivity` 来实现上述功能. 处理逻辑如下:

```java
@Subscribe
public void onReceivedTalkInvite(final TalkRequest call) {
    // ...一些提示 
    if (call.videoCall){    // 视频通话，要打开视频通话界面处理。因为要播放对方的视频。。
        // 这里视频对讲的逻辑完全交给 CameraActivity 来处理. 这里启动 CameraActivity,传入相关参数即可.
        Intent intent = new Intent(getContext(), CameraActivity.class);
        intent.putExtra(CameraActivity.VIDEO_TALK_DIALOG_ID, call.dialog_index);
        intent.putExtra(CameraActivity.VIDEO_TALK_DIALOG_IP, call.IP);
        intent.putExtra(CameraActivity.VIDEO_TALK_DIALOG_PORT, call.Port);
        intent.putExtra(CameraActivity.VIDEO_TALK_DIALOG_TOKEN, call.Token1);
        startActivity(intent);
    }else{  // 普通语音通话，在这里就可以处理。
    }
}
```

在 CameraActivity 里面,用户做出接听和拒绝的判断, 逻辑如下:

```java
new AlertDialog.Builder(this).setMessage("收到了用户的视频通话").setPositiveButton(android.R.string.ok, new DialogInterface.OnClickListener() {
    @Override
    public void onClick(DialogInterface dialog, int which) {
        //接受对讲
        acceptUserCall();
    }
}).setNegativeButton(android.R.string.cancel, new DialogInterface.OnClickListener() {
    @Override
    public void onClick(DialogInterface dialog, int which) {
        // 挂断对讲。
        // ...
        sdk.stopTalk();
        sdk.rejectUserCall(mDialogID, 1);
        // ...
    }
}).show();
```

在被叫同意视频对讲时,开始播放对方的视频,方法跟主叫一样, 也是打开一个 `PlayFragment` 来完成.见[播放视频](#播放视频)

```java
PlayFragment fragment = (PlayFragment) getSupportFragmentManager().findFragmentById(R.id.video_player_holder);
if (fragment == null) {
    fragment = PlayFragment.newVideoTalkInstance(CameraActivity.this, mDialogID);
    getSupportFragmentManager().beginTransaction().add(R.id.video_player_holder, fragment).commit();
}
```

### 挂断视频对讲

挂断视频对讲同[挂断语音对讲](#挂断对讲)一样,通过调用`stopTalk`来完成

```java
if (!TextUtils.isEmpty(mDialogID)) {
    // 表示这个界面正在视频对讲。这里挂断视频对讲。
    sdk.stopTalk();
}
```

### 获取所有活动的对讲信息

服务器会保存当前所有正在对讲的会话信息。可通过`ECSdk.queryActiveTalks()`来查询，返回一个对讲信息的数组。对讲信息对象的定义如下：

  ```java
public static class Talk_Info {
    public String szDialogID;   //对讲的唯一索引
    public String szCallerID;   //主叫用户的索引
    public String szCalleeID;   //被叫用户的索引
    public int nTime;
}
  ```

有了这个接口, 可以在界面上面显示当前所有用户的对讲状态. 一般高权限用户可能需要这样的功能.

## 播放视频

可以启动一个`PlayFragment`播放视频.`PlayFragment`专门处理视频播放业务,包括视频请求,播放,关闭等等逻辑.每个 Fragment 播放一个视频源,如果要播放多路视频,那创建多路 PlayFragment 即可.

注意,当A 用户播放 B 用户视频时,B 用户需要启动摄像头(Demo 中是打开 CameraActivity.), 否则 A 用户无法看到 B 的视频.

此`Fragment`支持一系列视频播放场景.通过不同的构造函数来实现不同场景.主要有:

- 播放用户的视频

  ```java
  /**	
  * 播放某个用户的视频.
  *
  * @param context       context
  * @param userId      用户 ID
  * @param channel     通道号.
  * @param enableAudio 是否使能视频中的伴音.
  * @return
  */
  public static PlayFragment playUserVideoWithChannelInstance(Context context, String userId, int channel, boolean enableAudio) 
  ```

  

- 视频对讲时,播放用户的视频

  ```java
  /**
  * 播放视频对讲时的视频。
  * @param context
  * @param dialogId		对讲的会话 ID
  * @return
  */
  public static PlayFragment newVideoTalkInstance(Context context, String dialogId) {
  ```

  

- 播放监控点的视频

- 播放其他人主动推送过来的视频.

  ```java
  /**
       * 播放推送来的某个用户或者某个设备的视频。PC端会推送某个用户或者某个监控点的视频过来，这时候就调用该接口进行播放
       * @param context
       * @param dialogId
       * @return
       */
  public static PlayFragment newPushedInstance(Context context, String dialogId) {
  ```

## 群组与集群

### 群组

群组相当于一个讨论组。创建了群组后，可以针对这个组统一收发消息、发起 [集群](#集群)对讲。
对群组的操作有以下几种：

#### 查询
可通过ECSdk.queryGroups来查询用户所在的所有群组，返回一个群组的数组。群组对象的定义如下：
```java
public static class Group_Info {
    public String szID;     // 表示群组的唯一ID
    public String szName;   // 群组名称
    public String szCreatorID;  // 创建人ID
}
```
#### 创建
可通过ECSdk.createGroup来创建一个群组.创建成功后，返回群组ID。

```java
/**
 * 创建分组。
 * <p> 一个分组表示若干用户的群体，类似QQ的讨论组。可对其发起集群对讲、进行群组聊天等功能。
 *
 * @param name
 * @return 分组的ID
 * @throws ECResponseErrorException
 */
public String createGroup(final String name) 
```

#### 添加用户
可通过ECSdk.addUserToGroup来给群组添加用户。
```java
/**
 * 添加用户到分组
 *
 * @param groupId 分组ID
 * @param userIds 用户ID数组
 * @return
 */
public int addUserToGroup(final String groupId, final String[] userIds)
```
添加某个用户后，相关用户会收到GroupUserAdd事件。事件里含有用户索引和群组索引。
```java
/**
 * 用户加入了群组。
 */
public class GroupUserAdd {
    public final String  user_index;    // 用户的 ID
    public final String  group_index;   // 群组的 ID
    public final EC.Group_Info gi;      // 群组对象
}

```
#### 删除用户
可通过ECSdk.removeUserFromGroup来从群组删除用户。
```java
/**
     * 从分组里删除某些用户
     *
     * @param groupId 群组索引
     * @param userIdx 用户索引数组
     * @return
     */
public int removeUserFromGroup(final String groupId, final String[] userIdx) 
```

删除用户后，相关用户会收到GroupUserRemoved事件。事件里面含有用户索引和群组索引。
```java
/**
 * 表示用户被移出群组了。
 */
public class GroupUserRemoved {
    public final String group_index;    // 群组的 ID
    public final String user_index;     // 用户的 ID
//  ...
}
```
#### 删除
可通过ECSdk.removeGroup来删除一个群组。删除群组后，相关用户会受到GroupRemoved事件。事件里面包含群组索引。
```java
/**
 
 * 表示一个群组被删除。
 */
public class GroupRemoved {
    public final String group_index;    // 群组的 ID 
}
```
### 集群
集群(或者称之为会议)相当于一个临时的语音聊天室，对于某个用户,最多只能有一个集群在进行。
集群是跟群组绑定的，一个群组内的成员可以发起一个集群对讲，组内其他成员可以选择参与到这个集群中。有时候我们也称集群对讲为会议，集群对讲与会议是一个概念。
对集群的操作有如下几种：

#### 主动开启集群
可通过ECSdk.startMeeting来启动集群。参数为群组索引，表示启动该组的集群会议。

下面一段代码表示创建一个群组，添加一些用户，并启动集群的过程:

```java
// 1 创建群组.
final String groupIdx = sdk.createGroup(name);
// 2 邀请所选用户加入群组.
String[] idxs = new String[userIdxs.size()];
for (int i = 0; i < idxs.length; i++) {
    idxs[i] = userIdxs.get(i);
}
int r = sdk.addUserToGroup(groupIdx, idxs);
if (r == 0) {
    // 3 开启集群.
    r = sdk.startMeeting(groupIdx);
}
```
#### 被动加入集群
当某个用户主动开启集群后，系统会向组内其他成员发起集群邀请信息.SDK底层会收到这个邀请信息,接下来可执行下面两种相关动作:

- 直接加入集群并抛出**MeetingStart**通知上层,注意这时如果已经在集群了,会断开当前集群,加入新集群.
- 抛出**MeetingPreStart**事件通知上层,由用户决定是否加入集群

默认情况下,SDK会执行第一种动作.可通过接口**ECSdk.setMeetingStartIntercepted**来设置是否执行第二种动作(拦截模式).
当启动拦截模式时,SDK底层会抛出**MeetingPreStart**事件,上层捕获到该事件,后即可决定是否加入集群.示例代码如下:
```java
/**
 * 当启动拦截模式时,SDK底层会抛出**MeetingPreStart**事件,上层捕获到该事件,即可决定是否加入集群
 * @param mps
 */
@Subscribe
public void onMeetingPreStart(MeetingPreStart mps) {
    final String group_index = mps.groupIndex;
    final String sMeetingRoomOperatorUserIndex = mps.userIndex;
    // 下面的代码是直接启动集群了.
    // ...
    // 可能已经有老的集群在启动中，先终止。
    sdk.stopMeeting();
    final int r = sdk.startMeeting(group_index);
    // ...
}
```
当不启动拦截模式时,SDK会自动加入集群,并向上层抛出**MeetingStart**事件.
注意,这两个事件只会二选一,不会同时存在.
两个事件的定义分别如下:

MeetingStart:

```java
/**
  * 表示群组的集群对讲开始
 */
public class MeetingStart {
    /**
     * 群组索引
     */
    public final String group_index;
    /**
     * 0表示集群对讲开始；否则表示加入集群对讲失败的错误码。
     */
    public final int errorCode;
}
```

MeetingPreStart:

```java
/*
 * 集群启动拦截事件.在拦截模式下,上层可以收到该事件,从而决定是否加入集群.
 */
public class MeetingPreStart {

    public final String groupIndex, userIndex;
}
```
当用户加入集群后，其他相关用户会收到该用户加入集群的事件，从而可更新集群信息：
```java
/**
 * 表示一个用户加入了集群
 */
public class MeetingUserAdded {
    public final String group_index;    // 群组 ID
    public final String user_index;     // 用户 ID
    // ...
}
```
#### 查询参与集群的用户
可用过ECSdk.queryMeetingUsers查询参与集群的用户
```java
/**
 * 查询当前会议室内的成员
 *
 * @param group_index   群组 ID
 * @return
 * @throws ECResponseErrorException
 */
public EC.Meeting_User_Info[] queryMeetingUsers(final String group_index) 
```
该接口返回一个数组，数组元素定义如下：
```java
public static class Meeting_User_Info {
    public String szUserID; // 用户 ID
    public int nReadFlag;   // 是否可听话
    public int nWriteFlag;  // 是否可说话
    public int nModeratorFlag; 
}
```
#### 退出集群
如果正在集群内，那调用ECSdk.stopMeeting()，可以离开集群(注意,集群依然在进行,只是调用者退出了集群,其他用户没有退出)。
```java
 /**
 * 离开集群会议
 */
public void stopMeeting()
```
当某个人离开集群后，集群内其他人员会收到用户退出集群的事件，据此更新集群人员列表：
```java
/**
* 表示用户退出集群了。
 */
public class MeetingUserRemoved {
    public final String  group_index;//群组ID
    public final String user_index;//用户ID
}

```
#### 集群终止
当所有用户退出集群，或者群组被删除时，相关人员会收到集群终止的事件。
```java

public class MeetingStoped {
    public final String group_index;
    // ...
}
```
#### 视频会议(集群通话+视频)
在开启集群时,同时播放其他人的视频,可以实现`视频会议`的功能.

播放他人的视频,可以通过 启动PlayFragment完成,可参考[播放视频](#播放视频)

SDK demo里面有视频会议相关调用,可参考 GroupsActivity 的实现.

## 对讲,集群的声音处理
SDK 底层默认会对扬声器和 mic 进行操作,以实现采集/播放声音的功能.这个行为也可以被上层拦截,上层自己实现音频的采集和播放.
### 音频采集
上层实现**AbsAudioRecorder**接口,并通过`ECSdk.setAudioRecorder`接口设置给 sdk.
```java
  public interface AbsAudioRecorder {
      void start();
      int read(short[] audioData, int offsetInShorts, int sizeInShorts);
      void release();
  }
```
### 音频播放
上层实现**AbsAudioTrack**接口,并通过`ECSdk.setAudioRecorder`接口设置给 sdk.
```java
public interface AbsAudioTrack {
    void start();
    int write(short[] audioData, int offsetInShorts, int sizeInShorts);
    void release();
}
```
设置自定义音频输入输出:
```java
//自定义音频输入
sdk.setAudioRecorder(TheApp.absAudioRecorder);
//自定义音频输出
sdk.setAudioTrack(TheApp.absAudioTrack);
```
### 对讲/集群的音频输入输出使能控制
音频采集/播放的过程中,可通过SDK接口来设置音频是否使能.这里包括音频输入使能和音频输出使能.当输入不使能时,SDK 不会接收来自服务器端的声音;当输出不使能时,SDK 不会发送本地声音到服务器.

```java
// 查询音频输入输出的使能状态
public boolean isInputAudioEnable() 	// 输入是否使能
public boolean isOutputAudioEnable()	// 输出是否使能
  
// 设置音频输入输出的使能状态
public void enableInputAudio(boolean enable) 	// 设置输入是否使能
public void enableOutputAudio(boolean enable)	// 设置输出是否使能
```

音频输入输出使能控制,可参考**AudioControlFragment**类的实现,该类演示了如何通过 CheckBox 来展示和控制音频输入输出的使能状态.

注: 这里说的输入输出使能控制,应用的对象仅限于对讲和集群,而对于视频上传过程中附带的音频(视频的伴音)则不起作用.对于伴音的音频使能与否,可参考[播放视频](#播放视频)里面的**enableAudio**字段

## 视频推送过程

视频推送过程指的是推送端(即运行本SDK的设备)的实时视音频流通过服务器,推送给客户端(播放端)的过程.媒体推送的应用场景包括**视频监控**(使用监控客户端播放设备的视频),**视频对讲**里面视频播放部分和**视频会议**里面视频播放部分.
视频推送遵循这样一个过程：

>  发起 --> 启动或暂停 --> 终止

SDK保证了同一时刻只能存在一个推送会话，即一个会话终止后，才会有下一个会话发起。

### 发起

有两种模式发起一个推送会话，被动推送模式和主动推送模式。一般情况下的应用都是被动推送模式.
#### 被动推送 

  在APP作为一个推送设备上线后，播放器可以向该设备发起播放视频请求。设备会收到这个请求，然后启动摄像头发起推送。这就属于被动推送。

  当播放端请求时，APP会收到StartVideoReq事件。

  ```java
  @Subscribe
  public void onVideoReq(ECSdk.StartVideoReq req) {        //收到视频推送请求。
    // ...
  }
  ```

  APP 可以灵活选择是否启动上传. 参考[启动](#启动)章节

#### 推送视频到服务器 

   APP可以向服务器请求推送(上传)视频，视频会被存储到服务器端.

  ```java
  // 第一个参数表示通道号.
  // 第二个参数表示上传原因.目前仅在服务器端做一个日志记录功能
  // 上传成功后,服务器会在未来某个时机发起申请视频的请求.终端断开服务器再重连上时,服务器也会再继续申请.除非手动取消上传为止.
  // 用户信息里面里面有个上传状态,可根据该状态来判断某个用户是否正在上传视频.
  final int r = sdk.uploadVideo(0, "主动上传");
  ```
值得注意的是，请求推送成功后，并不能马上就开始推送。仍然需要等待服务器的上传命令。服务器会在很短的将来向APP再发送上传命令，这时候，APP也会收到`StartVideoReq`。（就像是被动推送模式一样）

  在推送请求成功后，客户端可调用取消推送来结束推送状态：

  ```java
  inal int r = sdk.cancelUploadVideo(0);
  ```

### 启动

收到推送请求时,启动摄像头服务`BackgroundCameraService`,并且打开摄像头画面,设备即可推送音视频流到服务器.
可参考 `CameraActivity`相关代码:

```java
        // 启动摄像头服务；
        Intent camera = new Intent(this, BackgroundCameraService.class);
        camera.putExtra(VideoParam.KEY_INT_CAMERA_ID, 0);
        startService(camera);
        conn = new ServiceConnection() {
            @Override
            public void onServiceConnected(ComponentName name, IBinder service) {
                binder = (BackgroundCameraService.CameraBinder) service;
                showCameraOnThisActivity(); // 显示摄像头
            }

            @Override
            public void onServiceDisconnected(ComponentName name) {
                if (!isFinishing()) {
                    // 摄像头服务绑定失败,可能摄像头出错了?
                    Toast.makeText(CameraActivity.this, "摄像头错误", Toast.LENGTH_SHORT).show();
                    finish();
                }
            }
        };
        bindService(camera, conn, 0);
```
### 视频参数

#### 推送分辨率

推送分辨率取决于摄像头的采集的视频的分辨率.见`摄像头采集参数`说明.

#### 编码参数
除去摄像头采集参数外,视频上传还支持一些编码参数的设置. 比如编码算法,上传的帧率,码率等等参数.这些参数可以通过**SharedPreference**来设置给 PC 端.目前支持的参数参考如下表格:

| KEY                              | 类型   | VALUE                                                        | 说明                                                         |
| -------------------------------- | ------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| ST_0_AVTransMode                 | int    | 1 表示有线传输;<br />2 表示无限传输;<br />3 表示自适应无线传输 | 默认为 3,设置后下次登录后生效.<br />如果设置为 3,表示 SDK 会根据当前的网络情况自动调节码率.<br />不再以**{idx}_F_IV_BitRate**为准. 但是调节的最大码率不超过**{idx}_F_IV_BitRate** |
| {idx}_preferred_video_codec_mime | String | "video/avc"表示 H264编码<br />"video/hevc"表示 H265编码      | idx表示通道号,一般为 0. 表示第一个摄像头<br />设置后,下次推送视频时生效. |
| {idx}_F_IV_FrameRate             | String | 比如:"25"表示 25 帧.                                         | 设置后,下次推送视频时生效<br />实际编码帧率可能与设置的值无法完全一致<br />该选项也可以在 PC 端设备管理里面进行设置 |
| {idx}_F_IV_BitRate               | String | 比如:"512"表示 512kbps.                                      | 设置后,下次推送视频时生效<br />实际编码码率可能与设置的值无法完全一致<br />该选项也可以在 PC 端设备管理里面进行设置. |

#### 动态调整码率

除上面所提到的`{idx}_F_IV_BitRate`参数外, 码率也支持动态调整. 通过`Bus` 发送 `BitrateConfig` 消息即可调整码率.

```java
public class BitrateConfig {
    public final int idx;				// 表示要调整的是哪一路视频,即通道号
    public final boolean upload;	// true 表示调整码率是上传的码率(false 为录像码率)
    public final int kbps;		// 码率的值,单位 kbps
}
```

注意, `ST_0_AVTransMode`模式为 3 时,SDK 层也会自动调整上传码率,这种情况下,不建议使用 Bus 动态调整码率.否则,以哪个为准呢?

### 暂停

关闭摄像头预览可停止媒体推送
比如`CameraActivity`关闭时,会暂停媒体推送:

```java
@Override
public boolean onSurfaceTextureDestroyed(SurfaceTexture surface) {
    //关闭、释放Camera资源
    if (binder != null) {
        binder.cancelShowOnTexture(surface, 1);
    }
    return true;
}
```

  **注意**
  由于同一时刻只有一次推送会话，因此需要十分留意暂停状态。这个状态下，客户端看不到视频，也不会再发起新的会话；这样感觉就像进入一种假死状态。所以，如果不想推送视频了，尽量不要留在暂停状态，应该主动调用stopVideo结束会话。

### 终止

在没有任何客户端观看，或者在主动模式下取消推送，或者网络等原因导致推送异常等情况下，推送会自动终止。SDK层会释放相关资源；

用户也可以主动停止推送，sdk里面有stopVideo的方法，调用后即可终止推送。

在推送终止后,会收到VideoStreamError的事件.

```java
@Subscribe
public void onVideoStreamDone(VideoStreamError error) {
    binding.logInfo.append("视频停止上传");
}
```

### 外部媒体源

 SDK支持由调用者自己塞入媒体数据，视频目前支持YUV(I420/YV12/NV21/NV12)和H.264，音频支持PCM（8k，单声道，16bit）
推送发起时,可持续调用下面的接口发送媒体数据:

```java
    /**
     * 塞入H264数据
     * @param buffer        数据帧buffer
     * @param offset        有效数据起始位
     * @param length        帧长度
     * @param keyFrame      是否为关键帧
     * @param width         视频宽
     * @param height        视频高
     * @param timestampMillis   时间戳(毫秒)
     * @throws InterruptedException
     */
    public void pumpH264VideoEX(byte[] buffer, int offset, int length, boolean keyFrame, int width, int height, long timestampMillis)
```

```java
    /**
     * 塞入YUV数据
     *
     * @param idx             通道索引
     * @param data            yuv格式的数据帧
     * @param width           yuv宽度
     * @param height          yuv高度
     * @param format          yuv格式.0:420,1:YV12,2:NV21,3:NV12
     * @param timestampMillis
     */
    public synchronized void pumpYuvVideoEX(int idx, byte[] data, int width, int height, int format, long timestampMillis) {
```

```java
    /**
     * 塞入外部PCM数据
     *
     * @param buffer
     * @param offset
     * @param length
     * @param timestampMillis 毫秒
     */
    public synchronized void pumpPCMAudioEX(byte[] buffer, int offset, int length, long timestampMillis) {
```

如果不调用，则推送会暂停。<p>
在外部媒体源停止的时候,需要调用对应的pumpXXXEnd接口来告知SDK层释放相关资源.

下面是一个推送外部媒体源的典型用例:

```java
try {
	do {
        // 推送外部视频源              
		sdk.pumpH264VideoEX(f.buffer, f.offset, f.length, f.keyFrame, 480, 640, f.timeStamp);
		//推送外部音频源
        sdk.pumpPCMAudioEX(f.buffer, f.offset, f.length, f.timeStamp);
      ...
    } while (!quiting);
}catch (Exception ex){
  ex.printStackTrace();
} finally {
  	// 推送结束.
    sdk.pumpAudioEnd();
    sdk.pumpVideoEnd();
    ...
}
```
##  文件上传

文件上传是指将本地录像,抓拍产生的媒体文件上传到服务器端.

文件上传功能封装在FileUploader类，里面的方法有:

- 启动上传

```java 
void start(final UploadProgress progress)
```

- 停止上传

```java
public void stop()
```

- 获取上传进度:

```java
/**
     * 获取当前上传的进度（即百分之多少。）
     * @return
     */
public int getProgress()
```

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
多个文件上传示例:

* 启动上传：
```java
  for (FileUploader uploader :
                this.paths) {
            uploader.start(this); //这里的this是指UploadProgress接口的对象
        }
```
* 定时获取上传数据的百分比,并更新相关进度条
```java
    ProgressBar progress;
    progress = (ProgressBar) itemView.findViewById(R.id.progress);
    progress.setProgress(uploader.getProgress()); //设置进度条的进度为上传数据的进度
   
    if (uploader.getProgress() >= 100){
                 //上传完成
                 ...
                }
```

 * 中途退出上传：
```java
  uploader.stop();
```

##  日志上传
日志上传可以将ECSDK的运行日志上传到服务器，可以根据日志更方便地分析问题，上传日志需要程序主动调用。
调用接口：

```
 /**
  * @param context Context
  * @param deviceid 上传的设备唯一ID，用来区分是哪个设备
  */
XLogUploader.uploadTodayLog(context, deviceid)
```
注意：该方法是阻塞接口，不要在主线程使用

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
其中不同类型消息体参见[IM消息体格式](#im消息体格式)。

###  1. 发送消息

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
###  2. 展示消息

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


## 本地视频预览

本地视频预览功能一般步骤：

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
#### 摄像头采集参数

在摄像头预览时,可以获取到摄像头的**Parameters**对象, 进而指定一系列摄像头参数, 比如视频分辨率,摄像头的定焦模式等等. 这些参数将会应用到上传的视频的参数中.

```java
	// 通过params设置一些摄像头的内置参数
	params.setPreviewSize(640, 480);    // 设置分辨率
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

#### 动态更改摄像头分辨率

SDK 支持再启动预览后, 动态更改分辨率.通过`reConfigPreview`接口,可以在回调里面得到`Camera.Parameters`对象,更改其配置即可.

```java
binder.reConfigPreview(0, new CameraThread.OnChangeParamListener() {
                @Override
                public void onPreChangeCameraParam(CameraThread thread, Camera.Parameters params) {    // 该回调执行在子线程.
                  // 这里设置新的分辨率.
                }
}
```

`reConfigPreview`本质上是一个重启预览的操作.`onPreChangeCameraParam`的回调参数跟`showOnTexture`里面的回调参数没有不同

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
##### 自定义编码器设置

录像(或者上传)过程中可以自定义编码器实例的初始化,以实现更灵活的控制, 比如控制关键帧间隔,码率等.应用层实现`MediaCodecFactory`接口,通过 `ECSdk.setMediaCodecFactory`设置给 `ECSdk` 对象,则可实现上述功能.可参考 `demo` 中`MyMediaCodecFactory`类的实现.`setMediaCodecFactory` 如果传入 `null` 参数,表示使用 `SDK` 默认的编码器, 这样底层会创建一个默认的编码器实例.

自定义编码器的功能,请参考 `demo` 里面的录像相关功能,以及``MyMediaCodecFactory``的实现.

##### 终止录像

通过反注册MP4Recorder对象来终止录像

```java
  binder.unRegisterVideoProcessor(mp4Recorder);  //停止录像
  mp4Recorder = null;  //注意使录像文件对象为空
```

##### 查询录像回放

客户端可以查询设备上的录像，并可以进行下载回放，客户端播放时可以进行快进、慢放和拖拽进度。

通过 `void setRecordStoragePath(String path)` 来设置查询的录像文件夹，可以在sdk初始化之后便设置录像存放的文件夹

```java
  //设置录像文件夹目录为 "/sdcard/Pictures/ec_sdk_demo"
  File folder = new File(Environment.getExternalStoragePublicDirectory(DIRECTORY_PICTURES).getPath() + "/ec_sdk_demo");
  folder.mkdirs();
  sdk.setRecordStoragePath(folder.getPath());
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
#### 更多摄像头的操作

通过`getCameraInstance`方法,可以在回调里面得到`Camera`,`Camera.Parameters`对象,更改其配置即可.比如打开/关闭闪光灯:

```java
            // 通过该接口获取摄像头/摄像头参数示例.然后再开启/关闭闪光灯.
            // 注意,第一个参数表示第几个通道? 通道 0 对应主摄像头,一般只有主摄像头才支持操作闪光灯.
            // 当摄像头未启动时调用该接口,会抛出异常.做好捕获.
            binder.getCameraInstance(0, new CameraThread.OnGetCameraInstanceListener() {    // 该回调执行在子线程.
                @Override
                public void onGetCameraInstance(CameraThread thread, Camera camera, Camera.Parameters params) {
                    if (camera == null || params == null)return;    // 非空判断也是有必要的.比如可能摄像头初始化过程中还未完成,可能会空
                    String mode = params.getFlashMode();
                    params.setFlashMode(Camera.Parameters.FLASH_MODE_OFF.equals(mode) ? Camera.Parameters.FLASH_MODE_TORCH : Camera.Parameters.FLASH_MODE_OFF);
                    camera.setParameters(params);
                }
            });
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
## IM消息体格式

   应急指挥系统应该支持的消息类型如下：

- 1、文本消息体 （TextMessageBody）；

     `<Body Type="Text">这是一个文本消息！</Body>`

 - 2、图片消息体（ImageMessageBody）；

    `<Body Type="Image" Ext="图片的扩展名称">URL</Body>`

   ( Ext：图片扩展名；URL: 图片文件上传后的URL )

 - 3、附件消息体（FileMessageBody）；

    `<Body Type="File" Title="附件名称" Ext="附件的扩展名称" Size="1024">URL</Body>`

    ( Title : 附件名称；
     Ext: 附件扩展名；
     Size: 附件大小,单位B;
     URL: 文件上传后的URL )

 - 4、语音消息体（VoiceMessageBody）； 

    最大只能录制60秒
   
    `<Body Type="Voice" Length="6" Size="9000">URL</Body>`

    ( Length: 录制的时长，单位秒；
      Size: 附件大小,单位B;
      URL: 音频文件上传后的URL )

 - 5、视频消息体（VideoMessageBody）

     最多能录制10秒
     
    `<Body Type="Video" Length="9" Size="9000">URL</Body>`

     ( Length：视频时长；
       Size: 附件大小,单位B;
       URL： 视频上传后的URL; )

 - 6、地理位置消息体（LocationMessageBody）

    `<Body Type="Location" Lng="进度" Lat="纬度" Title="地理信息"></Body>`

     ( Lng： 经度
       Lat：纬度
       Title： 地理信息 )


 - 7、聊天状态消息（UserStateMessageBody）

    `<Body Type="UserState" State="1"></Body>`

    ( State: 聊天状态， 1开始输入；2停止输入； )


 - 8、分享视频消息（ShareVideoMessageBody）

    `<Body Type="ShareVideo" Title ="某某的视频">URL</Body>`

    ( Title:通道信息；
      URL: Icvs2://PUID/RES/Index;
      有效时长：3600秒； )
    
## SDK所需权限
- 摄像头 启动视频采集需要;
- 写文件 录像\拍照需要;
- 录音 对讲/集群时采集声音需要;
- 网络  登录服务器需要;
## 返回码说明

| 返回码     | 错误码描述                                 | 说明                                   |
| :--------- | ------------------------------------------ | -------------------------------------- |
| 10000      | Operating is in progress                   | 应急系统内部出错，请联系网管！         |
| 10001      | Unkown error                               | 通过索引查不到对应的对象               |
| 10002      | Memory allocation error                    | 用户已经在线                           |
| 10003      | Unkown frame info                          | Unkown frame info                      |
| 10004      | Audio play failed                          | 用户不在线                             |
| 10005      | Audio decode failed                        | 用户没有权限访问                       |
| 10006      | Already exists                             | 已经存在                               |
| 10007      | Request was rejected                       | 请求被拒绝                             |
| 10008      | Device not support                         | 终端类型不支持                         |
| 10009      | User not exists                            | 用户不存在                             |
| 10010      | No permission                              | 操作没权限                             |
| 10011      | User is busy.                              | 用户正忙                               |
| 10012      | Command timeout                            | 命令超时                               |
| 10013      | Param error                                | 参数错误                               |
| 10014      | Opteration not support                     | 操作不支持                             |
| 10015      | Enterprise not exists                      | 企业不存在                             |
| 10016      | Enterprise is banned                       | 企业被禁用                             |
| 10017      | Online user full                           | 在线用户已满                           |
| 10018      | User forbidden                             | 用户被禁用                             |
| 20001      | User not gotten                            | 未能获取到自己的索引                   |
| 20002      | User group not gotten                      | 查询用户分组失败                       |
| 20003      | Start meeting failed.maybe already started | 开启集群对讲失败，可能已经在集群对讲了 |
| 20004      | Connection closed                          | 与服务器连接已断开                     |
| 20005      | Team talk connection closed                | 集群通道意外断开                       |
| -30013     | Port is in use                             | 端口被占用.该错误一般是因为运行了多个 SDK 实例导致.比如 DEMO 和用户自己运行的 APP 都在跑这种情况|
| -30200     | User is not valid                          | 用户不合法                             |
| -30104     | Redirect error                             | 平台返回的重定向失败                   |
| -30108     | TCP receive error                          | TCP接收错误                            |
| -30109     | TCP send error                             | TCP发送出错                            |
| -30110     | Receive data timeout                       | 接收数据超时                           |
| -30201     | Unreachable                                | 平台地址不可达                         |
| -30202     | Unreachable                                | 平台地址不可达                         |
| -30203     | Unreachable                                | 平台地址不可达                         |
| -30204     | Unreachable                                | 平台地址不可达                         |
| -30251     | Password error                             | 平台返回密码错误                       |
| -30252     | PUID is not exists                         | 平台返回PUID不存在                     |
| -30253     | PUID is disabled                           | 平台返回PUID被禁用                     |
| -30254     | Post body is error                         | 平台返回POST报文格式出错               |
| -30255     | The number of pu is full                   | 平台返回PU接入数已满                   |
| -30256     | PUID is invalid                            | 平台返回非法的厂商ID                   |
| -30257     | PUID is in use                             | 平台返回PUID已被使用                   |
| -30258     | The device ID is already online            | 平台返回DevID已在线                    |
| -30259     | EPID's password is error                   | 平台返回厂商密码错误                   |
| -104       | Redirect error                             | 平台返回的重定向失败                   |
| -108       | TCP receive error                          | TCP接收错误                            |
| -109       | TCP send error                             | TCP发送出错                            |
| -110       | Receive data timeout                       | 接收数据超时                           |
| -201~ -204 | Unreachable                                | 平台地址不可达                         |
| -251       | Password error                             | 平台返回密码错误                       |
| -252       | PUID is not exists                         | 平台返回PUID不存在                     |
| -253       | PUID is disabled                           | 平台返回PUID被禁用                     |
| -254       | Post body is error                         | 平台返回POST报文格式出错               |
| -255       | The number of pu is full                   | 平台返回PU接入数已满                   |
| -256       | PUID is invalid                            | 平台返回非法的厂商ID                   |
| -257       | PUID is in use                             | 平台返回PUID已被使用                   |
| -258       | The device ID is already online            | 平台返回DevID已在线                    |
| -259       | EPID's password is error                   | 平台返回厂商密码错误                   |

