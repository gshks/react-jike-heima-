![1755141756028](image/README/1755141756028.png)

ant Design,scss

![1755143051034](image/README/1755143051034.png)

配置别名路径：

安装craco

登录表单校验模式

失焦：validateTrigger="onBlur"

手机号格式标准：pattern:/^1[3-9]\d{9}$/

登录页面的回调给后端

onFinish回调函数

封装request请求模块

请求拦截器/响应拦截器：

```

// 添加请求拦截器
http.interceptors.request.use((config)=> {
    return config
  }, (error)=> {
    return Promise.reject(error)
})

// 添加响应拦截器
http.interceptors.response.use((response)=> {
    // 2xx 范围内的状态码都会触发该函数。
    // 对响应数据做点什么
    return response.data
  }, (error)=> {
    // 超出 2xx 范围的状态码都会触发该函数。
    // 对响应错误做点什么
    return Promise.reject(error)
})

export { http }
```

登录-redux管理token-编写样板代码

```
npm i react-redux @reduxjs/toolkit
```


实现token 异步获取
