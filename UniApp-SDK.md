## `@huolala-tech/page-spy-uniapp`

该 SDK 目前仅支持 UniApp 小程序，对于 UniApp 编译为 H5 建议使用 @huolala-tech/page-spy-browser。

## 接入



### 1. 安装：
```
npm install @huolala-tech/page-spy-uniapp
// or
yarn add @huolala-tech/page-spy-uniapp
```


### 2. 域名白名单
将 page-spy 服务域名填入小程序的 http、websocket 请求白名单中。注意除了开发环境，小程序强制要求使用 https 和 wss 协议。

`https://your.pagespy.domain`

`wss://your.pagespy.domain`

### 3. 在入口文件中引入 SDK 并实例化：
```js
import PageSpy from '@huolala-tech/page-spy-uniapp';
new PageSpy({
  api: 'your.pagespy.domain',
  // 小程序默认使用 https 和 wss 协议，你可以通过下面的配置来关闭这一行为。 
  // enableSSL: false
})
```

## 配置参数

```ts
const pageSpy = new PageSpy(config?: InitConfig)

interface InitConfig {
  // server 地址域名，必填。
  // 例子："your.pagespy.domain"
  api: string;

  // project 作为信息的一种聚合，可以在调试端房间列表进行搜索
  // 默认值 'default'
  project?: string;

  // title 供用户提供自定义参数，可以用于区分当前调试的客户端
  // 对应的信息显示在每个调试连接面板的「设备id」下方
  // 默认值 '--'
  title?: string;

  // 手动指定 PageSpy 服务的 scheme。
  // 注意小程序除了开发环境外，强制要求使用 https 和 wss 协议，所以：
  //  - （默认）传值 undefined 或者 null：自动转换为 TRUE;
  //  - true：SDK 将通过 ["https://", "wss://"] 访问 PageSpy 服务;
  //  - false：SDK 将通过 ["http://", "ws://"] 访问 PageSpy 服务;
  enableSSL?: boolean | null;

  // 在 release 环境禁用。
  //  - true (Default)：默认仅允许 PageSpy 在开发版 ("develop") 和体验版 ("trial") 使用
  //  - false：允许正式版里开启
  disabledOnProd?: boolean;

  // PageSpy 所有内置插件默认开启，可以按需禁用指定插件。
  disabledPlugins?: (InternalPlugins | string)[];

  // 某些小程序平台例如 mPaaS，钉钉以及老版本的支付宝小程序，他们只支持全局单个 socket 连接，而且由于某些原因我们无法用代码
  // 区分出这些平台，所以我们提供了这个配置项来让你决定。
  // 如果你在开发 mPaaS，钉钉或者其他阿里系小程序，遇到了连接问题，可以将该配置项设为 true。
  // 重要提示：重要提示：重要提示：该字段非必要不使用，否则会有各种问题！
  singletonSocket?: boolean;
}

```


## 常见问题

* mpaas、钉钉小程序打开房间后没有数据:

初始化的时候设置 singletonSocket 为 true




