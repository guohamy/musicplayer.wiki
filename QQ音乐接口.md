# 搜索接口
http://s.music.qq.com/fcgi-bin/music_search_new_platform?t=0&n={2}&aggr=1&cr=1&loginUin={3}&format=json&inCharset=GB2312&outCharset=utf-8&notice=0&platform=jqminiframe.json&needNewCode=0&p={1}&catZhida=0&remoteplace=sizer.newclient.next_song&w={0}

* {0}=需要搜索的歌曲或歌手
* {1}=查询的页码数
* {2}=当前页的返回数量
* {3}=默认为0,是登录的QQ号ID

![JSON](http://www.guohamy.cn/file/images/code.jpg)

"f": "101369814|算什么男人|4558|周杰伦|852856|哎呦，不错哦|2496580|289|6|1|0|11580808|4632445|320000|0|31933476|32002118|6708265|6989683|0|001Js78a40BZU6|0025NhlN2yWrP4|001uqejs3d6EID|31|0"
* id = 101369814
* img = 001uqejs3d6EID

# 歌曲图片
http://imgcache.qq.com/music/photo/mid_album_90/{1}/{2}/{0}.jpg

* {0}=上面取到的Img
* {1]=上面取到的Img的倒数第二个字符
* {2}=上面取到的Img的最后一个字符

# 歌词
http://music.qq.com/miniportal/static/lyric/{1}/{0}.xml
* {0}=上面取到的id
* {1}=上面取到的id%100

# 播放地址
http://ws.stream.qqmusic.qq.com/{0}.m4a?fromtag=46
* {0}=上面取到的id