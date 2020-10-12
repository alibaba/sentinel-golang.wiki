## Overview

| 版本 | Milestone | 主要特性 |
|--|--|--|
| 0.5.0 | 2020.7 |  |
| 0.6.0 | 2020.8 |  |
| 1.0.0 | 2020.10.28 |  |


## 1.0 GA主要Feature(API Changes)

* 监控指标导出标准化   @宿何
* K8S CRD 作为动态数据源   @yuting
* 热点参数特殊值设置   @yuting
* adapter和DataSource拆分    @yuting

# Enhancement

* 优化float的比较
* block 时候的snapshot的规范化
* 各个维度的benchmark: 空的slot chain/各个slot的benchmark. 包括QPS/内存/Load   @yuting
* 去除panic       @sanxu0325
* 优化slot chain  @yuting
* 文档/英文文档    @宿何 + @yuting
* 配置项的优化
* 优化日志框架
* 完善测试。