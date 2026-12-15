# 进度日志：AgentTeams 本地调研验证

## 会话 1 — 2026-12-01

### 14:30 环境检查
- 工作目录 `/Users/weimingwei/Downloads/mayun/agent-teams` 为空
- 父目录 `mayun` 是一个空 git 仓库（无提交）
- 工具链：git / node 24 / pnpm 11 / python3.9 / uv / docker / java21 / mvn 均可用
- 创建规划文件 task_plan.md / findings.md / progress.md

### 阶段 1：克隆
- 克隆成功 → `./AgentTeams`，main@9fc34b2（v1.2.9，2026-12-01），1148 commits，1725 文件，fsck 干净
- 5 个 Harness 子模块（hermes/worker/qwenpaw/deepseek-harness/openhuman）未初始化（为空目录）

### 阶段 2-3：部署（已暂停）
- colima 未运行 → `colima start` 成功（6C/14G）
- 官方部署路径唯一：`bash <(curl -fsSL https://agentteams.cloud/install.sh)`（Makefile 的 install 目标也调用它）
- 脚本已下载到 `_deploy/install.sh`（5878 行，v1.2.9）并审查头部/关键行为
- 非交互模式 API Key 可为空；端口 13000/18080/18001/18088/18888 均空闲
- 运行脚本被自动模式拦截（外部来源未获用户点名）→ 询问用户 → 用户中断并切换任务

## 会话 1（续）— 2026-12-02 任务 B：技术文档

### B1 并行代码研究
- 核对用户大纲术语：SkillScan/middleware/Scheduler/subagent/SSE/TeamHarness/taskflow 存在；make dev/stream_bridge/Alembic/extension-api/waiver 不存在
- 启动 4 个 Explore 代理：A 控制器/权限、B TeamHarness 内核、C 运行时/基础设施、D 测试/发布/演进
- 已读 docs/zh-cn/overview.md（角色：Human/Manager/Worker/Team/Leader；四类声明式资源；两种部署形态）
