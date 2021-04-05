**支持不同的主题以及自定义完整的聊天UI界面**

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
    <link rel="stylesheet" type="text/css" href="vscode-webview-resource://xxxxxx" />
</head>
<body>
    <env self_id="123456" nickname="xxx" c2c="0" target_id="123456789" temp="0" path="vscode-webview-resource://xxxxxx/assets">
    <script src="vscode-webview-resource://xxxxxx"></script>
</body>
</html>
```
env中是一些环境变量  
`self_id`: 自己的账号  
`nickname`: 自己的昵称  
`c2c`: 私聊为1群聊为0  
`target_id`: 对方账号或群号  
`temp`: 临时会话为1否则为0  
`path`: assets文件夹的资源路径，可以用来加载表情等本地图片。(只能通过此path加载，无法使用文件路径)

> vscode对本地资源一律使用`vscode-webview-resource://`开头包装  
> 按Ctrl+Shift+P，选择`Open Webview Developer Tools`可以打开调试工具  

在JavaScript中通过vscode.postMessage方法与vscode通信，来接收和发送消息，以及调用api。  
可以制作自己喜欢的界面。制作文档暂无，可参考[default-theme](https://github.com/takayama-lily/vscode-qq/tree/master/assets/default-theme)和[console-theme](https://github.com/takayama-lily/vscode-qq/tree/master/assets/console-theme)  
(希望可以吸纳优秀的主题。请务必PR！