<script type="text/javascript"
   src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML">
</script>
$$ 此处插入公式 $$
\\( 此处插入公式 \\)

#Part A: Practice
##1. ODE solver:
>Practice Finished individually, encouraging to discuss with team member, use reference material, and software (Matlab etc) to illustrate your thinking and result. You can choose question 1 and 2, or 1 and 3.  1. Try to write the matlab code to solve the enzymatic reaction kinetics without ODE solver (ode45, or any other odesolver), but do the integration yourself. You can modify the week2-3 matlab code, mm.m, mmfunc.m. The time step for the difference equation needs to be chosen carefully. You should choose two time step sizes, and compare the results.

Reaction formula-->ODE formula:
 

* ODE45 Solver,  (Time, Time Log)
* Single Elular ODE (10 step, 100 step, best step in log, with ode45), time(100s -->1000s)
![1st oder Eular Solver](SystemBioCode/Projecting/ElularSolver1oder.png)
![2nd oder Eular Solver(longtie)](SystemBioCode/Projecting/ElularSolver2oder(longtie).png)
* Advante Elular ODE (10 step, 100 step , best step)