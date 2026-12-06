# Artificial Life Lab 人工生命实验室

一个在浏览器里实时运行的人工生命模拟器：植物、食草动物、食肉动物带着可遗传的基因组和小神经网络，在自然选择下觅食、捕猎、逃跑、繁殖和死亡。模拟全部在前端运行，后端（ICP / Motoko）只负责保存实验和快照。

> 来源：由 Caffeine 项目导出，2026-11-20 导入 GitHub，此后未持续维护。
> 当前状态：LICENSE 为 MIT，CI 已配；前后端均已本地验证通过（2026-12-06，见“已知问题”）。

## 功能

- 实时 2D 生态：植物 / 食草 / 食肉 / 尸体、地形分区（草原、干旱、水边）
- 基因 + 神经网络：7 个基因（speed、vision、metabolism、size、aggression、reproduction、efficiency），行为由可遗传的小神经网络驱动，带继承与突变
- 时间控制：暂停、单步、1x / 2x / 5x / 10x / 25x、快进指定周期
- 画布：缩放、平移、选中、悬停、轨迹与感知范围开关
- 观察器：单个生物的基因、神经网络图、祖先与后代、生命体征
- 仪表盘：种群统计、实时图表、进化时间线，数据全部来自真实模拟
- 环境：参数调节 + 5 个实验事件（drought、foodAbundance、predatorIntroduction、temperatureChange、mutationBoost）
- 实验：保存实验与快照、种子复现、JSON / CSV 导出、JSON 导入、两次实验叠加对比
- 界面：中英双语切换（默认中文），深色仪器控制台风格
- 账号：Internet Identity 登录，实验仅自己可见，新用户需管理员批准后才能保存

## 技术栈

- 前端：React 19 + Vite + Tailwind CSS 3 + shadcn / Radix UI + Zustand + TanStack Router / Query + Recharts
- 模拟引擎：纯 TypeScript，`src/frontend/src/engine/`（world、organisms、plants、physics、spatialHash、behavior、neuralNetwork、genetics、reproduction、selection、energy、events、lineage、statistics、serialization、rng、params）
- 后端：Motoko（moc 2.1.0），ICP canister，只做 experiments / snapshots / statistics 持久化
- 包管理：pnpm 10.26.1，Node >= 20.19

## 快速开始

### 只看模拟（不需要后端）

```bash
pnpm install
cd src/frontend
pnpm dev
```

打开 `/`，模拟会自动启动。保存、对比、管理页需要后端和登录，这一步会不可用，属于预期现象。

### 完整跑通（含后端）

```bash
# 后端构建与类型生成
cd src/backend && mops build
pnpm bindgen

# 前端
cd src/frontend && pnpm dev
```

- Vite 把 `/api` 代理到 `http://127.0.0.1:4943`（dfx 本地网络）。
- Internet Identity：本地 `DFX_NETWORK=local` 时为 `http://uqzsh-gqaaa-aaaaq-qaada-cai.localhost:8081/authorize`，线上默认 `https://id.ai`。
- 登录后新用户需管理员批准才能保存实验，闭环：登录 → 批准 → 保存实验 → 快照 → 种子复现 → 导出 CSV/JSON → 对比页。

### 常用命令

```bash
cd src/frontend && pnpm typecheck   # tsc --noEmit
cd src/frontend && pnpm fix         # biome check --write src
cd src/backend && mops check --fix  # 后端检查
cd src/backend && mops build; pnpm bindgen
```

## 配置

`src/frontend/env.json` 在仓库里五项全是字符串 `"undefined"`（backend_host、backend_canister_id、project_id、ii_derivation_origin、storage_gateway_url），且 `pnpm build` 会把它复制到 `dist/`。完整部署前必须用 caffeine / dfx 重新生成真实的 env，不要直接改 `dist/env.json`。

## 项目结构

```
src/frontend/src/
  engine/       模拟引擎（纯 TS，无 UI 导入）
  store/        Zustand 状态，useSimStore.ts
  components/   lab / inspector / dashboard / environment / experiments / compare
  pages/        LabPage、ExperimentsPage、ComparePage、AdminPage
  i18n/         中英双语，默认中文
src/backend/
  main.mo       入口
  lib/          experiments、snapshots、statistics、guards、oql
  mixins/       experiments-api、snapshots-api、statistics-api、api-doc
  migrations/   00000000_000000.mo
tests/e2e/      3 个 Caffeine 生成的端到端用例（lab-runs、save-experiment、second-user-private）
```

## 已知问题

- LICENSE 为 MIT（2026-12-06 定），CI 见 `.github/workflows/ci.yml`，前后端均已本地验证通过（见下）。
- 构建产物（`src/frontend/dist/`、`src/backend/dist/*.wasm` / `*.most`、`.old/`、`tests/e2e/.cache/`）已在 2026-12-06 的清理提交中移除，`.gitignore` 已覆盖 `dist/`、`.old/`、`.cache/`，重新构建不会再把它们提交进来。`deployed/backend.most` 除外，它是后端 stable 兼容基线，见下条。
- 后端验证纠正（2026-12-06）：清理时误删了 stable 基线，导致 `mops check` 跳过 stable 检查、`mops build` 不出 wasm（仍返回 0）。已纠正：`deployed/backend.most` 按原内容恢复（SHA 与原来一致），`mops.toml` 的 `[canisters.backend.check-stable]` 指向它，`.gitignore` 不再忽略 `deployed/`。此后 `mops check` / `check-stable` / `build` / `lint` 均通过，构建出的 `backend.wasm` 与原来提交的字节一致，`backend.did` 与原来提交的一致。
- i18n 有已知缺口：ParamsTable 与 EnvironmentPanel 对部分环境参数会回退到原始英文 key，补专用 key 后需做一次中英全量扫。
- 引擎目前没有单元测试，只有 3 个 e2e 用例；e2e 依赖 `@e2e-dev/web` 与 PocketIC sidecar，不是普通 Playwright。

## License

MIT License，见 [LICENSE](LICENSE)。
