An interface between the MediaPlayer and MediaElement (video tag).  

###Properties
**liveTime**  
_Type_ number  
Gets or sets the live time.  

**isLive**  
_Type_ boolean  
Gets or sets whether the content is a live stream.  
  
**isPauseAllowed**  
_Type_ boolean  
Gets or sets a value that specifies whether the pause method can be executed.  
  
**isPlayAllowed**  
_Type_ boolean 
Gets or sets a value that specifies whether the play method can be executed.  
   
**isSeekAllowed**  
_Type_ boolean  
Gets or sets a value that specifies whether the seek method can be executed.  
 
**mediaElement**  
_Type_ HTMLElement  
Gets or sets a value the underlying media element. This is a video tag.  

###Methods
**baseMediaElementAdapterConstructor()**  
The base class constructor. If you are deriving from the MediaElementAdapter class, you must call this base class constructor.  

**dispose()**  
Disposes this class.  

**nextTrack()**  
Skips to the next track in a playlist. This function is empty by default and meant to be overridden with a custom implementation.  

**pause()**  
Pauses the media.  

**play()**  
Sets the playbackRate to the default playbackRate for the media and plays the media.  

**previousTrack()**  
Skips to the previous track in a playlist. This function is empty by default and meant to be overridden with a custom implementation.  

**seek(time)**  
Navigates to the specified position in the media.  
_time_ (number) - the time to seek to in seconds.

**stop()**  
Navigates to the specified position in the media. 
