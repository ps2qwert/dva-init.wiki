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

## ReactNative 中使用Mobx
> 因为本项目中需要向下深度传递参数，所以我这里使用了mobx进行了统一的状态管理。虽然可以使用react-navigation进行路由跳转来携带参数，不过无疑是比较麻烦的。

> 一开始我在引入mobx遇到了很多问题，不过最大的问题莫过于红屏，最后在github中找到了解决方案，在react-native:0.54中要使用**mobx:3.6.2**和**mobx-react:4.4.3**,不能安装最新版本。

#### 安装
1. 安装依赖
```
npm i mobx@3.6.2 mobx-react@4.4.3 --save
npm i babel-plugin-transform-decorators-legacy babel-preset-react-native-stage-0 --save-dev
```
2. 打开 .babelrc 没有就创建一个，配置 babel 插件:
```
{
 'presets': ['react-native'],
 'plugins': ['transform-decorators-legacy']
}
```
在vscode中使用装饰器语法会报错，解决方法：
```
// 找到 首选项 > 设置 > 工作区设置;
{
  "javascript.implicitProjectConfig.experimentalDecorators": true
}
```

## 使用小于1的细边框线
```
boderWidth:StyleSheet.hairlineWidth
```

## 文本超出显示省略号
```
<Text numberOfLines={1}>quwioeuoueqoiueoqwiueioqw</Text>
```

## 使用DeviceEventEmitter做事件监听
> 做app项目中遇到很常见的一个功能，在其他页面操作完以后回到tabbar页面数据需要刷新。
```
// 发起通知
DeviceEventEmitter.emit('left')
// 接受通知
this.deEmitter = DeviceEventEmitter.addListener('left', (a) => {
    alert('收到通知：' + a);
});
```
> 使用后别忘记卸载，不然会重复订阅，造成内存泄漏
```
this.deEmitter && this.deEmitter.remove();
```
## ios下TextInput不能输入中文
> 解决方案在shouldComponentUpdate生命周期下写，强制让render进行变化
```
  shouldComponentUpdate(nextProps) {
    const { value, defaultValue } = this.props;
    return Platform.OS !== 'ios'
    || (value === nextProps.value && !nextProps.defaultValue)
    || (defaultValue === nextProps.defaultValue && !nextProps.value);
  }
```

## 自定义隐藏键盘
```
import { Keyboard } from 'react-native'
 
Keyboard.dismiss()
```

## 使用FlatList加载列表数据
> 在开发过程中相信大家对列表数据的加载是一定会遇到的。本次项目也是运用比较多的组件，在这里把组件中用的比较多的Props都一一列出来。
1. **renderItem** 渲染列表dom
2. **data**  FlatList数据源目前仅支持数组
3. **ListEmptyComponent** 用来放缺省图的属性
4. **extraData** 
5. **keyExtractor** 生成列表key值
6. **onEndReached** 触底用来加载下一页数据的时候调用
7. **onRefresh** 下拉刷新
8. **refreshing** 在等待加载新数据时将此属性设为 true，列表就会显示出一个正在加载的符号

## oppo部分机型键盘弹不出来的问题
> 在开发过程中发现一个难缠的bug，就是在oppo部分机型中，从路由A跳到路由B，再返回路由A的时候，触摸inputText框，键盘有概率弹不出来，最终发现解决办法是，新建一个Modal组件，将其显示后再隐藏，可以解决键盘弹不出来的问题

## ScrollView滑动不灵敏的问题
> 开发过程中发现ScrollView滑动不灵敏，一开始没有找到问题，最后发现可以在子级套一层TouchableOpacity
```
<ScrollView>
  <TouchableOpacity>
  </TouchableOpacity>
</ScrollView>                                                                                                                                                                                                                                                                                                                      
```

## 字体大小禁止跟随系统大小缩放

> 在android方法可以打开React-native 项目 中 android 文件=>进入到 app 目录> src >main >java > 包名 >MainActivity.java 文件中 头文件中加入
```
import android.content.res.Configuration;
import android.content.res.Resources; 这两个文件
@Override
public Resources getResources() {
 Resources res = super.getResources();
 Configuration config=new Configuration();
 config.setToDefaults();
 res.updateConfiguration(config,res.getDisplayMetrics() );
 return res;
}
```
> 也可以直接修改源码找到Libraries/Components/TextInput/TextInput.js和Text/Text.js
```
将allowFontScaling改为false
```