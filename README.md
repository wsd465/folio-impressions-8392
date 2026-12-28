# 印次 · 编辑设计作品集

一家独立出版社将在三个城市和不同的合作方见面。我想按读者和场地重排作品，保留每次提案的顺序，临开会时还能找回最早的版本。

![作品目录](evidence/gallery-1366.png)

## 运行

在解压后的仓库根目录，用 Python 3 启动静态服务，无需编译或安装网页依赖。

```sh
python -m http.server 8080 --bind 127.0.0.1
```

使用 Chrome 访问[作品集](http://127.0.0.1:8080/reference/)。通过加号收录，勾号移出。切换到展示序列可以上移、播放和导出。作品页支持组合筛选。浏览器标签页的会话存储保留筛选与选择。如需完全从零开始，请另开空白标签页后输入地址。直接双击 HTML 会受到本地文件读取限制。

### 版本室

先把夹层和字面加入队列，在版本室保存为甲。追加风向存为乙，再移除夹层存为丙。恢复甲后必须回到夹层、字面，同时恢复甲的筛选条件。乙丙要能继续查看或恢复。重复名称、空名称和未知版本不得覆盖原记录。

## 独立验收

将 [brief.md](brief.md) 和 [input/](input/) 发给答题者。评测方保留 [reference/](reference/)、[rubric.csv](rubric.csv)、[tests/](tests/) 和 [evidence/](evidence/)。[来源与许可](SOURCES.md)列明授权范围，[逐文件清单](sources.csv)提供校验值，[差异表](comparison.md)说明本题的独立要求。

打开[复验页](http://127.0.0.1:8080/tests/replay.html)。基准样本第 4 步只保留 A01 和 A03，第 6 步拒绝未知编号。完整样本包含版本室的专用操作。连续两次导入 input/events.json，选择任一步查看现场。改错按钮将第 2 步的队列判据替换为空数组，界面应指出第 2 步 queue。独立判据保存在 tests/expected.json，按步骤比较指定字段。导入自定义操作时仍按这套固定业务判据核对。

自动化复验需要 Chrome、Python 3、Node.js 和 Playwright。若尚未配置，可在解压目录执行 npm install --no-save --package-lock=false playwright@1.62.1，再执行以下命令。请先停止手动服务或另设 PORT。复验脚本会拉起静态服务、阻止外网请求并关闭浏览器。设置 PROOF_DIR 可另外保存实测截图和事件记录。

```text
$ node tests/verify.cjs
Windows 10.0.19045 Chrome 159.0.8154.113 Node v24.24.0 Playwright 1.62.1 Python 3.12.16
archive 1366x768 gallery 6; filter 2; queue A01 A03 history, export, feature PASS; replay 13 x2; negative 2.queue
archive 390x844 gallery 6; filter 2; queue A01 A03 history, export, feature PASS; replay 13 x2; negative 2.queue
local requests only; page errors 0; PASS
```
