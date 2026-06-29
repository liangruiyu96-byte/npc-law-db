# WorkBuddy 环境适配器

在 WorkBuddy 中运行此 skill 时使用本适配器。

## 核心原则：API 优先

WorkBuddy 内置 Bash 工具可直接运行 Python 脚本，因此 **API 优先策略是本 skill 在 WorkBuddy 中的默认和推荐方式**。浏览器自动化仅作为 API 失败时的回退方案，且需加载对应浏览器 skill。

---

## 方案一：Python 脚本（推荐）

### Python 环境

WorkBuddy 提供托管的 Python 运行时。优先使用托管版本：

- 托管 Python：`C:\Users\0\.workbuddy\binaries\python\versions\3.13.12\python.exe`
- 托管 venv：`C:\Users\0\.workbuddy\binaries\python\envs\default/bin/python`

首次使用前安装依赖：

```bash
C:/Users/0/.workbuddy/binaries/python/envs/default/bin/pip install -r C:/Users/0/.workbuddy/skills/npc-law-db/requirements.txt
```

### 运行脚本

所有脚本位于 skill 目录的 `scripts/` 子目录中。使用 Bash 工具执行，务必使用绝对路径：

```bash
# 搜索法规
C:/Users/0/.workbuddy/binaries/python/envs/default/bin/python \
  C:/Users/0/.workbuddy/skills/npc-law-db/scripts/download.py \
  --search "数据安全法" --size 100

# 精确标题搜索
C:/Users/0/.workbuddy/binaries/python/envs/default/bin/python \
  C:/Users/0/.workbuddy/skills/npc-law-db/scripts/download.py \
  --search "中华人民共和国数据安全法" --exact --size 100

# 获取法规详情
C:/Users/0/.workbuddy/binaries/python/envs/default/bin/python \
  C:/Users/0/.workbuddy/skills/npc-law-db/scripts/download.py \
  --info <bbbs_id>

# 下载法规文件到当前工作区
C:/Users/0/.workbuddy/binaries/python/envs/default/bin/python \
  C:/Users/0/.workbuddy/skills/npc-law-db/scripts/download.py \
  --download <bbbs_id> --format docx 输出文件名.doc

# 提取特定条款
C:/Users/0/.workbuddy/binaries/python/envs/default/bin/python \
  C:/Users/0/.workbuddy/skills/npc-law-db/scripts/article.py \
  51,211,347 民法典 --json

# 地区分类器（命令行）
C:/Users/0/.workbuddy/binaries/python/envs/default/bin/python \
  C:/Users/0/.workbuddy/skills/npc-law-db/scripts/region_classifier.py --test
```

> 注意：Git Bash 中路径使用正斜杠 `/`，`C:/Users/...` 格式即可。不要使用 `python` 裸命令——始终使用托管 Python 的绝对路径。

### 搜索结果处理

脚本输出直接打印到 stdout。如需保存搜索结果用于后续处理：

```bash
C:/Users/0/.workbuddy/binaries/python/envs/default/bin/python \
  C:/Users/0/.workbuddy/skills/npc-law-db/scripts/download.py \
  --search "汽车数据" --urls-only --size 100 > 汽车数据法规.json
```

---

## 方案二：直接 API 调用（WebFetch）

WorkBuddy 的 `WebFetch` 工具可发送 GET/POST 请求到 NPC API，无需浏览器。

### 搜索

向 `https://flk.npc.gov.cn/law-search/search/list` 发送 POST 请求：

```json
{
  "searchRange": 1,
  "searchType": 2,
  "searchContent": "数据安全",
  "pageNum": 1,
  "pageSize": 100,
  "orderByParam": {"order": "-1", "sort": ""},
  "flfgCodeId": [],
  "zdjgCodeId": [],
  "sxx": [],
  "gbrq": [],
  "sxrq": [],
  "gbrqYear": [],
  "xgzlSearch": false
}
```

请求头需包含：
- `Content-Type: application/json`
- `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36`
- `Referer: https://flk.npc.gov.cn/search`

### 获取详情

向 `https://flk.npc.gov.cn/law-search/search/flfgDetails?bbbs=<bbbs_id>` 发送 GET 请求。

### 获取下载链接

向 `https://flk.npc.gov.cn/law-search/download/pc?format=docx&bbbs=<bbbs_id>` 发送 GET 请求。

> 注意：WebFetch 适合小规模查询。大规模批量采集（200+ 条）推荐使用 Python 脚本方案。

---

## 方案三：浏览器自动化（回退）

仅在 API 和 Python 脚本均失败、或需要复杂 UI 交互（如高级检索的 AND/OR/NOT 逻辑组合）时使用。

WorkBuddy 提供以下浏览器 skill：

| Skill | 适用场景 | 加载方式 |
|-------|---------|---------|
| `browser-use` | 通用浏览器自动化 | `Skill("browser-use")` |
| `qqbrowser-skill` | QQ 浏览器自动化 | `Skill("qqbrowser-skill")` |
| `stealth-browser` | 反检测浏览器（需要绕过反爬时） | `Skill("stealth-browser")` |

浏览器工作流（以 browser-use 为例）：

```
1. 加载 browser-use skill
2. 导航到 https://flk.npc.gov.cn/index
3. 定位搜索输入框，输入关键词
4. 按 Enter 触发搜索（不要点击放大镜图标，它会跳转到高级检索页）
5. 在搜索结果页点击目标法规标题
6. 在详情页点击"下载"→"点击下载"
```

---

## 文件存储

文件默认保存到当前工作区目录。对于法规下载任务，将输出文件放在用户指定的路径或当前工作区根目录：

```bash
# 示例：下载到当前工作区
C:/Users/0/.workbuddy/binaries/python/envs/default/bin/python \
  C:/Users/0/.workbuddy/skills/npc-law-db/scripts/download.py \
  --download <bbbs_id> --format docx "D:/新建文件夹/2026-06-29-23-21-42/法规名称.doc"
```

---

## 与 Codex/Kimi 适配器的差异

| 特性 | Codex | Kimi | WorkBuddy |
|------|-------|------|-----------|
| API 调用 | Node REPL | mshtools | Bash + WebFetch |
| Python 脚本 | 需自行安装 | 需自行安装 | 托管 Python（已就绪） |
| 浏览器 | Playwright via Node REPL | browser_* 工具 | browser-use/qqbrowser/stealth-browser skills |
| 依赖安装 | `pip install` | `pip install` | 托管 venv + pip |
| 推荐方案 | API + Python | Python 脚本 | **Python 脚本（首选）** |

WorkBuddy 的最大优势是内置托管 Python，无需用户手动配置环境。API 优先的 Python 脚本方案比浏览器自动化更快、更可靠、更省 token。
