# 来源和修改

本仓库是面向 [chenqimiao/qm-music](https://github.com/chenqimiao/qm-music) 的独立补丁集，与上游项目分别维护。上游基线为 [v2.3.0](https://github.com/chenqimiao/qm-music/tree/7306f8ead46fb5c84e01295e66013470bed3a241)。

补丁含上游 Java 搜索服务和 Maven 配置的上下文，保留上游作者权利及 [Apache License 2.0](LICENSE)。本仓库所做修改为增加测试依赖和回归测试，并在 SubsonicSearchServiceImpl 的三个回填条件中增加非空关键词判断。未打包原应用、用户数据库、音频或部署凭据。
