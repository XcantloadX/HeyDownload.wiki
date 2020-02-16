## URL 格式
`https://haokan.baidu.com/v?vid=[视频ID]`  

## 视频地址
视频地址就在网页源码里  
<kbd>Ctrl + F</kbd> 搜索 `window.__PRELOADED_STATE__`  

![好看视频HTML](https://i.loli.net/2020/02/16/tb4QKXAk3DC8jWZ.png)  

## API
获取视频上传者：`haokan.baidu.com/videoui/api/videoauthor?vid=[视频ID]`   
获取视频评论：`haokan.baidu.com/videoui/api/commentget?rn=10&url_key=[视频ID]&pn=1&child_rn=2`  