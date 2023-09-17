## 2023/9/6   

### Gruhl D, Guha R, Kumar R, et al. **The predictive power of online chatter**[C]//Proceedings of the eleventh ACM SIGKDD international conference on Knowledge discovery in data mining. 2005: 78-87. 

(chatter：discussion around topics or items)
利用博客中对图书的讨论时间序列预测图书销量的峰值变化。

#### 方法设计

* 首先，采用手动确定的提取方式，提取出与某本图书相关的博客讨论情况。作者在这部分采用两个变量（讨论度时间序列和图书销量时间序列）的cross-covariance计算得到它们的互相关函数（cross-correlation function），来证明二者确实具有相关性，而且是时间上领先或滞后的相关，并衡量时间差的好坏（大小）；

* 接着采用作者姓名查询的算法，将手动提取博客讨论改为自动提取讨论情况，并证明了该自动提取方法在寻找讨论度时间序列问题上的可行性；

* 第三部分根据历史销售数据，采用移动平均和最小二乘预测、马尔可夫预测未来的销量峰值和销量波动情况，接着排除了历史销售数据，只根据时刻t之前的博客提及次数序列，预测时刻t的图书销量峰值情况，结果包括峰值提前、滞后、正在发生和没有峰值四种结果。
#### 模型评估
采用历史数据预测的模型准确度在60%-70%，完全基于博客数据的预测模型也取得较好的结果。

本文的工作可以简要概括为预测“在博客中频繁讨论某商品”的高意图行为向“购买该图书”的实际购买行为的转化。未来工作可以向：改进提及博客的自动检索算法如提高精度、扩大搜索范围等，进一步证明用chatter数据预测销量的可靠性，将本文思路拓展到其它领域的事件预测。


## 2023/9/7

### Ma Z, Sun A, Yuan Q, et al. Topic-driven reader comments summarization[C]//Proceedings of the 21st ACM international conference on Information and knowledge management. 2012: 265-274.

基于主题提取的用户评论总结。
#### 方法设计
本文首先定义了一种总结用户评论的方法：不同于基于点赞数或者用户本身的权重，对一篇博客或文章下的评论进行排序和展示，本文提出对一篇文章的所有评论，提取出潜在的主题，再根据主题对评论进行聚类，在聚类中选择出最具有代表性的评论进行展示，使得用户可以在浏览文章或博客时，从评论中获得更多有用或扩展的信息。

潜在主题提取采用了基于LDA（latent Dirichlet Allocation）方法的两种主题提取方法：MSTM和EXTM，两者的共同点是将文章看作主文档，将评论看作从文档，利用LDA模型从主题分布和对应的词袋中生成主文档和从文档。而二者的区别，也是本文的创新点之一，在于EXTM是MSTM的延申。在每个评论只有一个主题的假设前提下，MSTM认为从文档（即评论）的主题一定与主文档（新闻）相同，而EXTM认为评论的主题可以来自一部分与新闻弱相关或无关的扩展主题。

基于这一点，二者在算法的设计上存在细微差别：EXTM在MSTM的基础上，在根据新闻-评论关系选择从文档的主题分布时，利用一个符合二项分布的门，控制该主题是来自主文档的分布，或拓展主题的分布。

根据文档生成模型逆向推测主题的分布的方法与LDA相同，在本文中选择了吉布斯采样来获得潜在主题的可能分布。

在完成主题提取后，本文根据主题对评论进行聚类，并选择MMR(maximal marginal relevance)和R&L(rating and length)两种方法选择每个聚类中的代表评论。

MMR的思想是计算每条评论与中心点的相关性（cosine）；RL加权计算了每条评论的点赞情况和评论长度，作为排名依据。
#### 数据集
数据集是1005条雅虎新闻文章及其评论，用困惑度作为主题提取的评估标准。困惑度随主题数量设置的增大而减小；当主题数量相同时，EXTM的困惑度远低于MSTM；对EXTM，困惑度随拓展主题/主文档主题比值的增大而减小。

以上结果说明EXTM的主题提取方法更加自然准确，且提取效果随主题拓展程度增大而提高。
#### 模型评估
在50篇文章上选择3个最主要主题，对每个主题选择5条代表评论，对主题提取和评论选择方法进行人工打分，从评论的主题内相关性、主题多样性和主题相关性（评论主题与新闻内容相关性）三个角度打分。

主题提取方法包括MSTM EXTM和基于聚类的方法的CLUTO，评论选择方法包括MMR和R&L，最终EXTM-MMR是最优的潜在主题提取和评论选择组合，提供了基于主题的文章评论总结的方法流。


## 2023/9/9

### Joon Hee Kim, Amin Mantrach, Alejandro Jaimes, and Alice Oh. 2016. How to Compete Online for News Audience: Modeling Words that Attract Clicks. In Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining (KDD '16). Association for Computing Machinery, New York, NY, USA, 1645–1654. https://doi.org/10.1145/2939672.2939873

