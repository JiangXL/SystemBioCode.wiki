# Requirement
* 每个人都要用MATLAB写一个模拟100个以 上的 E.Coli 随机运动的程序，大家一定要互相交流。 
* 实验观察结果是每秒钟细胞大致运动20-30微米，不要求你们完全按照细菌运动的方式模拟，按照布朗运动的最简单方式模拟 ，假设 E.coli 数目不增长，不分裂

# Analysis 
E.coli is a Gram-negative, facultative anaerobic and nonsporulating bacterium. Cells are typically rod-shaped, and are about 2.0 $μm$ long and 0.25–1.0 $μm$ in diameter, with a cell volume of 0.6–$0.7μm^3$[1] 
 
假设E.coli服从布朗运动 
单个粒子的布朗运动：粒子之间的碰撞以及与碰撞容器壁视为完美碰撞，即系统总动量、总能量守恒。方向、行程金和单次运动时间分别服从正态分布。 
二维平面里，符合热力学尺度：30个粒子初始均匀分布-->x,y方向上，30个粒子运动开始时间服从正态分布 t~N(<t>,sigma1)

设2列独立的正随机变量序列![N](https://wikimedia.org/api/rest_v1/media/math/render/svg/d96c73f520497e5440a37f8f283ba93642d1eacb)和![N'](https://wikimedia.org/api/rest_v1/media/math/render/svg/69ff0dfeceb815f0e2fa5a44c310521cab421573)。定义![](https://wikimedia.org/api/rest_v1/media/math/render/svg/46aba99ef6165dcbdaf1acc90a1f876ddd85d5c3)
 ![Brown](https://wikimedia.org/api/rest_v1/media/math/render/svg/dabb31954c6e16c93afc1c9716346e18d1ce0d06)
为布朗运动。
统计上，粒子的数量复合玻尔兹曼分布。

We define that the smooth segments of this random walk are called "run", and the erratic intervals are called "tumbles". Some research found that, run intervals are distributed exponentially, with short intervals are more probable. The mean of run intervals is about 1 second, varying somewhat from cell to cell, but the lengths of successive intervals are not correlated. It is reasonable, because  exponential distribution is memoryless. Tumble intervals also are distributed exponentially, with a mean of about 0.1s, but the value is the same from cell to cell.[2]

# Conclusion

# Reference
1. https://en.wikipedia.org/wiki/Escherichia_coli
2. Motion in Bacteria
