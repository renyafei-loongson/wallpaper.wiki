Welcome to the wallpaper wiki!

 # 《“动态壁纸”使用方法》
 ## 首先下载文件
 下载wallpaper-1.0.0.sh  wallpaper.py  .wallpaper.conf 三个文件,
 把wallpaper.py 和 .wallpaper.conf两个放到普通用户（例如loongson）的目录下
 
 ## 配置文件
 ### 配置.wallpaper.conf文件：配置轮循的时间，图片的路径：根据本地存放图片的位置和FTP上存放图片的位置
    下面是配置文件.wallpaper.conf的示例数据：


 
          {
              "intervals": "10",
              "directorys":
              [
                  {
                         "type": "directory",
                         "value": "/usr/share/backgrounds/mate/nature"
                 }, 
                 {
                         "type": "url",
                         "value": "ftp://10.2.5.28/tmp/ryf"
                 }
                
            ]
        }
 

”intervals“：图片循环显示的时间，以秒为单位。
 如果想增加本地或FTP上的图片文件夹，就在directorys下 的中括号“[]”内添加，例如添加：
 

                ,{
                        "type": "directory",
                        "value": "/usr/share/backgrounds/mate/desktop"
                }
  ## 如果继续添加，注意逗号,一点要有
   如果是本机的图片路径："type": "directory",

   如果是FTP上的图片路径："type": "url"，
 
   "value":"图片的路径"

如果只有一个本机或FTP上的一个图片文件夹，配置示例数据

       {
              "intervals": "10",
              "directorys":
              [
                   {
                         "type": "directory",
                         "value": "/usr/share/backgrounds/mate/nature"
                   }
                               
             ]
        }

修改/usr/share/backgrounds/f21/default/f21.xml权限：

   `# chmod 777  /usr/share/backgrounds/f21/default/f21.xml`

## 安装
  
 在终端中进入wallpaper-1.0.0.sh文件存放的路径下，执行
  
     # sh wallpaper-1.0.0.sh
 ## 运行效果
  在桌面上生成“动态壁纸”的快捷图标，双击这个图标：
   1. 第一张壁纸立即切换，每隔10秒切换下一张 （因为上面.wallpaper.conf配置文件中配置"intervals": "10"），所以每隔10秒切换下一张图片。
   2. Alt+Ctrl+l  切换到用户登录界面，界面的背景图片立即变为第一张壁纸图片。每隔10秒切换到用户登录界面，图片变为下一张图片 （因为上面.wallpaper.conf配置文件中配置"intervals": "10"）。
   