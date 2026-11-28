> 📖 **项目总说明（先看这个）**：[项目总说明](https://github.com/lingtengtang1-glitch/rsi-data-spring-boot/blob/main/OVERVIEW.md) —— 课题、四个仓库关系、运行步骤、核心成果

# 改动说明（相对上游）

本文件说明：本仓库相对**从上游（xiong）拉取时的原始状态**，做了哪些添加与修改。

---

## 一、上游基线

| 项 | 值 |
|---|---|
| 上游仓库 | `https://github.com/ymxiong/rsi-flow-visual` |
| 基线提交 | `43b8f53`（作者 ymxiong，2026-11-18，`提交说明`） |
| 上游分支 | `origin/dev_main` |
| 当前分支 | `dev_main` |
| 当前 HEAD | `43b8f53`（**与上游一致，没有新增提交**） |

---

## 二、改动规模

```
跟踪文件改动：0 个
```

本仓库的**源码没有做任何修改**。唯一变动在 `node_modules` 里（不进版本库）。

---

## 三、仓库外的改动（不进 git）

### `node_modules/tslib/package.json` 删除 `exports` 字段

```
node_modules/tslib/package.json
    删除 "exports": { ... } 整块
```

**原因**：在 Node 24 环境下构建/运行时报：

```
Error loading tslib helper library
```

`tslib` 的 `exports` 映射与当前 Node 版本的 ESM 解析规则冲突。移除 `exports` 后回退到传统解析，构建恢复正常。

**注意**：

- 这个补丁**不会进版本库**（`node_modules` 被忽略）
- 重新 `yarn install` / `pnpm install` 后会丢失，报错会重现
- 本仓库是 `rsi-skill-platform` 的本地依赖（`file:../rsi-flow-visual`），它构建失败会连带前端无法启动

---

## 四、如何验证

```powershell
cd D:\skills_research\rsi-flow-visual

# 1. 确认没有跟踪文件改动
git status

# 2. 确认补丁状态（应输出"已移除"）
if ((Get-Content node_modules\tslib\package.json -Raw) -match '"exports"') { '仍存在' } else { '已移除' }

# 3. 构建（供前端使用）
yarn build   # 或 pnpm build
```

---

## 五、注意事项

1. **补丁会丢**：每次重新安装依赖后需要重新打（或改用 `patch-package` 固化）。
2. **本仓库不产出业务功能**：它是前端画布组件库（`@horsecoder/visual-core`），本研究中只作为前端依赖使用，未做功能改造。

---

## 相关仓库

| 仓库 | 地址 | 说明 |
|---|---|---|
| 后端 | https://github.com/lingtengtang1-glitch/rsi-data-spring-boot | 技能桥接、错误报告生成、任务编排 |
| 前端 | https://github.com/lingtengtang1-glitch/rsi-data-platform | 任务选择、运行触发、报告展示 |
| 画布框架 | https://github.com/lingtengtang1-glitch/rsi-data-visual | 技能链可视化组件库 |
| 流程框架 | https://github.com/lingtengtang1-glitch/rsi-flow | 流程引擎（`cc.eamon.open:flow-*`） |
---

## 环境依赖

### 运行环境

| 依赖 | 版本 |
|---|---|
| Node.js | 20+（本项目在 Node 24 下验证） |
| yarn / pnpm | 任意 |

### 构建

```bash
yarn install
yarn build      # 产物输出到 dist/（被 gitignore）
```

构建产物供 `rsi-data-platform` 通过 `file:` 依赖引用。

### 已知补丁（node_modules，不进版本库）

Node 24 下加载 `tslib` 会报：

```
Error loading tslib helper library
```

修复方式：删除 `node_modules/tslib/package.json` 里的 `exports` 字段。
重新安装依赖后需要重新打补丁。