# Loading video

![Application](https://raw.githubusercontent.com/darkopuflovic/ZembryoAnalyser/master/Screenshots/Application.png)
> Application main screen

![Button](https://raw.githubusercontent.com/darkopuflovic/ZembryoAnalyser/master/Screenshots/Buttons1.png)
> Buttons for loading video and calculating regions and data

The Open button displays a video selection dialog. After the video file is selected, the first frame is displayed, as well as the Slider, which can be used to select any frame from the video.

![Video](https://raw.githubusercontent.com/darkopuflovic/ZembryoAnalyser/master/Screenshots/Video.png)
> First frame of the video with automatically detected region

Close button closes all the data related to the current video, and sets the state of the application to the initial state.

Every Detect Region button is used to detect region according to the task on hand (region that most likely represent heart, region that should be tracked or region that represent edge of the medium).

Calculate buttons have to be used to compute all the data needed to display information about regions. If the region is detected automatically, using Detect Region button, computing can start immediately after region detection. If not, calculation can't start without choosing freehand region.

![Auto](https://raw.githubusercontent.com/darkopuflovic/ZembryoAnalyser/master/Screenshots/ApplicationSettings.png)
> Automatically detect region option

More about regions can be found on [Regions](https://github.com/darkopuflovic/ZembryoAnalyser/wiki/Regions) page.