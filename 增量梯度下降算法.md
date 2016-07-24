增量梯度下降算法：

# -*- coding:utf-8 -*-
# 增量梯度下降  y=1+0.5x
import sys
# 训练数据集
# 自变量x=(x0,x1)
x = [(1,1.15),(1,1.9),(1,3.06),(1,4.66),(1,6.84),(1,7.95)]
# 假设函数 h(x) = theta0*x[0] + theta1*x[1]
# y为理想theta值下的真实函数值
y = [1.37,2.4,3.02,3.06,4.22,5.42]
# 两种终止条件
loop_max=10000 # 最大迭代次数
epsilon=0.0001 # 精度
alpha=0.0005 # 步长
diff=0 # 每次实验时当前值与理想值间的差距
error0=0 # 上一次目标函数值之和
error1=0 # 当前次目标函数之和
m=len(x) # 训练数据条数

#init the parameters to zero
theta = [0,0]
count=0
finish=0
while count<loop_max:
	count+=1
	# 便利数据集 不断更新theta值
	for i in range(m):
		# 训练集代入，计算假设函数值h(x)与真实值y的误差值
		diff=(theta[0]+theta[1]*x[i][1])-y[i]
		# 求参数theta，增量梯度下降算法，每次只使用一组训练数据
		theta[0]=theta[0]-alpha*diff*x[i][0]
		theta[1]=theta[1]-alpha*diff*x[i][1]
		# 此时已经遍历了一遍训练集，求出了此时的theta值
        # 判断是否已收敛
        if abs(theta[0]-error0)<epsilon and abs(theta[1]-error1)<epsilon:
        	print "theta:[%f,%f]"%(theta[0],theta[1]),'error1:',error1
        	finish=1
        else:
        	error0,error1=theta
        if finish:
        	break;
print 'finish count:%s' %count
