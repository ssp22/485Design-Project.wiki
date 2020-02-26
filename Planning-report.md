#Abstract <br>
Non-alcoholic beer can be produced from beer using Membrane reverse osmosis (RO). First, the beer goes through a pre-concentration step to reduce the volume of the feed beer where the beer is passed through membrane modules. Then there is a diafiltration step where the alcohol is washed out, further reducing the alcohol content in the beer. The beer can also be adjusted further by adding water to achieve the desired alcohol content. Next, CO2 levels and hop extract levels are adjusted to give the beer it's characteristic flavor. In this paper we will examine ways to simulate the process using HYSYS software such as ASPEN and use design heuristics to determine the appropriate equipment. Next an economic analysis will be used to estimate design costs. 

# Initial information gathered about the process method <br>

According to several sources, modelling the de-alcoholization of beer is especially tricky using HYSYS software. The analytical methods used in papers that we have found include 
	• Wilson-2 (adjusted by Iglesias et. Al)
	• Uniquac
From the flowchart used in fig 1 of the aspen user manual "Don’t Gamble with Physical Properties for simulations", we determined that most components used in our system (alcohol/water) were polar components. Ethanol is a weak electrolyte, however beer overall contains sodium - a strong electrolyte. . Further separation of these components could be achieved using a distillation process to remove excess ethanol from the process. We decided to use an NRTL method to model our beer separation process
We leaned towards using UNIQUAC because it is a variant of the Wilson method that takes into account partial miscibility and differently sized particles

Initial Kinetic Data within the process:

Our process has no reactor, however it has a membrane osmosis unit and diafiltration unit. This is especially hard to model using Aspen. Alshehri et. Al used a USER 2 model which was liked to a user-supplied Fortran subroutine. Modelling a membrane separator using aspen will require inputs using an excel spreadsheet. These inputs include the number of components in the feed stream, the feed molar flow rate of each component, and the feed temperature and pressure, as well as membrane design parameters. Parameters such as membrane area can be modified to optimize the retentate purity. 

Alternatively, since we do not really know how to create Fortran subroutines, a Python program can be used to simulate the separation using basic principles of membrane distillation. We can use results from the Python model to model inlet and outlet flow rates and compositions that are input to a perfect separator block within Aspen. 

# Initial cost estimate for alcoholic beer
https://www.huffpost.com/entry/craft-beer-expensive-cost_n_5670015
Item	Cost in $/128 fl. oz
Raw materials	1.31
labor	.15
Excise taxes	0.62
Shipping	0.67
Distribution	2.73
Packaging	1.50
total	$6.98/fl oz


Initial manufacturing cost estimate for non-alcoholic beer
Item	Cost in $/128 fl. oz
Raw materials	1.31
labor	.15
Excise taxes	0.00
Shipping	0.67
Distribution	2.73
Packaging	1.50
total	$6.36/fl oz


This provides a total difference of $0.62/128 fl.oz of beer however a more accurate estimate can be provided through state by state excise duties
State	Excise duties ($/gal)
Alabama	1.05
Georgia	1.01
California	0.20
Texas	0.20
Florida	0.48

Since this is probably an internal process, raw material costs will not provide the best profit estimate for the dealcoholization of beer. 