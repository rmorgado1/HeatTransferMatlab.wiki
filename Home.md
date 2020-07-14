# Welcome to my HeatTransferMatlab wiki!

This repository is open for educational purposes only. If you are an engineering grad or undergrad student starting to use MATLAB or studying FEM, this is a good project to look at. Some advanced plotting features may be useful for your MATLAB project.

## Problem statement
Given a 2D thin plate in thermal equilibrium, develop the temperature profile of it using a FEM considering:
* Only conduction of heat within the plate;
* Rectangle plate of 40cm x 20cm;
* Left and right side of the plate are kept at 20 Celsius degrees;
* Initial condition of thermal equilibrium at 20 Celsius degrees;
* Temperature profile of the bottom side described by T(x) = 20*(1+(x^3)*(40-x)), x (0,40);
* No heat exchange between the top side of the plate and the surroundings.