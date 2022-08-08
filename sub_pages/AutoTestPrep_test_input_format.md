## Format
The **"AutoTestPrep"**, in default, read and parse table about function and test cases defined in an Excel file.
This page describes the table format about the function and test cases.

### File compositoin.
The input file should consist of the following sheets:

1. Test list sheet
A sheet contains a table about sheet to parse(function list table).
1. Sheets about functoin and test case to parse.
A sheet should consists of two tables, describing test target function and test case.

### Test list sheet
The test list sheet consits of a table about sheets to parse.
Image of sheet and table is below.

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/TestInputFormat/test_input_format_screen_short_001.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/TestInputFormat/test_input_format_screen_short_001.png" width="30%"/></a><br>

#### Sheets about functions and test case to parse.
A sheet consists of two table, describing about the function to test and the test cases.

1. Target function table. 
The table consists of the category, contents, data type prefix, data type, post fix, name, input or output, and remarks columns.  
The "category" column is "target function", "sub function", or "global variable".  
The "contents" is "body" or "argument" if its "category" is "target function" or "sub function", in otherwise "internal" or "external" if it is "global variable".  
The "prefix data type" is, maybe, only const if its "contents" is "argument", and if "global variable", it is static.   
The "data type" is data type of function, argument, or global variable. This cell must not contain "\*" meaning "pointer", or "&" meaning "reference".  
The "postfix data type" is "\*" meaning pointer or "&" meaning "reference" to the function return value, argument, or global variable.  
The "input or output" is "in", "out", "both", or empty. If it is "empty", "empty" is applied.  

The image of the table is below:

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/TestInputFormat/test_input_format_screen_short_002.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/TestInputFormat/test_input_format_screen_short_002.png" width="30%"/></a><br>

1. Test case in desicion table.
The table consists of the input/expects, condition, name, range, representative value, and test case columns.
The "input/expects" column is "input" or "expects".
The "condition" column is "argument" or "global variable" if it is "input". "Return value", "argument", or "global variable" is available if it is "expects".
The "name" is "variable name". Set argument or global varable name, or "ret_val" if its "input/expects" is "expects".
The "range" is range of equivalence division.
The "representative value" is value to use in test.
The test case columns has "A" character to row to use in the test.

The image of the table is below.

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/TestInputFormat/test_input_format_screen_short_003.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/TestInputFormat/test_input_format_screen_short_003.png" width="30%"/></a><br>

The image of overview of the sheet is below:

<a href="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/TestInputFormat/test_input_format_screen_short_004.png" onclick="return hs.expand(this)">
<img src="https://github.com/CountrySideEngineer/TestSupportTools/wiki/images/AutoTestPrep/TestInputFormat/test_input_format_screen_short_004.png" width="30%"/></a><br>
