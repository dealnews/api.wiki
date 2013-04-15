# Response Commands
The response body in any API call can contain an "actions" node that contains an array of actions that the application should perform. Furthermore the response will contain any data necessary to perform the action.

*Sample api call's response body*

    ...
    "actions": [
        {
            "name":"Display",
            "id":"uniqueIdForThisAction",
            "html":"<html>here is some markup</html>",
            "windowRect":"x,y,w,h",
            "logOnRender":"y(/n)",
        },
        ...
    ],
    ...

Note: If at any point the server cannot deliver content or otherwise does not perform as expected, the response to this failure will be to Log the message (currently, flurry) and to present nothing to the user.

## Actions ##
*Common Parameters*
* name: string, uniquely identifies the type of action to perform
* id: string, uniquely identifies the action

### Display ###
*Action to perform*
When receiving the Display action, the app will create a full screen window. It shall contain a html rendering widget (e.g., UIWebView) with the specified attributes. Note: If the html widget's rectangle does not exactly match the device's full screen rectangle, the region outside their intersection should be semi-transparent and should (not respond to input|close the window). The app will load the HTML into the widget and bring it's window to the forefront once it is ready to be displayed.

On iOS, a close button will be overlaid in the upper right hand corner. On android, the system back button shall be used.

*Parameters*
* html: string, the HTML to load in the web view
* windowRect: string, the location and size of the window to display: "x,y,w,h"
* logOnOpen: string, once html has been loaded and displayed, log a message to flurry.

**Important** This should be considered an extension of and can be used in conjunction with normal push notifications.

### Logout ###
The app should immediately log the user out, provide feedback and present the user with a choice to open the login screen. If the user is not logged in, the app should send a logError message to flurry.

*Parameters*
* message: string, the message to display to the user
