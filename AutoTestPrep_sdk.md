## Develop user custom stub/driver generator.
**`AutoTestPrep`**  provides a functino to develop and analyse test design document user formatted and generate test stub and driver as plugins.  
This page describes the procedure for developing a plugin in albeit briefly.  
  
## Environment
The development procedure is in the following environment.  
If unmatch with yours, exchange and match your environment.  
  
|Item|Name|  
|---|---|  
|OS|Windows10 Pro(1909)|  
|IDE|VisualStudioCommunity2019(Version 16.11.4)|  
|.NET|.NET Framework 4.7|  
  
## Developing
  
1. Create VisualStudio project
Start VisualStudio and select *"create new project"* in the dialog.

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_001.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_001.png" width="30%"/></a><br>

2. Select *"Class library (.NET Framework)"* from project template list, and click *"next"*.  

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_002.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_002.png" width="30%"/></a><br>

3. Set appropriate name and location for the project.  
After then, click *"Create"* button and run generate project and VisualStudio will start.  

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_003.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_003.png" width="30%"/></a><br>

4. After starting VisualStudio, right click at *"Refer"* in *"SolutionExplore"*, then start *"Reference manager"* from *"Adding reference"*.  

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_004.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_004.png" width="30%"/></a><br>

5. Click *"Reference"* button at the bottom rigth of the screen and show *"Select file to refer"* view.  
On the view, select *"StubDriverPlugin.SDK.dll"* at *"bin/sdk"* folder AutoTestPrep.exe file contained.  
After the selection, *"Add"* button to close the view.

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_005.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_005.png" width="30%"/></a><br>

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_006.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_006.png" width="30%"/></a><br>

6. *"Reference manager"* will be show again.
Make sure that *"StubDriverPlugin.SDK.dll"* is checked on the screen, and click *"OK"* button.

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_007.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_007.png" width="30%"/></a><br>

7. Show source code generated when the *"project"* created.
1. Add **"using"** sentence below:
<pre>
using StubDriverPlugin;
using StubDriverPlugin.Data;
</pre>  
9. Implement *"Execute"* method.  
The method returns a *"PluginOutput" data type object.  
Implement `SdkSample` class as below:  
<pre>
namespace AboutSDK_Sample
{
	public class SdkSample : IStubDriverPlugin
	{
		public PluginOutput Execute(PluginInput data)
		{
			var output = new PluginOutput("This is sample SDK!");
			return output;
		}
	}
}
</pre>
10. Build the solution or project.  
10. After building application succeeded, a DLL will be generated.

## Register the DLL inot AutoTestPrep
1. Register the DLL into AutoTestPrep.
Start AutoTestPrep.exe, then select *"generate"*, and *"Custom manager"* from menu bar.

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_008.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_008.png" width="30%"/></a><br>

2. After the selection, *"Register plugin"* view will be displayed.
Set *"plugin name"* and *"path to DLL file"*.
The *"path"* can be set by drag and dropping the DLL file into the area.

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_009.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_009.png" width="30%"/></a><br>

Note that the DLL file will be copied the folder the AutoTestPrep execution file located.
(This means that it is not needed to copy the DLL file in advance.)
1. After filling in the required fields, push *"register"* button.
When *"OK"* dialog is displayed, the registration is completed.
1. Restart *"AutoTestPrep.exe"*, and select *"generate"* in menu bar.
The registered plugin name will be found under the *"custom"* menu.

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_010.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_010.png" width="30%"/></a><br>

Click the item, and the plugin will be executed, and a dialog which has *"This is sample SDK!"* message will be displayed.
This means that the plugin has been executed!

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_011.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AboutSDK/AutoTestPrep_plugin_sdk_screen_short_011.png" width="30%"/></a><br>

