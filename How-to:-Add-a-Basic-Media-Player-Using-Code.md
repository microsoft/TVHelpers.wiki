This document explains how to add a basic media player to a blank application by using the [MediaPlayer](https://github.com/Microsoft/TVHelpers/wiki/MediaPlayer-Reference) class. If you follow these steps, the media player will be added through code as part of the initialization process. These steps can be used for either video or audio media. When you follow these steps, the media player will not automatically begin playback; instead, you must interact with it in order to play the video. 

When you create a [MediaPlayer](https://github.com/Microsoft/TVHelpers/wiki/MediaPlayer-Reference) object through code, you have the option to create the video or audio tag at a different time from when you create the [MediaPlayer](https://github.com/Microsoft/TVHelpers/wiki/MediaPlayer-Reference). This is not possible if you create the [MediaPlayer](https://github.com/Microsoft/TVHelpers/wiki/MediaPlayer-Reference) declaratively. For more information about simultaneously creating the tag and the [MediaPlayer](https://github.com/Microsoft/TVHelpers/wiki/MediaPlayer-Reference), see How to: Add a Basic Media Player Declaratively. 


To add a [MediaPlayer](https://github.com/Microsoft/TVHelpers/wiki/MediaPlayer-Reference), in your HTML file, add a div element to host the [MediaPlayer](https://github.com/Microsoft/TVHelpers/wiki/MediaPlayer-Reference):

`<div id="myMediaPlayer">`  
`<video src="http://www.contoso.com/video.mp4"></video>`   
`</div>`    

In your JavaScript file, call the MediaPlayer constructor:

```JavaScript
var mediaPlayer = new TVJS.MediaPlayer(document.getElementById("myMediaPlayer"));
```

 

