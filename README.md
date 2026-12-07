# Alteka VT Kounter
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![GitHub release](https://img.shields.io/github/release/Alteka/VTKounter.svg)](https://GitHub.com/Alteka/VTKounter/releases/)
[![GitHub issues](https://img.shields.io/github/issues/Alteka/VTKounter.svg)](https://GitHub.com/Alteka/VTKounter/issues/)

## About
VT Kounter is designed to help video operators see a nice, large, clear countdown timer for the current video playout. It can also send that timer information to OBS - this is useful for remote productions where you might use OBS to create a 'presenter return' style layout.

## Screenshots
Nice clear and large display that goes yellow at 30 seconds out, and red at 10 seconds.The optional progress bar gives you the bigger picture. And it can also show you the file or cue name too. We currently support QLab and Mitti, as these are our preferred options, but we're looking to add more.

![Windows - VT Kounter](/assets/VT%20Kounter%231.png)  ![Simple Configuration](/assets/VT%20Kounter%232.png) 

![Send the timer information to a text object in OBS](/assets/VT%20Kounter%233.png)


### Supported applications
- Qlab 4
- Qlab 5
- Vmix
- PVP (ProVideoPlayer)
- PlaybackPro Plus
- Mitti
- Blackmagic Hyperdeck

### Features
- Customizable time format
- Progress bar
- Show playing VT name (Not supported by all apps)
- Show armed VT name (Not supported by all apps)
- Webpage for remote viewing on local network
- Optional Warning / Danger colors when countdown is close to end
- Audio countdown

## Download
Get the latest release here: [Latest Release](https://github.com/Alteka/VTKounter/releases/latest)

### Design
The app is based around Electron to create and manage the windows. The content is heavily Vue.js driven.

#### Build Setup
``` bash
#Clone the repo into a folder
#cd into the folder and run the below

#You'll need to have node.js installed
#We've built using node 16.18.0

# install dependencies
npm install

# serve with hot reload at localhost:9080
npm run electron:serve

# build electron application for production
npm run electron:build
```

---


For more information please see our website: [Alteka Solutions](https://alteka.solutions/)

### Credits
Audio for the countdown is by drotzruhn on [freesound.org](https://freesound.org/people/drotzruhn/sounds/407640/)
