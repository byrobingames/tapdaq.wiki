If you don't have an account, create one on http://www.tapdaq.com and get your appID and clientKey.

### Important!!
To get it work on IOS you have to Download, Install and Enable “<a href="https://byrobingames.github.io/">byRobin Extension Manager</a>”

You cannot use this extension with other Supported Advertising Networks extensions.

### Main Features
* Cross Promotion
    - <a href="https://github.com/byrobingames/tapdaq/wiki/Implement-Tapdaq-Advertising-in-your-Stencyl-game#interstitial-ads">Interstitial Ad</a>
* Mediation
    - <a href="https://github.com/byrobingames/tapdaq/wiki/Implement-Tapdaq-Advertising-in-your-Stencyl-game#banner-ads">Banner Ad</a>
    - <a href="https://github.com/byrobingames/tapdaq/wiki/Implement-Tapdaq-Advertising-in-your-Stencyl-game#interstitial-ads">Interstitial Ad</a>
    - <a href="https://github.com/byrobingames/tapdaq/wiki/Implement-Tapdaq-Advertising-in-your-Stencyl-game#video-ads">Video Ad</a>
    - <a href="https://github.com/byrobingames/tapdaq/wiki/Implement-Tapdaq-Advertising-in-your-Stencyl-game#rewarded-video-ads">Rewarded Video Ad</a>
    - <a href="https://github.com/byrobingames/tapdaq/wiki/Implement-Tapdaq-Advertising-in-your-Stencyl-game#more-apps">More Apps</a>

### Supported Networks
This extension supports the following Networks.<br/>
**The networks SDK's are included in this extension, you don't need to enable the seperate extenions for those networks **<br/>
* Adcolony
* Admob
* AppLovin
* Chartboost
* Facebook Audience Network
* UnityAds
* Vungle
* Tapjoy
* IronSource

## How to use
This extension contains the following blocks. You can find them in your Palette under
the “Extension” tab.<br>

Fill in your Client Key and Appid in the Toolset Manager<br/>
You can find your Client Key and Appid under your [Account at Tapdaq.](https://tapdaq.com)<br/>
![tapdaqtoolset](https://byrobingames.github.io/img/tapdaq/tapdaqtoolset.png)<br/>

Admob and Facebook requires TestDeviceId for testing ads in your game, *Testads* will do this for you.<br/>
For the other networks you need to enable test mode in there dashboards.

Register your Placement Tags, you can also add multiple placement tags by comma-separating them e.g. firsttag,secondtag,thirdtag etc...

**Don't forget to disable Testads when your publish your game, or else it will show test ads to your players.**

## Start Tapdaq
***
**Start Tapdaq Session**<br/>
![starttapdaq](https://byrobingames.github.io/img/tapdaq/tapdaqstartsession.png)<br/>
Put the Start Tapdaq session block in the when created event of your first scene (for example in your loading scene). <br/>
**You only have to use this block once.!!**<br/>
***
## Banner Ads
***
**Load Banner**<br/>
![loadbanner](https://byrobingames.github.io/img/tapdaq/loadbanner.png)<br/>
From the dropdown you can select:
- Standaard
- Large
- Medium
- Full
- Leaderboard
- SmartPotrait
- SmartLandscape

Use this block before you can show an banner
***
**Show/Hide Banner ad**<br/>
![showhidebanner](https://byrobingames.github.io/img/tapdaq/showhidebanner.png)<br/>
From the dropdown you can select:
- Show
- Hide

Can only be used when banner is loaded.
***
**Move Banner ad**<br/>
![movebanner](https://byrobingames.github.io/img/tapdaq/movebanner.png)<br/>
From the dropdown you can select:
- Bottom
- Top

Move banner tot Bottom or Top on runtime.
***
**Banner Callbacks**<br/>
![bannercallback](https://byrobingames.github.io/img/tapdaq/bannercallbacks.png)<br/>
From the dropdown you can select:
- did load
- failed to load
- is clicked

Returns true when selected event happens.
***
## Interstitial Ads
***
**Load/Show Interstitial ad**<br/>
![loadshowinterstititial](https://byrobingames.github.io/img/tapdaq/loadshowinterstitial.png)<br/>
From the dropdown you can select:
- Load
- Show

Fill in the placementid. (don't forget to register)

Load Interstitial first before you can show it.
***
**Interstitial Callbacks**<br/>
![interstitialcallback](https://byrobingames.github.io/img/tapdaq/interstitialcallbacks.png)<br/>
From the dropdown you can select:
- will display
- did display
- is closed
- is clicked

Returns true when selected event happens.
***
## Video Ads
***
**Load/Show Video ad**<br/>
![loadshowvideo](https://byrobingames.github.io/img/tapdaq/loadshowvideo1.png)<br/>
From the dropdown you can select:
- Load
- Show

Fill in the placementid. (don't forget to register)

Load Video first before you can show it.
***
**Video Callbacks**<br/>
![videocallback](https://byrobingames.github.io/img/tapdaq/videocallbacks.png)<br/>
From the dropdown you can select:
- will display
- did display
- is closed
- is clicked

Returns true when selected event happens.
***
## Rewarded Video Ads
***
**Load/Show Rewarded Video ad**<br/>
![loadshowrewarded](https://byrobingames.github.io/img/tapdaq/loadshowrewarded1.png)<br/>
From the dropdown you can select:
- Load
- Show

Fill in the placementid. (don't forget to register)

Load Rewarded Video first before you can show it.
***
**Rewarded Video Callbacks**<br/>
![rewardedcallback](https://byrobingames.github.io/img/tapdaq/rewardedcallbacks.png)<br/>
From the dropdown you can select:
- will display
- did display
- is closed
- is clicked
- succeeded

Returns true when selected event happens.
***
## More Apps
***
**Load/Show More App**<br/>
![loadshowmoreapps](https://byrobingames.github.io/img/tapdaq/tapdaqloadmoreapps.png)<br/>
![loadshowmoreapps](https://byrobingames.github.io/img/tapdaq/tapdaqshowmoreapps.png)<br/>
From the dropdown you can select:
- Load
- Show

Load More Apps first before you can show it.
***
**More Apps Callbacks**<br/>
![moreappscallback](https://byrobingames.github.io/img/tapdaq/tapdaqmoreappscallbacks.png)<br/>
From the dropdown you can select:
- did load
- did fail to load
- will display
- did display
- did closed

Returns true when selected event happens.
***
## Are ads ready
***
**Is ad ready**<br/>
![isready](https://byrobingames.github.io/img/tapdaq/isready1.png)<br/>
From the dropdown you can select:
- intertitial
- video
- rewarded video
Fill in the placementid. (don't forget to register)

Returns true when selected ad type is ready, it remains true as long the ad type is ready.
**Is More Apps ready**<br/>
![ismoreappsready](https://byrobingames.github.io/img/tapdaq/tapdaqmoreappsisready.png)<br/>

Returns true when selected ad type is ready, it remains true as long the ad type is ready.
***
## Mediation Debugger
***
**Open mediation Debugger**<br/>
![opendebugger](https://byrobingames.github.io/img/tapdaq/opendebugger.png)<br/>

This will open the Mediation Debugger, only supported on Android.<br/>
(_will be support for iOS in the future_)
***