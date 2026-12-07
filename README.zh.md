# 最终身份计划 v1：Shell 证书编码规范

官网：[finalidentityplan.org](https://finalidentityplan.org)

仓库：https://github.com/finalidentityplan/v1-shell-cert-spec

本仓库定义最终身份计划证书的字节级 shell 编码：

- 规范 Crockford Base32；
- Data Matrix 分片载荷；
- CRC-32 帧；
- 重组规则；
- 测试向量。

## 文档

| 文档 | 内容 |
|---|---|
| [01-transport.md](zh/01-transport.md) | 分片格式、Base32、Data Matrix 配置 |
| [02-vectors.md](zh/02-vectors.md) | 证书、Base32 和分片向量 |

英文对应版本：

- [01-transport.md](en/01-transport.md)
- [02-vectors.md](en/02-vectors.md)

证书输入由 core 规范定义：

https://github.com/finalidentityplan/v1-core-spec

## 许可证

Copyright 2026 Final Identity Plan contributors。

采用 CC BY 4.0。见 [LICENSE](LICENSE)。
