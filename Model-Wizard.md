I will assume we'll be using the GUI version (instead of the command line version) of COMSOL and I will start from the startup page.

![Startup page](https://github.com/YuanzheSu/Thermal_Modeling_Of_Implantable_Probe/blob/master/assets/wiki/1.png)
Selecting Model Wizard is recommended. 

### Space Dimension
![Space Dimension](https://github.com/YuanzheSu/Thermal_Modeling_Of_Implantable_Probe/blob/master/assets/wiki/2.png)

The first step in a model wizard is to select the space dimension. In general, the lower the dimension, the faster the model runs and the more accurate the results are. For our project, a 3D model is built.

### Select Physics

The second thing to do is to select physics. The importance of this is addressed in the Introduction section. For our project, we chose `Heat Transfer in Solids`. It can be founded in the `Heat Transfer` module and can also be searched. After click add, the added physics interface will be shown in the bottom left corner.

![Physics_Heat Transfer](https://github.com/YuanzheSu/Thermal_Modeling_Of_Implantable_Probe/blob/master/assets/wiki/3.png)

Note this is doing 'SinglePhysics' simulation. To do 'Multiphysics' simulation, it is recommended to look through the module to see if COMSOL have the built-in multiphysics condition. For example, we can find `Laser Heating` under the `Heat Transfer` module. And after we click add, we can find that two physics module `Eelectromagnetic Waves, Beam Envelopes` and `Heat Transfer In Solids` are added. Also, a multiphysics module `Electromagnetic Heating` is also added to couple the above two physics module together. This should meet our need to simulate laser heating questions. 

![Physics_Laser Heating](https://github.com/YuanzheSu/Thermal_Modeling_Of_Implantable_Probe/blob/master/assets/wiki/4.png)

If the desired physical condition is not included in the COMSOL built-in library, we must add the physics module one by one, and then manually couple them later in the program (not discussed in this wiki).

### Select Study

The final step in the model wizard is to choose a study. `Stationary` and `Time Dependent` are the common choices. For our project, we chose a stationary study.


![Select Study](https://github.com/YuanzheSu/Thermal_Modeling_Of_Implantable_Probe/blob/master/assets/wiki/5.png)
 