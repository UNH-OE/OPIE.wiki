OPIE is MATLAB motion tracking software. The code is kept at https://github.com/UNH-OE/OPIE. 


## Introduction

This manual is meant to show someone the steps involved with using the OPIE system.  The user should have a fairly good general understanding of computers and cameras.  A user unfamiliar with MATLAB should be careful because some of the ideas expressed in this manual and used in the analysis system are unique to that operating platform.  Much of its detail involves customizing a test to provide better final results.  While this system was meant to be user friendly it was also designed to be very universal and flexible.  This flexibility is what makes it such a useful system, however it also accounts for most of the complexities.


## Setting up a test

Before any testing can be done the limitations of the test must be known.  For instance the OPIE software will have little chance of obtaining relevant information if the video it is analyzing is blurred by motion or has to low a resolution.  Before recording video one must first make sure that the images are going to tell the whole story as well as possible.  Eliminating blur and providing a high resolution are contradictory goals.  The same goes for wanting to have a high sampling rate and use little of the computer’s memory.  These limitations demand compromise.

By running the file `param.m` through MATLAB some of these compromises may be solved.  If you desire to know for instance what shutter rate you should use to eliminate blur, you can select the proper menu item, answer the questions and follow the instructions at the end.  All of the menu items work basically the same and two or three questions will have to be answered to find the information.

| To find | Need to know |
|---------|--------------|
| Speed to avoid blur | Shutter speed, resolution | 
| Shutter speed to avoid blur | Max speed, Resolution |
| Resolution to avoid blur | Shutter speed, Max speed |
| Memory required | Frame rate, Test Length, Size of each frame |
| Length of test | Frame rate, size of each frame, memory |
| Frame rate | Distance between markers, scaling factor, max speed |
| Velocity to stay in search | Distance between markers, Scaling factor, Frame rate |
| Distance points should be separated | Frame rate, Max speed, Scaling factor |

It is important to note that `param.m` considers blur the movement of one pixel width during a shutter period.  This is a very strict definition of blur.  Movement of four or more pixels might not even be very significant and therefore the blur avoidance characteristics can be followed fairly loosely.

The resolution required in `param.m` can be found easily by recording a calibration frame and then running the program `res.m` in MATLAB.  This program works basically the same as the OPIE version but is in a command prompt style.  The end of the program will give two numbers for resolution.  The larger number is the worst case scenario for blur and should be used in ''param.m'', however, the smaller number may be not meet the necessary accuracy requirements for the test so be careful when positioning and zooming the camera.

TODO: Add the remainder from the old [user manual](https://github.com/UNH-OE/OPIE/blob/master/doc/manual.pdf).