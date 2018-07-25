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
import cn.jpush.reactnativejpush.JPushPackage;
public class MainApplication extends Application implements ReactApplication {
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
}
```
> android/app/src.../MainActivity.java
```
import android.os.Bundle;
import cn.jpush.reactnativejpush.JPushPackage;
import cn.jpush.android.api.JPushInterface;
    @Override
    protected void onCreate(Bundle savedInstanceState ) {
        super.onCreate(savedInstanceState);
        JPushInterface.init(this);
    } 

    @Override
    protected void onPause() {
        super.onPause();
        JPushInterface.onPause(this);
    }

    @Override
    protected void onResume() {
        super.onResume();
        JPushInterface.onResume(this);
    }
```

## View不能直接填写内容
```
<View>fjoiuewoif</View> 这样写会红屏
<View><Text>fjdslf</Text></View> 需要套一层<Text>
```
## TouchableOpacity标签里面只能套一层
```
<TouchableOpacity>
  <View>
    <Text></Text><Image/>
  </View>
</TouchableOpacity>
```
## android下的物理返回键监听
```
constructor(props) {
  super(props);
  this._didFocusSubscription = props.navigation.addListener('didFocus', payload =>
       BackHandler.addEventListener('hardwareBackPress', this.onBackButtonPressAndroid)
  );
}
componentDidMount() {
    this._willBlurSubscription = this.props.navigation.addListener('willBlur', payload =>
        BackHandler.removeEventListener('hardwareBackPress', this.onBackButtonPressAndroid)
    )
}
componentWillUnmount() {
   this._didFocusSubscription && this._didFocusSubscription.remove();
   this._willBlurSubscription && this._willBlurSubscription.remove();
}

    onBackButtonPressAndroid = () => {
        //这里的路由信息是你自己项目中的，通过这个原理，我们还是可以提示一些其他信息，比如表单没填写完整等等
        console.warn(this.props.navigation.state.routeName)
        if (this.props.navigation.state.routeName == "Home") {
            if (this.lastBackPressed && this.lastBackPressed + 2000 >= Date.now()) {
                //最近2秒内按过back键，可以退出应用。
                BackHandler.exitApp()
                return false
            }
            this.lastBackPressed = Date.now();
            toastBottom('再按一次退出应用');
            return true;
        } else {
            return true;
        }
    };
```

## android下modal弹窗显示时，物理返回键无效
> 在onRequestClose方法中通过修改Modal的visible属性为false即可控制其关闭