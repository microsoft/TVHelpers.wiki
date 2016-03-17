The [MediaPlayer](https://github.com/Microsoft/TVHelpers/wiki/MediaPlayer-Reference) uses the standard W3C tracks element. If the [MediaPlayer](https://github.com/Microsoft/TVHelpers/wiki/MediaPlayer-Reference)'s video tag has track elements, the [MediaPlayer](https://github.com/Microsoft/TVHelpers/wiki/MediaPlayer-Reference) will automatically display UI to allow the user to turn on and off captions as well as see which captions are currently enabled.

Below is a code example:

HTML  
`<div id="myMediaPlayer">`  
`<video src="http://www.contoso.com/video.mp4">`  
`<track src="captions.vtt" label="English" kind="captions" srclang="en-us" default>`  
`</video>`  
`</div>`  

JavaScript
```JavaScript
var mediaPlayer = new TVJS.MediaPlayer(document.getElementById("myMediaPlayer"));
```