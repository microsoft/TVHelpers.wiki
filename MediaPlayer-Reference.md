A UI controls for video playback.

###Constructors
**MediaPlayer(element, options)**  
Creates a new MediaPlayer object.  

_element_ (HTMLElement) The DOM element that will host the control.  
_options_ (Object) The set of properties and values to apply to the new MediaPlayer control.

###Properties
**controlsVisible**  
_type_ boolean  
Gets a property that specifies whether the transport controls are visible.  
 
**endTime**  
_type_ boolean  
Gets or sets maximum playback position of the media. By default, the value is the duration of the media.  
 
**element**  
_type_ HTMLElement  
The DOM element that hosts the MediaPlayer control.  
 
**commands**    
_type_ HTMLElement  
Gets or sets the commands that appear in the transport controls. The collection is an array of HTMLElements.  

**compact**    
_type_ boolean  
Gets or sets a value indicating whether the MediaPlayer is using a layout that minimized space used, but only has room for a limited number of commands or a layout that has room for a lot of commands, but takes up more space.  

**fullScreen**    
_type_ boolean   
Gets or sets a value indicating whether the MediaPlayer is full screen.  

**thumbnailEnabled**    
_type_ boolean  
Gets or sets a value indicating whether to use thumbnails for fast forward, rewind and scrubbing. If true, the fast forward, rewind and scrub operations will pause the mediaElement and cycle thumbnails as the user changes position. If false, the fast forward, rewind operations will increase or decrease the mediaElement's playbackRate and the scrub operation will move the position.  

**thumbnachapterSkipBackButtonVisibleilEnabled**    
_type_ boolean  
Gets or sets whether the chapter skip back button is visible.  

**chapterSkipBackButtonEnabled**    
_type_ boolean  
Gets or sets whether the chapter skip back button is enabled.  

**chapterSkipForwardButtonVisible**    
_type_ boolean  
Gets or sets whether the chapter skip forward button is visible.  

**chapterSkipForwardButtonEnabled**    
_type_ boolean  
Gets or sets whether the chapter skip forward button is enabled.  

**fastForwardButtonVisible**    
_type_ boolean  
Gets or sets whether the fast forward button is visible.  

**fastForwardButtonEnabled**    
_type_ boolean  
Gets or sets whether the fast forward button is enabled.  

**nextTrackButtonVisible**    
_type_ boolean   
Gets or sets whether the next track button is visible.   

**nextTrackButtonEnabled**    
_type_ boolean   
Gets or sets whether the next track button is enabled.   

**playFromBeginningButtonVisible**    
_type_ boolean   
Gets or sets whether the play from beginning button is visible.   

**playFromBeginningButtonEnabled**    
_type_ boolean   
Gets or sets whether the play from beginning button is enabled.   

**playPauseButtonVisible**    
_type_ boolean   
Gets or sets whether the play / pause button is visible.   

**playPauseButtonEnabled**    
_type_ boolean   
Gets or sets whether the play / pause button is enabled.   

**playbackRateButtonVisible**    
_type_ boolean   
Gets or sets whether the playback rate button is visible.   

**playbackRateButtonEnabled**    
_type_ boolean   
Gets or sets whether the playback rate button is enabled.   

**previousTrackButtonVisible**    
_type_ boolean   
Gets or sets whether the previous track button is visible.   

**previousTrackButtonEnabled**    
_type_ boolean   
Gets or sets whether the previous track button is enabled.   

**rewindButtonVisible**    
_type_ boolean   
Gets or sets whether the rewind button is visible.   

**rewindButtonEnabled**    
_type_ boolean   
Gets or sets whether the rewind button is enabled.   

**stopButtonVisible**    
_type_ boolean   
Gets or sets whether the stop button is visible.  

**stopButtonEnabled**    
_type_ boolean   
Gets or sets whether the stop button is enabled.  

**timeSkipBackButtonVisible**    
_type_ boolean   
Gets or sets whether the time skip back button is visible.  

**timeSkipBackButtonEnabled**    
_type_ boolean   
Gets or sets whether the time skip back button is enabled.  

**timeSkipForwardButtonVisible**    
_type_ boolean   
Gets or sets whether the time skip forward button is visible.  

**timeSkipForwardButtonEnabled**    
_type_ boolean   
Gets or sets whether the time skip forward button is enabled.  

**zoomButtonVisible**    
_type_ boolean   
Gets or sets whether the zoom button is visible.  

**zoomButtonEnabled**    
_type_ boolean   
Gets or sets whether the zoom button is enabled.  

