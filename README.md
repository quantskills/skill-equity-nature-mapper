<!-- LIANGSHUYUAN:BADGE:START -->
<div align="center">

[![量枢院](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2&message=Quant+Pivot+Academy&color=0f172a&style=for-the-badge)](https://lsy.quant789.com/)
[![期次](https://img.shields.io/static/v1?label=%E6%9C%9F%E6%AC%A1&message=%E9%87%8F%E6%9E%A2%E9%99%A2%E4%BA%8C%E6%9C%9F&color=0e6ba8&style=for-the-badge)](https://github.com/quantskills/LiangShuYuan)
[![成员](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2%E6%88%90%E5%91%98&message=logan&color=d97706&style=for-the-badge)](https://lsy.quant789.com/honors)

**🏛️ 量枢院（Quant Pivot Academy）共创成果** · **量枢院二期（2026年7月）** · 编号 `JUL-07` · 作者：**logan**

量枢院是 PandaAI 生态中的 AI 量化研究共建社区 · [🏛️ 量枢院官网](https://lsy.quant789.com/) · [🏆 公开荣誉榜](https://lsy.quant789.com/honors) · [📚 全部往期成果](https://github.com/quantskills/LiangShuYuan) · [🌐 三平台策略展厅](https://quantskills.github.io/LiangShuYuan/)

</div>

---
<!-- LIANGSHUYUAN:BADGE:END -->

# skill-equity-nature-mapper · 股权性质分类地图

第二期作业标黄任务（A 股公司行为扩展，2 星）。

## 目录

```text
skill-equity-nature-mapper/
├── README.md
├── 开发产物/
│   ├── SKILL.md
│   ├── skill.json
│   ├── DEMO说明.md
│   ├── scripts/build.py
│   ├── scripts/test.py
│   └── references/api_guide.md
└── 生产产物/
    ├── SKILL.md
    └── 数据库.parquet
```

## 快速开始

```powershell
$env:PANDA_DATA_USERNAME="你的账号"
$env:PANDA_DATA_PASSWORD="你的密码"

cd 开发产物
python scripts/test.py
python scripts/build.py
```

## 核心能力

1. 拉取 A 股股权性质（作业接口名 `get_stock_equity_nature`）
2. 标准化为 `company_nature` + `nature_group` 分类地图
3. 落地 `生产产物/数据库.parquet`，供 agent 直接读取
