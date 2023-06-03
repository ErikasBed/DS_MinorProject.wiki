The goal of the test plan is to verify that the developed system is performing as expected, including reading the sensor data, computing it accordingly to the inverse kinematic model and successfully controlling the motor. Besides the intended operation, system should have a certain level of fault tolerance, which is achieved by applying hardware and software redundancy strategies. In addition, system should provide a membership service to easily adapt data transfer and integrity between different nodes of the system, allowing to add or remove trailers without need to change the algorithm by the user.
The test plan will be executed following the previously estimated FMEA results, however, due to time constraints and the opportunity to fix certain types of faults by simply implementing more hardware redundancy, which can be achieved relatively easily, but brings a little necessity to perform it, the issues aimed to be fixed were narrowed down to 3 groups:
1.	Loss of a Truck. Failures associated with a loss of the truck are noted as #1, #7 and #12 in the table X.
2.	Loss of a Trailer. Failures #2, #5, #8 and #12 represent the loss of the Trailer.
3.	Uncertainty of the signals. Faults related to signals being tampered with are mentioned in faults #6 and #13.
The scope of the testing will be limited to the control algorithm of the system, fault tolerance of previously mentioned 3 groups of faults, as well as basic membership service. Table below represents the steps that has to be checked to either pass or fail functionality of the system. The test happens mostly by verifying if architecture works as intended, as well as disconnecting/connecting power, CAN communication and sensor wires to verify that applied fault tolerance measures are working. Test will be performed without changing the algorithm, but using HANTune and *Software for CAN readings in RT*.
Table (*): Test plan execution. 


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/37060/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/37060/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-size:10.0pt;
	font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border:1.0pt solid windowtext;
	white-space:normal;}
.xl64
	{font-size:10.0pt;
	font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:none;
	white-space:normal;}
.xl65
	{font-size:10.0pt;
	font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;
	white-space:normal;}
.xl66
	{font-size:10.0pt;
	font-family:Tahoma, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:none;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72" lang=EN-US style='tab-interval:36pt;
word-wrap:break-word'>



N.O. | Step | Pass if
-- | -- | --
1 | Connect one cart to the tractor and verify if   it can control the motor depending on both desired rotation angle and   articulation angle of the first cart. | Motor is being controlled correctly per   kinematic model by changing two potentiometer values.
2 | Connect one more cart, and verify if motor is   controlled by 3 inputs | Motor is being controlled correctly per   kinematic model by changing three potentiometer values. Both carts sequence   is known to the main controller and End-of-Line resistor switches   accordingly.
3 | Disconnect last cart, and verify if motor   control is back to two inputs. | Motor is being controlled correctly per   kinematic model by changing mentioned potentiometer values.
4 | Disconnect the power source of the main   tractor. Verify if main tractor role switches to the redundant tractor. | Motor control continues as intended, main   tractor role moves to a secondary tractor.
5 | Without recovering the system, disconnect the   motor control PWM signal of the new main tractor, and verify that a third   tractor receives control of the motor by becoming main tractor. | Motor control continues as intended after   some time, allowing to create a deviation fault, thus the control of the   motor and role of the main tractor is reassigned to the third redundant   tractor.
6 | Recover the system and connect second   trailer. Disconnect one of each tractors | Motor is being controlled correctly per   kinematic model by changing three potentiometer values. Both carts sequence   is known to the main controller.
7 | Disconnect a single CAN communication channel   of each Tractor-Cart and Cart-Cart connection. Verify motor control   continues. | Motor is still  controlled correctly per kinematic model by   changing three potentiometer values. Both carts sequence is known to the main   controller.
8 | Recover the system. Disconnect the   potentiometer connection going to the first cart. | Motor is still  controlled correctly per kinematic model by   changing three potentiometer values.
9 | Recover the system. Disconnect the   potentiometer connection going to the second cart. | Motor is still  controlled correctly per kinematic model by   changing three potentiometer values.
10 | Recover the system. Using the HANTune,   manipulate the values sent by the single communication channel. Verify that   the tampered values are dismissed by the tractor. | Tractor places the CAN channel or a cart into   a TimeOut mode, which means for certain period of time the values sent by   that channel/cart are dismissed and data sent by redundant channels are   controlling the motor.



</body>

</html>
