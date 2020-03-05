**PFD:**  
![image](https://user-images.githubusercontent.com/59621282/75940855-ff29bf80-5e42-11ea-94a3-69c8eb19a24c.png)

**Stream Table:**  
Our process cannot be modeled in ASPEN. We modeled it through python (initial_mass_balance_optimization2.ipynb). The code is attached in the repository if interested. In addition, a stream table is not applicable to our problem. Our process is a semi-batch process. This means our stream compositions vary with time. Thus, our guidelines, defined by Professor Chad, is to develop a concentration profile of ethanol in the beer vessel over time. Below is the figure. 

![image](https://user-images.githubusercontent.com/59621282/75956893-b76c5d80-5e6d-11ea-86e1-4876e4499b80.png)      
Ethanol Concentration profile of Beer in the Vessel over Time

**Equipment Summary:**  
V-101:  
Horizontal  
Carbon Steel    
Volume of beer vessel = 4.764 m^3  
L = 2.70 m  
D = 1.5 m  

P-101:  
Centrifugal/electric drive  
Carbon Steel  
Power required = 65.61 kW  
85% efficient  
Discharge Pressure = 41 bar    

V-102:  
Membrane Operating Area = 1540000cm2   

P-102:  
Centrifugal/electric drive  
Carbon Steel   
Power required = 65.61 kW  
85% efficient  
Discharge Pressure = 41 bar    

V-103:  
Membrane Operating Area = 1540000cm2  

Screenshot of simulation:

- Pump power   
![image](https://user-images.githubusercontent.com/59622935/75956056-f4cfeb80-5e6b-11ea-86c7-2491269a02cc.png)   
Pump Power Estimate

[Python Code](https://github.com/ssp22/485Design-Project/blob/master/initial_mass_balance_optimization2.ipynb)