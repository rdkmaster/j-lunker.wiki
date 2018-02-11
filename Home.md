# J-lunker

## 用J-lunker来做啥

J-lunker可以在线运行任意前端代码，并且可以在代码被编辑之后，立即重新运行。它可以让你很方便的将代码及其结果和行为分享给他人。

J-lunker和embed.plnkr.co在功能、用法上都非常相似，就连名字也很相似不是吗？

## 为啥需要J-lunker

你可能已经知道了，embed.plnkr.co的功能和J-lunker几乎是一样的了，那为啥还需要J-lunker呢？这里是一些原因：

- **避免被GFW干扰**：这是我创造J-lunker的最主要原因，GFW在我们使用plunker来分享和运行代码的过程中，制造了太多的麻烦了，Jigsaw的demo代码的读者们常常抱怨这一点。
- **更快的速度**：我在国内部署了一个J-lunker的服务器，这样就可以让多数Jigsaw的demo代码读者享受到更快的代码打开和运行速度了，相信他们会很开心的。
- **只将代码的运行效果共享给授权的人，而非所有人**：J-lunker及其轻量，因此它可以非常容易的[部署](https://github.com/rdkmaster/j-lunker#how-to-deploy)到任何范围可控且安全的环境中去，因此你就不需要担心你将代码发给plunker上去运行之后，被不信任的人（包括plunker在内）偷走了。

如果上述任何一个理由也适合你，那么J-lunker就是一个更好的选择。

## 代码持久化在哪

J-lunker本身不永久保存被运行的代码，J-lunker的用户自行保存，J-lunker只是提供在线运行他们的功能。如果你和[Jigsaw](https://github.com/rdkmaster/jigsaw)、[angular.io](https://angular.io)、[angular.cn](https://angular.cn)那样，也有大量需要在线演示的代码的话，那J-lunker对你来说是很适合的工具。自行持久化代码的好处是你可以很容易通过CI或者其他脚本来更新或者生成这些代码。

## 如何使用

J-lunker的用法和embed.plnkr.co极其相似。拷贝下面的代码，保存到一个文件中去，假设命名为`embed.html`，使用任意的浏览器打开它，你应该可以立即看到J-lunker运行后的效果了。

```
<html>
<head>
<meta charset="UTF-8">
</head>
<body>
  <form id="mainForm" method="post" target="_self"
  		action="http://rdk.zte.com.cn/rdk/service/app/j-lunker/server/eval">
    <input type="hidden" name="option[show]" value="index.html,preview" />
    <input type="hidden" name="entries[asset/styles.css][content]" value="
h1 {
  font-size: 30px;
  transition: .5s;
}

h1:hover {
  color: red;
}

a {
  cursor: pointer;
  transition: .3s;
}

a:hover {
  color: blue;
}
" />
    <input type="hidden" name="entries[script/script.js][content]" value="
function gotoProject() {
  window.open('https://github.com/rdkmaster/j-lunker');
}
    ">
    <input type="hidden" name="entries[index.html][content]" value="
&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
  &lt;title&gt;J-lunker basic template&lt;/title&gt;
  &lt;link rel=&quot;stylesheet&quot; type=&quot;text/css&quot; href=&quot;asset/styles.css&quot;&gt;
  &lt;script type=&quot;text/javascript&quot; src=&quot;script/script.js&quot;&gt;&lt;/script&gt;
&lt;/head&gt;
&lt;body&gt;
&lt;h1&gt;Hello J-lunker!&lt;/h1&gt;
&lt;p&gt;
  This is the basic template.
  &lt;a onclick=&quot;gotoProject()&quot;&gt;Click here to star us.&lt;/a&gt;
&lt;/p&gt;
&lt;/body&gt;
&lt;/html&gt;
    ">
    <input type="hidden" name="title" value="J-lunker basic template." />
  </form>
  <script>document.getElementById("mainForm").submit();</script>
</body>
</html>
```

这个`embed.html`文件没有任何依赖，可以将它保存到你的web服务器下的任意目录，这样你就可以通过对应的链接来将他分享给任何人了，或者也可以将代码插入在你的文档、文章中去。使用CI或者脚本来创建这样的文件是很简单的事情。

注意到这个文件的核心部分是一个表单（form），以及一些隐藏了的inputs。这些inputs的`name`属性值定义了一个J-lunker可识别的属性，`value`定义了该属性的值。J-lunker目前可以支持的属性有：

- `option[show]`：关键字`option`表明这里定义的是一个选项，值`show`是这个选项的名字，它的值是`index.html,preview`，这个选项告诉J-lunker在页面准备继续之后，就打开`index.html`这个文件，以及打开运行效果预览区。
- `entries[asset/styles.css][content]`：`entries`用于定义一个文件，`asset/styles.css`是文件名和路径。此属性的值就是文件的内容。注意需要对文件内容做uri编码。
- `title`：此属性用于定义运行结果的页面的标题。

这里给出Jigsaw的生产环境中的live demo的代码作为例子：<http://rdk.zte.com.cn/j-lunker>。

我们的[CI环境](https://travis-ci.org/rdkmaster/jigsaw/branches)每天自动检查两遍<http://rdk.zte.com.cn/j-lunker>这个站点以确保它是可用的。

## 如何部署

如果你只需要运行你的代码，在开始部署之前，请查看[这个段落]()

You do not need to deploy j-lunker if you just simply want to evaluate your codes, check [this section](https://github.com/rdkmaster/j-lunker#how-to-use) before you start to deploy your own j-lunker server.

This section tells you how to deploy a j-lunker server in your own server, by doing this, you can evaluate the codes within your own server, the codes will not be sent to public and they are safe.

Follow these steps:

1. Clone or [download](https://codeload.github.com/rdkmaster/j-lunker/zip/master) this repo and unzip to any dir.
2. J-lunker's server need jre 1.8 or later, please install jre 1.8 or add a JAVA_HOME environment variable. You can also copy the jre to `proc/bin/jre` in case of you can not install jre 1.8 - maybe you need another version of jre.
3. Just simply run `start.bat`, j-lunker's server and web server should start running if you are going to deploy j-lunker in Windows or just for a test. You can try your j-lunker by following [this section](https://github.com/rdkmaster/j-lunker#how-to-use). Remember to replace the target server from `http://rdk.zte.com.cn` to `http://localhost:8080`.

There are some more steps to do if you are going to deploy j-lunker in Linux or any other OS.
1. Config your web server, I will show you how to do this by using nginx as the web server. You need to add a reverse proxy config by adding the following lines to nginx.conf under the server section:

```
location /rdk/service {
    proxy_pass http://localhost:5812;
}
```

This config tell nginx to proxy every `/rdk/service` request to j-lunker's server. Don't forget to restart or reload nginx.

Check [this file](https://github.com/rdkmaster/j-lunker/blob/master/nginx-1.11.9/conf/nginx.conf) if you need to shoot some trouble with your web server.

2. Make the `www` dir as the root of your web server, or add the following lines to your nginx.conf in case of your web server has other root:
```
location /j-lunker {
    root   /dir/to/j-lunker/www/;
    index  index.html index.htm;
}
```

Check [this file](https://github.com/rdkmaster/j-lunker/blob/master/nginx-1.11.9/conf/nginx.conf) if you need to shoot some trouble with your web server.

3. Change the listening port of the web server to any one you like, the default value is `8080`.
4. Goto `proc/bin` dir, and run `sh run.sh` command, j-lunker's server should start running now. Notice once more, the server needs jre 1.8+.
5. Everything is done, you can try your own j-lunker by following [this section](https://github.com/rdkmaster/j-lunker#how-to-use). Remember to replace the target server from `http://rdk.zte.com.cn` to `http://localhost:8080`.
6. Feel free to leave me an issue if you have any problem while deploying j-lunker.

## Contributing

Any PR is welcomed, please feel free to push me PRs.
