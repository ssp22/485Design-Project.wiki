# Abstract <br>
Non-alcoholic(NA) beer can be produced from beer using reverse osmosis (RO), a membrane separation technique. NA beer has the advantage of being free from state excise duties. First, the beer goes through a pre-concentration step to reduce the volume of the feed beer by passing it through membrane modules. Then, there is a diafiltration step where the alcohol is washed out, further reducing the alcohol content in the beer. The beer can also be adjusted further by adding water to achieve the desired alcohol content. In this paper, we will examine ways to simulate the process using HYSYS software, such as ASPEN, and use design heuristics to determine the appropriate equipment. With the information attained, an economic analysis will be used to determine the minimum capacity of NA beer needed(barrels/year(BPA)) to return at least 15%, 20%, 25%, 30%, and 35% IRR on the invested capital costs. 

# Block flow diagram
![image](https://user-images.githubusercontent.com/59622935/75406485-68e71e00-58c5-11ea-9d01-6898ca43aeab.png)

# ASPEN Plan

Our process has no reactor. However, it has a membrane osmosis unit and diafiltration unit, both of which are especially hard to model using Aspen. Alshehri et. Al [6] used a USER 2 model, which was linked to a user-supplied Fortran subroutine. Modeling a membrane separator using Aspen will require inputs using an excel spreadsheet. These inputs include the number of components in the feed stream, the feed molar flow rate of each component, and the feed temperature and pressure, as well as membrane design parameters. Parameters such as membrane area can be modified to optimize the retentate purity. 

Alternatively, since we do not really know how to create Fortran subroutines, a Python program can be used to simulate the separation using basic principles of membrane distillation. We can use results from the Python model to model inlet and outlet flow rates and compositions that are input to a perfect separator block within Aspen. 

### Reverse Osmosis

Reverse Osmosis is the process of transporting solvent through a membrane from a higher concentration of solutes to that of a lower concentration. This is achieved by applying a pressure on feed greater than the sum of the osmotic pressure and pressure of the permeate. Below is an illustration of reverse osmosis[3].

![image](https://user-images.githubusercontent.com/59621282/75416488-406e1c80-58e3-11ea-993b-5e539a9acc63.png)

In our scenario, water and ethanol will be permeable through the membrane, making up the permeate. Other components of beer will remain in the retentate and be recycled back into the beer tank. To determine the degree of separation attainable, rates of mass transport must be calculated. For water, the rate of mass transport[3] is

![image](https://user-images.githubusercontent.com/59621282/75420267-8aa7cb80-58ec-11ea-92b5-1dd13e98887e.png)

where P_M = permeance, l_m = thickness of membrane, delta P = P_feed - P_permeate, and delta pi = pi_feed - pi_permeate. The osmotic pressure of each side of the membrane is determined by 

![image](https://user-images.githubusercontent.com/59621282/75420943-06564800-58ee-11ea-91c9-02c1a698aec9.png)

where v = specific volume of the liquid, x = mole fraction, gamma = activity coefficient, R = gas constant, and T = temperature. 

For the flux of solutes(e.g. ethanol), the following equation[3] is 

![image](https://user-images.githubusercontent.com/59621282/75420894-ed4d9700-58ed-11ea-9a04-a5cff3d93b50.png)

where K is the solute solubility through the membrane and D is the diffusion through the membrane. For simplicity, we are going to neglect resistances in the fluid boundary layers and denote c(s) as the concentration of solute on the **feed side** and concentration of solute on the **permeate side**. Below depicts the concentration profiles for solute transport through the membrane if resistances in fluid boundary layers are not negligible[3]. 

![image](https://user-images.githubusercontent.com/59621282/75420508-01dd5f80-58ed-11ea-8897-c4b021ac3e3a.png)

# Thermodynamic method <br>

According to several sources, modeling the de-alcoholization of beer is especially tricky using HYSYS software. The analytical methods used in papers that we have found include:<br>
	• Wilson-2 (adjusted by Iglesias et. Al) [1]<br>
	• UNIQUAC [2]<br>
From the flowchart used in Fig. 1 of the Aspen user manual "Don’t Gamble with Physical Properties for simulations" [4], we determined that most components used in our system (alcohol/water/sodium) were polar components. Moreover, ethanol and sodium are electrolytes. Further separation of these components could be achieved using a distillation process to remove excess ethanol from the process. We decided to use an NRTL method to model our beer separation process.
We leaned towards using UNIQUAC, a subset of NRTL, because it is a variant of the Wilson method that takes into account partial miscibility and differently sized particles. [5]

# Initial cost estimate for the process

The total raw material cost of beer can be estimated as: <br>
(cost of raw materials - cost of products) <br>

 = Cost of beer + cost of water - cost of non-alcoholic beer <br>
 = (Cost of beer - cost of non-alcoholic beer) + cost of water  <br>

From an online source, we obtained a breakdown cost of beer that included all costs of packaging, distribution, marketing to get a complete raw material cost estimate: [7]

![image](https://user-images.githubusercontent.com/59621282/75422162-d0669300-58f0-11ea-818a-8e8f262a3613.png)

This provides a total difference of $0.62/128 fl.oz of beer. However, a more accurate estimate can be provided through state by state excise duties

![image](https://user-images.githubusercontent.com/59621282/75422144-c349a400-58f0-11ea-9263-877956646eb1.png)


This, however, does not account for capital costs, which will significantly bring down the profit margin.

## References

[1] https://web.wpi.edu/Pubs/E-project/Available/E-project-042219-161319/unrestricted/MQP_Paper.pdf <br>
[2] https://www.sciencedirect.com/science/article/pii/S0963996915301071 <br>
[3] Seader, J. D., & Henley, E. J. (2010). Separation process principles. Chichester: John Wiley.  
[4] "Don’t Gamble with Physical Properties for simulations" <br>
[5] https://www.sciencedirect.com/science/article/pii/S0376738812004255 <br>
[6] ALshrhri et al (shown in code tab) <br>
[7] https://www.huffpost.com/entry/craft-beer-expensive-cost_n_5670015 <br>
