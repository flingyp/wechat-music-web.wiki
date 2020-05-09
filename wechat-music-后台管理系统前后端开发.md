# wechat-music后台管理系统

+ wechat-music-web 管理系统前端文件夹
  + [vue-admin-template文档](https://panjiachen.github.io/vue-element-admin-site/zh/)
+ wechat-music-koa 管理系统后端文件夹

## 使用Vue-admin-template搭建wechat-music后台管理系统(前端部分)

+ [Github地址](https://github.com/PanJiaChen/vue-admin-template)
  + git clone https://github.com/PanJiaChen/vue-admin-template
  + npm install 建议还是使用 cnpm install
  + npm run dev
+ [Vue-admin-template的官网文档](https://panjiachen.github.io/vue-element-admin-site/zh/)
+ 1. 删除不需要的组件创建blog组件 playlist组件 swiper组件 并且保留404组件 login组件
+ 2. 配置vue-router相应的路由
```js
export const constantRoutes = [
    {
        path: '/',
        redirect: '/playlist/list'
    },

    {
        path: '/login',
        component: () => import('@/views/login/index'),
        hidden: true
    },

    {
        path: '/playlist',
        component: Layout,
        children: [
            {
                path: 'list',
                component: () => import('@/views/playlist/list'),
                meta: { title: '歌单管理', icon: 'table' }
            }
        ]
    },

    {
        path: '/swiper',
        component: Layout,
        children: [
            {
                path: 'swiper',
                component: () => import('@/views/swiper/swiper'),
                meta: { title: '轮播图管理', icon: 'example' }
            }
        ]
    },

    {
        path: '/blog',
        component: Layout,
        children: [
            {
                path: 'blog',
                component: () => import('@/views/blog/blog'),
                meta: { title: '博客管理', icon: 'tree' }
            }
        ]
    },

    {
        path: '/404',
        component: () => import('@/views/404'),
        hidden: true
    },

    // 404 page must be placed at the end !!!
    { path: '*', redirect: '/404', hidden: true }
]
```



## 使用NodeJS的Koa框架搭建后台管理系统（后端部分）

+ `mkdir webchat-music-koa` 创建文件夹
+ `npm init -y` 初始化
+ `npm install koa` 或者 `cnpm install koa`
+ 创建 app.js

### Koa 必修的Hello Word的应用

```js
const Koa = require('koa')
const app = new Koa()

app.use(async ctx => {
    ctx.body = 'hello word'
})

app.listen(3000, () => {
    console.log('服务运行在http://localhost:3000/中')
})
```

## 后端部分请求处理 微信小程序 接口凭证的缓存和更新

> 获取小程序全局唯一后台接口调用凭据（`access_token`）。**调用绝大多数后台接口时都需使用 access_token，开发者需要进行妥善保存**

+ [关于微信小程序调用接口凭证的官方说法](https://developers.weixin.qq.com/miniprogram/dev/api-backend/open-api/access-token/auth.getAccessToken.html)
+ 注： `access_token` 的有效期目前为 **2 个小时**，需定时刷新，重复获取将导致上次获取的 `access_token` 失效
+ 后端发送请求依然还是使用 `request` 、`request-promise`
  + `npm install request`
  + `npm install request-promise`
+ 请求到的接口凭证 的 access_topken 保存在JSON文件中
+ 记录一个坑： 微信小程序接口凭证调用次数是有上限的 一天 200次

```js
const rp = require('request-promise')
const fs = require('fs')
const path = require('path')

const fileName = path.resolve(__dirname, './access_token.json')

const APPID = 'wx8939d6abe6252f2d'
const APPSECRET = 'xxxxxxxxxxx'
const URL = `https://api.weixin.qq.com/cgi-bin/token?grant_type=client_credential&appid=${APPID}&secret=${APPSECRET}`

// 请求 access_token
const updateAccessToken = async () => {
    // 获取到接口凭证是字符串类型
    const resStr = await rp(URL)
    // 转换成 JSON对象
    const res = JSON.parse(resStr)
    // 下面是将请求到的 res 里的 access_token 保持到JSON文件中
    if(res.access_token) {
        fs.writeFileSync(fileName, JSON.stringify({
            access_token: res.access_token,
            createTime: new Date()
        }))
    } else { 
        // 如果因为网络服务器等其他问题没有请求到 res.access_token 则再次调用 updateAccessToken() 
        await updateAccessToken()
    }
}

// 读取 access_token
const getAccessToken = async () => {
    try {
        // 读取 access_token.json 文件的内容  是字符串类型
        const readRes = fs.readFileSync(fileName, 'utf8')
        // 转换成 JSON 对象
        const readObj = JSON.parse(readRes)
        // 文件里的  access_token 创建时间的毫秒数
        const createTime = new Date(readObj.createTime).getTime()
        // 获取当前时间 的毫秒数
        const nowTime = new Date().getTime()
        // 判断 文件里的 access_token 是否已经超过两小时(过期) 如果过期重新 请求 access_token
        if(nowTime - createTime /1000/60/60 >= 2) {
            await updateAccessToken() 
            await getAccessToken()
        }
        return readObj.access_token
    } catch (error) {
       // 异常的捕获 当文件不存在 时 try 里的读取文件操作会报错 这时候会到 catch 里  
       // 然后调用 updateAccessToken() 方法  再去读取 getAccessToken()
        await updateAccessToken() 
        await getAccessToken()
    }
}

// access_token` 的有效期目前为 **2 个小时**，需定时刷新，重复获取将导致上次获取的 `access_token` 失效 
// 所以要设置个定时器  每过一定的时间(2个小时但提前五分钟)去 请求 access_token
setInterval(async () => {
    await updateAccessToken()
}, (7200 - 300) * 1000);

module.exports = getAccessToken
```

```js
// path.resolve() 方法将路径或路径片段的序列解析为绝对路径。
// Node.js 中，__dirname 总是指向被执行 js 文件的绝对路径 所以当你文件所在位置是 /d1/d2/myscript.js 它的值就是 /d1/d2
const fileName = path.resolve(__dirname, './access_token.json')

// 官方：http://nodejs.cn/api/fs.html#fs_fs_writefilesync_file_data_options 
fs.writeFileSync(fileName, JSON.stringify({
    access_token: res.access_token,
    createTime: new Date()
}))

// 官方：http://nodejs.cn/api/fs.html#fs_fs_readfilesync_path_options
const readRes = fs.readFileSync(fileName, 'utf8')

// try {} catch{} 语法
try{
    
} catch {
    
}
```

## HTTP API 触发云函数获取歌单列表

+ 在wechat-music-koa 管理系统后端 中需要用到 `koa-router` 来管理路由
  + `npm install koa-router`
+ 关于如何通过 `koa-router` 来管理多路由可以参考这篇文章
  + https://www.jianshu.com/p/642956ee43f3

```js
// 在 app.js中管理路由
const Koa = require('koa')
const app = new Koa()
const Router = require('koa-router')
const router = new Router()

const playlist = require('./controller/playlist.js') 
router.use('/playlist', playlist.routes())

app.use(router.routes())
app.use(router.allowedMethods())

app.use(async ctx => {
    ctx.body = 'hello word'
})

app.listen(3000, () => {
    console.log('服务运行在http://localhost:3000/中')
})
```

```js
// 在 playlist.js 请求 云函数 music 路由的 playlist 数据
const Router = require('koa-router')
const router = new Router()
const getAccessToken = require('../utils/getAccessToken.js')
const ENV = 'test-4z53i'   // 云开发环境ID
const rp = require('request-promise')

router.get('/list', async(ctx,next) => {
    const access_token = await getAccessToken()  // 接口凭证
    const url = `https://api.weixin.qq.com/tcb/invokecloudfunction?access_token=${access_token}&env=${ENV}&name=music`
    const options = {
        method: 'POST',
        uri: url,
        body: {
            $url: 'playlist',
            start: 0,
            count: 50
        },
        json: true // Automatically stringifies the body to JSON
    };
    
    ctx.body = await rp(options)
        .then(res => {
            return JSON.parse(res.resp_data).data
        })
        .catch(function (err) {
            return err
        });
})

module.exports = router
```

## 管理系统前端部分 歌单列表数据显示 和 前后端跨域问题的解决

1. 前端部分 向 后端部分获取数据

+ 前端部分数据获取 必须在 后端中

```js
ctx.body = {
    data,
    code: 20000  //  Vue-admin-template 模板要求
}
```

2. 解决跨域问题

```js
// 在后端部分  
// npm install koa2-cors  并且在app.js配置如下代码 

const cors = require('koa2-cors')
// 跨域
app.use(cors({
    origin: ['http://localhost:9528'], // 允许谁跨域
    credentials: true
}))
```

3. 后端部分Koa2 获取前端部分的请求参数的获取

```js
// 通过 ctx.request.query 来获取请求参数的值  是一个对象
const query = ctx.request.query
const res = await callCloudFn(ctx, 'music', {
    $url: 'playlist',
    start: parseInt(query.start),
    count: parseInt(query.count)
})
```

4. scroll.js函数 封装

```js
const scroll = {
    isEnd: false,
    start(callback) {
        let timer = null
        callback && window.addEventListener('scroll', () => {
            if (timer) {
                clearTimeout(timer)
            }
            // 函数防抖
            timer = setTimeout(() => {
                // 浏览器向上滚动的高度
                const scrollTop = document.documentElement.scrollTop || document.body.scrollTop
                // 文档的真实高度
                const scrollHeight = document.documentElement.scrollHeight
                // 浏览器窗口（文档）的可视高度,就是肉眼可见的那部分全屏高度
                const clientHeight = document.documentElement.clientHeight
                if (!this.isEnd && scrollHeight == scrollTop + clientHeight) {
                    window.scrollTo(0, scrollTop - 100)
                    // 请求数据
                    callback()
                }
            }, 300)
        })
    },
    // 当有需求是触底不执行 callback()时 则执行 scroll.end()
    end() {
        this.isEnd = true
    }
}

export default scroll
// 当页面触底时  scrollHeight  == scrollTop + clientHeight
// 当页面 滚动到底部时 执行 callback()。 当isEnd 为 true 时 不允许执行 callback()。
// 在此项目中 当用户滚动到页面最底部时 再去后端部分请求数据， 当滚动到页面最底部后,后端已经没有数据给前端部分了则调用 scroll.end()停止向后端获取数据
```

## HTTP API 调用云数据库实现歌单数据更新

+ [关于HTTP API调用云数据库]([https://developers.weixin.qq.com/miniprogram/dev/wxcloud/reference-http-api/database/#%E6%95%B0%E6%8D%AE%E5%BA%93](https://developers.weixin.qq.com/miniprogram/dev/wxcloud/reference-http-api/database/#数据库))

1. koa 如何获取 POST 请求参数

```js
// 1. 安装 koa-body  npm install koa-body
// 2. 在 后端部分app.js配置相应的代码
const koaBody = require('koa-body')

// 接收POST参数
app.use(koaBody({
    multipart: true,
}))

// 3. 获取POST请求参数
// 通过 ctx.request.body 就可以获取请求参数 
```

+ 但是在项目中我遇见了一个坑：当前端部分采用POST携带参数请求后端 POST类型的/playlist/updatePlaylist 时，前端部分不会获取到数据 而是报一个 `Request failed with status code 405` 405状态码的错误。
+ 原因应该都了解一点，不行网上搜一搜
+ 所以我还是统一采用了GET请求方式

```js
// 前端部分
export function update(params) {
    return request({
        params,
        url: `${baseURL}/playlist/updatePlaylist`,
        method: 'get',
    })
}
// 后端部分
router.get('/updatePlaylist', async (ctx, next) => {
    const params = ctx.request.query
    const query = `
        db.collection('playlist').doc('${params._id}').update({
            data: {
                name: '${params.name}',
                copywriter: '${params.copywriter}'
            }
        })
    `
    const res = await callCloudDB(ctx, 'databaseupdate', query)
    ctx.body = {
        code: 20000,
        data: res
    }
})
```

2. 前端部分点击更新的代码

```js
onSubmit() {
    // 更新数据
    // this.playlist 就是更新后的数据
    update(this.playlist).then((res) => {
        if(res.data.modified > 0) {
            this.$message({
                message: '更新成功',
                type: 'success'
            })
        } else {
            this.$message.error('更新失败')
        }
        // 返回管理歌单页面
        this.$router.push('/playlist/list')
    })
},
```

## HTTP API 调用云数据库实现歌单删除

1. 当点击歌单删除按钮时

```js
onDel(row) {
    this.delDialogVisible = true // 显示删除对话框
    this.info.id = row._id   // 保存 被删除项的_id值
},
```

2. 当点击对话框里的确定按钮时

```js
doDel() {
    del({id: this.info.id}).then((res) => {
        this.delDialogVisible = false // 隐藏对话框
        if(res.data.deleted > 0) {
            this.playlist = []   // 清空歌单列表数据
            this.getList()   // 重新获取数据
            this.$message({
                message: '删除成功',
                type: 'success'
            })
        } else {
            this.$message.error('删除失败')
        }
    })
},
// del 向后端发起请求     params = {id: this.info.id}
export function del(params) {
    return request({
        params,
        url: `${baseURL}/playlist/del`,
        method: 'get'
    })
}
```

3. 后端向云数据库发送删除请求

```js
router.get('/del', async (ctx,next) => {
    const params = ctx.request.query
    const query = `db.collection('playlist').doc('${params.id}').remove()`
    const res = await callCloudDB(ctx, 'databasedelete', query)
    ctx.body = {
        code: 20000,
        data: res
    }
})
```



## HTTP API 调用云存储下载文件展示轮播图

1. 前端部分

```js
// 在 created 调用 this.getList()
getList() {
    this.loading = true
    fetchList().then((res) => {
        console.log(res)
        this.swiperList = res.data
        this.loading = false
    })
},
// fetchList()
import request from '@/utils/request'
const baseURL = 'http://localhost:3000'

export function fetchList() {
    return request({
        url: `${baseURL}/swiper/list`,
        method: 'get'
    })
}
```

2. 后端部分

```js
// 首先： 后端部分向云数据库swiper集合查找图片的fileid
// 然后:  拿到fileid在调用HTTP API 去获取文件下载链接 
	// 关于 获取文件下载链接： https://developers.weixin.qq.com/miniprogram/dev/wxcloud/reference-http-api/storage/batchDownloadFile.html

router.get('/list', async (ctx, next) => {
    // 1. 去云数据库中swiper集合查找图片的fileid
    const query = `db.collection('swiper').get()`
    const res = await callCloudDB(ctx, 'databasequery', query)
    // console.log(res)
    // 2. 调用 文件下载链接接口 batchDownloadFile
    let fileList = []
    const data = res.data
    for(let i=0, len=data.length; i<len; i++) {
        fileList.push({
            fileid: JSON.parse(data[i]).fileid,
            max_age: 7200
        })
    }
    const dlRes = await cloudStorage.download(ctx, fileList)
    // console.log(dlRes)
    let returnData = []
    for(let i=0, len=dlRes.file_list.length; i<len; i++) {
        returnData.push({
            download_url: dlRes.file_list[i].download_url,
            fileid: dlRes.file_list[i].fileid,
            _id: JSON.parse(data[i])._id
        })
    }

    ctx.body = {
        code: 20000,
        data: returnData
    }
})
```

```js
// 关于  获取文件下载链接 封装了个模块的  cloudStorage
const getAccessToken = require('./getAccessToken.js')
const rp = require('request-promise')

const cloudStorage = {
    async download(ctx, fileList) {
        const ACCESS_TOKEN = await getAccessToken()
        const options = {
            method: 'POST',
            uri: `https://api.weixin.qq.com/tcb/batchdownloadfile?access_token=${ACCESS_TOKEN}`,
            body: {
                env: ctx.state.env,
                file_list: fileList
            },
            json: true
        }

        return await rp(options)
            .then((res) => {
                return res
            })
            .catch((err) => {
                console.log(err)
            })
    }
}

module.exports = cloudStorage
```

## **HTTP API调用云存储上传文件并保存云数据库**

```js
// 上传文件 要上传两个地方 1. 上传云数据库swiper集合中 2. 上传云存储中
```

1. 前端部分

```js
// 当点击 点击上传 按钮时 向后端部分 /swiper/upload 发起请求

// 图片上传成功后执行的
uploadSuccess(res) {
    if(res.id_list.length > 0) {
        this.$message({
            message: '上传成功',
            type: 'success'
        })
        this.swiperList = []
        this.getList()
    }
},
```

2. 后端部分

+ 关于图片上传的步骤 参考文档
  +  获取文件上传链接： https://developers.weixin.qq.com/miniprogram/dev/wxcloud/reference-http-api/storage/uploadFile.html
+ 1. 获取请求地址 
+ 2. 根据请求地址上传云存储中

```js
// 后端接收到请求
router.post('/upload', async (ctx,next) => {
    // 是将上传图片 上传到云存储中
   const fileid = await cloudStorage.upload(ctx)
    // console.log(fileid)
   // 把上传的图片的fileid再存储到数据库swiper中
   const query = `
        db.collection('swiper').add({
            data: {
                fileid: '${fileid}'
            }
        })
   `
    const res = await callCloudDB(ctx, 'databaseadd', query)

    ctx.body = {
        code: 20000,
        id_list: res.id_list
    }
})

// await cloudStorage.upload(ctx) 函数
async upload(ctx) {
    // 1. 请求图片地址 
    const file = ctx.request.files.file
    const path = `swiper/${Date.now()}-${Math.random()}-${file.name}`
    const ACCESS_TOKEN = await getAccessToken()
    const options = {
        method: 'POST',
        uri: `https://api.weixin.qq.com/tcb/uploadfile?access_token=${ACCESS_TOKEN}`,
        body: {
            path,
            env: ctx.state.env
        },
        json: true
    }

    const info = await rp(options)
    .then((res) => {
        return res
    })
    .catch((err) => {
        console.log(err)
    })

    // console.log(info)
    // 2. 上传图片到云存储中
    const params = {
        method: 'POST',
        headers: {
            'content-type': 'multipart/form-data'
        },
        uri: info.url,
        formData: {
            key: path,
            Signature: info.authorization,
            'x-cos-security-token': info.token,
            'x-cos-meta-fileid': info.cos_file_id,
            file: fs.createReadStream(file.path)
        },
        json: true
    }
    // 注： 这里上传到云存储中后没有返回值
    await rp(params)
    // 所以我们返回图片的 file_id 下一步吧图片 file_id 存储到 数据库中
    return info.file_id
}
```

##  **HTTP API调用云存储删除文件**

```js
// 要删除 数据库的内容  还有 删除云存储的内容
```

1. 前端部分

```js
// 弹出对话框
onDel(row) {
    this.swiper = row
    this.delDialogVisible = true
},
// 点击确认删除
doDel() {
    this.loading = true
    this.delDialogVisible = false
    del(this.swiper).then((res) => {
        console.log(res)
        this.$message({
            message: '删除成功',
            type: 'success'
        })
        this.loading = false
        this.getList()
    })
}
```

2. 后端部分 接收到请求 就去数据库和 云存储中删除数据

+ 关于云存储删除文件 参考官方文档：https://developers.weixin.qq.com/miniprogram/dev/wxcloud/reference-http-api/storage/batchDeleteFile.html
+ 关于数据库删除记录 参考官方文档： https://developers.weixin.qq.com/miniprogram/dev/wxcloud/reference-http-api/database/databaseDelete.html

```js
router.get('/del', async (ctx, next) => {
    const params = ctx.request.query
    // 删除云数据库内容 根据图片的 _id 删除
    const query = `db.collection('swiper').doc('${params._id}').remove()`
    const delDBRes = await callCloudDB(ctx, 'databasedelete', query)
    // 删除云存储内容
    const delStorageRes = await cloudStorage.delete(ctx, [params.fileid])

    ctx.body = {
        code: 20000,
        data: {
            delDBRes,
            delStorageRes
        }
    }
})
// 删除云存储的函数
async delete(ctx, fileid_list) {
    const ACCESS_TOKEN = await getAccessToken()
    const options = {
        method: 'POST',
        uri: `https://api.weixin.qq.com/tcb/batchdeletefile?access_token=${ACCESS_TOKEN}`,
        body: { 
            env: ctx.state.env,
            file_id: fileid_list,
        },
        json: true
    }

    return await rp(options)
        .then((res) => {
        return res
    })
        .catch((err) => {
        console.log(err)
    })
}
```

## HTTP API 实现博客列表读取和删除功能

1. 前端部分博客数据的展示

```js
getList() {
    this.loading = true
    fetchList({
        start: this.blogList.length,
        count: this.count
    }).then((res) => {
        // console.log(res)
        const data = res.data
        let _blogList = []
        for(let i=0, len=data.length; i<len; i++) {
            _blogList.push(JSON.parse(data[i]))
        }
        this.blogList = this.blogList.concat(_blogList)
        if(_blogList.length < this.count) {
            scroll.end()
        }
        this.loading = false
        // console.log(_blogList)
    })
},
```

2. 后端部分博客数据

```js
router.get('/list', async (ctx,next) => {
    const params = ctx.request.query
    const query = `
        db.collection('blog').skip(${params.start}).limit(${params.count}).orderBy('createTime', 'desc').get()
    `
    const res = await callCloudDB(ctx, 'databasequery', query)
    ctx.body = {
        code: 20000,
        data: res.data
    }
})
```

3. 删除功能

```js
// 前端部分
// 点击删除按钮
onDel(row) {
    this.blog = row
    this.delDialogVisible = true
},
// 确认删除
doDel() {
    this.delDialogVisible = false
    this.loading = true
    del(this.blog).then((res) => {
        // console.log(res)
        if(res.data.delBlogRes.deleted>0) {
            this.blogList = []
            this.getList()
            this.$message({
                message: '删除成功',
                type: 'success'
            })
            this.loading = false
        }
    })
},
```

```js
// 后端部分
router.post('/del', async (ctx, next) =>{
    const params = ctx.request.body
    // console.log(params)
    // 删除数据库 blog集合
    const queryBlog = `db.collection('blog').doc('${params._id}').remove()`
    const delBlogRes = await callCloudDB(ctx, 'databasedelete', queryBlog)
    // 删除数据库 blog-comment 集合
    const queryComment = `db.collection('blog-comment').where({
        blogId: '${params._id}'
    }).remove()`
    const delCommentRes = await callCloudDB(ctx, 'databasedelete', queryComment)
    // 删除数据库 blog云存储的图片
    const delStorageRes = await cloudStorage.delete(ctx, params.img)
    ctx.body = {
        code: 20000,
        data: {
            delBlogRes,
            delCommentRes,
            delStorageRes,
        }
    }
})
```




