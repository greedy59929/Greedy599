[README.html](https://github.com/user-attachments/files/30402592/README.html)
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Cross Clipboard 使用教程</title>
  <style>
    body{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;max-width:860px;margin:36px auto;padding:0 20px;line-height:1.7;color:#18212f}
    code,pre{background:#f1f4f8;border-radius:7px;padding:3px 7px}pre{padding:14px;overflow:auto}.ok{border-left:4px solid #28a745;padding-left:14px}.warn{border-left:4px solid #e59b18;padding-left:14px}
  </style>
</head>
<body>
<h1>Cross Clipboard 一键部署与使用</h1>

<h2>一、在其他 Windows 电脑安装</h2>
<ol>
  <li>完整解压部署包，不要直接在压缩包里运行。</li>
  <li>双击 <code>install.bat</code>。</li>
  <li>Windows 弹出管理员权限提示时选择“是”。</li>
  <li>出现“Installation completed and service is running”即安装完成。</li>
</ol>
<p class="ok">安装器会自动完成：复制独立 EXE、开放 TCP 8765、开放 mDNS UDP 5353、创建登录启动任务、创建桌面入口并立即启动。</p>
<p>可以直接覆盖升级。安装器会先关闭正在运行的旧服务，再替换 EXE 并重新启动，无需手动退出程序。</p>

<h2>二、iPhone 导入快捷指令</h2>
<p>iPhone 与 Windows 必须连接同一个普通 Wi-Fi。不要使用禁止设备互访的访客 Wi-Fi。</p>
<p>用 iPhone Safari 打开：</p>
<ul>
  <li><a href="http://crossclipboard.local:8765/shortcut/push">导入“发送剪贴板到Windows”</a></li>
  <li><a href="http://crossclipboard.local:8765/shortcut/pull">导入“获取Windows剪贴板”</a></li>
</ul>
<p>下载后点击 <code>.shortcut</code> 文件并选择“添加快捷指令”。如果出现配对 Token 输入框，保持默认内容并直接添加，无需复制或输入 Token。</p>

<h2>三、文字、图片、视频和文件同步</h2>
<h3>iPhone → Windows</h3>
<ol><li>iPhone 复制文字、图片、视频或文件。</li><li>运行“发送剪贴板到Windows”。</li><li>Windows 使用 <code>Ctrl+V</code>。</li></ol>
<h3>Windows → iPhone</h3>
<ol><li>Windows 复制文字、图片、视频或文件。</li><li>运行“获取Windows剪贴板”。</li><li>在 iPhone 支持的位置长按并粘贴或保存文件。</li></ol>

<h2>四、绑定轻点背面</h2>
<p>进入“设置 → 辅助功能 → 触控 → 轻点背面”：双击绑定发送，三击绑定获取。</p>

<h2>五、IP 自动匹配</h2>
<p>快捷指令访问固定地址 <code>crossclipboard.local</code>。Windows 每两秒检测一次 IP，路由器重新分配 IP 后会自动更新，无需重新修改快捷指令。</p>

<h2>六、桌面入口与开机启动</h2>
<p>桌面上的 <code>跨设备剪贴板</code> 可一键启动和查看状态。程序还会在当前用户登录 Windows 后自动启动。</p>
<p>如果桌面入口被安全软件或桌面重定向漏掉，双击部署包中的 <code>repair_desktop_shortcut.bat</code> 即可重新创建。</p>
<p><strong>固定配对 Token：</strong><code>4c67d69c0fab8d08cd8de67413af9424e4f135a8de25f030</code>。重启、升级或重新安装后保持不变。</p>
<p><strong>iPhone 免配置：</strong>部署包内的两个已签名快捷指令可直接使用默认配对值连接本机服务。</p>
<p><strong>局域网免配对：</strong>来自本机或同一私有局域网的快捷指令请求无需校验导入时保存的 Token，因此旧版和新版快捷指令均可直接连接。</p>
<p><strong>卸载：</strong>双击部署包中的 <code>一键卸载.bat</code>，确认 UAC 后即可完整删除后台服务、计划任务、开机启动、桌面入口和安装目录。</p>

<h2>七、排错</h2>
<ul>
  <li>Safari 打开 <code>http://crossclipboard.local:8765/health</code>，正常应显示 <code>{"ok":true}</code>。</li>
  <li>确认两台设备连接相同 Wi-Fi，并关闭路由器的 AP Isolation/客户端隔离。</li>
  <li>同一个局域网只运行一台名为 <code>crossclipboard.local</code> 的服务。</li>
  <li>文字上限为 1 MiB；图片、视频或文件单项上限为 256 MiB。</li>
  <li>多文件或文件夹会自动打包为 ZIP。</li>
</ul>

<h2>八、卸载</h2>
<p>进入 <code>%LOCALAPPDATA%\CrossClipboard</code>，双击 <code>uninstall.bat</code>。</p>
</body>
</html>
