# Overview
Here is described analysis mods that have been implemented and tested upon QACoverageTool development.
# State-Transitions Diagrams mod
## Purposes
This analysis mod is applicable to visualise transitions between any count of system states. State-Transitions Diagram mod may be required to check coverage of tests that follow *All-States Coverage* and *All-Transitions Coverage* criterias.
Be aware this mod is hard applicable to check *path* or *transitions pairs* due to path is not visualized directly, only *states* and *transitions*. However all unique path with theirs apperance frequency will be representated via `<file_name>_stats.xlsx` and `<file_name>_stats_vis.pdf` files.
## Usage
### Configuration
There is an exmple of State-Transitions Diagrams mod section of yaml config:
```yaml
state-transition:
   #All generated files will be saved here.
   output_directory: EXAMPLE
   file_names: EX_TEST
   #Table and sheet where data to analysis will be take from
   input_directory: tables_to_analisys
   input_table: EXAMPLE.xlsx
   input_sheet: test
   
   #States and transitions will be assigned to object based on these table columns.
   #When values from objects columns is same for several states/transitions then these states/transitions 
   #will be related to this object
   
   #You may mention here a several columns. So each unique compination of values of mentioned columns 
   #will be considered as one unique object
   objects:
      - TestCase
   
   #Sequence of transitions and states will be considered based on this field
   sequences:
      - StepID
      
   #Transitions will be took from these fields
   #You may mention here a several columns. Each unique combination of values from mentioned columns 
   #will be considered as one transition
   transitions:
      - Action
   
   #States will be took from these fields
   #You may mention here a several columns. Each unique combination of values from mentioned columns 
   #will be considered as one state
   states:
      - CountToPlace
      - CountToCancel
```
### Required Table Structure
To make possible to apply this analysis mod for table the table must have columns that 
* *sequence of transition* 
* *instance that's changes states or instance that transitions are taking place within* 
* *transitions* 
* *states* 

can be considered based on.

<details><summary>Example</summary>

<HTML>
<HEAD>
</HEAD>

<BODY TEXT="#000000">
<TABLE FRAME=VOID CELLSPACING=0 COLS=5 RULES=NONE BORDER=0>
	<COLGROUP><COL WIDTH=69><COL WIDTH=53><COL WIDTH=52><COL WIDTH=97><COL WIDTH=104></COLGROUP>
	<TBODY>
		<TR>
			<TD WIDTH=69 HEIGHT=17 ALIGN=LEFT>TestCase</TD>
			<TD WIDTH=53 ALIGN=LEFT>StepID</TD>
			<TD WIDTH=52 ALIGN=LEFT>Action</TD>
			<TD WIDTH=97 ALIGN=LEFT>CountToPlace</TD>
			<TD WIDTH=104 ALIGN=LEFT>CountToCancel</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
			<TD ALIGN=LEFT>cancel</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
			<TD ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
			<TD ALIGN=LEFT>cancel</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
			<TD ALIGN=LEFT>cancel</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="4" SDNUM="1049;">4</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="4" SDNUM="1049;">4</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="4" SDNUM="1049;">4</TD>
			<TD ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
			<TD ALIGN=LEFT>cancel</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="4" SDNUM="1049;">4</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="5" SDNUM="1049;">5</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="5" SDNUM="1049;">5</TD>
			<TD ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
			<TD ALIGN=LEFT>cancel</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="4" SDNUM="1049;">4</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="5" SDNUM="1049;">5</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="6" SDNUM="1049;">6</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="6" SDNUM="1049;">6</TD>
			<TD ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
			<TD ALIGN=LEFT>cancel</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="6" SDNUM="1049;">6</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="7" SDNUM="1049;">7</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="7" SDNUM="1049;">7</TD>
			<TD ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
			<TD ALIGN=LEFT>cancel</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="7" SDNUM="1049;">7</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="8" SDNUM="1049;">8</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="8" SDNUM="1049;">8</TD>
			<TD ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
			<TD ALIGN=LEFT>cancel</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="4" SDNUM="1049;">4</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="8" SDNUM="1049;">8</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="9" SDNUM="1049;">9</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="9" SDNUM="1049;">9</TD>
			<TD ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
			<TD ALIGN=LEFT>cancel</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="9" SDNUM="1049;">9</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="10" SDNUM="1049;">10</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="10" SDNUM="1049;">10</TD>
			<TD ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
			<TD ALIGN=LEFT>cancel</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="10" SDNUM="1049;">10</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="11" SDNUM="1049;">11</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="11" SDNUM="1049;">11</TD>
			<TD ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
			<TD ALIGN=LEFT>cancel</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="11" SDNUM="1049;">11</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="12" SDNUM="1049;">12</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="12" SDNUM="1049;">12</TD>
			<TD ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
			<TD ALIGN=LEFT>cancel</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="12" SDNUM="1049;">12</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=LEFT>place</TD>
			<TD ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
	</TBODY>
</TABLE>
</BODY>

</HTML>

* **TestCase** can be considered as instance that changes states or instance that transitions are taking place within
* **StepID** can be considered as transitions sequence within **TestCase**
* **Action** can be considered as transition
* **CountToPlace** and **CounToCancel** can be considered as states within **TestCase**
</details>


