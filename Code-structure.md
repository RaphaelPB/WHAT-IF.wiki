`last updated: 27 February 2020 by Raphael (rapp@env.dtu.dk)`  
The decision-support tool can be used in single-run mode or in scenario mode:

* **WHATIF_main.py** 
Single run of the model, collects the parameters from the data module, creates an hydroeconomic optimization model, solves it and exports the results 
* **WHATIF_scenario.py** 
Multiple runs of the model, collects the parameters from the data module, creates an hydroeconomic optimization model, 
solves it for all specified scenarios and exports the results for each scenario as well as a synthesis of all scenarios
* **WHATIF_scenario_mpc.py** 
Same with the possibility of using the Model Predictive Control (MPC) framework which avoids the perfect foresight assumption

The **bin** folder contains the main libraries for the decision support tool:

* **data_collection.py**
Collects the data from the excel files (MainFile, WaterModule, AgricultureModule, CropMarketModule, EnergyModule) into a python object
* **hydroeconomic_optimization.py** 
Formulates the optimization problem of the water-energy-food management (and investments at a later stage) 
* **result_analysis.py**
Performs the analysis of the results and exports them towards the excel/python files 
* **model_predictive_control.py**
Routines for the Model Predictive Control (MPC) framework

The **Data** folder contains the requiered data for the different modules:

* **MainFile.xlsx** Is the configuration file, specifying the time steps, options and scenarios that are used by the model.
* **WaterModule.xlsx** Data supporting the Water module, including the hydrology (runoff, evapo-transpiration, precipitation, groundwater recharge, catchments …), the reservoirs and the environmental requirements
* **AgricultureModule.xlsx** Data supporting the Agriculture module, including farming zones, farm types, crops and cultures characteristics.
* **CropMarketModule.xlsx** Data supporting the crop market module, including crop markets, demands, value of crops, transport routes and food security constraints.
* **EnergyModule.xlsx** Data supporting the energy production and energy markets modules, including hydropower plants, other power plants, power technologies, fuels, energy markets, demands, value of energy and transmission lines.