## 2023/9/24

### Lucio La Cava, Davide Costa, and Andrea Tagarelli. 2023. SONAR: Web-based Tool for Multimodal Exploration of Non-Fungible Token Inspiration Networks. In Proceedings of the 46th International ACM SIGIR Conference on Research and Development in Information Retrieval (SIGIR '23). Association for Computing Machinery, New York, NY, USA, 3200–3204. https://doi.org/10.1145/3539618.3591821

本文提出了一种通过多模式方式探索NFT网络的交互式工具。
本质上是将预测模型应用在Web3中的NFT这一具体场景上。以利用Sonar模型预测具有收藏价值的数字藏品或者发现可能存在版权问题的NFT藏品为例，展示Sonar在NFT市场的应用价值。

#### 方法设计
1、多模式探索方式具体指利用图像识别与文本处理对NFT藏品进行建模。通过使用预训练的神经网络学习密集向量表示，避免人工或领域对特征选择产生影响。其中语言预训练模型PLM选择了BERT，图像预训练模型选择了ViT，一个基于CNN的架构。
2、在完成预训练与对NFT藏品进行初步表示后，利用双峰表示模型将图像与文本嵌入输入到一个注意力模块中，进行融合，得到最终的NFT表示。
3、利用每个NFT藏品的表示构建NFT图，包括藏品级别和藏品集合级别。NFT藏品作为图节点，包括其售卖时间的时间戳信息，有向边包括了时间先后顺序（方向），两个藏品的相似度（权重）等信息。集合图类似。
4、利用图信息，可以在NFT网络中发现有收藏潜力的NFT藏品，或者存在抄袭等问题的藏品。

#### 数据集
使用了来自其它文献中开源的目前最大和最具代表性的NFT数据集。包括2017-2021年间NFT数据、NFT的交易记录、收藏情况、类别和其它相关事务。

#### 实际应用
Sonar作为下游任务app，根据任务功能开发了用户交互界面，可以选择NFT或集合粒度的藏品发现、检测。目前已经弥补了NFT市场的部分空白：
1）在不同粒度上检测潜在的抄袭现象
2）发现潜在的有利可图的投资

#### 启发
本文非常善于在新兴领域发现应用场景，将成熟的技术灵活地契合到新的应用实例中。
