# 环境
## 环境安装
### Neo4J环境
[相关环境的安装文档](https://github.com/yantaoqiao/QASystemOnMedicalKG.wiki.git)

## 环境启动
1. 配置要求：要求配置neo4j数据库及相应的python依赖包。neo4j数据库用户名密码记住，并修改相应文件。
2. 知识图谱数据导入：python build_medicalgraph.py，导入的数据较多，估计需要几个小时。
3. 启动问答：python chat_graph.py