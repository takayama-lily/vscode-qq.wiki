**从v0.3.0开始支持不同的主题以及自定义完整的聊天UI界面**

* 聊天视图启动时会加载一个js和一个css文件  
* 在`@设置`中加入`theme_css`和`theme_js`参数来设置它们的路径
* 路径可以是本地文件，或者网络url
* 两个参数必须同时设置才有效，否则会使用默认UI(即加载所选主题下的app.js和style.css)
* 视图启动时html大约如下
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" type="text/css" href="${css}" />
</head>
<body>
    <env self_id="${self}" nickname="${client.nickname}" c2c="${type === "u" ? 1 : 0}" target_id="${uin}" temp="0" path="${path}">
    <script src="${js}"></script>
</body>
</html>
```
> 按Ctrl+Shift+P，选择`Open Webview Developer Tools`可以打开开发者工具

`css`和`js`是当前使用的css和js资源URI

env中是一些环境变量  
`self_id`: 自己的账号  
`nickname`: 自己的昵称  
`c2c`: 私聊为1群聊为0  
`target_id`: 对方账号或群号  
`temp`: 临时会话为1否则为0  
`path`: assets文件夹的绝对路径，可以用来获得表情图片。(要加载本地图片只能通过此path，无法使用文件路径)

在JavaScript中通过vscode.postMessage方法与vscode通信，来接收和发送消息，以及调用api。  
可以制作自己的app了。制作文档暂无，可参考[default-theme](https://github.com/takayama-lily/vscode-qq/tree/master/assets/default-theme)  
(希望可以吸纳优秀的主题。请务必PR！