**goToLiveButtonVisible**    
_type_ boolean   
Gets or sets whether the LIVE button is visible.  

**goToLiveButtonEnabled**    
_type_ boolean   
Gets or sets whether the LIVE button is enabled.  

**fullScreenButtonVisible**    
_type_ boolean   
Gets or sets whether the full screen button is visible.  

**fullScreenButtonEnabled**    
_type_ boolean   
Gets or sets whether the more button is enabled.  

**castButtonVisible**    
_type_ boolean   
Gets or sets whether the CAST button is visible.  

**castButtonEnabled**    
_type_ boolean   
Gets or sets whether the CAST button is enabled.  

**playbackRateButtonVisible**    
_type_ boolean   
Gets or sets whether the playback rate button is visible.  

**playbackRateButtonEnabled**    
_type_ boolean   
Gets or sets whether the playback rate button is enabled.  

**muteButtonVisible**    
_type_ boolean   
Gets or sets whether the mute button is visible.  

**muteButtonEnabled**    
_type_ boolean   
Gets or sets whether the mute button is enabled.  

**volumeButtonVisible**    
_type_ boolean   
Gets or sets whether the volume button is visible.  

**volumeButtonEnabled**    
_type_ boolean   
Gets or sets whether the volume button is enabled.  

**seekBarVisible**    
_type_ boolean   
Gets or sets whether the volume button is enabled.  

**seekingEnabled**    
_type_ boolean   
Gets or sets whether the seeking is enabled.  

**markers**    
_type_ array  
Gets or sets the MediaPlayer's marker collection.    

**mediaElementAdapter**    
_type_ TVJS.MediaElementAdapter  
Gets or sets an interface that your application can implement to have more control over synchronization between the MediaPlayer and your media.    

**startTime**    
_type_ number  
Gets or sets minimum playback position of the media. By default the value is zero.    

**targetCurrentTime**    
_type_ number  
Gets the current time as it is represented in the UI. While fast forwarding or rewinding, this property may be different than the video or audio tag's 'currentTime' property. This is because during an fast forward or rewind operation, the media is paused while the timeline animates to simulate a fast forward or rewind operation.    

**targetPlaybackRate**    
_type_ number  
Gets the current time as it is represented in the UI. While fast forwarding or rewinding, this property may be different than the video or audio tag's 'currentTime' property. This is because during an fast forward or rewind operation, the media is paused while the timeline animates to simulate a fast forward or rewind operation.  

**timeFormatter**    
_type_ function  
Gets or sets a function that converts raw time data from the video or audio tag into text to display in the UI of the MediaPlayer.  

**thumbnailImage**    
_type_ string
Sets the path to the current thumbnail image to display.    

**thumbnailImage**    
_type_ string
Sets the path to the current thumbnail image to display.    

###Methods
**addMarker(time, type, data, extraClass)**  
Adds a new timeline marker.   
_time_ (number) The marker type.    
_time_ (number) The marker data.  
_time_ (number) An extra class that can be used to style the marker.    
    
**chapterSkipBack()**  
Seeks to the previous chapter marker.      
    
**chapterSkipForward()**  
Seeks to the next chapter marker.      
     
**dispose()**  
Disposes this control.      
    
**fastForward()**  
Increases the playback rate of the media.      
     
**goToLive()**  
Navigates to the real-time position in live streamed media.      
     
**hideControls()**  
Hides all the UI associated with the MediaPlayer.      
    
**nextTrack()**  
Plays the next track.      
  
**pause()**  
Pauses the media.      
    
**play()**  
Sets the playbackRate to the default playbackRate for the media and plays the media.      
     
**previousTrack()**  
Plays the next track.      
     
**removeMarker(time)**  
Removes all chapter markers at the specified time.  
_time_ (number) The time of the marker to remove.  
     
**rewind()**  
Decreases the playbackRate of the media.    

**seek(time)**   
_time_ (number) The position in seconds to seek to.  
Navigates to the specified position in the media.    

**setContentMetadata(time, metadata)**   
Sets the metadata fields for the given peice of media. This method should be called before changing the video stream.  
_time_ (number) The type of content that will be played by the mediaPlayer.   
_metadata_ (Object) A collection of name value pairs that provide additional information about the current media.  

**showControls()**   
Displays the UI associated with the MediaPlayer.   

**stop()**   
Stops the media.   

**timeSkipBack()**   
Moves the current timeline position backward by a short interval.   

**timeSkipForward()**   
Moves the current timeline position forward short interval.   