# JUAN Simple SDK for iOS（SDK说明）

[TOC]

## 一. Engineering configuration (工程配置说明)
Project general-deployment Info only check Portrait and do not check the rest (工程General-Deployment Info 只勾选Portrait其余不要勾选)
1.Import all contents in JA folder (导入JA文件夹内所有内容)
2.In the Build Settings of the Project, add '-objc' in the Other Linker Flags parameter
! [project_objc] (project_objc. PNG)  (配置Project的Build Settings里，Other Linker Flags参数里添加`-ObjC`
   ![project_objc](project_objc.png))
3. Import system dependency libraries (导入系统依赖库)：
   1. libz.tbd
   2. libiconv.tbd
   3. libc++.tbd
   4. libbz2.tbd
   5. CoreMotion.framework
   6. AVFoundation.framework
   7. VideoToolbox.framework
   8. OpenGLES.framework
   9. OpenAL.framework
   
   
   
## 二. Modify the history (修改历史)
   2019-5-8
   New request device state (online/offline state)
   新增请求设备状态（在线/离线状态）
   We need to import AFNetworking framework, and the configuration file info.plist should be set to YES
   需要导入AFNetworking框架，配置文件Info.plist增加Allow Arbitrary Loads，设为YES


  2019-8-15
  Support for multiple languages
  支持多语言
  Support new languages key
  支持新增多语言key
  1.Add the corresponding "key" and "value" in JACalendar. Strings (language file)
  在JACalendar.strings（语言文件）添加对应的“key”和"value"
  2. Import the header file # import "JASettingLanguagesManager. h"
  导入头文件 #import "JASettingLanguagesManager.h"
  3.demo ： JA_SETTINGLANGUAGES_STR(@"key")
  
  2019-8-16
  Add the interface callback interface of modification setting information to get the modified content of the user
  增加修改设置信息界面回调接口，获取用户修改后的内容
  ///demo
  Click the "save" button to call back
  点击“保存”按钮 回调
  #pragma mark - JANVRSettingsViewControllerButtonClickDelegate
  - (void)JANVRSettingsViewControllerSaveButtonClickWithDeviceID:(NSString *)deviceID withDeviceName:(NSString *)deviceName withUserName:(NSString *)userName withPasswird:(NSString *)password {
  NSLog(@"deviceID=%@,deviceName=%@,userName=%@,password=%@",deviceID, deviceName,userName,password);
  }
  
    2019-9-5
    The new UI
    新UI
    1.Added playback interface to transfer time and channel number
    增加回放接口，可传时间和通道号
    2. Support IP+ port connection
    支持 IP+端口 连接
    3. Support NVR & IPC & panoramic device preview and playback
    支持NVR & IPC & 全景设备预览和回放
    4. Support IPC distribution network interface, after the successful distribution network IPC DevID back to upper managementk
    支持IPC配网接口，配网成功后将IPC DevID 返回给上层管理

 
 
 
 ## 三. How to use Simple SDK (SDK API)
 
 /**
 Screenshot results, click the screenshot button to trigger
 截图结果, 点击截图按钮会触发
 
 @param channel 通道号
 @param image 截到的图片对象
 @param compltion 回调结果Block
 */
 - (void)screenShotWithChannel:(NSInteger)channel
 Image:(UIImage *)image
 Compltion:(void(^)(BOOL success))compltion;
 
 /**
 Recording, triggered when the start recording button is clicked
 录像, 点击开始录像按钮时会触发
 
 @param channel 通道号
 @return 录像保存路径
 */
 - (NSString *)startRecordWithChannel:(NSInteger)channel;
 
 /**
 Video result, triggered when the end video button is clicked
 录像结果, 点击结束录像按钮时会触发
 
 @param compltion 回调结果Block
 */
 - (void)stopRecordWithCompletion:(void(^)(BOOL success))compltion;
 
 /**
 Get the first frame of the video (can be used to make a thumbnail display)
 获取录像的第一帧图片（可用于做略缩图显示）
 image :获取到的图片
 channel : 那个通道的图片
 */
 - (void)getVideoFirstImage:(UIImage *)image WithChannel:(NSInteger)channel;
 
 /**
 Playback interface, can transfer time and channel number
 回放接口，可传时间和通道号
 time : 开始播放时间戳
 channel : 通道号
 */
 - (void)playbackWithStartTime:(NSInteger)time Channel:(NSInteger)channel;
 
 
 /**
 Go to the device Settings page
 去向设备设置页面
 */
 - (void)toSetDevice;
