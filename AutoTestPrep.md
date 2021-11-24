## About
The **"AutoTestPrep"** is a tool to reduce cost/time of unit test (some time called **"component test"**) in software development.
## Purpose

The **"AutoTestPrep"** generates test driver and stub codes to run unit test based on test design documents.
This will enable user to get code for the test only by designing it.

## How to use
1. Start tool.

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AutoTestPrep_screen_shot_001.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AutoTestPrep_screen_shot_001.png" width="30%"/></a><br>

2. Set the test design file.<br/>
Drag and drop test design document file into "input(test design file):" area.<br/>
(If the "test output directory" area is empty, it will be filled by the path of the parent directory the document is contained.)

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AutoTestPrep_screen_shot_002.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AutoTestPrep_screen_shot_002.png" width="30%"/></a><br>

3. Set the stub buffer size.<br/>
Set the size of buffers for stub.<br/>
The value is **"100"** in default.

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AutoTestPrep_screen_shot_003.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AutoTestPrep_screen_shot_003.png" width="30%"/></a><br>

4. Set **"standard"** header file name.
Select the tab *"header(for driver)"* written in Japanese and header file name or path test drive file should include.
Set a file name in a line.

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AutoTestPrep_screen_shot_004.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AutoTestPrep_screen_shot_004.png" width="30%"/></a><br>

5. Set **"user"** header file.
Select the tab *"header (for stub)"* written in Japanese and header file name or path each the stub file should include.
Set a file name in a line.

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AutoTestPrep_screen_shot_005.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AutoTestPrep_screen_shot_005.png" width="30%"/></a><br>

6. Click *"generate"*, *"stub and driver"*, and you can find **"Google test"** and **"Min unit"**, the famous test frame work name.
   Select one of them to use, and the generating code will start.
   While the generating, the application can not access, wait a moment.

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AutoTestPrep_screen_shot_006.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AutoTestPrep_screen_shot_006.png" width="30%"/></a><br>

7. The generating code done successfully, a diaglog wil be shown in a view.
   If error, other dialog will be shown.
   
<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AutoTestPrep_screen_shot_007.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/AutoTestPrep_screen_shot_007.png" width="30%"/></a><br>

## Attention
1. This tool generates only code.
Please generated the executable file to run tests by compiling and linking codes using IDE, and so on.... 

## 