Welcome to the SAM_Revit wiki!

SAM_Revit is part of OpenSource SAM plugin. 

# How to use it
Our connection with Revit starts on version 2020.2
You can only use Dynamo Revit and Grasshopper on Rhino7Inside currently version 7.0.20314.3001, 09/11/2020. 

We support now push and pull SAM object from and to Revit. 

[Example WIP Video](https://www.youtube.com/watch?v=2gxGOMbanvw)  
[Example WIP Video 1](https://youtu.be/crGGQk_-dtA)

## Issue and requirement

0. Currently support SI units. 

1. Currently it could happened when I set up model with shared coordinate that elements are imported in wrong place
at current stage try to Link architect model using Internal Origin to Internal Origin.

2. Due to units, please make sure you open model and set **Project units** -> **Length** to **Meter**

3. Make sure you close first GH, Rhino and then Revit otherwise it can crush Revit. 

4. Please use [SAM template](https://github.com/HoareLea/SAM_samples/tree/master/Revit) as your Revit template. 

5. Before you push SAM to Revit, run component **SAMAnalytical.RevitCheck** to see if there is any warning, error that could cause problem during push to Revit.
