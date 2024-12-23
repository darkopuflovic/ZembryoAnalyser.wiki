# Application settings

The application settings are opened by clicking on the gear button. There are 2 sections inside settings:

## Design settings

![Design](https://raw.githubusercontent.com/darkopuflovic/ZembryoAnalyser/master/Screenshots/Design.png)
> Design settings

This section allows the user to change the look of the application.

The reset settings button allows you to return to the basic settings.

When Transparent chrome is on, the window chrome region is transparent. In other cases, Accent color is used.

Chrome radius checkbox is used to round UI elements inside application.

Rounded buttons makes UI elements completely round.

Option for allowing Inactive chrome, makes different color of the chrome when application is not in focus.

Color options button opens a dialog that contains color options for the application. From that dialog it is possible to choose Accent color as well as Background color for the application (Light or Dark).

![Colors](https://raw.githubusercontent.com/darkopuflovic/ZembryoAnalyser/master/Screenshots/ColorDialog.png)
> Color dialog

## Application settings

![Design](https://raw.githubusercontent.com/darkopuflovic/ZembryoAnalyser/master/Screenshots/ApplicationSettings.png)
## Application settings

Application settings consist of two groups:
- Motion Detection settings
- Edge Detection settings

## Motion Detection settings
- Skip frames in the results: This option allows skipping of n number of frames. After successfully read frame, n number of frames will be dropped from the results.
- Skip frames in the video: Related to the previous options, but it allows frames to be skipped entirely in the video.

## Edge detection settings
- Distance from the edge (threshold): This setting allows user to set threshold (in pixels) that can be used to determine is the tracking object closer or further away from the edge.
- Save distance from the edge: If checked this setting will allow data about minimal distance from the edge to be saved as well.