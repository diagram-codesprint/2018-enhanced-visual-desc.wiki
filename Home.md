Here is the [slack channel](https://diagram2018codesprint.slack.com/messages/CAQHTU201) for this repo

# Design details
* need to compile a list of images which had description requirements. (Charles)
* Possible option would be if SR passes the description that it auto collapses.
* CSS to position the button (Charles)
* How to get the image width to set details width?  JS?


# Use Cases
* Screen Reader
* Keyboard
* Mouse
* touchscreen

# Options
* Short Desc. only
* Short and long exists
* Short and multiple long


# Project Implementation
* Short mapped to alt of image
* Icon is visible (bottom right hand of image)
* Summary/Details with: 
* In summary goes our icon
* Aria-Label of summary "Show additional descriptions"
* inside details goes long description(s)
* (NOTE: description(s) inside of details should be presented in a UL)