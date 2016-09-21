Welcome to the discuz-ucenter_api_for_java wiki!
Introduction

JRE：jdk 1.5以上
操作系统：Windows, Linux, Unix等等
UCenter：1.5+

简单介绍

长期以来，JAVA开发人员一直找不到好的社区系统，而现在广泛使用的PHP论坛又不能同时使用。 本项目提供了JAVA和Discuz! Ucenter的基本API接口， 你可以在此基础上集成你的应用。
安装方法

第一步：UCenter 添加应用

    应用名称: [你的系统名称]
    接口 URL: [你的应用地址] etc: http://yourhost:80/context/
    应用 IP: [你的应用服务器的IP地址]
    通信密钥: 123456[随便设]，并将这个值考到config.properties里的UC_KEY

第二步：客户端配置

    UC_API = http://localhost/uc

    UC_IP = 127.0.0.1

    UC_KEY = 123456

    UC_APPID = 3

    UC_CONNECT =

第三步：启动客户端

    将应用接口发布服务器上。启动。 注意：web.xml 中必须含有：

<servlet>

<servlet-name>

api

</servlet-name>

<servlet-class>

com.fivestars.interfaces.bbs.api.UC

</servlet-class>

<load-on-startup>

2

</load-on-startup>

</servlet>

<servlet-mapping>

<servlet-name>

api

</servlet-name>

<url-pattern>

/api/uc.php

</url-pattern>

</servlet-mapping>

第四步：

运行测试程序： http://localhost/context/Jsp_demo.jsp

结束！

祝你好运！

Introduction

同步登陆实现方法介绍
Details

现找到UC.java

里面有一个方法 ``` protected String doAnswer(HttpServletRequest request, HttpServletResponse response){ //处理 String $code = request.getParameter("code"); if($code==null) return API_RETURN_FAILED;

 //....

}

``` 所有同步操作在此方法中实现。

你可以根据同步的“代码”设定执行方法来实现你的功能。（这部分工作必须由你来实现）

``` } else if($action.equals("synlogin")) {

        if(!API_SYNLOGIN ) return (API_RETURN_FORBIDDEN);

        doLogin(request, response, $get);


    } else if($action.equals("synlogout")) {

        if(!API_SYNLOGOUT ) return (API_RETURN_FORBIDDEN);

        doLogout(request, response, $get);

}

//添加如下方法：并实现他

protected void doLogin(HttpServletRequest request, HttpServletResponse response,Map<String,String> $get){

}
protected void doLogout(HttpServletRequest request, HttpServletResponse response,Map<String,String> $get){

}
protected void doUpdatePwd(HttpServletRequest request, HttpServletResponse response,Map<String,String> $get){

}

```

# register.wiki

    Client uc = new Client();

    //setcookie('Example_auth', '', -86400); // 生成同步退出的代码 String $returns = uc.uc_user_register("cccc", "ccccc" ,"ccc@abc.com" ); int $uid = Integer.parseInt($returns); if($uid <= 0) {

        if($uid == -1) {

            System.out.print("用户名不合法");

        } else if($uid == -2) {

            System.out.print("包含要允许注册的词语");

        } else if($uid == -3) {

            System.out.print("用户名已经存在");

        } else if($uid == -4) {

            System.out.print("Email 格式有误");

        } else if($uid == -5) {

            System.out.print("Email 不允许注册");

        } else if($uid == -6) {

            System.out.print("该 Email 已经被注册");

        } else {

            System.out.print("未定义");

        }

    } else {

        System.out.println("OK:"+$returns);

    }

# login.wiki
    Client e = new Client(); String result = e.uc_user_login("username", "password");

    LinkedList[String> rs = XMLHelper.uc_unserialize(result); if(rs.size()>0){

        int $uid = Integer.parseInt(rs.get(0)); String $username = rs.get(1); String $password = rs.get(2); String $email = rs.get(3); if($uid > 0) {

            System.out.println("登录成功"); System.out.println($username); System.out.println($password); System.out.println($email);

    String $ucsynlogin = e.uc_user_synlogin($uid); System.out.println("登录成功"+$ucsynlogin);

    //本地登陆代码 //TODO ... .... } else if($uid == -1) {

        System.out.println("用户不存在,或者被删除");

    } else if($uid == -2) {

        System.out.println("密码错");

    } else {

        System.out.println("未定义");

    } }else{

        System.out.println("Login failed"); System.out.println(result);

    }

#UserSynchronization.wiki
Introduction

刚注册用户第一访问其它应用的时候需要在该App重新login一次。
主要原因

以Ucenter为基础的app的会员信息是相互独立，只有会员帐号是共享的，刚注册的用户只保存在当前APP和Ucenter中。然而，UCenter的下的App会在登陆的时候去同步Ucenter的会员系统。如果当前App没有当前帐号，则会将该用户资料添加该子App系统中去。


#logout.wiki
    Client uc = new Client();

    //setcookie('Example_auth', '', -86400); // 生成同步退出的代码 String $ucsynlogout = uc.uc_user_synlogout(); System.out.println("退出成功"+$ucsynlogout);
