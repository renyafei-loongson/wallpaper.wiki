Welcome to the wallpaper wiki!

 # 《“动态壁纸”用户使用手册》
 ## 安装环境
    龙芯Fedora21
 ## 下载文件
 下载wallpaper-1.0.1.sh文件
 ## 安装方法
 切换到管理员

     # su
       (输入密码)

进入到wallpaper-1.0.1.sh文件的存放路径下

     # cd <wallpaper-1.0.1.sh保存路径下>
     # sh wallpaper-1.0.1.sh

 ## 运行效果
  1. 第一张壁纸立即切换，每隔10秒切换下一张图片。
  2. Alt+Ctrl+l  切换到用户锁定界面，界面的背景图片立即变为第一张壁纸图片。
 ## 配置方法

  重新打开一个终端进入到普通用户（例如loongson）的目录下

     # vim .wallpaper.conf
    
  打开之后里面每个参数代表的含义是：
*       ”intervals“：图片循环显示的时间，以秒为单位。
*       配置本机上的图片："type": "directory"
*       配置FTP上的图片："type": "url"
*       "value":"图片的路径"

 如果想增加本地或FTP上的图片文件夹，就在“directorys”下 的中括号“[]”内添加，例如添加本地图片文件夹：
 
                ,{
                        "type": "directory",
                        "value": "/usr/share/backgrounds/mate/desktop"
                }
 
  ## 执行"python changeconfig.py"
  如果修改了配置文件.wallpaper.conf文件，执行

       # python changeconfig.py

  执行效果才会立即生效。
  安装wallpaper-1.0.1.sh时，

  把changeconfig.py放到了系统文件的/opt/wallpaper/目录下，

  打开另一个终端，进入到/opt/wallpaper/目录下，
  
     # cd /opt/wallpaper/
   
  执行：

     # python changeconfig.py 

  运行效果会立即生效。