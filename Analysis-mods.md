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

# Parameters Traceability mod
## Purposes
This mod is applicable to check whether all required values combinations are covered or not. This approach may be applicable to check coverage of tests that follow *pairwise* or *n-wise* coverage criterias. The number of times a particular combination occurs will be reflected as number in cell across two or more values that presents in columns and index of result table. So the number `1` stamped in cell across values `index: IValue_1`, `column: CValue_2` of result table means that combination `IValue_1` + `CValue_2` appears only once in input table
## Usage
### Configuration
There is an example of `traceability-matrix` mod config section:
```yaml
parameters-traceability:
   #All generated files will be saved here.
   output_directory: EXAMPLE
   file_names: EX_TEST
   #Table and sheet where data to analysis will be take from
   input_directory: tables_to_analisys
   input_table: TEST/1_2_1_TEST.xlsx
   input_sheet: Cases

   index:
      - Sequencer
      - Object

   columns:
      - Transitions
      - States
```
### Required table structure
There is no specific table structure required. Only one restriction is absence of merged cells

<details><summary>Example</summary>

#### INPUT Table

<HTML>
<HEAD>
	
</HEAD>

<BODY TEXT="#000000">
<TABLE FRAME=VOID CELLSPACING=0 COLS=6 RULES=NONE BORDER=0>
	<COLGROUP><COL WIDTH=56><COL WIDTH=77><COL WIDTH=59><COL WIDTH=78><COL WIDTH=59><COL WIDTH=85></COLGROUP>
	<TBODY>
		<TR>
			<TD WIDTH=56 HEIGHT=17 ALIGN=LEFT>CaseID</TD>
			<TD WIDTH=77 ALIGN=LEFT>Sequencer</TD>
			<TD WIDTH=59 ALIGN=LEFT>Object</TD>
			<TD WIDTH=78 ALIGN=LEFT>Transitions</TD>
			<TD WIDTH=59 ALIGN=LEFT>States</TD>
			<TD WIDTH=85 ALIGN=LEFT>ConfigName</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=LEFT>Multiple</TD>
			<TD ALIGN=LEFT>Multiple</TD>
			<TD ALIGN=LEFT>Multiple</TD>
			<TD ALIGN=LEFT>Multiple</TD>
			<TD ALIGN=LEFT>std_case_1</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="2" SDNUM="1049;">2</TD>
			<TD ALIGN=LEFT>Single</TD>
			<TD ALIGN=LEFT>Single</TD>
			<TD ALIGN=LEFT>Multiple</TD>
			<TD ALIGN=LEFT>Single</TD>
			<TD ALIGN=LEFT>std_case_2</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="3" SDNUM="1049;">3</TD>
			<TD ALIGN=LEFT>Single</TD>
			<TD ALIGN=LEFT>Single</TD>
			<TD ALIGN=LEFT>Single</TD>
			<TD ALIGN=LEFT>Multiple</TD>
			<TD ALIGN=LEFT>std_case_3</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="4" SDNUM="1049;">4</TD>
			<TD ALIGN=LEFT>Multiple</TD>
			<TD ALIGN=LEFT>Single</TD>
			<TD ALIGN=LEFT>Single</TD>
			<TD ALIGN=LEFT>Single</TD>
			<TD ALIGN=LEFT>std_case_4</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=RIGHT SDVAL="5" SDNUM="1049;">5</TD>
			<TD ALIGN=LEFT>Single</TD>
			<TD ALIGN=LEFT>Multiple</TD>
			<TD ALIGN=LEFT>Single</TD>
			<TD ALIGN=LEFT>Single</TD>
			<TD ALIGN=LEFT>std_case_5</TD>
		</TR>
	</TBODY>
</TABLE>
</BODY>

</HTML>

#### OUTPUT Table

<HTML>
<HEAD>
	
</HEAD>

<BODY TEXT="#000000">
<TABLE FRAME=VOID CELLSPACING=0 COLS=6 RULES=NONE BORDER=0>
	<COLGROUP><COL WIDTH=77><COL WIDTH=78><COL WIDTH=59><COL WIDTH=49><COL WIDTH=59><COL WIDTH=49></COLGROUP>
	<TBODY>
		<TR>
			<TD WIDTH=77 HEIGHT=17 ALIGN=LEFT><BR></TD>
			<TD WIDTH=78 ALIGN=LEFT>Transitions</TD>
			<TD WIDTH=59 ALIGN=LEFT>Multiple</TD>
			<TD WIDTH=49 ALIGN=LEFT><BR></TD>
			<TD WIDTH=59 ALIGN=LEFT>Single</TD>
			<TD WIDTH=49 ALIGN=LEFT><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT>States</TD>
			<TD ALIGN=LEFT>Multiple</TD>
			<TD ALIGN=LEFT>Single</TD>
			<TD ALIGN=LEFT>Multiple</TD>
			<TD ALIGN=LEFT>Single</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=LEFT>Sequencer</TD>
			<TD ALIGN=LEFT>Object</TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT><BR></TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=LEFT>Multiple</TD>
			<TD ALIGN=LEFT>Multiple</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT>Single</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=LEFT>Single</TD>
			<TD ALIGN=LEFT>Multiple</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=LEFT><BR></TD>
			<TD ALIGN=LEFT>Single</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=RIGHT SDVAL="1" SDNUM="1049;">1</TD>
			<TD ALIGN=RIGHT SDVAL="0" SDNUM="1049;">0</TD>
		</TR>
	</TBODY>
</TABLE>
</BODY>

</HTML>


</details>

