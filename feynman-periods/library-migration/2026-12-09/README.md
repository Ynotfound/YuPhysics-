# 费曼周期研究资料 / Feynman periods Library snapshot

本次迁移保留两处 Library 研究目录中的 1,712 份原创研究文件及其原始字节。没有修改原有 U41 文稿。第三方文献 *Feynman integrals, coactions and Lie-algebra representations* 未重新分发。

- [MANIFEST.csv](MANIFEST.csv)：每个原始相对路径、字节数、SHA-256 和所在分卷。
- [ARCHIVES.json](ARCHIVES.json)：23 个独立 ZIP、每卷 SHA-256；第 002 卷较大，拆为连续二进制片段。
- [11 月 29 日至 12 月 8 日增量归档](Feynman_Period_Research_Increment_20261129_20261208.zip)：保留原包；内容可能与其他分卷重复。

除第 002 卷外，各 ZIP 都能独立解压。下载第 002 卷的所有片段到同一目录后，按文件名顺序拼接：

```sh
cat library-research-002.zip.part-* > library-research-002.zip
```

拼接后按 `ARCHIVES.json` 校验 SHA-256，再解压。分卷内的代码是研究材料，不必执行即可阅读或校验归档。
