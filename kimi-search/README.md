# Kimi Web Search

## 说明

- 用 openclaw 自带的搜索工具的 Kimi，可能出现 API Key 不可用的问题。
- 另外 openclaw 搜索工具只能同时支持一个搜索引擎，如果需要多引擎搜索，还是要用Skills。
- 最好在 openclaw 的 TOOLS.md 加入类似 **"搜索时请调用kimi-search skill，不要用自带的 web_search 工具功能"** 的指示，否则 openclaw 可能消耗额外的token去尝试工具调用。
- 同时可以在 openclaw.json 中将 web_search 关闭（实测感觉并没有那么好用）。
```openclaw.json
  "tools": {
    "web": {
      "enabled": false
    }
  }
```

## 前置条件

### 1. 安装依赖

```bash
pip install openai httpx
```

### 2. 购买 API Key

* 在moonshot官网注册并登录
https://platform.moonshot.cn/

* 充值
https://platform.moonshot.cn/console/pay-detail

* 创建项目
https://platform.moonshot.cn/console/projects

* 创建API Key
https://platform.moonshot.cn/console/api-keys

### 3. 配置环境变量

* 当前bash内生效（测试）
```bash
export MOONSHOT_API_KEY="your_api_key"
```

* openclaw 配置文件
```.openclaw/openclaw.json
"env": {"MOONSHOT_API_KEY":"your_api_key"}
```

* 环境变量文件
```.openclaw/.env
MOONSHOT_API_KEY=your_api_key
```
