> 本文档是学习[Angular JS 仿拉勾网 WebApp 开发移动端单页应用](http://coding.imooc.com/lesson/80.html#mid=2256)学习日志

- # 一 了解涉及到的技术
- ## 1.1 `angular`
    诞生于`2009年`，由`Misko Hevery` 等人创建，后为`Google`所收购。是一款优秀的`前端JS框架`，已经被用于`Google`的多款产品当中。`AngularJS`有着诸多特性，最为核心的是：`MVC`、`模块化`、`自动化双向数据绑定`、`语义化标签`、`依赖注入`等等。

- ## 1.2 `bower`
    `twitter` 推出的一款包管理工具，基于`The Only Real Dev Language`的`模块化思想`，把功能`分散`到各个模块中，让模块和模块之间存在`联系`，通过 `Bower` 来管理模块间的这种联系。  
    `包`是指一系列有意义的资源的集合，在`bower`这里，更多体现在`json`文件，它是这些资源的配置文件，一个完整的包都应该有一个`bower.json`文件。
    `管理`包含`获取`，`下载`，`安装`，`更新`，`查找`,`注册`等等一系列对资源的操作。

    > Bower 的基础功能有哪些？

    `注册模块`：每个包需要确定一个唯一的 ID 使得搜索和下载的时候能够正确匹配   
    `文件存储`：把文件存储在一个有效的网络地址上,使用的时候可以直接下载到  
    `上传下载`：你可以把你的包注册后上传存储，使用的时候可以使用一条命令直接下载到当前项目  
    `依赖分析`：它帮我们解决了包与包直接的依赖关系，当我们下载一个`包A`的时候,由于它依赖`包B`,所以`bower`会自动帮我们下载好`包B`  

    > Bower 与 npm 的关系

    `npm`是专门管理`node`模块的管理工具，而`bower`是`node`的模块，因为`bower`是依赖`node`，`npm`和`git`。正如前面所言，`npm`是擅长的是`管理node模块`，而`bower`管理的`范围更大`，涉及html,css,js和图片等`媒体资源`。或许，这也是人们喜欢在`服务器端`使用`npm`,而在`客户端`使用`bower`。

    > 为什么要使用Bower?

    - `节省时间`  
        为什么要学习`Bower`的第一个原因，就是它会为你节省寻找客户端的依赖关系的时间。一般安装`jQuery`的时候，都需要去`jQuery`网站`下载包`或`使用CDN版本`。但是有了`Bower`，只需要输入一个命令，`jquery`就会安装在本地计算机上，你__不需要__去记`版本号`之类的东西，你也可以通过`Bower`的`info`命令去查看任意库的信息。  
    - `脱机工作`  
        `Bower`会在用户主目录下创建一个`.bower`的文件夹，这个文件夹会下载所有的资源、并安装一个软件包使它们可以离线使用。如果你熟悉`Java`，`Bower`即是一个类似于现在流行的`Maven`构建系统的`.m2`仓库。每次你下载任何资源库都将被安装在两个文件夹中 —— 一个在的应用程序文件夹，另一个在用户主目录下的`.bower`文件夹。因此，下一次你需要这个仓库时，就会用那个用户主目录下`.bower`中的版本。  
    - `可以很容易地展现客户端的依赖关系`  
        你可以创建一个名为`json`的文件，在这个文件里你可以指定所有客户端的依赖关系，任何时候你需要弄清楚你正在使用哪些库，你可以参考这个文件。  
    - `让升级变得简单`  
        假设某个库的新版本发布了一个重要的安全修补程序，为了安装新版本，你只需要运行一个命令，`bower`会自动更新所有有关新版本的依赖关系。

- ## 1.3 `gulp`
    `gulp`是前端开发过程中对代码进行构建的工具，是自动化项目的构建利器；不仅能对网站资源进行优化，而且在开发过程中很多重复的任务能够使用正确的工具自动完成；使用她，我们不仅可以很愉快的编写代码，而且大大提高我们的工作效率。

    `gulp`是基于`Nodejs`的自动任务运行器， 她能自动化地完成 `javascript`/`coffee`/`sass`/`less`/`html`/`image`/`css` 等文件的的`测试`、`检查`、`合并`、`压缩`、`格式化`、`浏览器自动刷新`、`部署文件生成`，并`监听文件`在改动后重复指定的这些步骤。在实现上，她借鉴了`Unix操作系统`的`管道（pipe）思想`，前一级的`输出`，直接变成后一级的`输入`，使得在操作上非常简单。

    `gulp` 和 `grunt` 非常类似，但相比于 `grunt` 的频繁 `IO` 操作，`gulp` 的流操作，能更快地更便捷地完成构建工作。
    ```node
    gulp.src() 读取文件和文件夹
    gulp.dest() 生成文件和文件夹
    gulp.watch() 监控文件和文件夹
    gulp.task() 定制任务
    gulp.pipe() 用流的方式处理文件
    ```

- ## 1.4 `less` 样式预处理器
    `LESS`将`CSS`赋予了动态语言的特性，是`css预编译处理`，如`变量`，`继承`，`运算`，`函数`。`LESS`既可以在`客户端`上运行 (支持`IE 6+`, `Webkit`, `Firefox`)，也可以借助`Node.js`或者`Rhino`在服务端运行。  
    本质上，`LESS` 包含一套`自定义`的`语法`及一个`解析器`，用户根据这些语法定义自己的样式规则，这些规则最终会通过`解析器`，`编译生成`对应的 `CSS 文件`。`LESS `并没有`裁剪` CSS `原有的特性`，更不是用来`取代` CSS 的，而是在现有 CSS 语法的基础上，为 CSS 加入`程序式语言`的特性。

    > 基础使用案例

```less
//这里是一些简单的LESS语法
//@import 'a.less'
//自动计算依赖文件生成对应的综合的css文件
@width:400px;
@height:300px;
@font_size:12px;
@bg:#111;

textarea {
    width:@width;
    height:@height;
    font-size:@font_size;
}
.bg{
.fun(123px);
    background-color:@bg;
.select{
width:@width;
}
&:after{
content:'';
}
}
.fun(@px){
height:@px;
}
```
> 生成的css文件形式

```css
    textarea {
    width: 400px;
    height: 300px;
    font-size: 12px;
    }
    .bg {
    height: 123px;
    background-color: #111111;
    }
    .bg .select {
    width: 400px;
    }
    .bg:after {
    content: '';
    }

```
- ## 1.5 单页应用

`单页应用（SPA）`是指在浏览器中运行的应用，它们在使用期间`不会重新加载`页面。像所有的应用一样，它旨在帮助用户`完成任务`，比如`编写文档`或者`管理Web服务器`。可以认为`单页应用`是一种从`Web服务器`加载的`富客户端`。
说白就是无刷新，整个`webapp`就一个`html`文件，里面的各个功能页面是`javascript`通过`hash`,或者`history api`来进行`路由`，并通过`ajax`拉取`数据`来实现`响应功能`。因为整个`webapp`就一个`html`，所以叫`单页面`。
`单页应用`的页面切换流畅,属于`前后端分离`的典型。


- # 二 安装相关环境
    先安装好`node`和`git bash`两个软件，注意不一定要下载最新的版本，可以下载之前的稳定版本，然后通过`node`命令指示符全局安装相关环境。

```node
//已经翻墙
npm install -g bower
npm install -g gulp

//未翻墙
npm i -g cnpm
cnpm i -g bower
cnpm i -g gulp
```

- # 三 开始写项目

- ## 3.1 git初始化

将`gitbash`添加到右键功能栏，[相关教程](https://github.com/mowatermelon/studyNode/wiki/软件折腾之为右键添加Gitbash)
,新建项目文件夹，并在项目文件夹中执行`git初始化`。

```bash
git init
```

执行完成之后，空项目文件夹中应该有以下文件夹

```text
- .git
    - hooks
    - info
    - objects
    - refs
```

- ## 3.2 bower初始化

在项目文件夹中右键选择`open with code`，在`vscode`中打开当前项目文件,如果没有下载的可以点击链接进行下载[Download scode](https://code.visualstudio.com/Download)，在终端中输入bower初始化指令。

```node
PS X:\XX\demo> bower init
? name angular_app //项目名称
? description this is a test angular webapp //项目描述
? main file //项目主目录
? keywords angular gulp less bower //项目关键词
? authors mowatermelon //作者名称
? license MIT //项目版权
? homepage //项目主页
? set currently installed components as dependencies? Yes //现在是否已经按照一些组件，请根据实际情况输入 yes or no
? add commonly ignored files to ignore list? Yes//是否忽略一些默认需要忽略检测的文件 yes or no
? would you like to mark this package as private which prevents it from being ac
? would you like to mark this package as private which prevents it from being ac
cidentally published to the registry? Yes

{
  name: 'angular_app',
  authors: [
    'mowatermelon'
  ],
  description: 'this is a test angular webapp',
  main: '',
  keywords: [
    'angular',
    'gulp',
    'less',
    'bower'
  ],
  license: 'MIT',
  homepage: '',
  private: true,
  ignore: [
    '**/.*',
    'node_modules',
    'bower_components',
    'test',
    'tests'
  ]
}

? Looks good? Yes//相关文件夹是否正确生成
PS X:\XX\demo> bower install --save angular
//默认安装不是不会更新到包管理中的，需要添加--save 才会自动保存到bower管理中。
//针对移动端不存在兼容性，如果是pc项目，需要考虑ie兼容，需要安装低版本
//bower install --save angular#1.2
bower not-cached    https://github.com/angular/bower-angular.git#*
bower resolve       https://github.com/angular/bower-angular.git#*
bower download      https://github.com/angular/bower-angular/archive/v1.6.6.tar.
gz
bower extract       angular#* archive.tar.gz
bower resolved      https://github.com/angular/bower-angular.git#1.6.6
bower install       angular#1.6.6

angular#1.6.6 bower_components\angular
//添加到配置文件


//新建.bowerrc路径配置文件，这个必须通过指令新建，window默认文件必须有文件名
PS X:\XX\demo>null>.bowerrc
//命令执行之后会新建文件，但是会报错，这个报错可以忽略。
//该命令只能在系统或者node的命令管理器中执行，请注意这个语句在`vscode`终端中是不能执行的

```

- ## 3.3 bowerrc处理

新建`.bowerrc文件`之后在文件中配置以下json，设置默认的包下载文件夹名称

```json
{
    "directory": "lib"
}
```

然后在vscode终端中开始安装其他包

```node
PS X:\XX\demo> bower install --save requirejs
bower cached        https://github.com/angular/bower-angular.git#1.6.6
bower validate      1.6.6 against https://github.com/angular/bower-angular.git#^
1.6.6
bower not-cached    https://github.com/jrburke/requirejs-bower.git#*
bower resolve       https://github.com/jrburke/requirejs-bower.git#*
bower download      https://github.com/jrburke/requirejs-bower/archive/2.3.5.tar
.gz
bower extract       requirejs#* archive.tar.gz
bower resolved      https://github.com/jrburke/requirejs-bower.git#2.3.5
bower install       angular#1.6.6
bower install       requirejs#2.3.5

angular#1.6.6 lib\angular

requirejs#2.3.5 lib\requirejs
```

如果发现包安装错误或者安装多余可以进行包的卸载

```node
PS X:\XX\demo> bower uninstall --save requirejs
bower uninstall     requirejs
```

- ## 3.4 安装less

```node
PS X:\XX\demo> bower install --save less
bower not-cached    https://github.com/less/less.git#*
bower resolve       https://github.com/less/less.git#*
bower download      https://github.com/less/less/archive/v2.7.2.tar.gz
bower extract       less#* archive.tar.gz
bower resolved      https://github.com/less/less.git#2.7.2
bower install       less#2.7.2

less#2.7.2 lib\less
```

- ## 3.5 安装gulp

```node
PS X:\XX\demo> bower install --save gulp
bower not-cached    https://github.com/gulpjs/gulp.git#*
bower resolve       https://github.com/gulpjs/gulp.git#*
bower download      https://github.com/gulpjs/gulp/archive/v3.9.1.tar.gz
bower extract       gulp#* archive.tar.gz
bower resolved      https://github.com/gulpjs/gulp.git#3.9.1
bower install       gulp#3.9.1

gulp#3.9.1 lib\gulp
```

安装其他gulp插件

```node
npm  install --save-dev gulp gulp-clean gulp-concat gulp-connect gulp-cssmin gulp-imagemin gulp-less gulp-load-plugins gulp-uglify open
//每个模块之间通过空格隔开，可以进行批量安装
```

- ## 3.6 编写相关gulp命令

在当前项目的根目录下新建一个'gulpfile.js'，并编写相关gulp指令

```javascript
var gulp =require('gulp');
var $ = require('gulp-load-plugins')();
var open =  require('open');

var app ={
    srcPath:'src/',
    devPath:'build/',
    proPath:'dist/'
}
gulp.task('lib',function(){
    gulp.src('bower_components/**/*.js')
    .pipe(gulp.dest(app.devPath+'vendor'))
    .pipe(gulp.dest(app.proPath+'vendor'))
    .pipe($.connect.reload());//网页自动刷新
});

gulp.task('html',function(){
    gulp.src(app.srcPath+'**/*.html')
    .pipe(gulp.dest(app.devPath))
    .pipe(gulp.dest(app.proPath))
    .pipe($.connect.reload());//网页自动刷新
});

gulp.task('json',function(){
    gulp.src(app.srcPath+'data/**/*.json')
    .pipe(gulp.dest(app.devPath+'data'))
    .pipe(gulp.dest(app.proPath+'data'))
    .pipe($.connect.reload());//网页自动刷新
});

gulp.task('less',function(){
    gulp.src(app.srcPath+'style/index.less')
    .pipe($.less())//less文件进行css预编译
    .pipe(gulp.dest(app.devPath+'css'))
    .pipe($.cssmin())//生产环境中的css文件需要进行压缩
    .pipe(gulp.dest(app.proPath+'css'))
    .pipe($.connect.reload());//网页自动刷新
});

gulp.task('js',function(){
    gulp.src(app.srcPath+'script/**/*.js')
    .pipe($.concat('index.js'))
    .pipe(gulp.dest(app.devPath+'js'))
    .pipe($.uglify())//生产环境中的js文件需要进行压缩
    .pipe(gulp.dest(app.proPath+'js'))
    .pipe($.connect.reload());//网页自动刷新
});

gulp.task('image',function(){
    gulp.src(app.srcPath+'image/**/*')
    .pipe(gulp.dest(app.devPath+'image'))
    .pipe($.imagemin())//生产环境中的image文件需要进行压缩
    .pipe(gulp.dest(app.proPath+'image'))
    .pipe($.connect.reload());//网页自动刷新
});

gulp.task('build',['image','js','less','lib','html','json']);

gulp.task('serve',['build'],function(){
    $.connect.server({
        root:[app.devPath],
        livereload:true,
        port:1234
    });
    open('http://localhost:1234');

    //对项目文件进行相关监听，如果有改变则自动执行相关生成方法
    gulp.watch(app.srcPath+'script/**/*.js',['js']);
    gulp.watch(app.srcPath+'bower_components/**/*.js',['lib']);
    gulp.watch(app.srcPath+'**/*.html',['html']);
    gulp.watch(app.srcPath+'style/index.less',['less']);
    gulp.watch(app.srcPath+'image/**/*',['image']);
});

gulp.task('default',['serve']);//输入gulp默认执行的命令

gulp.task('clean',function(){
    gulp.src([app.devPath,app.proPath])
    .pipe($.clean());
});
```
编写完成之后可以直接执行`gulp`命令就可以直接在生产和开发环境中生成对应文件。

- ## 3.7 后续添加

- # 四 参考网站
  - [node官网](https://nodejs.org/en/)
  - [angular2官网](https://angularjs.org/)
  - [angular4官网](https://angular.io/)
  - [angular中文社区](http://www.angularjs.cn/)
  - [Bower官网](https://bower.io/)
  - [使用Bower进行前端依赖管理](http://www.cnblogs.com/nickai/p/5864898.html)
  - [gulp官网](http://www.gulpjs.com.cn/docs/getting-started/)
  - [gulp详细入门教程](http://www.cnblogs.com/horanly/p/6596415.html)
  - [less官网](http://lesscss.org/)
  - [less中文官网](http://lesscss.cn/)
  - [LESS CSS 框架简介](https://www.ibm.com/developerworks/cn/web/1207_zhaoch_lesscss/)
  - [LESS CSS 框架简介](https://www.ibm.com/developerworks/cn/web/1207_zhaoch_lesscss/)
  - [LESS在线编辑器](http://tool.oschina.net/less)
