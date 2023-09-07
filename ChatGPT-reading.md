## 2023/9/6   

### Gruhl D, Guha R, Kumar R, et al. **The predictive power of online chatter**[C]//Proceedings of the eleventh ACM SIGKDD international conference on Knowledge discovery in data mining. 2005: 78-87. 

(chatter：discussion around topics or items)
利用博客中对图书的讨论时间序列预测图书销量的峰值变化。

文章分为三部分：

* 首先，采用手动确定的提取方式，提取出与某本图书相关的博客讨论情况。作者在这部分采用两个变量（讨论度时间序列和图书销量时间序列）的cross-covariance计算得到它们的互相关函数（cross-correlation function），来证明二者确实具有相关性，而且是时间上领先或滞后的相关，并衡量时间差的好坏（大小）；

* 接着采用作者姓名查询的算法，将手动提取博客讨论改为自动提取讨论情况，并证明了该自动提取方法在寻找讨论度时间序列问题上的可行性；

* 第三部分根据历史销售数据，采用移动平均和最小二乘预测、马尔可夫预测未来的销量峰值和销量波动情况，接着排除了历史销售数据，只根据时刻t之前的博客提及次数序列，预测时刻t的图书销量峰值情况，结果包括峰值提前、滞后、正在发生和没有峰值四种结果。

采用历史数据预测的模型准确度在60%-70%，完全基于博客数据的预测模型也取得较好的结果。

本文的工作可以简要概括为预测“在博客中频繁讨论某商品”的高意图行为向“购买该图书”的实际购买行为的转化。未来工作可以向：改进提及博客的自动检索算法如提高精度、扩大搜索范围等，进一步证明用chatter数据预测销量的可靠性，将本文思路拓展到其它领域的事件预测。



