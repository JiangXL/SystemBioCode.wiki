# Requirement
* 每个人都要用MATLAB写一个模拟100个以 上的 E.Coli 随机运动的程序，大家一定要互相交流。 
* 实验观察结果是每秒钟细胞大致运动20-30微米，不要求你们完全按照细菌运动的方式模拟，按照布朗运动的最简单方式模拟 ，假设 E.coli 数目不增长，不分裂
# Analysis 
_E.Coli_ is a Gram-negative, facultative anaerobic and nonsporulating bacterium. Cells are typically rod-shaped, and are about 2.0 $μm$ long and 0.25–1.0 $μm$ in diameter, with a cell volume of 0.6–$0.7μm^3$[1]. The thin straight filaments of bacteria calle pili, that enable it to attach to specific substrate, and thicker longer helical filaments, called flagella, that enable it to swim.
Typically, _E.Coli_ can tumble and swim in liquid. We define that the smooth segments of this random walk are called "run", and the erratic intervals are called "tumbles". Some esearch found that, run intervals are distributed exponentially, with short intervals are more probable. The mean of run intervals is about 1 second, varying somewhat from cell to cell, but the lengths of successive intervals are not correlated. It is reasonable, because  exponential distribution is memoryless. Tumble intervals also are distributed exponentially, with a mean of about 0.1s, but the value is the same from cell to cell.[2]

We stimulate 200 bacteria in a microfluicds channel($500 \mu m * 1000\mu m$) in 100s. We wonder how single bacteria motor which lead to random walk of population.

Frist, we assume that all the bacteria uniform distrubution in filed of $[-200\mu m,200 \mu m] *[-200 \mu m, 200 \mu m]$. Then every single bacteria random walk obey $N~(20\mu m,1)$ in 100s on X-axis and Y-axis seperatly. The result of demo show:
$$ <Distance_X(t)>\approx <Distance_Y(t)>\approx 0 ......(1.1)$$
$$ D=\frac{d<{Distance_X(t)}^2>}{2dt}\approx\frac{d<{Distance_Y(t)}^2>}{2dt}\approx20 \mu m^2 s^{-1}.....(1.2)$$

The result of D
假设E.coli服从布朗运动 单个粒子的布朗运动：粒子之间的碰撞以及与碰撞容器壁视为完美碰撞，即系统总动量、总能量守恒。方向、行程金和单次运动时间分别服从正态分布。 二维平面里，符合热力学尺度：30个粒子初始均匀分布-->x,y方向上，30个粒子运动开始时间服从正态分布 t~N(<t>,sigma1)统计上，粒子的数量复合玻尔兹曼分布。
# Conclusion

# Reference
1. https://en.wikipedia.org/wiki/Escherichia_coli
2. _E.Coli_ in Motion, p33. Howar C.Berg
