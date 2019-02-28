# react-native 分包问题

> 当项目上线时遇到一个严重的问题，就是不兼容android4.0以上5.0以下的机型。最后了解到时因为函数超过65536，导致包过大。单个DEX文件可被引用的方法总数被限制为65536。通常APK包含一个classes.dex文件，因此Android应用的方法总数不能超过这个数量，这包括Android框架、类库和你自己开发的代码。这时就需要用MultiDex将一个DEX文件分拆成多个DEX文件解决。

> 找到android/app/src/main/java/com/demo/MainApplication.java目录下

```
import android.content.Context;
import android.support.multidex.MultiDex;

  @Override
  protected void attachBaseContext(Context base) {
      super.attachBaseContext(base);

      MultiDex.install(this);
  }
```

> android/app/build.gradle
```
dependencies{
 compile 'com.android.support:multidex:1.0.1'
}
```