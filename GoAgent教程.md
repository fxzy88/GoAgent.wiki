# 步骤:
## 一、部署GAE
 * 首先你得有google账号，没有的去申请，然后通过去申请appid。（申请google账号在这里不多说明，不会的自行去百度）
   申请appid地址 https://appengine.google.com

 * 创建appid（应用id）：

      1.、登录谷歌邮箱，转到Google App Engine（GAE）首页：https://appengine.google.com/ 点 Create Application 那个按钮，转到的页面上有一行：You can create your new cloud project in the Google Developers Console. 点击这个 Google Developers Console 转到项目创建页面。由于这个Google Developers Console（谷歌开发者控制台）中文页面是繁体中文，语法是台湾的。

     2.点击页面左上方的建立專案，蓝色按钮，弹出的浮窗上，專案名稱下面的框内输入你要创建的appid的名字（这个名字可以是纯英文字母、字母和数字组合也可以，但是开头必须是英文字母，也可以在中间加连字符），比如我输入一个exemple00d，效果如下图



 ![genotype matrix format](https://camo.githubusercontent.com/14fd2269cd2257b03e493e10130b592c0f6032b1/68747470733a2f2f6f71336573712e626c333330312e6c69766566696c6573746f72652e636f6d2f79326d4a3573484b37594e556a70654b316c68356f534130535a574179464e4a4665684d38634f42345f30576c2d644c6a5a5874416b354b2d525371525775656a447059565a5051396343484a6d58324758387a64397831687244695638796745694143785255443675307477304a67673358704370563141376161645a766a6b51314b4d6c786558596a566a504656335869586b6b6e42314538444e67665949354c495971736872585f7275592f496d616765253230312e706e673f707369643d31)



    3.上图中，如果输入的appid的名字是唯一的、没有人用过，那么就会如上图两个蓝色箭头所指的，是一样的。否则，在“您的檔案ID將會是”后面那里的id后面会自动給你加个序号，所以，id尽量填写个独一无二的，免的增加麻烦。。然后勾选“我同意……”，再点“建立”，稍等片刻就会建立完成，浏览器右下方会弹出提示。如下图，出现对勾√这就表示这个创建成功了。页面会自动跳转到这个id的管理页。



![genotype matrix format](https://camo.githubusercontent.com/0dc5bcf00fab59875c05241c99177bb4a50e444b/68747470733a2f2f6f71336573712e626c333330312e6c69766566696c6573746f72652e636f6d2f79326d507342396f573654476f2d4e44752d346f436e554b72665f6a37426b48435a756d583736714644337752696a6f38634233466235316243747179664c3967714735316a6d66496f543968454676634a484f4e7a77663861544e44357246775a5f2d5f49443854487a786e6d465176477841484b6f454c66655864706d42657161426f4a49627a394d6d633372345f467a324e7350324944427a473577357070477355566d785a436e4d4b382f496d616765253230342e706e673f707369643d31)



   4.接上面，点击页面左上方的 Google Developers Console 转到之前的页面，再点建立專案创建第2个id（注：每个谷歌账号允许创建25个appid，每个id每天是1G的流量，也就是说一个谷歌账号每天就是25G的流量，当天的流量用完后会在美国加州时间零时重置。一般个人使用只需要创建几个够用就行）。

 * 上传GoAgent的服务端程序到创建好的appid

     1.下载GoAgent主程序，链接：http://pan.baidu.com/s/1o6FrsBw 密码：qhrx  （3.2.3版本）



     2.将创建好的几个appid复制到文本中用单竖线|隔开，比如：exemple001a|exemple02a|exemple00c

     3.转到这个页面：https://www.google.com/settings/security/lesssecureapps 将不够安全的应用的访问权限设置成启用。

     4.打开VPN  没有的去下载  或则使用我分享的[代理](https://github.com/fxzy88/GoAgent/wiki/Chrome-GAE)(配置好的GoAgent），打开代理，即那个黑色的窗口。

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


* 打开GAE首页：https://appengine.google.com/， 看看创建的appid的状态Status是不是Running，如果是Running就说明真的上传成功了。

## 二、编写配置文件
* proxy.ini文件（local文件夹里）：找到[gae] enable= 1这两行，把appid填上去:


[gae]

enable = 1

**appid= asd12|asd13|asd14**

**password=**


* 编辑proxy.user.ini文件(local文件夹下）：新建记事本文件，重命名为proxy.user.ini，里面填写：

[iplist]

  **google_cn =  74.125.237.44|64.233.188.198|64.233.188.18|**

  **google_hk =  74.125.237.44|64.233.188.198|64.233.188.18|**

 * ip填的是用**gogo搜出来的ip**，也可以按照上述格式随意填，然后用[GoGo搜ip](https://github.com/fxzy88/GoAgent/wiki/%E6%90%9Cip%E6%95%99%E7%A8%8B)导入。还有一点就是，上述地方，**=后面都有空格**。


## 三、部署浏览器
* 下载chrome，360安全卫士软件管理就有，或则链接(不支持在线更新)：http://pan.baidu.com/s/1i3GhDg5 密码：sfpl

     支持在线更新链接：http://pan.baidu.com/s/1qWxC2b6 密码：9x6g
* [配置浏览器](https://github.com/fxzy88/GoAgent/wiki/Proxy-SwitchySharp)

## 四、如何使用
* 代开GoAgent
* 打开chrome，选择8087全局代理(GoAgent)

![github](https://lh3.googleusercontent.com/-kLuPspBk0Ns/VWrf1rjcatI/AAAAAAAAAbo/_nmELJafQKE/w506-h930/JW2V38%2524V_GMSVBM4M5EBE%257E0.png)

* 你也可以按照上图选择自由切换，自由切换模式下，遇到打不开的网页，点新建规则，把www换成*，然后刷新即可。

## 五、有问题
* 如果链接后提示出现SSL错误，或则没有真正的连接到某网站，亦或则不是私密链接，请点[这](https://github.com/fxzy88/GoAgent/wiki/%E8%A7%A3%E5%86%B3SSL%E9%94%99%E8%AF%AF)
* 如果代理页面出现大批黄色字体，请[换ip](https://github.com/fxzy88/GoAgent/wiki/%E6%90%9Cip%E6%95%99%E7%A8%8B)解决。





  