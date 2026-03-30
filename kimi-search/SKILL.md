---
name: kimi-search
description: 【极简版省token】使用 Kimi API 的内置功能 $web_search 执行网络搜索。
requires:
  env: MOONSHOT_API_KEY/KIMI_API_KEY
---

# Kimi 网络搜索

使用 Kimi API 在互联网上搜索最新信息。本工具会向 `https://api.moonshot.cn` 发起网络请求。

## 依赖安装

在运行脚本之前，请确保安装了所有必需的 Python 依赖包（`openai` 和 `httpx`）：

```bash
pip install openai httpx
```

## 配置环境变量与凭据

此脚本需要 Moonshot API 密钥才能运行。需要配置 `MOONSHOT_API_KEY` 或者 `KIMI_API_KEY`

```bash
export MOONSHOT_API_KEY="your_api_key_here"
```

## 使用方法

```bash
python3 scripts/kimi_search.py "您的搜索词"
```

## License

MIT License - Feel free to use and modify.