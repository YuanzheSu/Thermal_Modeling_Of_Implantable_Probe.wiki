## How to make COMSOL Multiphysics Simulation
*A quick starting guide using the implantable probe project as an example*.

***Disclaimer**: This guide is based purely on my experience and may subject to errors. The official website always provides detailed guides and forum posts for whatever question you may have.*

### Introduction
COMSOL is nothing but a partial differential equation (PDE) solver. Originated from MATLAB, COMSOL is a software that solves (coupled) PDE(s) numerically by splitting the region of interest into small meshes (called finite elements). The software tries to find the numerical value of interest for each element that satisfies the governing equation(s). In principle, making a good COMSOL model is easy given the following steps.

1. **Know the physics**. This software cannot help you discover new physics phenomenon which give rise to new physical equations. You have to tell it what equation(s) to solve and it will solve it for you. 

2. **Set the correct conditions**. The function itself in together with boundary conditions (BCs) determined the overall solution of the function. So setting the correct boundary conditions (in both time and space domain) is as important as choosing the correct equation sets.

3. **Tune the solver**. This include building a appropriate `mesh` and set the correct parameter for the `study`. It will be discussed in detail in their section.

In the later part of the wiki, I will introduce how I build the implantable probe simulation step by step.



[f1]: http://chart.apis.google.com/chart?cht=tx&chl=W=I\\times{}V\\times{}(1-EQE)
