## 创建
方式一：命令：flutter create --template=plugin --platforms=android,ios flutter_plugin_demo
方式二：android studio 创建项目 -> project type 选择plugin

android代码开发：
1.打开example/android，开发库代码

ios代码开发：
1.cd example/ios  # 进入 iOS 项目目录
2.pod install    # 安装 Flutter 和插件依赖
3.open example/ios/Runner.xcworkspace
4.选中项目根目录 → ​​Build Settings​​ → ​​Framework Search Paths​
  "$(PROJECT_DIR)/Flutter/Release"  # Release 模式
  "$(PROJECT_DIR)/Flutter/Debug"    # Debug 模式
5.开发：在左侧项目导航栏中，展开Pods > Development Pods，找到你的库名（如your_plugin）
       直接修改其中的iOS原生代码（如ios/Classes/下的文件）：
        Development Pods/
          └── your_plugin/
              └── ios/
                  └── .symlinks/plugins/ble/ios/Classes/
                      ├── YourPlugin.h
                      └── YourPlugin.m
6.安装不了时：General -> VPN & Device Management, then select your Developer App certificate to trust it.
7.运行报错：
cd example/    # 进入 example 目录
flutter clean  # 清理缓存
flutter pub get # 重新获取依赖
cd ios
pod deintegrate      # 清除旧 Pod 依赖
rm Podfile.lock       # 删除锁定文件
pod install --repo-update

## 通讯（例子）

class FlutterPluginDemo {
  static const MethodChannel _channel = 
      MethodChannel('flutter_plugin_demo'); // Channel ID需与原生端一致[2,6](@ref)

  static Future<String> getPlatformVersion() async {
    return await _channel.invokeMethod('getPlatformVersion');
  }
}

public class FlutterPluginDemoPlugin implements MethodCallHandler {
  @Override
  public void onMethodCall(MethodCall call, Result result) {
    if (call.method.equals("getPlatformVersion")) {
      result.success("Android " + Build.VERSION.RELEASE); // 返回Android版本[2](@ref)
    } else {
      result.notImplemented();
    }
  }
}

@implementation FlutterPluginDemoPlugin
- (void)handleMethodCall:(FlutterMethodCall*)call result:(FlutterResult)result {
  if ([call.method isEqualToString:@"getPlatformVersion"]) {
    result([@"iOS " stringByAppendingString:[[UIDevice currentDevice] systemVersion]]);
  } else {
    result(FlutterMethodNotImplemented);
  }
}
@end

使用
// example/lib/main.dart
FutureBuilder<String>(
  future: FlutterPluginDemo.getPlatformVersion(),
  builder: (context, snapshot) {
    return Text(snapshot.data ?? 'Loading...');
  },
)



FOUNDATION_EXPORT double blelightVersionNumber;
FOUNDATION_EXPORT const unsigned char blelightVersionString[];
