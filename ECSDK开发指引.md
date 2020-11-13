**前言**

  在对**应急指挥系统**进行开发前，首先弄清楚几个概念:

  - **用户**   即系统内的成员，事先由管理员分配。用户拥有唯一的ID，具体定义参见[用户](#用户)。

  - **部门**   即用户所属组织，每个用户必所属一个部门，部门之下还允许有子部门，部门也是由管理员分配得来的。具体定义参见[部门](#部门)。

  - **群组**   相当于一个讨论组，用户可创建、删除一个群组，并且给群组添加、删除成员。具体参见[群组](#群组)。

  - **集群**   相当于一个临时的语音聊天室，具体参见 [集群](#集群)。
  
  - **监控点** 一个独立的监控设备（摄像头），该设备可接入到应急指挥系统，这样其他用户就可以预览设备的视频、查看其位置等等。

    开发过程中若遇到问题可参考[常见问题](#常见问题)文档，或联系我们。



**目录**
<!-- TOC -->

- [接口返回值定义规范](#接口返回值定义规范)
- [登录与注销](#登录与注销)
    - [初始化](#初始化)
    - [登录](#登录)
    - [注销](#注销)
    - [反初始化​](#反初始化​)
- [获取其他用户或者监控点的位置信息](#获取其他用户或者监控点的位置信息)
- [群组与集群](#群组与集群)
    - [群组](#群组)
        - [查询](#查询)
        - [创建](#创建)
        - [添加用户](#添加用户)
        - [删除用户](#删除用户)
        - [删除](#删除)
    - [集群](#集群)
        - [主动开启集群](#主动开启集群)
        - [被动加入集群](#被动加入集群)
        - [查询参与集群的用户](#查询参与集群的用户)
        - [退出集群](#退出集群)
        - [集群终止](#集群终止)
- [对讲](#对讲)
    - [主动发起对讲](#主动发起对讲)
    - [被动接收到对讲申请](#被动接收到对讲申请)
    - [对讲建立和结束](#对讲建立和结束)
- [媒体推送过程](#媒体推送过程)
    - [发起](#发起)
    - [启动/暂停](#启动暂停)
    - [终止](#终止)
- [媒体源](#媒体源)
    - [内部媒体源](#内部媒体源)
        - [视频推送的过程](#视频推送的过程)
        - [音频推送的过程](#音频推送的过程)
    - [外部媒体源](#外部媒体源)
- [请求播放对方视频](#请求播放对方视频)
    - [协商](#协商)
        - [1. A请求B的视频](#1-a请求b的视频)
        - [2. B收到A的请求,并作出应答:](#2-b收到a的请求并作出应答)
        - [3. A收到B的应答:](#3-a收到b的应答)
    - [播放](#播放)
    - [推送](#推送)
- [文件上传](#文件上传)
- [短消息](#短消息)
    - [1. 发送消息](#1-发送消息)
        - [用户消息](#用户消息)
        - [群组消息](#群组消息)
    - [2. 展示消息](#2-展示消息)
- [视频](#视频)
    - [1. 启动摄像头服务](#1-启动摄像头服务)
    - [2.  打开预览窗口](#2--打开预览窗口)
    - [3. 摄像头的使用功能](#3-摄像头的使用功能)
        - [功能1:  切换](#功能1--切换)
        - [功能2:  抓拍](#功能2--抓拍)
        - [功能3:  录像](#功能3--录像)
            - [启动录像](#启动录像)
            - [终止录像](#终止录像)
        - [功能4:  叠加GPS](#功能4--叠加gps)
        - [功能5:  使能文字叠加](#功能5--使能文字叠加)
    - [4.  退出](#4--退出)
- [声音](#声音)
    - [播放声音](#播放声音)
    - [采集声音](#采集声音)
    - [自定义音频输入输出接口](#自定义音频输入输出接口)
- [发送GPS](#发送gps)
- [IM消息体格式](#im消息体格式)
- [SDK所需权限](#sdk所需权限)
- [返回码说明](#返回码说明)

<!-- /TOC -->

## 接口返回值定义规范
因为ECSdk主要向平台端进行远程交互，所以接口可能会执行不成功。成功与否，可通过错误码（[返回码说明](#返回码说明)。）来进行判断。获取错误码主要有两种途径：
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

    系统通过当前登录用户的部门ID，使用`sdk.queryDepartmentUsers(myInfo.departmentIdx) `来获取本部门下的所有用户信息【**注**：`sdk.queryDepartmentUsers(0)`可获取所有部门下的用户】，并且依照这些用户信息的不同，来进行不同的显示。
```java
    /**
     * 查询部门下的用户。
     *
     * @param department 部门索引，0表示查询所有部门下的用户
     * @return
     * @throws ExecutionException
     * @throws ECResponseErrorException
     */
    public EC.User_Info[] queryDepartmentUsers(final String department) throws ECResponseErrorException {
        ...
    }
```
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

查询用户:

  ```java
   /**
       * 查询部门下的用户
       * @param department 部门索引， 0表示查询所有部门下的用户
       * @return 用户数组
       */
  public EC.User_Info[] queryDepartmentUsers(final int department){
  }
  ```



 * ### 部门

     部门的定义

  ```java
    public static class Department_Info {
        public String szID;         //部门的唯一ID
        public String szName;       //部门名
        public String szParentID;   //所属父部门的ID
    }
  ```

获取
部门列表

  ```java
      /**
       * 获取部门列表
       * <p> 每个用户属于一个行政部门，这里可获取到所有的部门。
       *
       * @return 部门的数组
       */
      public EC.Department_Info[] queryDepartments(){
      }
  ```

## 群组与集群

### 群组

群组相当于一个讨论组。创建了群组后，可以针对这个组统一收发消息、发起 [集群](#集群)对讲。有时候我们也称集群对讲为会议，集群对讲与会议是一个概念，当一个群组正在集群对讲时，称这个群组为活动的状态。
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
```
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
```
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
集群是跟群组绑定的，一个群组内的成员可以发起一个集群对讲，组内成员可以选择参与到这个集群中。
对集群的操作有如下几种：
#### 主动开启集群
可通过ECSdk.startMeeting来启动集群。参数为一个群组索引，表示启动该组的集群会议。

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
 *
 * @param mps
 */
@Subscribe
public void onMeetingPreStart(MeetingPreStart mps) {
    final String group_index = mps.groupIndex;
    final String sMeetingRoomOperatorUserIndex = mps.userIndex;

    // 下面的代码是直接启动集群了.
    // 而且如果有老的集群,先关掉老的集群.

    final ECSdk sdk = MainActivity21.sdk;
    binding.logInfo.append("拦截模式下,集群对讲启动了.尝试加入集群. " + group_index + "\n");
    final ProgressDialog show = ProgressDialog.show(getActivity(), "集群对讲", "集群对讲，正在加入中...", false);
    AsyncTask.execute(new Runnable() {
        @Override
        public void run() {
            try {
                // 可能已经有老的集群在启动中，先终止。
                sdk.stopMeeting();
                final int r = sdk.startMeeting(group_index);
                if (r == 0) {
                    TheApp.teamTalkingGroupIdx = group_index;
                    runOnUiThread(new Runnable() {
                        @Override
                        public void run() {
                            binding.logInfo.append("集群" + group_index + "启动." + "\n");
                        }
                    });
                } else {
                    runOnUiThread(new Runnable() {
                        @Override
                        public void run() {
                            binding.logInfo.append("加入集群：" + group_index + "未成功：" + DisplayFilter.translate(r) + "\n");
                        }
                    });
                }
            } finally {
                show.dismiss();
            }
        }
    });
}
```
当不启动拦截模式时,SDK会自动加入集群,并向上层抛出**MeetingStart**事件.
注意,这两个事件只会二选一,不会同时存在.
两个事件的定义分别如下:

MeetingPreStart:
```java
/*
 * 集群启动拦截事件.在拦截模式下,上层可以收到该事件,从而决定是否加入集群.
 */
public class MeetingPreStart {

    public final String groupIndex, userIndex;
}
```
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

当用户加入集群后，其他相关用户会收到用户加入集群的事件，从而可更新集群信息：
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
    public int nReadFlag;   // 是否可听话（已弃用）
    public int nWriteFlag;  // 是否可说话（已弃用）
    public int nModeratorFlag; 
}
```
#### 退出集群
如果正在集群内，那调用ECSdk.stopMeeting()，可以离开集群(注意,集群依然在进行,只是调用者退出了)。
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

## 对讲
一个对讲的过程,称之为一个会话.会话ID表示唯一的一个对讲过程.
```java
 /**
    /**
     * 这里抽象出一个类，表示用户的额外信息。SDK里面并不提供这些信息，这只是上层应用做的抽象。
     */
    public static class UserInfoEx {
        // 下面变量某个为true，表示当前用户正在主叫或被叫
        public boolean asCaller, asCallee;
        /**
         * 会话ID.一个对讲会话对应着一个dialog_idx.如果正在对讲则为非空,并且上面两个值其中一个为true
         */
        public String dialog_idx = "";
    }
```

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

发起对讲成功后,被叫用户会收到对讲申请,具体见下一小节.

###  被叫接收到对讲申请

被动接收到对讲申请时,会收到TalkRequest事件.

```java
@Subscribe
public void onReceivedTalkInvite(final TalkRequest call) 
```

TalkRequest类的成员变量有：

```java
    public boolean bCaller;    //是否是主叫
    public String dialog_index;
    public boolean videoCall;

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

- 当被叫接通后,语音通道建立.这时候SDK会收到TalkBegin事件.该事件内含对讲双方的信息和回话 ID.其定义如下:
```java
public class TalkBegin {
    public final String  dialogIdx;
    public final String  caller;
    public final String  callee;
}
```
根据此事件,可以更新对讲双方的对讲状态.示例代码如下:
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
- 挂断对讲 调用stopTalk函数即可挂断对讲.挂断后,对讲结束.

  ```java
  /**
     * 挂断对讲
    */
  public synchronized void stopTalk() 
  ```
- 当一方挂断对讲后,对讲结束,另一方会收到onTalkRemoved事件,在这里也要更新对讲双方的对讲状态.不再赘述。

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
## 媒体推送过程

媒体推送过程指的是推送端(即运行本SDK的设备)的实时音视频流通过服务器,推送给客户端(播放端)的过程.我们也称媒体推送为媒体会话，媒体推送遵循这样一个过程：

>  发起 --> 启动或暂停 --> 终止

需要注意的是，SDK保证了同一时刻只能存在一个推送会话，即一个会话终止后，才会有下一个会话发起。

### 发起

有两种模式发起一个推送会话，被动推送模式和主动推送模式。

#### 被动推送 

  在APP作为一个推送设备上线后，播放器可以向该设备发起播放视频请求。设备会收到这个请求，然后发起推送。这就属于被动推送。

  当播放端发起请求时，APP会收到StartVideoReq事件。

  ```java
  @Subscribe
  public void onVideoReq(ECSdk.StartVideoReq req) {        //收到视频推送请求。
    // ...
  }
  ```
  APP 可以灵活选择是否启动上传.  ​

#### 主动推送 

   APP可以向服务器请求上传，这属于主动推送
  ```java
  // 第一个参数表示通道号,对于SDK固定填0就可以
  // 第二个参数表示上传原因.目前仅在服务器端做一个日志记录功能
  // 上传成功后,服务器会在未来某个时机发起申请视频的请求.终端掉线重连时,服务器也会再继续申请.除非手动取消上传为止.
  // 用户信息里面里面有个上传状态,可根据该状态来判断某个用户是否正在上传视频.
  final int r = sdk.uploadVideo(0, "主动上传");
  ```
​值得注意的是，请求推送成功后，并不能马上就开始推送。仍然需要等待服务器的上传命令。服务器会在很短的将来向APP再发送上传命令，这时候，APP也会收到`StartVideoReq`。（就像是被动推送模式一样）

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
### 暂停
关闭摄像头预览可停止媒体推送
比如在`CameraActivity`里面如下代码:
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

在没有任何客户端观看，或者取消推送，或者网络等原因导致推送异常等情况下，推送会自动终止。SDK层会释放相关资源；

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
### 声音控制

  SDK内部处理了音频采集、编码等过程，用户可以控制是否推送音频。比如可在按住按键时才推送音频，松开按键暂停推送。很简单，发送一个Event即可实现：

```java
@Override
public boolean onTouch(View v, MotionEvent event) {
  if (event.getAction() == MotionEvent.ACTION_DOWN) {
    bus.post(new AudioAction(true));	// 表示启动音频推送
    binding.pressToTalk.setText("正在说话");
  } else if (event.getAction() == MotionEvent.ACTION_UP || event.getAction() == MotionEvent.ACTION_CANCEL) {
    bus.post(new AudioAction(false));	// 表示暂停音频推送
    binding.pressToTalk.setText("按住说话");
  }
  return true;
}
```
## 请求播放用户视频

DEMO里面A用户播放B的视频的时候,是这样一个过程:
```
协商 --> 播放
```
### 协商
协商就是A向B请求视频的过程,即A用户请求B的视频,B收到提示,B可以选择同意与拒绝并给A应答.

#### 1. A请求B的视频

```java
    private void reqiestVideo(final EC.User_Info info) {
        final ProgressDialog show = ProgressDialog.show(this, getString(R.string.app_name), "请稍候");
        AsyncTask.execute(new Runnable() {
            @Override
            public void run() {
                try {
                    final int r = sdk.requestVideo(info.nIndex, 0, mPreviewVideoDialogIndex);
                    if (r != 0) {
                        runOnUiThread(new Runnable() {
                            @Override
                            public void run() {
                                binding.logInfo.append("请求观看视频失败，错误码：" + r + "\n");
                            }
                        });
                        return;
                    }
                    runOnUiThread(new Runnable() {
                        @Override
                        public void run() {
                            binding.logInfo.append("观看视频请求已发出，等待对方接受\n");
                        }
                    });
                } finally {
                    show.dismiss();
                }
            }
        });
    }
```
#### 2. B收到A的请求,并作出应答:

```java
    /**
     * 收到他人请求观看视频的请求.
     * @param req
     */
    @Subscribe
    public void onVideoRequested(VideoRequested req){
        binding.logInfo.append("收到了" + req.user_index + "的观看视频请求[ "+req.dialog_index+"]。\n");
        // 启动一个新的ACTIVITY,有同意和拒绝两个按钮.分别对应视频接听和视频挂断
        StartVideoActivity.startActivity(getActivity(), req.user_index, req.dialog_index);
    }
```

```java
    // 视频接听
    sdk.answerUserVideo(req.dialogIdx, 0);
    // 视频挂断
    sdk.answerUserVideo(req.dialogIdx, 1);
```


#### 3. A收到B的应答:

当B拒绝A观看视频,这是A做出相关提示即可,并不进行视频播放.
```java
    @Subscribe
    public void onVideoRequestRejected(VideoRequestRejected rejected){
        binding.logInfo.append("用户拒绝您观看视频请求["+rejected.dialog_index+"]." + rejected.code + "\n");
    }
```

当B同意A观看视频
```java
/**
 * 表示请求观看别人视频的时候,对方同意了.
 * @param accepted
 */
@Subscribe
public void onVideoRequestAccepted(VideoRequestAccepted accepted){
    MainActivity21 main = (MainActivity21) getActivity();
    binding.logInfo.append("用户["+main.mRequestVideoUser.szName+"]同意您观看视频请求["+accepted.dialog_index+"]." + "\n");   
}
```

​        **值得注意的是**,这个协商的过程,只是在应用层面进行的,服务器端并不进行实际鉴权,所以协商的过程上不是必需的,也就是说A直接播放B的视频,也可以播放.用户可以根据自己的需求,加上协商,或者不加协商.
### 播放
收到B的同意的应答后,A可以启动一个PlayFragment进行实际的播放了.PlayFragment专门处理视频播放业务.
```java
PlayFragment playFragment = PlayFragment.newInstance(getActivity(), main.mRequestVideoUser.szUserID, 0, accepted.ip, accepted.port, accepted.token);
getActivity().getSupportFragmentManager().beginTransaction().add(android.R.id.content, playFragment).addToBackStack(null).commit();
```
PlayFragment支持一系列设置参数.播放某个用户的视频,需要传入该用户的userID(作为播放的PUID),视频通道索引(一般为0,一个安卓的设备仅支持一个通道).
另外还包括如下的播放参数,可通过Bundle传给PlayFragment.
```java

    /**
     * 1表示使能播放音频，0表示不使能。
     */
    public static final String KEY_INT_AUDIO_ENABLE = "audio-enable";
    /**
     * 允许的延迟时间。网络情况不好时，将该值设大一些，播放效果会更流畅一些，但是会牺牲实时性。
     */
    public static final String KEY_INT_VIDEO_DELAY_US = "video-delay";
    /**
     * streamId 播放的视频流的id
     */
    public static final String KEY_INT_STREAM_ID = "stream-id";

    /**
     * 传输流的模式，TCP或者UDP
     */
    public static final String KEY_INT_TRANSPORT_MODE = "start-stream-transport-mode";

    /**
     * 是否禁止使用硬解码
     */
    public static final String KEY_BOOLEAN_FORBID_HW_ON_VIDEO = "forbid-hw-on-video";
    /**
     * 是否观看视频结束时清屏
     */
    public static final String KEY_BOOLEAN_PUSH_BLANK_BUFFERS_ON_STOP = "push-blank-buffers-on-stop";

```
这些参数以"KEY_TYPE_XXX"形式存在,TYPE为INT表示为int型的参数,STR表示为字符串型参数,BOOLEAN表示未布尔型参数.比如如果只需要播放视频,不播放音频时候,可以这样设置:
```java
        PlayFragment fragment = new PlayFragment();
        Bundle args = new Bundle();
        args.putInt(StreamParam.KEY_INT_AUDIO_ENABLE, enableAudio ? 1:0);    
        fragment.setArguments(args);
```
### 推送
A启动播放后,B会收到视频推送的指令,这时便可启动视频推送，具体参见[视频推送的过程](#视频推送的过程)。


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
## 声音

### 播放声音
ECSDK收到远端发来的声音数据后，会在底层进行播放。同时，sdk也支持将声音回调出来，以便上层处理。

通过注册一个FarendAudioProcess回调来得到声音数据：
```java
        sdk.setFarendAudioProcessor(new AudioIO.FarendAudioProcess() {
            @Override
            public boolean onAudio(short[] pcm, int length, long timestampNano) {
                // 如果返回true,则底层会把这段声音丢弃;
                // 如果返回false,则底层会继续处理这段声音,比如进行播放.

                Log.i(TAG,String.format("收到了远端发来的声音,长度:" + length));
                return false;
            }
        });
```
FarendAudioProcess回调接口的定义如下：
```java
    /**
     * 收到远端音频时的回调.
     * Created by Administrator on 2018/03/01.
     */
    public static interface FarendAudioProcess {
        /**
         * @param pcm
         * @param length
         * @param timestampNano nanoTime        SystemClock.elapsedRealtimeNanos
         * @return true表示底层忽略该端音频,false表示底层处理音频.比如收到对讲声音时进行播放.
         */
        public boolean onAudio(short[] pcm, int length, long timestampNano) ;
    }
```

### 采集声音
ECSDK默认使用设备的MIC来采集声音.sdk默认在一个会话开始时,启动mic采集,在所有会话结束后,停止mic采集.可通过接口:
```
// ECSDK.java
public void setReleaseAudioRecorderWhenOutputAudioDisabled(boolean release) 
```
传入参数`true`来设置在音频输出不使能的情况下,自动释放mic.
这种情况下,在使能音频输出情况,即调用`sdk.enableOutputAudio(true)`(比如当PTT按键按下)时,SDK会启动mic进行采集,反之,即调用`sdk.enableOutputAudio(false)`时,SDK释放MIC.

### 自定义音频输入输出接口
用户可以在全局类中自定义实现静态的音频输入输出接口：
```
    //TheApp.java

    //音频输入接口
    static AbsAudioRecorder absAudioRecorder =  new AbsAudioRecorder() {
        @Override
        public void start() {

        }

        @Override
        public int read(short[] audioData, int offsetInShorts, int sizeInShorts) {

        }

        @Override
        public void release() {

        }
    };

    //音频输出接口
    static AbsAudioTrack absAudioTrack = new AbsAudioTrack() {
        @Override
        public void start() {

        }

        @Override
        public int write(short[] audioData, int offsetInShorts, int sizeInShorts) {
            
        }

        @Override
        public void release() {
           
        }
    };
```
之后可以通过 `sdk.setAudioRecorder(TheApp.absAudioRecorder)` 和 `sdk.setAudioTrack(TheApp.absAudioTrack)` 来使用自己的音频输入方法.
```
public void setAudioTrack(AbsAudioTrack track)

public void setAudioRecorder(AbsAudioRecorder recorder)
```
如果用户没有自定义音频接口，则会使用SDK默认的音频输入输出方法。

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

| 返回码        | 错误码描述                                    | 说明                  |
| :--------- | ---------------------------------------- | ------------------- |
| 10000      | Operating is in progress                 | 应急系统内部出错，请联系网管！     |
| 10001      | Unkown error                             | 通过索引查不到对应的对象        |
| 10002      | Memory allocation error                  | 用户已经在线              |
| 10003      | Unkown frame info                        | Unkown frame info   |
| 10004      | Audio play failed                        | 用户不在线               |
| 10005      | Audio decode failed                      | 用户没有权限访问            |
| 10006      | Sem Error                                | 已经存在                |
| 10007      | Thread error                             | 请求被拒绝               |
| 10008      | Device not support                       | 终端类型不支持             |
| 10009      | User not exists                          | 用户不存在               |
| 10010      | No permission                            | 操作没权限               |
| 10011      | User is busy.                            | 用户正忙                |
| 20001      | User not gotten                          | 未能获取到自己的索引          |
| 20002      | User group not gotten                    | 查询用户分组失败            |
| 20003      | Start meeting failed.maybe already started | 开启集群对讲失败，可能已经在集群对讲了 |
| 20004      | Connection closed                        | 与服务器连接已断开           |
| 20005      | Team talk connection closed              | 集群通道意外断开            |
| -30200     | User is not valid                        | 用户不合法               |
| -30104     | Redirect error                           | 平台返回的重定向失败          |
| -30108     | TCP receive error                        | TCP接收错误             |
| -30109     | TCP send error                           | TCP发送出错             |
| -30110     | Receive data timeout                     | 接收数据超时              |
| -30201     | Unreachable                              | 平台地址不可达             |
| -30202     | Unreachable                              | 平台地址不可达             |
| -30203     | Unreachable                              | 平台地址不可达             |
| -30204     | Unreachable                              | 平台地址不可达             |
| -30251     | Password error                           | 平台返回密码错误            |
| -30252     | PUID is not exists                       | 平台返回PUID不存在         |
| -30253     | PUID is disabled                         | 平台返回PUID被禁用         |
| -30254     | Post body is error                       | 平台返回POST报文格式出错      |
| -30255     | The number of pu is full                 | 平台返回PU接入数已满         |
| -30256     | PUID is invalid                          | 平台返回非法的厂商ID         |
| -30257     | PUID is in use                           | 平台返回PUID已被使用        |
| -30258     | The device ID is already online          | 平台返回DevID已在线        |
| -30259     | EPID's password is error                 | 平台返回厂商密码错误          |
| -104       | Redirect error                           | 平台返回的重定向失败          |
| -108       | TCP receive error                        | TCP接收错误             |
| -109       | TCP send error                           | TCP发送出错             |
| -110       | Receive data timeout                     | 接收数据超时              |
| -201~ -204 | Unreachable                              | 平台地址不可达             |
| -251       | Password error                           | 平台返回密码错误            |
| -252       | PUID is not exists                       | 平台返回PUID不存在         |
| -253       | PUID is disabled                         | 平台返回PUID被禁用         |
| -254       | Post body is error                       | 平台返回POST报文格式出错      |
| -255       | The number of pu is full                 | 平台返回PU接入数已满         |
| -256       | PUID is invalid                          | 平台返回非法的厂商ID         |
| -257       | PUID is in use                           | 平台返回PUID已被使用        |
| -258       | The device ID is already online          | 平台返回DevID已在线        |
| -259       | EPID's password is error                 | 平台返回厂商密码错误          |

