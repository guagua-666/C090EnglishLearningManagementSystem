<p><h1 align="center">90.学习英语管理系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

基于springboot的学习英语管理系统：前端 thymeleaf、jquery，后端 maven、springmvc、spring、mybatis，角色分为管理员、用户；集成学习单词、每日一句、听力练习等功能于一体的系统。

本学习系统分为注册登录模块，公告展示模块，背单词模块，听力练习模块，阅读书籍模块，每日一句模块，个人中心模块，以及后台管理模块。
#### 登录注册模块

### 访问与账号

- 用户端登录地址：http://localhost:8080/
- 管理端登录地址：http://localhost:8080/toAdmin
- 用户：333@qq.com 123
- 管理员：111@163.com 123

### 技术实现

- 前端：Thymeleaf
- 后端：Spring Boot
- 数据访问：MyBatis
- 项目类型：Spring Boot Web 应用

### 核心代码模块

- 核心类：BookController、CollectionController、ListenController、LoginController、MainPageController、NoticeController、RegisterController、TestController、UpdateBookController、UpdateNoticeController、UpdateUserController、UpdateWordController
- 页面文件：index.html、main.html、Book-Add.html、Book-Update.html、Book-View.html、Notice-Add.html、Notice-Update.html、Notice-View.html、User-Add.html、User-Update.html

### 主要功能

- 登录功能
    - 验证信息：输入邮箱与密码，如果正确则进入网站首页，如果错误则提示错误信息
    - 登录拦截：在进入网站页面之前，系统会检测用户是否带有Session，如果没有则没有权限进入其他页面
- 注册功能
    - 新用户可以输入邮箱与密码进行注册，提交信息后返回登录页面提示去邮箱激活
    - 系统通过QQ邮箱服务器发送给新用户，新用户点击收到激活网站进行注册
#### 公告展示模块
- 网站首页会展示管理员发布的公告
- 用户可以查看发布的历史公告

#### 每日一句模块
- 网站首页会随机展示句子与翻译
- 图片展示使用了必应的每日一图api

#### 背单词模块
- 选择单词
    - 用户可以根据单词的等级进行学习
- 学习单词
    - 会从未学习过的单词之中随机抽取相应等级的单词
    - 页面会展示该单词是否被收藏，以及当前的学习进度
    - 用户可以点击收藏，认识，不认识，下一个等按钮进行学习

#### 听力练习模块
- 用户可以选择哪些年份的真题与等级
- 用户可以播放听力，以及查看真题

#### 阅读书籍模块
- 用户可以选择喜欢的书籍进行阅读
#### 个人中心模块
- 用户可以自行修改自己的名字，邮箱以及密码

#### 后台管理模块
- 管理员可以进入后台，对系统的用户，单词，书籍，公告进行管理

## 环境

- <b>IntelliJ IDEA 2021.3</b>

- <b>Mysql 5.7.26</b>

- <b>Maven</b>

- <b>JDK 1.8</b>

## 运行截图
![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)

![](screenshot/7.png)

![](screenshot/8.png)

![](screenshot/9.png)