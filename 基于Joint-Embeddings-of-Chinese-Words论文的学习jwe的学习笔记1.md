Welcome to the -jwe- wiki!
Joint Embeddings of Chinese Words,Characters, and Fine-grained 
# 摘要
这是一篇2017年发表在EMNLP(Empirical Methods in Natural Language Processing)会议上的论文，作者来自于香港科技大学 — Jinxing Yu。
这篇论文提出的一种联合嵌入汉字及其字符和细粒度子字符组件的方法。
学习到汉语词嵌入可以利用外部语境共现信息，并吸收丰富的内部子词语义信息。
本文用了三种可能性来评估上下文词，字符和组件是否能够预测当前目标词，并收集的13253个子字符组件来证明现有的分解汉字的方法不够。
对词类相似度和词类类比任务，有较好的性能。
代码：
https://github.com/HKUST-KnowComp/JWE/blob/master/src/jwe.c
# 这个模型提出的背景
