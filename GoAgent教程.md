# 步骤:
## 一、部署GAE
 * 首先你得有google账号，没有的去申请，然后通过去申请appid。（申请google账号在这里不多说明，不会的自行去百度）
   申请appid地址 https://appengine.google.com

 * 创建appid（应用id）：

      1.点击Creat Application，转到应用id创建页面，在Application Identifier:下面的输入框内输入应用id的名字（要求必须是6到30个字符之间。小写字母、数字和连字符是可以的。必须以字母开头，字母或者数字结尾，连字符结尾是被禁止的）

     2.点击Check Availability，如果提示“Sorry”那就修改一下（尽量用生僻的字符串，这样就不会出现Sorry），如果提示“Yes”就是这个名字可以用，然后勾选“I accept these terms”那一项，再点页面下方的Creat Application，如果跳转到的页面提示“Application Registered Successfully”那就表示这个id创建成功了。

    3.然后点击页面左上方的“Google app engine”转到id的列表页，再点Creat Application创建第2个id（注：每个谷歌账号允许创建25个appid，每个id每天是1G的流量，也就是说一个谷歌账号每天就是25G的流量，当天的流量用完后会在美国加州时间零时重置。一般个人使用只需要创建几个够用就行）

 * 上传GoAgent的服务端程序到创建好的appid

     1.下载GoAgent主程序，链接：http://pan.baidu.com/s/1hqBzLVe 密码：sx7k  （3.1.2版本）
链接：http://pan.baidu.com/s/1o6FrsBw 密码：qhrx  （3.2.3版本）



     2.将创建好的几个appid复制到文本中用单竖线|隔开，比如：exemple001a|exemple02a|exemple00c

     3.转到这个页面：https://www.google.com/settings/security/lesssecureapps 将不够安全的应用的访问权限设置成启用。

     4.打开VPN  没有的去下载  或则使用我分享的代理，打开代理，即那个黑色的窗口。

     5.将IE代理服务器设置成127.0.0.1:8087，方法：[方法点这](https://github.com/fxzy88/GoAgent/wiki/IE%E4%BB%A3%E7%90%86%E8%AE%BE%E7%BD%AE)

 * 将下载下来的GoAgent程序压缩包解压出来，解压路径中最好别包含中文，打开解压后的文件夹里面的server文件夹，双击运行uploader.bat那个批处理程序。打开后如下图


    ![genotype matrix format](https://lh3.googleusercontent.com/SebCATEwMt8pRFa7nCBJIXCb4KLh_GxwJeRdz7P1Jjw=w570-h271-no)


 * 将文本中的appid复制，再右键点上传窗口，粘贴进去，然后回车。如下图：


![genotype matrix format](https://lh6.googleusercontent.com/-zEI3JQPqJ_0/VWU4lvUSvaI/AAAAAAAAAQw/P4V-bJiyF50/w576-h187-no/68747470733a2f2f716e7a6b73772e626c333330312e6c69766566696c6573746f72652e636f6d2f79326d503944707a716552316f53572d4a784d776c6656504a446c6167334f7857746d35724f787579354453374e59766c4c654e51574831775357.png)


 * 然后输入你的google账号和密码

 * 如果不出意外就会如下图所示上传，如果不是下图那样，说明不安全的应用没开启 ，或则VPN不能用，亦或则IE代理设置不成功，具体原因请自己检查


 ![genotype matrix format](https://lh5.googleusercontent.com/-xG-s5bNJ8eU/VWU4lQ26a9I/AAAAAAAAAQs/YsSl04L13pM/w518-h322-no/68747470733a2f2f716e7a6b73772e626c333330312e6c69766566696c6573746f72652e636f6d2f79326d4d7676565a5064757848414b63687a4939397a4e554a41535241306e474a736842364d73443449634d59475a73374c346931427a506c4743.png)


 * 上传成功即


 ![genotype matrix format](https://lh4.googleusercontent.com/5bpl0ftP-lQg_8gj4tf8XmjpTPxuAeTkfBqvjvEJC9I=w469-h143-no)


 * 然后打开解压后的GoAgent主程序，打开local文件夹， 新建记事本，命名为proxy.user.ini  里面填写：

   [iplist]

  google_cn = ip地址

  google_hk = ip地址

 * 打开配置文件proxy.ini   把appid= **goagent**中的goagent**换成你申请的appid** ,   **3.1.2版本password= cfu**   3.2.3版本password= **
保持即可。

### 例如

3.1.2这样填写（proxy.ini文件）：找到[gae] enable= 1这里，把appid和password填上去，3.2.3版本password=后面空着

[gae]

enable = 1

**appid= asd12|asd13|asd14**

**password= cfu**


编辑proxy.user.ini文件：

[iplist]

  **google_cn =  74.125.237.44|64.233.188.198|64.233.188.18|**

  **google_hk =  74.125.237.44|64.233.188.198|64.233.188.18|**

 * **注意**3.2.3版本password中不需要填cfu，从其他地方下载的3.1.2版本也不需要填。因为我这里提供的这个设置了密码，默认的是没有密码的，所以需要填写，切记！ip填的是用**gogo搜出来的ip**，也可以随意填，然后用[GoGo搜ip](https://github.com/fxzy88/GoAgent/wiki/%E6%90%9Cip%E6%95%99%E7%A8%8B)导入。还有一点就是，上述地方**，=后面都有空格**，切记！如果代理页面出现大批黄色字体，请[换ip](https://github.com/fxzy88/GoAgent/wiki/%E6%90%9Cip%E6%95%99%E7%A8%8B)解决。


## 二、部署浏览器
* 下载chrome，360安全卫士软件管理就有，或则链接：http://pan.baidu.com/s/1i3GhDg5 密码：sfpl
* [配置浏览器](https://github.com/fxzy88/GoAgent/wiki/Proxy-SwitchySharp)

## 三、如何使用
* 代开GoAgent
* 打开chrome，选择8087全局代理(GoAgent)

![github](https://lh3.googleusercontent.com/-kLuPspBk0Ns/VWrf1rjcatI/AAAAAAAAAbo/_nmELJafQKE/w506-h930/JW2V38%2524V_GMSVBM4M5EBE%257E0.png)

* 你也可以按照上图选择自由切换，自由切换模式下，遇到打不开的网页，点新建规则，把www换成*，然后刷新即可。
* 如果链接后提示出现SSL错误，或则没有真正的连接到某网站，亦或则不是私密链接，请点[这](https://github.com/fxzy88/GoAgent/wiki/%E8%A7%A3%E5%86%B3SSL%E9%94%99%E8%AF%AF)





  