# AutoPentest-Assistant

渗透测试辅助平台 —— 集成化 Web 漏洞扫描与信息收集

## 快速开始

```bash
# 安装依赖
pip install -r requirements.txt

# CLI 模式 — 一键扫描
python main.py example.com

# Web 界面 — 浏览器操作
python -m web.app
# 访问 http://127.0.0.1:5000
```

## 功能架构

```
Phase 1: 信息收集          Phase 2: 漏洞检测          Phase 3: 报告
┌──────────────────┐      ┌──────────────────┐      ┌──────────────┐
│ • 子域名枚举      │      │ • SQLi 快速扫描   │      │ • JSON 报告   │
│ • 端口扫描        │      │ • sqlmap 深度确认  │      │ • Web 可视化  │
│ • Web 指纹识别    │      │ • 目录爆破(dirsearch)│      │ • 存档管理    │
│ • DNS 全记录查询  │      └──────────────────┘      └──────────────┘
│ • WHOIS 注册信息  │
│ • SSL 证书信息    │
└──────────────────┘
```

## 核心模块

| 模块 | 实现方式 | 功能 |
|------|---------|------|
| `recon/subdomain.py` | 自研 | crt.sh 被动查询 + DNS 爆破 |
| `recon/port_scan.py` | 自研 + nmap | TCP 快速扫描 / nmap 深度识别 |
| `recon/fingerprint.py` | 自研 | HTTP 响应头 + HTML 特征 → 技术栈识别 |
| `recon/dns_enum.py` | 自研 | A/MX/TXT/NS/SOA 全记录 + 区域传送检测 |
| `recon/whois_lookup.py` | socket 自研 | 注册信息查询（无系统依赖） |
| `recon/ssl_info.py` | ssl 自研 | 证书链/SAN 域名/加密套件/有效期 |
| `vuln_scan/sqli_check.py` | 自研 | 布尔盲注 + 报错注入 + 时间盲注 + WAF 绕过 |
| `integ/sqlmap_wrapper.py` | 集成 sqlmap | SQLi 深度自动化确认与枚举 |
| `integ/dirsearch_wrapper.py` | 集成 dirsearch | 目录/文件爆破 |
| `integ/adig_wrapper.py` | 集成 adig | DNS 查询（Windows MINGW64 自带） |
| `integ/nslookup_wrapper.py` | 集成 nslookup |  DNS 查询兜底 |
| `core/orchestrator.py` | 调度器 | 全流程编排 + JSON 报告生成 |
| `web/app.py` | Flask | Web 管理界面（扫描/报告可视化） |

## 工具依赖

| 工具 | 安装方式 | 用途 |
|------|---------|------|
| sqlmap | `pip install sqlmap` | SQLi 深度扫描 |
| dirsearch | `pip install dirsearch` | 目录爆破 |
| adig | MINGW64 自带 | DNS 查询 |
| nmap | `winget install nmap` 或官网 | 服务版本识别 |
| playwright | `pip install playwright` | 浏览器自动化 |

## 使用示例

### CLI 快速扫描
```bash
# 完整扫描
python main.py http://testasp.vulnweb.com/showforum.asp?id=1

# 轻量扫描（仅自研工具）
python main.py example.com --light

# 跳过耗时模块
python main.py example.com --skip-port --skip-subdomain
```

### Web 管理界面
```bash
python -m web.app
# 浏览器 → http://127.0.0.1:5000
```

### 浏览器自动化
```bash
python assets/browser.py navigate http://127.0.0.1:5000
python assets/browser.py click "a:has-text('查看')"
python assets/browser.py text body
```

## 验证结果

| 测试场景 | 结果 |
|---------|------|
| httpbin.org（安全站点） | ✅ 无误报 |
| testasp.vulnweb.com（漏洞站点） | ✅ 检出 SQLi，sqlmap 确认 MSSQL 2014 |
