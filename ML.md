## [Transformer](https://zhuanlan.zhihu.com/p/97448796)
### RNN(循环神经网络)
- [一文搞懂RNN（循环神经网络）基础篇](https://zhuanlan.zhihu.com/p/30844905)
![RNN](https://picx.zhimg.com/v2-9e50e23bd3dff0d91b0198d0e6b6429a_r.jpg?source=172ae18b)
- [反向传播算法](https://zhuanlan.zhihu.com/p/40378224)（Back Propagation）。
> Tips:
1.梯度下降的一种实现；
- [seq2seq](https://finthon.com/keras-nlp3/)
> Tips:
序列到序列任务
- [Attention注意力机制](https://jalammar.github.io/visualizing-neural-machine-translation-mechanics-of-seq2seq-models-with-attention/)
> Tips:一种用于计算输入的多个特征对某个输出的影响权重的方法。按注意力字面理解，就是将注意力放到权重更高的特征上来优化输出。
- Self-Attention：不再计算输入对输出的权重影响，而是输入本身内部的权重，即句子中每个单词对当前单词的影响权重。
### 术语解释
- 梯度：向量，用于指明在函数的某一点，沿着哪个方向函数值上升/下降最快，该向量的模表名变化速度/程度的大小。
> Tips:
1.当下的最佳选择、最佳前进方向；
2.对每个自变量求偏导得到的向量；
3.用于更新参数；
- 学习率：权重更新时的系数
- 激活函数：加入非线性因素。
- 损失函数：衡量预测值和真实值之间差异的函数，函数值趋于0时模型准确率越高。
- 词嵌入(Word Embedding)：将每个单词（token）转换为可计算的向量。