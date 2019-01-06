### 当前手势API
```
//这个视图是否在触摸开始时想成为响应器
onStartShouldSetPanResponder: (evt, gestureState) => true,
//到现在对这个API解释比较模糊，不过会在onStartShouldSetPanResponder之前调用
onStartShouldSetPanResponderCapture: (evt, gestureState) => true,
//当视图不是响应器时，该指令被在视图上移动的触摸调用：这个视图想“声明”触摸响应吗? 
onMoveShouldSetPanResponder: (evt, gestureState) => true,
//到现在对这个API解释比较模糊，不过会在onMoveShouldSetPanResponder之前调用
onMoveShouldSetPanResponderCapture: (evt, gestureState) => true,
onPanResponderGrant: (evt, gestureState) => {
   // 开始手势操作。给用户一些视觉反馈，让他们知道发生了什么事情！
   // gestureState.{x,y} 现在会被设置为0
},
onPanResponderMove: (evt, gestureState) => {
   // 最近一次的移动距离为gestureState.move{X,Y}

   // 从成为响应者开始时的累计手势移动距离为gestureState.d{x,y}
},
onPanResponderTerminationRequest: (evt, gestureState) => true,
onPanResponderRelease: (evt, gestureState) => {
   // 用户放开了所有的触摸点，且此时视图已经成为了响应者。
   // 一般来说这意味着一个手势操作已经成功完成。
},
onPanResponderTerminate: (evt, gestureState) => {
   // 另一个组件已经成为了新的响应者，所以当前手势将被取消。
},
onShouldBlockNativeResponder: (evt, gestureState) => {
   // 返回一个布尔值，决定当前组件是否应该阻止原生组件成为JS响应者
   // 默认返回true。目前暂时只支持android。
   return true;
},
```

### 执行顺序

1. 如果onStartShouldSetPanResponderCapture为true
```
//点下触发
onStartShouldSetPanResponderCapture
onPanResponderGrant
onShouldBlockNativeResponder
onPanResponderStart
//移动触发
onPanResponderMove
//抬起触发
onPanResponderEnd
onPanResponderRelease
```
2. 如果onStartShouldSetPanResponderCapture为false
```
//点下触发
onStartShouldSetPanResponderCapture
onStartShouldSetPanResponder
onPanResponderGrant
onShouldBlockNativeResponder
onPanResponderStart
//移动触发
onPanResponderMove
//抬起触发
onPanResponderEnd
onPanResponderRelease
```
3. 如果onStartShouldSetPanResponderCapture和onStartShouldSetPanResponder都为false
```
//点下触发
onStartShouldSetPanResponderCapture
onStartShouldSetPanResponder
onMoveShouldSetPanResponderCapture
onPanResponderGrant
onShouldBlockNativeResponder
//移动触发
onPanResponderMove
//抬起触发
onPanResponderEnd
onPanResponderRelease
```
4. 如果onStartShouldSetPanResponderCapture和onStartShouldSetPanResponder和onMoveShouldSetPanResponderCapture都为false
```
//点下触发
onStartShouldSetPanResponderCapture
onStartShouldSetPanResponder
onMoveShouldSetPanResponderCapture
onMoveShouldSetPanResponder
onPanResponderGrant
onShouldBlockNativeResponder
onPanResponderStart
//移动触发
onPanResponderMove
//抬起触发
onPanResponderEnd
onPanResponderRelease
```
5. 如果onStartShouldSetPanResponderCapture和onStartShouldSetPanResponder和onMoveShouldSetPanResponderCapture和onMoveShouldSetPanResponder都为false，将不再触发手势，直到达到某种业务条件，返回true为止
```
//点下触发
onStartShouldSetPanResponderCapture
onStartShouldSetPanResponder
onMoveShouldSetPanResponderCapture
onMoveShouldSetPanResponder
onMoveShouldSetPanResponderCapture
onMoveShouldSetPanResponder
```

> 当前业务主要需要对手势的执行顺序有一定理解，记录下来加深印象，想要了解更加详细的内容可以查看这篇文章[react-native的PanResponder详解研究](https://blog.csdn.net/zramals/article/details/78403508)
