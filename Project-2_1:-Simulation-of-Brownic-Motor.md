# Project2.1:Requirement
* 每个人都要用MATLAB写一个模拟100个以 上的 E.Coli 随机运动的程序，大家一定要互相交流。 
* 实验观察结果是每秒钟细胞大致运动20-30微米，不要求你们完全按照细菌运动的方式模拟，按照布朗运动的最简单方式模拟 ，假设 E.coli 数目不增长，不分裂

# Analysis ([Prj2_1and2](https://github.com/JiangXL/SystemBioCode/blob/master/Projecting/Prj2_1and2.m))
_E.Coli_ is a Gram-negative, facultative anaerobic and nonsporulating bacterium. Cells are typically rod-shaped, and are about 2.0 $μm$ long and 0.25–1.0 $μm$ in diameter, with a cell volume of 0.6–$0.7μm^3$[1]. The thin straight filaments of bacteria calle pili, that enable it to attach to specific substrate, and thicker longer helical filaments, called flagella, that enable it to swim.

Typically, _E.Coli_ can tumble and swim in aqueous media. We define that the smooth segments of this random walk are called "run", and the erratic intervals are called "tumbles". Some esearch found that, run intervals are distributed exponentially, with short intervals are more probable. The mean of run intervals is about 1 second, varying somewhat from cell to cell, but the lengths of successive intervals are not correlated. It is reasonable, because  exponential distribution is memoryless. Tumble intervals also are 0distributed exponentially, with a mean of about 0.1s, but the value is the same from cell to cell.[2]

For random walk of bacteria population, we can find that,
$$ E_x(X(t))=\overline{X(t)}=0  $$
$$ Var(X(t))=\overline{{X(t)}^2}-{\overline{X(t)}}^2=\overline{{X(t)}^2}=2Dt$$

We stimulate 200 bacteria in a microfluicds channel($500 \mu m * 1000\mu m$) in 100s. We wonder how single bacteria motor which lead to random walk of population. The speed of "run" is setted to $20 \mu ms^{-1}$.[3]
### Single bacteria run in pseudo gassuis distribution
Frist, we assume that all the bacteria uniform distrubution in filed of $[-200\mu m,200 \mu m] *[-200 \mu m, 200 \mu m]$. Then every single bacteria random walk obey $N~(0,1)$ in 100s on X-axis and Y-axis seperatly. The result of population demo shows: (Every X(t) mean the position of particle at time t refre to start point)
$$ \overline{X(t)}\approx \overline{Y(t)}\approx 0 ......(1.1)$$
$$ D = \frac{d\overline{{X(t)}^2}}{2dt}\approx\frac{d\overline{{Y(t)}^2}}{2dt}\approx20 \mu m^2 s^{-1}.....(1.2) $$

For single bacteria, both mean of distance and square mean are more variable, but reasonable. Because we assume time of single _E.Coli_ "run" obey $ N(0,1)$(including negative direction).  In fact, results can be proved by some stastical method. However mean of $ Speed*N(0,1)$ is no clear in biology, even may not make sence.  
![pseudo gassuis distribution](https://github.com/JiangXL/SystemBioCode/raw/master/Projecting/2_randn_Statistical.png)
### Single bacteria run in exponential distribution
So, we try to use exponential distribution with "run" and "tumble".  Because exponential distributin is memorryless, so it maybe suitable to _E.Coli_ which only has single cell! We set that the run intervals obey exponential distribution with mean of 1s, and tumble intervals obey exponential distribution with mean of 0.1s. _E.Coli_ change direction random uniformly. The time of run is setted by eqution(1.3).
$$ time=\frac{t_{run}^2}{t_{run}+t_{tumble}}......(1.3)$$
Finally, It also show:
$$ \overline{X(t)}\approx \overline{Y(t)}\approx 0 ......(1.4)$$
$$ D = \frac{d\overline{{X(t)}^2}}{2dt}\approx\frac{d\overline{{Y(t)}^2}}{2dt}\approx20 \mu m^2 s^{-1}.....(1.5) $$
![exprnd ](https://github.com/JiangXL/SystemBioCode/raw/master/Projecting/2_exprnd_ratio_Statistical.png)
It also suggests random walk of bacteria. Brownian motion also can be modeled by bionomal distrubution.[4]

Above algorithm trouble in time. Because we do cycle to calculate the run time and tumbles time by normal distribution or exponential distribution in every frame. We are recalculate the time in constant time step! But fortunatly, it work at end, where some stastical priciple work.

# Conclusion
Both normal distribution and exponential show similar result to simulate the random walk of _E.Coli_. Exponential distribution seem to represent more direct meant of biology. The big confusion is what do probility mean in total process. And it seem that $Var(X(t)) \propto t$ if $E(X(t))\approx 0$. So more argument should be pushed. We should be very carefully to deal with statistics, or result may don't make sence totally!

# Reference and Reading List
1. https://en.wikipedia.org/wiki/Escherichia_coli
2. _E.Coli_ in Motion, p33. Howar C.Berg(2003).
3. _E.Coli_ in Motion, p35. Howar C.Berg(2003).
4.  Random walk models in biology, E.A.Codling et al.(2008)
5.  http://staff.ustc.edu.cn/~yjdeng/TSP2016/ppt/C11.pdf