# Maven
在pom.xml中定位第18行,根据您的steam位置情况修改:
```
<Steam.path>D:/SteamLibrary/steamapps</Steam.path>
```
Maven定位的其他mod是通过创意工坊下载的mod位置和游戏本体位置定位的,因此您需要先通过创意工坊安装其他诸如basemod的模组.  
当然,您也可以自行修改mod的路径.这需要您在<dependencies>..</dependencies>中修改.  