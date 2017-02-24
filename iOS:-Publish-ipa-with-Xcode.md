### If you are ready to publish your game to iTunes Connect, please follow this instruction.
(You can test your game the same as always in Stencyl).

If you are publish your game with Stencyl, you will get this error:<br/>
![upload_error](http://www.byrobingames.com/stencyl/tapdaq/error90179.png)

1- Publish to "iOS" in Stencyl <br/>(Or you can use the xcode project thats already build when test on device with Stencyl, skip this step and step 2,3)<br/>
![Stencyl_Publish_IOS](http://www.byrobingames.com/stencyl/batch/wiki/Stencyl_Publish_IOS.png)<br/>

2- Select Publish to AppStore<br/>
![Stencyl_Publish_IOS](http://www.byrobingames.com/stencyl/batch/wiki/publishappstore.png)<br/>

3- Save .ipa to, after saving delete it.<br/>

4- Now open Finder and open your game in Xcode: ../**YOUR_NAME**/stencylworks/games-generated/**YOUR_GAME**/Export/ios/**YOUR_GAME**.xcodeproj (double click on it)<br/>

5- Delete Build Haxe by clicking your right mouse button<br/>
![delete_hax](http://www.byrobingames.com/stencyl/batch/wiki/delete_hax.png)<br/>
Or to run your game from xcode, run "haxelib setup /path/to/Stencyl/plaf/haxe/lib" from terminal.

6- Go to: "Targets->**YOUR_GAME**->Capabilities"<br/>
![Capabilities](http://www.byrobingames.com/stencyl/batch/wiki/Capabilities.png)<br/>

7- Push **Fix Issue** button in **"Game Center"** section<br/>
![enablepushnotification](http://www.byrobingames.com/stencyl/batch/wiki/enablepushnotification.png)<br/>

## Upload .ipa to App Store with Xcode<br/>
1- Create an archive of your app. Go to Product->Archive (You have to connect your device to create an Archive)<br/>
![archive](http://www.byrobingames.com/stencyl/batch/wiki/archive.png)<br/>

2- Upload your app to iTunes Connect. It will automatic validate the archive<br/>
![validate-export](http://www.byrobingames.com/stencyl/batch/wiki/validate-export.png)<br/>

3- Follow instructions

## Upload .ipa to App Store with Application Loader<br/>
1- Create an archive of your app. Go to Product->Archive<br/>
![archive](http://www.byrobingames.com/stencyl/batch/wiki/archive.png)<br/>

2- Validate the archive.<br/>
![validate-export](http://www.byrobingames.com/stencyl/batch/wiki/validate-export.png)<br/>
3- Export: Save for iOS App Store Deployment (Follow instruction)<br/>
.ipa will save on your Desktop.<br/>
![SaveforIOS](http://www.byrobingames.com/stencyl/batch/wiki/SaveforIOS.png)<br/>

4- Open Application Loader

5- Do what you alway's do to upload your .ipa