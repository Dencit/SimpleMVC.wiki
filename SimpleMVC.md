# 1、目录说明
## 【1公用目录】
weixin_api/
微信的基本授权目录，作为二级api，用redis做缓存，单独放在独立域名里，由计时器刷新7200秒失效的token，通过shell脚本实现。
weixin_api/shell/
计时器刷新api/bangju/weixin/index.php 的shell 脚本。

webtest /Library/ system.php
公用文件，定义了路径变量，每个控制器入口页面都需要引入。
webtest/Api/index.php
webtest/Admin/index.php
webtest/Home/index.php 
webtest/ReHome/index.php
以上入口文件，都引入了system.php，并做进一步设置，控制器也在这里初始化。

webtest/Library/Commons/ config.class.php
公用设置文件，所有设置的基础类，通过继承修改。
webtest/Api/Commons/apiConfig.class.php
webtest/Admin/Commons/adminConfig.class.php
webtest/Home/Commons/homeConfig.class.php
webtest/ReHome/Commons/rehomeConfig.class.php
以上设置文件 在对应的入口文件内 初始化，传递设置对象 给 控制器，也可在其他文件中调用。 

webtest/Test/
基类测试目录，改写功能或功能异常时使用。
webtest/Test/database.php   数据库综合测试
webtest/Test/encrypt.php   加解密综合测试
webtest/Test/nosql.php   负载缓存综合测试
webtest/Test/third.php  第三方工具综合测试
webtest/Test/tool.php  测试工具综合测试

## 【2库类目录】
webtest/Library/Commons/ 公用类 
webtest/Library/Commons/
webtest/Library/Debugs/ 测试类 包含框架测试 和 一般测试 webtest/indexTest.php 和控制器基类 中使用
webtest/Library/Https/ 调用 api/bangju/weixin/ 二级微信api 的请求类 
webtest/Library/Thirds/ 第三方库类
webtest/Library/Controlers/ 控制器类 
webtest/Library/Modelers/ 数据模型类 wpdb
webtest/Library/Views/ 视图类 

## 【3系统目录】
webtest/Api/  管理后台 ( 使用该框架重构的二级微信api，由于企业号只能指定和企业号应用相同的信任域名，所以api放在项目内；如果是服务号，可以单独放一个域名，特别是有支付证书的场景。)
webtest/Admin/ 管理后台 ( 使用boostrap ui 基本展示了 控制器类 和 视图类的使用 ) 
webtest/Home/ 前台 ( 无ui 基本展示了微信授权登录 和 创建用户的 基本功能，使用了模型类 和 二级微信api请求类 )
webtest/ReHome/ 前台 ( 与以上相同，主要是在此基础上使用了 重构的redis+pdo类 ,原理可在webtest/Test/nosql.php 测试文件中了解)
