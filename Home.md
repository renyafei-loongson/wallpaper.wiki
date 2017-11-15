Welcome to the wallpaper wiki!

《“动态壁纸”使用方法》
 ### 首先下载文件
 下载wallpaper-1.0.0.sh shwallpaper.py  .wallpaper.conf 三个文件,
 把shwallpaper.py 和 .wallpaper.conf两个放到普通用户（例如loongson）的目录下

 ### 配置.wallpaper.conf文件：配置轮循的时间，图片的路径：根据本地存放图片的位置和FTP上存放图片的位置

 `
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
 `

”intervals“：图片循环显示的时间，以秒为单位。
 如果想增加本地或FTP上的图片文件夹，就在directorys下 []内添加，例如添加
 `

                ,{
                        "type": "directory",
                        "value": "/usr/share/backgrounds/mate/desktop"
                }
  ## 如果继续添加，注意,一点要有
   如果是本机的图片路径："type": "directory",

   如果是FTP上的图片路径："type": "url"，
 
   "value":"图片的路径"

