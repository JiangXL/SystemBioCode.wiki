# Qusetion
* 每个人都要用MATLAB写一个模拟100个以 上的 E.Coli 随机运动的程序，大家一定要互相交流。 
* 实验观察结果是每秒钟细胞大致运动20-30微米，不要求你们完全按照细菌运动的方式模拟，按照布朗运动的最简单方式模拟 ，假设 E.coli 数目不增长，不分裂。
# Analysis
E.coli is a Gram-negative, facultative anaerobic and nonsporulating bacterium. Cells are typically rod-shaped, and are about 2.0 μm long and 0.25–1.0 μm in diameter, with a cell volume of 0.6–0.7μm3[1]

假设E.coli服从布朗运动
单个粒子的布朗运动：粒子之间的碰撞以及与碰撞容器壁视为完美碰撞，即系统总动量、总能量守恒。方向、行程金和单次运动时间分别服从正态分布。
二维平面里，符合热力学尺度：30个粒子初始均匀分布-->x,y方向上，30个粒子运动开始时间服从正态分布 t~N(<t>,sigma1)-->

设2列独立的正随机变量序列![N](https://wikimedia.org/api/rest_v1/media/math/render/svg/d96c73f520497e5440a37f8f283ba93642d1eacb)和![N'](https://wikimedia.org/api/rest_v1/media/math/render/svg/69ff0dfeceb815f0e2fa5a44c310521cab421573)。定义![](https://wikimedia.org/api/rest_v1/media/math/render/svg/46aba99ef6165dcbdaf1acc90a1f876ddd85d5c3)

 ![Brown](https://wikimedia.org/api/rest_v1/media/math/render/svg/dabb31954c6e16c93afc1c9716346e18d1ce0d06)

为布朗运动。

建模要简洁，才能突出重点

Figure:
 1. Space distrubtion in round with size(10cm)， all the paritcal at a moment t0, one partical during the time in the space. 
 2.  

# Simulate Result

# Refence
[1] https://en.wikipedia.org/wiki/Escherichia_coli
[2] https://zh.wikipedia.org/wiki/%E5%B8%83%E6%9C%97%E8%BF%90%E5%8A%A8

# More
统计上，粒子的数量复合玻尔兹曼分布。