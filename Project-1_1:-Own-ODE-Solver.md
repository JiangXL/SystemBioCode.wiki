3146c0
6
$$[E]+[S]\rightleftharpoons[ES]\overset{k_2}{\rightarrow}[E]+[P]$$
0c88b3
7
3146c0
8
After Simplifing Equations:
9
10
$$\frac{\mathrm{d} [S]}{\mathrm{d} t}=k_{-1}[ES]-k_1([E_0-[ES])$$
11
12
$$\frac{\mathrm{d} [ES]}{\mathrm{d} t}=k_{-1}[ES]+k_1[E][S]+k_2[ES]$$
13
14
## Euler Method ##
24370a
15
* 1st order Euler ODE Solver (10 step, 100 step, 1000 step, 100s)
16
   $$y_{n+1}\approx y_n+(x_{n+1}-x_n)f_n$$
3146c0
17
![1st oder Eular Solver](https://github.com/JiangXL/SystemBioCode/blob/master/Projecting/ElularSolver1oder.png)
24370a
18
* 2nd order Eular ODE Solver (10 step, 100 setp, 1000 step, 100s ,1000s)
19
$$ y_(n+1)\approx y_n+\frac{x_{n+1}-x_n}{2}(f_n+f_{n+1})  $$
20
![2nd order Eular ODE Solver](https://github.com/JiangXL/SystemBioCode/blob/master/Projecting/2nd%20EluerSolver%20.png)
3146c0
21
![2nd oder Eular Solver(longtime)](https://github.com/JiangXL/SystemBioCode/blob/master/Projecting/2nd%20EluerSolver%20.png)
2fbfc6
22
23
** Results: **
24
24370a
25
 * The more step and the more close to reality. By low step, the stimulation is unstable.
26
 * The longer time and the more steps are need,
27
 * 2nd order are moer reasonable than 1st order odesolver.
0c88b3
28
29
# Dilution of protein due to cell growth #
24370a
30
**a.** A single bacterial cell at time $t=0$ has volume $V_0$. After a time interval $T_d$, the doubling time, the cell grows and divides into two cells, each of volume $V-0$; after another interval $T_d$, there are four cells and so on.
68a32d
31
32
**b.** Show that the combined volume of cells at time t may be written as $$V(t)=V_0e^{(\gamma t)}$$ Find \gamma in the terms of $T_d$. The protein X is created at some rate k(t), so that the total number of molecules of X satisfies 
33
$\frac{dn}{dt}=k(t)$ . Show the concentration $[X]=\frac{n}{V}$ satisfies 
34
$$\frac{d[X]}{dt} = k(t)V−\gamma[X]$$
24370a
35
Discuss the origin of the decay term. 
68a32d
36
2fbfc6
37
**c.** In addition to the term derived in (b), there should be an extra term that takes into account the degradation of protein by proteinase, which we can model by the effective reaction X→δφ . Modify the equation in part (b) in include protein degradation.
38
39
_proof:_
40
41
* b: 
42
$$ V(t)=V_0 2^{\frac{t}{T_d}}=V_0e^{\frac{In2t}{T_d}}=V_0e^{\gamma t} $$
43
$$\Rightarrow \gamma=\frac{In2}{T_d}  $$
44
45
$$\frac{d[X]}{dt}=\frac{\frac{n}{V}}{dt}=\frac{Vdn}{V^2dt}+\frac{ndV}{V^2dt}=\frac{k(t)}{V}+\frac{nV_0\gamma}{V}=\frac{k(t)}{V}+\gamma[X]$$
46