本文研究单词对新闻文章标题点击率的影响，主要内容包括：一、计算单个单词的点击率对标题点击率的影响，证明传统的单词选择经验的科学性；二、提出基于单词点击率的标题生成方法HCTM；三、在雅虎新闻数据集上验证HCTM在生成高点击率的新闻标题的任务上对比baseline的提升。
#### 方法设计
首先在文章标题点击率的概念和计算上，定义了标题“单词点击率”的定义：在一天之内，包含单词w的文章标题的被点击次数/该标题的出现次数。接着计算每个单词的平均点击率和点击率变化情况，计算单词点击和标题点击的相关性，并按词汇类别进行研究，发现：
1、	当前文章的点击率和标题中单个单词的平均点击率呈正相关；
2、	对于点击的吸引率，存在动词＞名词，副词＞形容词，最高级＞比较级的规律，介词和限定词（determiner）对标题点击率基本无影响
以上两点证明了利用单词点击率生成标题的可行性。

接着介绍了基于点击的标题生成模型，是LDA主题模型的扩展：
1、	将文档分为标题和正文两部分，对标题部分单独采用Dirichlet分布生成标题和单词的多项分布；
2、	将单词在特定主题下的点击率建模为伯努利分布，用beta分布给出其先验；
3、	最终得到的观测值是标题中词语的点击情况，以此作为样本得到特定主题下单词点击的后验
4、	最后使用坍缩Gibbs抽样方法进行后验抽样和推断，得到基于主题的单词点击率

#### 数据集
最后，在雅虎新闻文章数据集上，选择了体育、经济和科技三个主题的文章进行数据验证，实验包括两部分：
#### 模型验证
1、	利用HCTM分析文章标题特征，得到与文章主题高相关的词和高点击率的词。实验发现：在同一主题内，文章标题中高点击率的词汇变化比与主题高关联度的词汇变化快，说明在同一主题领域内，读者的兴趣点是随时间快速变化的；
2、	利用HCTM为一篇文章生成高点击率标题词汇排名。以前七天的文章和标题作为训练集，以第八天的文章作为测试集，生成可能组成高点击率标题的词汇，与实际标题做对比。结果显示：与baseline方法（wCTR，LDA，ALDA，TextRank）相比，HCTM有更高的precision和AUC值，说明该方法在为文章生成高点击率标题词汇的预测任务上有更好的表现。

#### 启发
1、	文章对LDA提出扩展，建模和采样存在一定的技术难度；
2、	文章创新点找的很好，而且很好地与方法结合起来

## 2023/9/15

### Erdal Kuzey, Jilles Vreeken, and Gerhard Weikum. 2014. A Fresh Look on Knowledge Bases: Distilling Named Events from News. In Proceedings of the 23rd ACM International Conference on Conference on Information and Knowledge Management (CIKM '14). Association for Computing Machinery, New York, NY, USA, 1689–1698. https://doi.org/10.1145/2661829.2661984

Present a novel graph coarsening algorithm based on the information theoretic principle of minimum description length.
提出了一种基于最小描述长度的信息论原理的图粗化算法
Named events: individual entities in knowledge bases（知识库中的词条，如创建一条百度词条，为某个政治事件、人物、灾害、新兴技术）

#### 方法设计
文章工作用参与实体、时间顺序以及事件之间的层次结构等细粒度语义来从新闻文章数据库中提取事件并将每一个新闻事件形成等价类，用以填充知识库中的知识图谱。
文章工作分为三步：首先用语义类型（semantic types，即可以描述一个新闻事件的大类）标记新闻，将新闻文章映射到事件类当中；第二，将新闻按照层次结构分类，每个类别是一个事件；第三，将相关事件按照时间顺序进行组织，并附带其相关的语义注释，如涉及到的人、地点、组织，然后填入知识库。

首先，利用LM‘s 将文章映射到Wikipedia的32000个categories上，然后用自然语言处理模型，得到Wikipedia每个类的head word，根据head word匹配Wordnet事件类，只有6800个类别，含5-6层子类别，完成新闻到事件类的映射；

接着为了提取规范化的命名事件，并按时间顺序进行连接，文章提出了集成聚类和排序任务的多视图属性图的粗化方法，首先建立包含每个新闻文章的MVAG，包括文章节点、实体、种类和边集。

然后提出基于信息论的最小描述长度，对MVAG进行粗化，分别利用贪心和随机算法，集成事件提取和链接的过程

#### 数据集
在i) Wikinews的新闻文章和ii)维基百科文章中引用的新闻来源上验证模型的效果

#### 实验验证
1、	逐层映射的新闻归类和语义标记方法，从新闻中提取出事件的top5关键词与真实值的余弦距离由于利用tf-idf的基线方法
2、	利用基于信息论的最小描述长度的多视角属性图粗化算法，对事件的分类和按序链接效果均优于kmeans、multi-level clustering等基线方法

#### 启发
本文除了对新闻文章进行时间分类和链接外，还关注了文章中出现的实体，用以填充语义库，在工业领域有较高的实用价值
