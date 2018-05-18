## android集成极光推送
`npm install jcore-react-native --save`

`npm install jpush-react-native --save`

`react-native link`
>如果已经链接过其他第三方库的话，要附加当前库名，如：react-native link jcore-react-native.
不然会重复链接其他的库，会报错。
再输入极光那边的appkey
如果还有问题，请检查一下文件
### 检查
> android/app/build.gradle
```
android {
    ...
    defaultConfig {
        applicationId "com.pushdemo" // 此处改成你在极光官网上申请应用时填写的包名
        ...
        manifestPlaceholders = [
                JPUSH_APPKEY: "d4ee2375846bc30fa51334f5",   //在此替换你的APPKey
                APP_CHANNEL: "developer-default"        //应用渠道号
        ]
    }
    dependencies {
     ...
     compile project(‘:jpush-react-native‘)
     compile project(‘:jcore-react-native‘)
     ...
    }
}
```
> android/settings.gradle
```
include ‘:app‘, ‘:jpush-react-native‘, ‘:jcore-react-native‘
project(‘:jpush-react-native‘).projectDir = new File(rootProject.projectDir, ‘../node_modules/jpush-react-native/android‘)
project(‘:jcore-react-native‘).projectDir = new File(rootProject.projectDir, ‘../node_modules/jcore-react-native/android‘)
```
> android/app/src.../MainApplication.java
```
    private boolean SHUTDOWN_TOAST = false;
    private boolean SHUTDOWN_LOG = false;

    private final ReactNativeHost mReactNativeHost = new ReactNativeHost(this) {

        @Override
        protected boolean getUseDeveloperSupport() {
            return BuildConfig.DEBUG;
        }


        @Override
        protected List<ReactPackage> getPackages() {
            return Arrays.<ReactPackage>asList(
                    new MainReactPackage(),
                    //加入 JPushPackage
                    new JPushPackage(SHUTDOWN_TOAST, SHUTDOWN_LOG)
            );
        }
    };
```