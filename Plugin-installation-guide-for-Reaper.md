# Plugin installation guide for Reaper
This page is merely a starting point for developers that would like to test out changes made to the plugin in an actual DAW (_Digital Work Station_). Also, this guide is intended for such developers that may not have experience using a DAW. For the untrained DAW user, we suggest using [_Reaper_](https://www.reaper.fm/) which can be obtained for free during the trial period. The following guide is made for Reaper v5.76 and may or may not work on any other version.

## Prerequisites
* Reaper installed
* Compiled Plugin in VST(.dll) or VST3(.vst3) format

## Adding the plugin into _Reaper_
1. Goto _options_ -> _Preferences_
2. Select the _Plug-ins_ -> _VST_ tab 

3. Click _Add..._ and choose the folder containing the Plugin and click _OK_
4. Click _Rescan_ to update _Reaper_
5. Click _Apply_ and _OK_ to complete adding the plugin to _Reaper_

## Add the plugin to an audio track 
1. Start by adding a track: _Insert_ -> _Media file..._
2. Click the _FX_ button and a window should pop up
3. Choose the plugin in either VST or VST3 format
4. Click _OK_ and the plugin should open in a floating window
*** 
There you go, the plugin should be added to an audio track. If you play the track in the DAW and move around the sliders, there should be sound effects. Also, the Button beside the _FX_ toggles all of the plugins for a given track, so make sure it's green so the plugin isn't bypassed.
