# GCE-R1

GCE-R1 是一台全三进制、三节点异构、基于同步弹性数据流架构的实验计算机。项目当前遵循《GCE-R1 完整设计方案 v1.0》中的冻结接口，重点验证：

- `-3 V / 0 V / +3 V` 三值数据通路；
- `VALID/READY` 同步弹性链路；
- `φT` 传输与 `φX` 执行两相周期模型；
- CTN0 算术、CTN1 转换/访存和 CTN2 流控节点；
- ASN-C `9 x 9` 三进制存储器和 `ROW_NEG` 近存操作。

首阶段从单 trit 标准单元开始。`circuits/spice/cells/cell01_revA/` 中的 CELL-01 Rev.A 是候选晶体管级拓扑，尚未通过 SPICE 或实物验证，不应视为生产电路。

## 文档入口

架构、接口、电气约束、器件预算和验证边界见 `docs/`。SPICE 候选设计见 `circuits/spice/`，原始 CELL-01 Rev.A 设计文件归档在 `circuits/spice/cells/cell01_revA/`。

英文文档：`README.md`。英文贡献指南：`CONTRIBUTING.md`。

## 当前阶段

1. CELL-01：单 trit 接收器、P/N 锁存器和输出驱动器候选实现；
2. CELL-02：单独设计的 `VALID/FULL/READY` 控制单元；
3. 下一步：单 trit SPICE 扫描、10-trit 链路和标准单元实物板。

本项目不承诺现代操作系统、二进制 ISA、动态调度或 MHz 级性能。6000 只三极管是冻结架构的绝对上限。
