## Installation

1. Install the ADT bundle: http://developer.android.com/sdk/installing/bundle.html
1. Make sure debug mode is enabled on glass:  Settings -> Device Info -> Turn on Debug
1. Plug glass into your computer
1. Install the following APKs: [GlassLauncher.apk](http://web.engr.oregonstate.edu/~lazewatd/apk/GlassLauncher.apk), [BarcodeScanner-debug.apk](http://web.engr.oregonstate.edu/~lazewatd/apk/BarcodeScanner-debug.apk), [ROSGlass.apk](http://web.engr.oregonstate.edu/~lazewatd/apk/ROSGlass.apk) (`adb install [path to apk]`)
  If you see `Failure [INSTALL_FAILED_ALREADY_EXISTS]`, use `adb install -r`
1. Create a text QR code with your computer's IP address in the form `[ip address]:[port]`  (http://zxing.appspot.com/generator/)

## Running

1. On your computer, `roslaunch projector_interface/study/glass.launch ip:=[ip address] port:=[port]` (this is included in study_prereqs.launch, so if that is already running, don't run glass.launch).
1. Swipe once to the left from the "ok glass" screen and click on Glass Launcher
1. Swipe to, and click on "Glass ROS Bridge"
1. This will bring up a barcode scanner. Scan the QR code you just made.

That's it. There should be a pose message published on /head_pose. Tapping once on the side of glass will publish a click, as will double-winking.

For the study, instruct participants to tap, rather than winking, since that needs to be calibrated for each person.