## 1. Lund, Brady D., and Ting Wang. "Chatting about ChatGPT: how may AI and GPT impact academia and libraries?." Library Hi Tech News 40.3 (2023): 26-29.
[https://www.emerald.com/insight/content/doi/10.1108/LHTN-01-2023-0009/full/html](https://www.emerald.com/insight/content/doi/10.1108/LHTN-01-2023-0009/full/html)

ChatGPT详细介绍：一、ChatGPT相关术语的定义、ChatGPT的介绍包括历史、技术和功能；二、提供了一个ChatGPT关于人工智能如何影响学术界的采访的输出的例子，说明ChatGPT的能力；三、提出ChatGPT由于大量训练数据可能存在偏见和隐私问题，应该谨防滥用。

## 2. Hassani, Hossein, and Emmanuel Sirmal Silva. "The role of ChatGPT in data science: how ai-assisted conversational interfaces are revolutionizing the field." Big data and cognitive computing 7.2 (2023): 62.
[https://doi.org/10.3390/bdcc7020062](https://doi.org/10.3390/bdcc7020062)

一篇关于ChatGPT之于数据科学领域的综述。首先介绍了ChatGPT是基于transformers的预训练模型，在自然语言处理上具有强大的优势；接着列举出ChatGPT在数据科学领域的应用：生成合成数据、文本挖掘、自然语言处理如：情感分析、实体识别等；以及ChatGPT辅助编程的例子；最后提出ChatGPT作为自然语言处理模型的不足之处，如：在数学问题上会出现原则性错误。文章接着讨论了ChatGPT在数据科学领域的未来发展，认为道德和诚信的伦理问题应该被重视。

## 3. Van Dis, Eva AM, et al. "ChatGPT: five priorities for research." Nature 614.7947 (2023): 224-226.
[https://doi.org/10.1038/d41586-023-00288-7](https://doi.org/10.1038/d41586-023-00288-7)

一篇关于ChatGPT的议论报道，站在迎接不可避免的趋势的角度辩证讨论ChatGPT的颠覆性技术：1、坚持人类对科学实践的责任。通过两个精神疾病预后相关知识的问题，举例说明ChatGPT给出的回答可能由于数据缺失或谬误而产生偏差；使用ChatGPT得到的学术结论存在抄袭于侵权问题；2、在此基础上提出了应尽快确立关于ChatGPT的使用的规定，确保研究的透明性。最后文章提出问题：ChatGPT作为最先进的自然语言处理模型，发展前景会是如何？哪些相关技术和伦理问题更值得关注？

## 4. Lo, Chung Kwan. "What is the impact of ChatGPT on education? A rapid review of the literature." Education Sciences 13.4 (2023): 410.
[https://doi.org/10.3390/educsci13040410](https://doi.org/10.3390/educsci13040410)

关于ChatGPT对教育行业的影响的文献综述。文章提出了三个问题：1、ChatGPT在不同领域表现如何？2、如何使得ChatGPT在教学领域发挥长处？3、ChatGPT的潜在问题？
1、ChatGPT在经济领域的表现优于高等教育学生水平，而在物理、医学教育和数学领域较差；2、在教育领域ChatGPT可以作为教学助手，其功能主要在教学准备和学习质量评估两部分；3、ChatGPT在教育领域存在的问题分为两方面：准确性和可靠性：在心理学、数学等众多领域出现写得好但是虚假错误的问题，ChatGPT生成的内容可以绕过抄袭。针对问题提出的策略有：更新学习任务设计方式、针对AI生成内容进行检查、指定政策等，旨在从形式、内容和政策上适应和利用ChatGPT对教育领域带来的影响。

## 5. Sallam, Malik. "ChatGPT utility in healthcare education, research, and practice: systematic review on the promising perspectives and valid concerns." Healthcare. Vol. 11. No. 6. MDPI, 2023.
[https://doi.org/10.3390/healthcare11060887](https://doi.org/10.3390/healthcare11060887)

一篇关于ChatGPT在医疗教育、研究与保健领域的文献综述。类似地列出了应用和局限性，并提出应对措施。应用：改善写作；数据分析、辅助编程、文献综述，以此节约时间用于医学研究；简化工作流程；改进个性化学习。局限性：道德、版权、透明度和法律问题、偏见问题、不正确引用与传播、网络安全和信息传播风险等。迫切需要一项涉及卫生保健的倡议，促进指定道德准则，约束在医疗保健和学术界使用ChatGPT的规范。

## 6. Zhao, J., Wu, W., Zhang, X. et al. A short-term trend prediction model of topic over Sina Weibo dataset. J Comb Optim 28, 613–625 (2014). 
[https://doi.org/10.1007/s10878-013-9674-0](https://doi.org/10.1007/s10878-013-9674-0) 

新浪微博话题的短期趋势预测。本文强调了话题趋势预测对舆情监督和引导、维持网络秩序、应对突发事件的重要性（意义），分析对微博话题传播热度具有影响力的数据属性，建立话题传播模型。提出现有的研究存在数据集规模和噪声影响、话题预测准确度的问题。本文利用主成分分析法对微博数据属性和用户属性进行量化，研究其对话题传播的影响；建立以用户为节点的社交网络，分析话题沿用户关系的传播。最后建立短期趋势预测模型，包括话题发展加速度和发展最大速度，预测话题在时间节奏上的传播速度。
最终在具体的新浪微博数据集上进行验证，得到对话题传播趋势具有显著影响的数据属性；将预测得到的趋势与话题实际趋势对比，验证模型的有效性。

## 7. Fu, Lifang, and Feifei Zhao. "Prediction of Hot Topics of Agricultural Public Opinion Based on Attention Mechanism LSTM Model." IJAEIS vol.12, no.4 2021: pp.1-16.
[ http://doi.org/10.4018/IJAEIS.289429]( http://doi.org/10.4018/IJAEIS.289429)

基于微博和新闻评论数据集的事件话题热度预测：针对农业话题的数据集，采用jieba分词后，使用LDA模型提取事件的热点关键词并进行分类，每个分类对应一种话题，话题的热度用包含了该分类下的关键词的文本数量计算；采用lstm网络，以天为单位输入时间序列数据，预测每个话题在未来的热度变化趋势

## 8. （话题提取）王林,许郡蒙.分布式K-means聚类在微博热点主题发现的应用[J].计算机仿真,2020,37(08):121-125.

本文介绍了一种基于微博文本的话题提取方法。对k-means算法进行改进并采用分布式方法进行计算。对k-means算法的改进体现在：针对k-means中心难以选取的问题，将isodata（迭代自组织分析算法）得到的k值作为k-means算法的初始聚类中心，以此提高聚类的精度。

