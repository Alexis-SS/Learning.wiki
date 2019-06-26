* 数据挖掘的基本任务包括利用分类与预测、聚类分析、关联规则、时序模式、偏差检测、智能推荐等方法。
* 数据挖掘带来的好处可以从两大方面分析：
  * user（客户价值分析、个性化服务、智能推荐等）和event（基于事件的各个维度和不同指标进行数据分析）
* 数据挖掘建模过程
  * 挖局目标
  * 数据取样：相关性 可靠性 有效性
  * 数据探索：规律 趋势 如何分类等等做一些基本的观察和探索
  * 数据预处理
  * 挖掘建模：属于哪类问题（分类 聚类 关联规则 时序模式或者智能推荐），选用哪种算法构建模型
***
* 数据质量分析：
  * 缺失值分析
  * 异常值分析  
`#-*- coding: utf-8 -*-`
`import pandas as pd`  
`catering_sale = '../data/catering_sale.xls'`#餐饮数据  
`data = pd.read_excel(catering_sale, index_col = u'日期')` #读取数据，指定‘日期’列为索列    `importmatplotlib.pyplot as plt` #导入图像库`  
`plt.rcParams ['front.sans-serif'] = [SimHei] ` #用来正常显示中文标签  
`plt.rcParams['axes.unicode_minus'] = False`  #用来正常显示符号  
`plt.figure()` #建立图像  
`p = data.boxplot()` #画箱线图，直接使用DataFrame的方法  
`x = p['fliers'][0].get_xdata()` #'flies'即为异常值标签  
  
  * 一致性分析  
* 数据特征分析   
  
 







