````
#!/usr/bin/python
#coding=utf-8
import math
import numpy as np
from numpy import shape, ones, arange
from array import array

def loadDataSet():
    dataMat=[];labelMat=[]
    fr=open('testSet.txt')
    for line in fr.readlines():
        lineArr=line.strip().split()
        labelMat.append(int(lineArr[2]))
        dataMat.append([1.0,float(lineArr[0]),float(lineArr[1])])        
    return dataMat,labelMat

def sigmoid(inx):
    return 1.0/(1+np.exp(-inx))

# 梯度上升算法
def gradAscent(dataMatIn,labelMatIn):
    dataMatrix=np.mat(dataMatIn)
    labelMatrix=np.mat(labelMatIn).transpose()
#     print dataMatrix
#     print labelMatrix
    m,n=shape(dataMatrix)
    print m
    print n
    alpha=0.001
    maxcycles=500
    weights=ones((n,1)) 
    for k in range(maxcycles):
        h=sigmoid(dataMatrix*weights)
        error=labelMatrix-h
        weights=weights+alpha*dataMatrix.transpose()*error
    return weights

# 随机梯度上升算法
def stocGradAscent(dataMatIn,labelMatIn):
    m,n=shape(dataMatIn)
    alpha=0.01
    weights=ones(n)
    print weights
    for i in range(m):
        # print dataMatIn[i]
        h=sigmoid(sum(dataMatIn[i]*weights))
        error=labelMatIn[i]-h
        weights=weights+alpha*error*dataMatIn[i]
    return weights
        
# 改进的梯度上升算法
def stocGradAscent1(dataMatIn,labelMatIn):
    m,n=shape(dataMatIn)
    weights=ones(n)
    numIter=150
    for j in range(numIter):
        dataIndex=range(m)
        for i in range(m):
            alpha=4.0/(1.0+i+j)+0.01
            randIndex=int(np.random.uniform(0,len(dataIndex)))
            h=sigmoid(sum(dataMatIn[randIndex]*weights))
            error=labelMatIn[randIndex]-h
            weights=weights+alpha*error*dataMatIn[randIndex]
            del(dataIndex[randIndex])
    return weights
            

def plotBestFit(weights):
    import matplotlib.pyplot as plt
    dataMat,labelMat=loadDataSet()
    dataArray=np.array(dataMat)
    # print dataArray
    n=shape(dataArray)[0]
    xcord1=[];ycord1=[]
    xcord2=[];ycord2=[]
    for i in range(n):
        if int(labelMat[i])==1:
            xcord1.append(dataArray[i,1])
            ycord1.append(dataArray[i,2])
        else:
            xcord2.append(dataArray[i,1])
            ycord2.append(dataArray[i,2])
    fig=plt.figure()
    ax=fig.add_subplot(111)
    ax.scatter(xcord1,ycord1,s=30,c='red',marker='s')
    ax.scatter(xcord2,ycord2,s=30,c='green')
    x=arange(-3.0,3.0,0.1)
    y=-(weights[0]-weights[1]*x)/weights[2]
    ax.plot(x,y)
    plt.xlabel('X1')
    plt.ylabel('X2')
    plt.show()

in1,in2=loadDataSet()
#ws=gradAscent(in1,in2)
print in1
print np.array(in1)
ws=stocGradAscent1(np.array(in1), in2)
print ws
plotBestFit(ws)
    
        
````  
        