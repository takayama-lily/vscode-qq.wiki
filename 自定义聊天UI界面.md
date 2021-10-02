**支持不同的主题以及自定义完整的聊天UI界面**

* 聊天视图启动时会加载一个空白html页以及一个js和一个css文件  
* 在`@设置`中加入`theme_css`和`theme_js`参数来设置它们的路径
* 路径可以是本地文件，或者网络url (修改会立即生效，不用重启插件)
* 两个参数必须同时设置才有效，否则会使用默认UI(即加载所选主题下的app.js和style.css)

> 命令面板中选择`Open Webview Developer Tools`可以打开调试工具  

可以制作自己喜欢的界面。制作文档暂无，可参考[console-theme](https://github.com/takayama-lily/vscode-qq/tree/master/assets/console-theme)和[default-theme](https://github.com/takayama-lily/vscode-qq/tree/master/assets/default-theme)  