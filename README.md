# CxB-Coffee

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

咖啡馆点单命令行工具：交互式选商品、自动算小计与合计、连续开单，订单存进 SQLite。

## ✨ 功能

- 交互式菜单（`questionary`），方向键选品、输入数量。
- 单价按「分」存储，避免浮点误差；小计与合计自动计算。
- 自动生成递增单号，同一张订单的多行共用同一个号。
- 订单存进 SQLite（`orders.db`），建表与索引带 `IF NOT EXISTS`，可重复启动。
- 数据库层用 `CHECK` 约束兜底：数量必须 > 0、单价不能为负，绕过 CLI 直接写也写不进脏数据。
- 支持按单号查询历史订单。
- 单元测试覆盖价格查询、小计、单号生成、读写往返。

## 📦 安装

需要 Python 3.10+。

```bash
git clone https://github.com/EzraX21/CxB-Coffee.git
cd CxB-Coffee
uv sync
```

## 🚀 使用

```bash
uv run python main.py
```

按提示选商品、填数量；选「退出/合计」结束当前订单并保存。

菜单在 `cli_tools.py` 的 `MENU` 里，加一行就能加商品（价格单位是分）：

```python
MENU = {
    1: ("拿铁", 2800),
    2: ("美式", 2200),
    # 加一行就是一个新商品
    5: ("摩卡", 3000),
}
```

订单数据存在同目录的 `orders.db`（已在 `.gitignore` 里排除）。

## 🧪 开发

```bash
uv run pytest -q            # 测试
ruff check .                # 静态检查
ruff format --check .       # 格式校验
```

## 📄 许可证

MIT。
