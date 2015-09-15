Welcome to the wxWidgets-Program-development wiki!

# 一、目的：
这段时间学习算法，想模仿着写一个棋类游戏的ai，但对前端显示这块，深感力不从心。由于是c和erlang出身，接触最多的是erlang，erlang里的GUI是用的wxWidgets，之前也接触过js和qt，最后选择了wxWidgets,是因为c++和erlang的原因吧。学习wxWidgets不需要深究原理，会用就行，同时为了实践理解c++

# 二、概述

### wxWidgets特点：
#### 优势：
* 许可协议为LGPL，即使用其开发的软件不一定要公开源码
* 跨平台
* 提供本地外观
* 多语言绑定

#### 劣势：
* 文档资源匮乏
* 缺乏很好的商业化支持

### 体系结构：
统一API ---> 各自平台API的port ---> 各平台API ---> 平台操作系统

### 类库
![](http://kevdmx.blog.51cto.com/attachment/200807/200807251216947975953.jpg)

1. wxAui:高级用户界面库
2. wxBase:基础库
3. wxNet：网络库
4. wxRichText:通用富文本控件库
5. wxXML：xml解析库
6. wxCore：核心GUI库
7. wxAdvanced:高级GUI库
8. wxMedia:多媒体库
9. wxGL：openGL应用库
10. wxHTML：html库
11. wxODBC:数据库访问库
12. wxQA:质量保证库
13. wxDbGrid:数据表显示和编辑库
14. wxXRC:xml资源处理库。

# 开发环境的搭建

略

