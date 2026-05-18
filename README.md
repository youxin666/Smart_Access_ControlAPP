# 多功能家庭门禁系统

基于 Vue 2 / uni-app 开发的 Android 智能门禁配套 App，用于连接 OneNET 物联网平台并控制家庭门禁设备。

## 功能

- 查看门禁设备在线状态
- 展示人脸、IC 卡、指纹数量
- 生成并下发临时密码
- 查看和修改管理员密码、门禁密码
- 一键远程开门
- 通过 OneNET API 查询设备属性并下发控制指令

## 技术栈

- Vue 2
- uni-app
- HBuilderX
- OneNET 物联网平台 API
- ThorUI 键盘输入组件

## 项目结构

```text
.
├── pages/index/index.vue      # 主页面和门禁控制逻辑
├── components/                # 键盘等公共组件
├── static/                    # 图标和静态资源
├── key.js                     # OneNET token 生成工具
├── config.js                  # OneNET 示例配置
├── manifest.json              # uni-app 应用配置
└── pages.json                 # 页面路由配置
```

## 配置说明

开源版本已移除真实 OneNET 鉴权信息。运行前请在 `config.js` 中替换为自己的设备参数：

```js
const onenetConfig = {
  authorKey: 'YOUR_ONENET_AUTHOR_KEY',
  version: '2022-05-01',
  userId: 'YOUR_ONENET_USER_ID',
  productId: 'YOUR_ONENET_PRODUCT_ID',
  deviceName: 'YOUR_ONENET_DEVICE_NAME'
}
```

## 运行方式

1. 使用 HBuilderX 打开本项目目录。
2. 在 `config.js` 中填写自己的 OneNET 配置。
3. 运行到 Android 真机或模拟器。
4. 如需发布 APK，可通过 HBuilderX 云打包或本地打包完成。

## 说明

本项目用于智能门禁课程设计/原型验证，展示移动端 App 与物联网云平台、门禁硬件之间的基础联调流程。正式生产环境建议将鉴权密钥放到后端服务中统一管理，避免在客户端暴露。
