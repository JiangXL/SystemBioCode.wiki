# 1.ODE solver: #
Practice Finished individually, encouraging to discuss with team member, use reference material, and software (Matlab etc) to illustrate your thinking and result. You can choose question 1 and 2, or 1 and 3.  1. Try to write the matlab code to solve the enzymatic reaction kinetics without ODE solver (ode45, or any other odesolver), but do the integration yourself. You can modify the week2-3 matlab code, mm.m, mmfunc.m. The time step for the difference equation needs to be chosen carefully. You should choose two time step sizes, and compare the results.

## Reaction Formula-->ODE Formula: ##

$$[E]+[S]\rightleftharpoons[ES]\overset{k_2}{\rightarrow}[E]+[P]$$

After Simplifing Equations:

$$\frac{\mathrm{d} [S]}{\mathrm{d} t}=k_{-1}[ES]-k_1([E_0-[ES])$$

$$\frac{\mathrm{d} [ES]}{\mathrm{d} t}=k_{-1}[ES]+k_1[E][S]+k_2[ES]$$

## Euler Method ##
* Single Elular ODE (10 step, 100 step, best step in log, with ode45), time(100s -->1000s)
![1st oder Eular Solver](https://github.com/JiangXL/SystemBioCode/blob/master/Projecting/ElularSolver1oder.png)

![2nd oder Eular Solver(longtime)](https://github.com/JiangXL/SystemBioCode/blob/master/Projecting/2nd%20EluerSolver%20.png)

* Advante Elular ODE (10 step, 100 step , best step)

# Dilution of protein due to cell growth #

***
