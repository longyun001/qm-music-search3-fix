![QM Music search3 pagination](cover.svg)

# QM Music 空查询分页修复

**[回归测试补丁](01-regression.patch) · [修复补丁](02-fix.patch) · [上游源码](https://github.com/chenqimiao/qm-music/blob/7306f8ead46fb5c84e01295e66013470bed3a241/qm-music-parent/qm-music-core/src/main/java/com/github/chenqimiao/qmmusic/core/service/complex/impl/SubsonicSearchServiceImpl.java) · [来源与许可](NOTICE.md)**

当客户端通过 Subsonic search3 遍历曲库时，空查询的最后一页应只返回剩余歌曲，超出末尾应返回空列表。QM Music v2.3.0 的搜索服务会在结果不足时用关联歌手或专辑补足列表。空查询也触发这条路径，可能让依靠空页结束计数的客户端继续翻页。

本补丁在三个回填分支增加 `StringUtils.isNotBlank(query)` 判断，保留关键词搜索的关联补充逻辑。补丁以 v2.3.0 为基线，已向上游提交 [PR #88](https://github.com/chenqimiao/qm-music/pull/88)。审阅和合并进度请以 PR 页面为准。

## 测试结果

使用模拟的 18,000 首歌曲记录，不需要曲库或数据库。表中列出本地复跑结果。

| 服务层测试 | 原版 | 修复后 |
| --- | :---: | :---: |
| 空查询越界 | 失败 | 通过 |
| 空白与 null 越界 | 失败 | 通过 |
| 最后一页仅余两首 | 失败 | 通过 |
| 首尾歌曲可访问 | 通过 | 通过 |
| 请求零条时不读取歌曲 | 通过 | 通过 |
| 专辑越界时不从歌手补充 | 失败 | 通过 |
| 保留关键词的歌手回填 | 通过 | 通过 |
| 模拟 Feishin 分段计数，12 次请求得到 18,000 | 失败 | 通过 |

本次用 Temurin 25、ECJ 3.44.0 和 JUnit 4.13.2，复用本地 v2.3.0 应用包的依赖，分别编译原版与修改后的搜索服务，并将新编译目录放在类路径首位。未启动 Spring、真实客户端或生产服务。下方给出从上游构建的 Maven 复现路径，要求 JDK 25 和 Maven。本次未执行完整 Maven 构建。

## 在新目录中复现

以下命令适用于 Bash 或 Git Bash。两个仓库并排放置，核对准确提交后再应用补丁。

```sh
git clone https://github.com/longyun001/qm-music-search3-fix.git
git -c core.autocrlf=false clone --branch v2.3.0 --depth 1 https://github.com/chenqimiao/qm-music.git
cd qm-music
test "$(git rev-parse HEAD)" = "7306f8ead46fb5c84e01295e66013470bed3a241" || exit 1
git apply --check ../qm-music-search3-fix/01-regression.patch
git apply ../qm-music-search3-fix/01-regression.patch
mvn -B -f qm-music-parent/pom.xml -pl qm-music-core -am -Dtest=SearchPaginationRegressionTest -Dsurefire.failIfNoSpecifiedTests=false test
```

第一轮应执行 8 项测试，其中 5 项失败。若出现编译错误、依赖未下载或没有运行指定测试，请先解决环境问题。然后应用修复。

```sh
git apply --check ../qm-music-search3-fix/02-fix.patch
git apply ../qm-music-search3-fix/02-fix.patch
mvn -B -f qm-music-parent/pom.xml -pl qm-music-core -am -Dtest=SearchPaginationRegressionTest -Dsurefire.failIfNoSpecifiedTests=false test
```

验收时核对测试类名称和执行数量。预期 8 项通过。只需修改服务时，可在相同干净基线上单独应用 02 补丁。撤回修改时先用 `git apply --reverse --check` 检查，再按 02、01 的顺序用 `git apply --reverse` 撤回实际应用过的补丁。请勿直接覆盖运行中的安装目录。
