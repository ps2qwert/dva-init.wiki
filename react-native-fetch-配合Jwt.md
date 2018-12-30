> 在本次项目中我们使用jwt的方式来维护我们的登录态，简单来说就是登录的时候会获取一个短Token和长Token，当短Token失效时使用长Token去直接换取新的短Token,帮助用户重新登录。只有当两个Token都失效时，才需要用户去手动登录。

> 听起来没有什么问题，但是在实现过程发现了比较麻烦的问题，rn并不能像WEB一样直接刷新页面，重新请求获取到数据。这样就会导致一个情况，用来获取数据的接口报告异常去重新获取新的Token了，应该获取的业务数据丢失了，页面显示空白,根本不能通过阶段性测试。临时解决方案是跳转到App首页，不过这并不是最好的解决方案，甚至影响了用户体验。

> 当时也查阅了各方面的资料，发现针对于rn这方面问题几乎没有。对此非常纳闷，感觉这是一个很常见的需求啊。只好自己想办法，首先肯定不能从业务层面下手，因为这样的话要修改的东西太多，最后确定在请求上面fetch上进行进一步的优化。在请求获取业务数据的过程中被重新获取Token这项操作打断了，我只需要在重新获取Token之后重新执行获取业务数据的请求不就可以了嘛。

#### 最终解决方法
> 在checkStatus这个函数中来判断当前token是否失效，我将本次请求数据的内容，和接口地址传了进去
```
/**
 * 请求函数封装.
 *
 * @param  {string} url       想要请求的接口地址
 * @param  {object} [options] 请求携带的参数设置
 */
export const request = (url, options) => {
  const searchStr = obj2String(options.data)
  let initObj = {}
  if (options.method === 'GET') { // 如果是GET请求，拼接url
    url += '?' + searchStr
    initObj = {
      method: options.method,
      headers: {
        "Accept": "application/json",
        "content-type": "application/json",
        'Api-Version': App.Version,
        'App-Version': App.AppVersion,
        'Platform' : Platform.OS == 'android' ? 'android' : 'ios',
        ...options.headers
      },
    }
  } else {
    if(options.hasUrlData != false){
      url += '?' + searchStr
    }
    initObj = {
      method: options.method,
      headers: {
        "Accept": "application/json",
        "content-type": "application/json",
        'Api-Version': App.Version,
        'App-Version': App.AppVersion,
        'Platform' : Platform.OS == 'android' ? 'android' : 'ios',
        ...options.headers
      },
      body: JSON.stringify(options.data),
    }
  }
  const myFetch = fetch(url,initObj)
  return new Promise((resolve, reject) => {
    _fetch(myFetch,10000)
      .then((data)=>checkStatus(data,initObj,url))
      .then(parseJSON)
      .then(data => {
        // console.warn('返回数据',data)
        resolve({ data });
      })
      .catch(err => {
        // console.warn('请求失败',err)
        reject(err)
      });
  })
}
```

> 在这里当需要重新获取Token时候，我重新发起了一个请求去获取新token,并且用这个新token和之前传进来请求体和接口地址。继续之前没有完成的业务请求，将中间过程链接起来。使得页面上能够顺利获取到数据。
```
  if (response.status == 401) {

      isRefreshLogin = true
      // console.warn('------------401 start-----------')
      let Token = await refreshLogin(),
      refreshResponse = await refreshFetch(url,initObj,Token);
      // console.warn('重新请求',refreshResponse)
      return refreshResponse

  }
```
### 总结

> 整个过程会请求三次 第一请求判断是否需要换取Token ——>  如果需要将会执行一直个换取token的请求 ——> 接着用新的token去完成之前没有完成的请求。当然如果在后续的过程中能够发现更好的解决方式，一定虚心学习。 在本次方案中有很多知识点，如fetch，Promise，async/await等等。每一个部分都可以单独写文章，如果后续有时间的话，一定会记录下来。