# -*-coding:utf-8 -*-
from __future__ import absolute_import
import os
import tensorflow as tf
import numpy as np
from scipy.fftpack import fft2

input=tf.random_normal(shape=[1,3,3,2])
out=tf.layers.conv2d(input,filters=3,kernel_size=[2,2],padding="same", activation=tf.nn.relu, bias_initializer=tf.ones_initializer )         #

sess=tf.InteractiveSession()
sess.run(tf.global_variables_initializer())

params=tf.global_variables()
kernelv,bias,inputv,outv=sess.run([params[0],params[1], input,out])

print "kernel:", kernelv
print "bias:", bias
print "inputv:", inputv
print "outv:", outv

# inputv[0,1,1,1]*kernelv[w,h,c,0]
# [2,2,2,2]
# inputs [1,3,3,2]
# kernes [2,2,2,3]
# outs[1,3,3,3]
out2=np.zeros(shape=[3,3,3])
pix=0
for ft in range(3):          # 输出通道
    for oh in range(3):      # 输出高度
        for ow in range(3):  # 输出宽度
            sum1 = 0
            for ch in range(2):  # 核的高度；
                for ww in range(2): # 窗口宽
                    for wh in range(2): # 窗口高
                        xi=ow+ww
                        yi=oh+wh
                        if xi>2 or yi>2:
                            pix=0
                        else:
                            pix=inputv[0,xi,yi,ch]
                        sum1+=pix*kernelv[ww,wh,ch,ft]
            sum1+=1
            out2[ow,oh,ft]=max(sum1,0)
print "out2:", out2






















# from low_lever_sdrec.image_input import DataSre, frequency, view
#
# train_path = "/home/desktop/Documents/develop/data/test"
# train_data=DataSre(train_path)

# input=tf.Variable(tf.random_normal(shape=[1, 4, 4, 1], mean=225))
#
# bnoutput=tf.layers.batch_normalization(input,training=True)

# output=tf.layers.conv2d(input,filters=8, kernel_size=[5, 5], strides=(2, 2), padding="valid")
#
# poolout1=tf.layers.max_pooling2d(input,pool_size=[5,5],strides=[2,2], padding="valid")  # 14*14
#
# pool6_flat = tf.reshape(poolout1, [-1, 5 * 5 * 2])
#
# dense1 = tf.layers.dense(inputs=pool6_flat, units=40, activation=tf.nn.relu)
#
# dropout=tf.layers.dropout(dense1,rate=0.8,training=True)
#
# poolout2=tf.layers.max_pooling2d(input,pool_size=[3,3],strides=[2,2], padding="valid")  # 12*12



# denseout3=tf.layers.dense(input,units=10, activation=tf.nn.relu)
# tf.layers.max_pooling2d(inputs=,pool_size=, strides=, padding=,)

# tf.nn.conv2d

# tf.layers.dense()
# tf.layers.dropout(input,rate,noise_shape=, seed=,training=,name=)

# output2=tf.layers.conv2d(output,filters=8, kernel_size=[3, 3], padding="SAME")
# with tf.Session() as sess:
#     sess.run(tf.global_variables_initializer())
#
#     train_param = tf.global_variables()
#
#     print "input:",sess.run(input)
#     print "bn_output:", sess.run(bnoutput)
    # print "poolout1:", sess.run(poolout1)
    # # 池化层
    # print "pool6_flat:" ,sess.run(pool6_flat)
    #
    # dsv=sess.run(dense1)
    #
    # print "dense1:", np.count_nonzero(dsv)
    # dv=sess.run(dropout)
    # print "dropout:", np.count_nonzero(dv,axis=-1)
    # print "valid:" ,sess.run(poolout2)

    # input_value=sess.run(input)
    # kernel_value=sess.run(train_param[1])
    # bias_vaule=sess.run(train_param[2])
    # # outputv=sess.run(output)
    # print outputv
    # # train_param=tf.global_variables()
    # # print len(train_param)
    # print "input:",input_value
    # print input_value[0,0:3, 0:3,0]
    # print "kernel:",kernel_value
    # print kernel_value[0, 0:3, 0:3, 0]
    # print "bias:",bias_vaule
print os.getcwd()
a=str(0.984747)
with open("test.dat","wb") as f:
    f.write(a)






