
## [3.1.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v3.0.7...compound-engineering-v3.1.0) (2026-04-24)

### Features

* **ce-brainstorm:** 用散文探测严谨性缺口，先于第二阶段 ([#677](https://github.com/EveryInc/compound-engineering-plugin/issues/677)) ([304a975](https://github.com/EveryInc/compound-engineering-plugin/commit/304a975d02b362eac8e715e482f0118ee623da91))
* **ce-brainstorm:** 产品层级实现端到端 ID 可追溯性 ([#629](https://github.com/EveryInc/compound-engineering-plugin/issues/629)) ([bd77d55](https://github.com/EveryInc/compound-engineering-plugin/commit/bd77d5550a492974a26b648df4a9dc556acb9dec))
* **ce-code-review:** 添加 Swift/iOS 堆栈特定的评审者角色 ([#638](https://github.com/EveryInc/compound-engineering-plugin/issues/638)) ([701ae10](https://github.com/EveryInc/compound-engineering-plugin/commit/701ae10c2dfc60fa50fed11f596c61a0906b3cc4))
* **ce-commit-push-pr:** 在判断允许时跳过证据提示 ([#663](https://github.com/EveryInc/compound-engineering-plugin/issues/663)) ([75cf4d6](https://github.com/EveryInc/compound-engineering-plugin/commit/75cf4d603da4d2449658ddfe97b374a1f9c67362))
* **ce-debug:** 环境健全性、假设审计、更多技术 ([#649](https://github.com/EveryInc/compound-engineering-plugin/issues/649)) ([cce95fb](https://github.com/EveryInc/compound-engineering-plugin/commit/cce95fb814a69a1414af4bee34933cbc117d2449))
* **ce-demo-reel:** 添加本地保存作为 catbox 上传的替代方案 ([#647](https://github.com/EveryInc/compound-engineering-plugin/issues/647)) ([fdf5fe4](https://github.com/EveryInc/compound-engineering-plugin/commit/fdf5fe4af56dab1f40cbf83e2e761997bce8c939))
* **ce-ideate:** 主题门控、惊喜我、以及保证合同 ([#671](https://github.com/EveryInc/compound-engineering-plugin/issues/671)) ([6514b1f](https://github.com/EveryInc/compound-engineering-plugin/commit/6514b1fce5df62582673fe7274c97a90e9aea45c))
* **ce-plan:** 在计划模板中添加 U-ID 和来源追踪 ([#632](https://github.com/EveryInc/compound-engineering-plugin/issues/632)) ([44ce9dd](https://github.com/EveryInc/compound-engineering-plugin/commit/44ce9dd127ccbc300b18051aa2bf7c718112a79c))
* **ce-proof:** 扩大触发器并展示 Markdown 查看 ([#618](https://github.com/EveryInc/compound-engineering-plugin/issues/618)) ([e0f2a4f](https://github.com/EveryInc/compound-engineering-plugin/commit/e0f2a4f9d748124fecb41114856690f88f8fc2e9))
* **ce-setup:** 检查 ast-grep CLI 和代理技能 ([#653](https://github.com/EveryInc/compound-engineering-plugin/issues/653)) ([23dc11b](https://github.com/EveryInc/compound-engineering-plugin/commit/23dc11b95ae46dc6be0308306de5c8f16329fe49))
* **ce-test-browser:** 自由端口扫描和自动服务器启动 ([f8720da](https://github.com/EveryInc/compound-engineering-plugin/commit/f8720da3d1ba9e6d9fc161a6377f3ba83a8ab978))
* **ce-test-browser:** 在流水线模式下进行端口扫描并自动启动 ([22d493b](https://github.com/EveryInc/compound-engineering-plugin/commit/22d493b192108970a3d54378f8de2fd72ac62863))
* **codex:** 原生插件安装清单 + 仅代理转换器 ([#616](https://github.com/EveryInc/compound-engineering-plugin/issues/616)) ([3ed4a4f](https://github.com/EveryInc/compound-engineering-plugin/commit/3ed4a4fa0f6f4d08144ae7598af391b4f070b649))
* **lfg:** 添加 ce-commit-push-pr 步骤并移除 ralph-loop ([1f20c38](https://github.com/EveryInc/compound-engineering-plugin/commit/1f20c3842d26a02ed8baca13eb737ca635320719))
* **pi:** 通过 pi-subagents + pi-ask-user 提供一流支持 ([#651](https://github.com/EveryInc/compound-engineering-plugin/issues/651)) ([7ddfbed](https://github.com/EveryInc/compound-engineering-plugin/commit/7ddfbed33b08e5ad0dc56a3ecc19adb9a10ebb2c))

### Bug Fixes

* **ce-brainstorm:** 在通用流程中强制执行交互规则 ([#669](https://github.com/EveryInc/compound-engineering-plugin/issues/669)) ([494313e](https://github.com/EveryInc/compound-engineering-plugin/commit/494313e8ebf7635f18087a4091d2ba5ef98c0eba))
* **ce-debug:** 停止挂起的交接并读取完整问题线程 ([#646](https://github.com/EveryInc/compound-engineering-plugin/issues/646)) ([86d9a2c](https://github.com/EveryInc/compound-engineering-plugin/commit/86d9a2c55f49eb49dbbc3d918ce859dbe273d44e))
* **ce-demo-reel:** 防止录制演示中出现机密信息 ([#664](https://github.com/EveryInc/compound-engineering-plugin/issues/664)) ([9ddcd22](https://github.com/EveryInc/compound-engineering-plugin/commit/9ddcd22aee55e538d53d7d14aaf0ebebce84cae5))
* **ce-ideate:** 细化错误意图、惊喜我调度，并删除作者引用 ([#672](https://github.com/EveryInc/compound-engineering-plugin/issues/672)) ([f0433d9](https://github.com/EveryInc/compound-engineering-plugin/commit/f0433d9150b0c62a1fd65db7ffdb08a7c45fdb7f))
* **ce-learnings-researcher:** 删除不可读的 schema 路径引用 ([#630](https://github.com/EveryInc/compound-engineering-plugin/issues/630)) ([05ea109](https://github.com/EveryInc/compound-engineering-plugin/commit/05ea109bdb68c6f7686d7ab4f52518d9a23a903e))
* **ce-proof:** 纠正操作形状并添加重试/批处理纪律 ([#658](https://github.com/EveryInc/compound-engineering-plugin/issues/658)) ([a9fd842](https://github.com/EveryInc/compound-engineering-plugin/commit/a9fd8421f42d598e8d85c4cb50cbec0fa3d6af46))
* **ce-resolve-pr-feedback:** 停止丢弃未解决和可操作的反馈 ([#617](https://github.com/EveryInc/compound-engineering-plugin/issues/617)) ([153bea8](https://github.com/EveryInc/compound-engineering-plugin/commit/153bea8669d63848f57942e842cd58ed664e7435))
* **ce-test-browser:** 在流水线模式下跳过 headed/headless 问题 ([47350c3](https://github.com/EveryInc/compound-engineering-plugin/commit/47350c3e4e612fa341d8e43e4d1709ab391fbe42))
* **ce-update:** 与主 plugin.json 比较，而非发布标签 ([#660](https://github.com/EveryInc/compound-engineering-plugin/issues/660)) ([351d12e](https://github.com/EveryInc/compound-engineering-plugin/commit/351d12ec5b795bff4c5e633e9a64644f045340c6))
* **ce-update:** 从 CLAUDE_PLUGIN_ROOT 父目录派生缓存目录 ([#645](https://github.com/EveryInc/compound-engineering-plugin/issues/645)) ([6155b9d](https://github.com/EveryInc/compound-engineering-plugin/commit/6155b9de3c2d60ca424386f2dfcb0dfa7668f2c1))
* **ce-update:** 用 claude 插件更新替换缓存清扫 ([#656](https://github.com/EveryInc/compound-engineering-plugin/issues/656)) ([b9ae6b7](https://github.com/EveryInc/compound-engineering-plugin/commit/b9ae6b758d0d538648cc4dbb09dfb0fa8c0858fb))
* **lfg:** 使用平台中立的技能引用 ([#642](https://github.com/EveryInc/compound-engineering-plugin/issues/642)) ([b104ce4](https://github.com/EveryInc/compound-engineering-plugin/commit/b104ce46bea4b1b9b0e9cfbdd9203dbc5a0aa510))
* **main:** 恢复版本漂移，修复陈旧测试，记录学习 ([#678](https://github.com/EveryInc/compound-engineering-plugin/issues/678)) ([bc8ae1a](https://github.com/EveryInc/compound-engineering-plugin/commit/bc8ae1a6b5375f7fbb8120104b3222391da470bb))
* **question-tool:** 当工具不可用时停止静默跳过 ([#620](https://github.com/EveryInc/compound-engineering-plugin/issues/620)) ([d359cc7](https://github.com/EveryInc/compound-engineering-plugin/commit/d359cc7e2f4dd5e920e7daa6dbd1eddc8f53bc19))
* **skills:** 将技能描述限制在 harness 限制内 ([#643](https://github.com/EveryInc/compound-engineering-plugin/issues/643)) ([13f95ba](https://github.com/EveryInc/compound-engineering-plugin/commit/13f95ba6392f86aa8dd9b4430b84f0b7523c6c89))
* **skills:** 计划是决策产物；进度来自 git ([#666](https://github.com/EveryInc/compound-engineering-plugin/issues/666)) ([c33bf70](https://github.com/EveryInc/compound-engineering-plugin/commit/c33bf70f46b74979651c7229544743604b965713))

## [3.0.7] - 2026-04-24

### Fixed
- **ce-test-browser:** 在流水线模式 (`mode:pipeline`) 下完全跳过 headed/headless 问题 -- 代理在没有用户时会无限阻塞 `AskUserQuestion`

## [3.0.6] - 2026-04-24

### Changed
- **ce-test-browser:** 端口扫描和服务器自动启动现在仅在流水线模式 (`mode:pipeline` / `PIPELINE_MODE=1`) 下发生；手动调用使用首选端口不变，并询问用户自行启动服务器
- **lfg:** lfg：第 6 步现在将 `mode:pipeline` 传递给 `ce-test-browser`，以便并行 LFG 运行自动声明不冲突的端口

## [3.0.5] - 2026-04-24

### Changed
- **ce-test-browser:** 始终在启动前寻找空闲端口——从首选端口向上扫描，以避免并行代理在 3000 端口冲突；如果没有进程在监听，则在已声明端口上自动启动开发服务器

## [3.0.4] - 2026-04-24

### Changed
- **lfg:** 添加 `ce-commit-push-pr` 作为第 8 步，以便完整的自主工作流以推送分支并打开 PR 结束，而不仅仅是 `<promise>DONE</promise>`

## [3.0.3](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v3.0.2...compound-engineering-v3.0.3) (2026-04-24)
### 错误修复

* **ce-ideate:** 提升错误意图、惊喜派遣，并删除作者引用 ([#672](https://github.com/EveryInc/compound-engineering-plugin/issues/672)) ([f0433d9](https://github.com/EveryInc/compound-engineering-plugin/commit/f0433d9150b0c62a1fd65db7ffdb08a7c45fdb7f))

## [3.0.2](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v3.0.1...compound-engineering-v3.0.2) (2026-04-24)


### 功能

* **ce-commit-push-pr:** 在判断允许时跳过证据提示 ([#663](https://github.com/EveryInc/compound-engineering-plugin/issues/663)) ([75cf4d6](https://github.com/EveryInc/compound-engineering-plugin/commit/75cf4d603da4d2449658ddfe97b374a1f9c67362))
* **ce-ideate:** 主题门、惊喜派遣和保证合同 ([#671](https://github.com/EveryInc/compound-engineering-plugin/issues/671)) ([6514b1f](https://github.com/EveryInc/compound-engineering-plugin/commit/6514b1fce5df62582673fe7274c97a90e9aea45c))


### 错误修复

* **ce-brainstorm:** 在通用流程中执行交互规则 ([#669](https://github.com/EveryInc/compound-engineering-plugin/issues/669)) ([494313e](https://github.com/EveryInc/compound-engineering-plugin/commit/494313e8ebf7635f18087a4091d2ba5ef98c0eba))
* **ce-demo-reel:** 防止在录制演示中出现机密信息 ([#664](https://github.com/EveryInc/compound-engineering-plugin/issues/664)) ([9ddcd22](https://github.com/EveryInc/compound-engineering-plugin/commit/9ddcd22aee55e538d53d7d14aaf0ebebce84cae5))
* **ce-update:** 与主 plugin.json 比较，而非发布标签 ([#660](https://github.com/EveryInc/compound-engineering-plugin/issues/660)) ([351d12e](https://github.com/EveryInc/compound-engineering-plugin/commit/351d12ec5b795bff4c5e633e9a64644f045340c6))
* **skills:** 计划是决策产物；进度来自 git ([#666](https://github.com/EveryInc/compound-engineering-plugin/issues/666)) ([c33bf70](https://github.com/EveryInc/compound-engineering-plugin/commit/c33bf70f46b74979651c7229544743604b965713))

## [3.0.1](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v3.0.0...compound-engineering-v3.0.1) (2026-04-23)


### 错误修复

* **ce-proof:** 纠正操作形状并添加重试/批处理纪律 ([#658](https://github.com/EveryInc/compound-engineering-plugin/issues/658)) ([a9fd842](https://github.com/EveryInc/compound-engineering-plugin/commit/a9fd8421f42d598e8d85c4cb50cbec0fa3d6af46))
* **ce-update:** 用 claude 插件更新替换缓存清扫 ([#656](https://github.com/EveryInc/compound-engineering-plugin/issues/656)) ([b9ae6b7](https://github.com/EveryInc/compound-engineering-plugin/commit/b9ae6b758d0d538648cc4dbb09dfb0fa8c0858fb))

## [3.0.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.68.1...compound-engineering-v3.0.0) (2026-04-22)


### ⚠ 重大更改

* **cli:** 将所有技能和代理重命名为一致的 ce- 前缀 ([#503](https://github.com/EveryInc/compound-engineering-plugin/issues/503))

### 功能

* **ce-brainstorm:** 产品层级，具有端到端 ID 可追溯性 ([#629](https://github.com/EveryInc/compound-engineering-plugin/issues/629)) ([bd77d55](https://github.com/EveryInc/compound-engineering-plugin/commit/bd77d5550a492974a26b648df4a9dc556acb9dec))
* **ce-code-review:** 添加 Swift/iOS 堆栈特定的评审者角色 ([#638](https://github.com/EveryInc/compound-engineering-plugin/issues/638)) ([701ae10](https://github.com/EveryInc/compound-engineering-plugin/commit/701ae10c2dfc60fa50fed11f596c61a0906b3cc4))
* **ce-debug:** 环境健全性、假设审计、更多技术 ([#649](https://github.com/EveryInc/compound-engineering-plugin/issues/649)) ([cce95fb](https://github.com/EveryInc/compound-engineering-plugin/commit/cce95fb814a69a1414af4bee34933cbc117d2449))
* **ce-demo-reel:** 添加本地保存作为 catbox 上传的替代方案 ([#647](https://github.com/EveryInc/compound-engineering-plugin/issues/647)) ([fdf5fe4](https://github.com/EveryInc/compound-engineering-plugin/commit/fdf5fe4af56dab1f40cbf83e2e761997bce8c939))
* **ce-plan:** 在计划模板中添加 U-ID 和来源追踪 ([#632](https://github.com/EveryInc/compound-engineering-plugin/issues/632)) ([44ce9dd](https://github.com/EveryInc/compound-engineering-plugin/commit/44ce9dd127ccbc300b18051aa2bf7c718112a79c))
* **ce-proof:** 扩大触发器并展示 Markdown 查看 ([#618](https://github.com/EveryInc/compound-engineering-plugin/issues/618)) ([e0f2a4f](https://github.com/EveryInc/compound-engineering-plugin/commit/e0f2a4f9d748124fecb41114856690f88f8fc2e9))
* **ce-resolve-pr-feedback:** 删除机器人噪音，集中测试运行 ([#610](https://github.com/EveryInc/compound-engineering-plugin/issues/610)) ([b35de99](https://github.com/EveryInc/compound-engineering-plugin/commit/b35de997884e9d6cf69ef19c983d9e61cf9e4bd8))
* **ce-resolve-pr-feedback:** 将聚类限制为仅跨回合 ([#611](https://github.com/EveryInc/compound-engineering-plugin/issues/611)) ([2dd0a6e](https://github.com/EveryInc/compound-engineering-plugin/commit/2dd0a6e6c73abcd74c3709583e03cace63116cdf))
* **ce-review:** 在交互模式中添加每个发现的判断循环 ([#590](https://github.com/EveryInc/compound-engineering-plugin/issues/590)) ([27cbaf8](https://github.com/EveryInc/compound-engineering-plugin/commit/27cbaf8161af8aad3260b58d0d9de03d6180a66c))
* **ce-setup:** 检查 ast-grep CLI 和代理技能 ([#653](https://github.com/EveryInc/compound-engineering-plugin/issues/653)) ([23dc11b](https://github.com/EveryInc/compound-engineering-plugin/commit/23dc11b95ae46dc6be0308306de5c8f16329fe49))
* **codex:** 原生插件安装清单 + 仅代理转换器 ([#616](https://github.com/EveryInc/compound-engineering-plugin/issues/616)) ([3ed4a4f](https://github.com/EveryInc/compound-engineering-plugin/commit/3ed4a4fa0f6f4d08144ae7598af391b4f070b649))
* **doc-review, learnings-researcher:** 层级、链分组、重写 ([#601](https://github.com/EveryInc/compound-engineering-plugin/issues/601)) ([c1f68d4](https://github.com/EveryInc/compound-engineering-plugin/commit/c1f68d4d55ebf6085eaa7c177bf5c2e7a2cfb62c))
* **pi:** 通过 pi-subagents + pi-ask-user 提供一流支持 ([#651](https://github.com/EveryInc/compound-engineering-plugin/issues/651)) ([7ddfbed](https://github.com/EveryInc/compound-engineering-plugin/commit/7ddfbed33b08e5ad0dc56a3ecc19adb9a10ebb2c))


### 错误修复

* **ce-compound:** 引用以保留指示符开头的 YAML 数组项 ([#613](https://github.com/EveryInc/compound-engineering-plugin/issues/613)) ([d8436b9](https://github.com/EveryInc/compound-engineering-plugin/commit/d8436b9a3c5b5370e51ec168a251ccb45f0d826e))
* **ce-debug:** 停止挂起交接并读取完整问题线程 ([#646](https://github.com/EveryInc/compound-engineering-plugin/issues/646)) ([86d9a2c](https://github.com/EveryInc/compound-engineering-plugin/commit/86d9a2c55f49eb49dbbc3d918ce859dbe273d44e))
* **ce-gemini-imagegen:** 将 Pillow 底层版本提升至 10.3.0 以清除 4 个 CVE ([#608](https://github.com/EveryInc/compound-engineering-plugin/issues/608)) ([e152428](https://github.com/EveryInc/compound-engineering-plugin/commit/e1524287f73ea1ec9598aa63b5a31745ff503c7))
* **ce-learnings-researcher:** 删除不可读的 schema 路径引用 ([#630](https://github.com/EveryInc/compound-engineering-plugin/issues/630)) ([05ea109](https://github.com/EveryInc/compound-engineering-plugin/commit/05ea109bdb68c6f7686d7ab4f52518d9a23a903e))
* **ce-plan:** 关闭退出门并尊重用户命名的资源 ([#597](https://github.com/EveryInc/compound-engineering-plugin/issues/597)) ([d8e87c1](https://github.com/EveryInc/compound-engineering-plugin/commit/d8e87c17907b53bead27c223c5f10c7e765d67d8))
* **ce-plan:** 内联交接菜单，使后计划选项永不被跳过 ([#615](https://github.com/EveryInc/compound-engineering-plugin/issues/615)) ([9497a00](https://github.com/EveryInc/compound-engineering-plugin/commit/9497a00d90bdedf6d1741aa4cf1287fb139ed990))
* **ce-plan:** 在非软件通用捕获之前运行歧义门 ([#598](https://github.com/EveryInc/compound-engineering-plugin/issues/598)) ([49249d7](https://github.com/EveryInc/compound-engineering-plugin/commit/49249d73170b64046a9a6ba38186d483f28047bd))
* **ce-pr-description:** 限制描述大小并添加预应用预览 ([#605](https://github.com/EveryInc/compound-engineering-plugin/issues/605)) ([409b07f](https://github.com/EveryInc/compound-engineering-plugin/commit/409b07fbc75148f2c149c1e66744549f5f1dcd58))
* **ce-release-notes:** 在描述中使用反引号包裹 `<skill-name>` 令牌 ([#603](https://github.com/EveryInc/compound-engineering-plugin/issues/603)) ([2aee4d4](https://github.com/EveryInc/compound-engineering-plugin/commit/2aee4d42031892e7937640a003d11fad82420944))
* **ce-resolve-pr-feedback:** 停止丢弃未解决和可操作的反馈 ([#617](https://github.com/EveryInc/compound-engineering-plugin/issues/617)) ([153bea8](https://github.com/EveryInc/compound-engineering-plugin/commit/153bea8669d63848f57942e842cd58ed664e7435))
* **ce-update:** 从 CLAUDE_PLUGIN_ROOT 父目录派生缓存目录 ([#645](https://github.com/EveryInc/compound-engineering-plugin/issues/645)) ([6155b9d](https://github.com/EveryInc/compound-engineering-plugin/commit/6155b9de3c2d60ca424386f2dfcb0dfa7668f2c1))
* **ce-work:** 拒绝将计划重新范围化为人类时间阶段 ([#600](https://github.com/EveryInc/compound-engineering-plugin/issues/600)) ([b575e49](https://github.com/EveryInc/compound-engineering-plugin/commit/b575e49c291371b178775a2bd50dbb1cc16210f5))
* **lfg:** 使用平台中立的技能引用 ([#642](https://github.com/EveryInc/compound-engineering-plugin/issues/642)) ([b104ce4](https://github.com/EveryInc/compound-engineering-plugin/commit/b104ce46bea4b1b9b0e9cfbdd9203dbc5a0aa510))
* **question-tool:** 当工具不可用时停止静默跳过 ([#620](https://github.com/EveryInc/compound-engineering-plugin/issues/620)) ([d359cc7](https://github.com/EveryInc/compound-engineering-plugin/commit/d359cc7e2f4dd5e920e7daa6dbd1eddc8f53bc19))
* **skills:** 将技能描述限制在 harness 限制内 ([#643](https://github.com/EveryInc/compound-engineering-plugin/issues/643)) ([13f95ba](https://github.com/EveryInc/compound-engineering-plugin/commit/13f95ba6392f86aa8dd9b4430b84f0b7523c6c89))
### 代码重构

* **cli:** 将所有技能和代理重命名为一致的 ce- 前缀 ([#503](https://github.com/EveryInc/compound-engineering-plugin/issues/503)) ([5c0ec91](https://github.com/EveryInc/compound-engineering-plugin/commit/5c0ec9137a7350534e32db91e8bad66f02693716))

## [2.68.1](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.68.0...compound-engineering-v2.68.1) (2026-04-18)

### 错误修复

* **ce-compound-refresh:** 恢复 ce:compound 交接 ([#591](https://github.com/EveryInc/compound-engineering-plugin/issues/591)) ([821c69c](https://github.com/EveryInc/compound-engineering-plugin/commit/821c69c567269ed617c56d95564f7ba1d883f364))
* **ce-pr-description:** 将返回块标记为交接 ([#593](https://github.com/EveryInc/compound-engineering-plugin/issues/593)) ([cc78551](https://github.com/EveryInc/compound-engineering-plugin/commit/cc78551e7cac788d5e43efc835c040f696e5b936))
* **git-commit-push-pr:** 在委托交接后应用 PR 描述 ([#594](https://github.com/EveryInc/compound-engineering-plugin/issues/594)) ([1afd63c](https://github.com/EveryInc/compound-engineering-plugin/commit/1afd63cc764173368a30cbd92af704f5b7602e6d))

## [2.68.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.67.0...compound-engineering-v2.68.0) (2026-04-17)

### 功能

* **ce-ideate:** 模式感知 v2 创意 ([#588](https://github.com/EveryInc/compound-engineering-plugin/issues/588)) ([12aaad3](https://github.com/EveryInc/compound-engineering-plugin/commit/12aaad31ebd17686db1a75d1d3575da79d1dad2b))
* **ce-release-notes:** 添加用于浏览插件发布历史的技能 ([#589](https://github.com/EveryInc/compound-engineering-plugin/issues/589)) ([59dbaef](https://github.com/EveryInc/compound-engineering-plugin/commit/59dbaef37607354d103113f05c13b731eecbb690))
* **proof, ce-brainstorm, ce-plan, ce-ideate:** HITL 审核循环模式 ([#580](https://github.com/EveryInc/compound-engineering-plugin/issues/580)) ([e7cf0ae](https://github.com/EveryInc/compound-engineering-plugin/commit/e7cf0ae9571e260a00db458dd8e2281c37f1ec8b))

## [2.67.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.66.1...compound-engineering-v2.67.0) (2026-04-17)

### 功能

* **ce-polish-beta:** 人机协作的润色阶段，位于 /ce:review 与合并之间 ([#568](https://github.com/EveryInc/compound-engineering-plugin/issues/568)) ([070092d](https://github.com/EveryInc/compound-engineering-plugin/commit/070092d997bcc3306016e9258150d3071f017ef8))

### 错误修复

* **ce-plan, ce-brainstorm:** 可靠的交接菜单 ([#575](https://github.com/EveryInc/compound-engineering-plugin/issues/575)) ([3d96c0f](https://github.com/EveryInc/compound-engineering-plugin/commit/3d96c0f074faf56fcdc835a0332e0f475dc8425f))
* **ce-pr-description:** 通过临时文件交接 PR 正文 ([#581](https://github.com/EveryInc/compound-engineering-plugin/issues/581)) ([c89f18a](https://github.com/EveryInc/compound-engineering-plugin/commit/c89f18a1151aa289bcc293dc26ff49a011782c7b))
* **resolve-pr-feedback:** 解除 /loop 调度阻塞 ([#582](https://github.com/EveryInc/compound-engineering-plugin/issues/582)) ([4ccadcf](https://github.com/EveryInc/compound-engineering-plugin/commit/4ccadcfd3fb3a08666aa4c808a123500bb14ac46))

### 杂项杂务

* **claude-permissions-optimizer:** 放弃该技能，改用 /less-permission-prompts ([#583](https://github.com/EveryInc/compound-engineering-plugin/issues/583)) ([729fa19](https://github.com/EveryInc/compound-engineering-plugin/commit/729fa191b60305d8f3761f6441d1d3d15c5f48aa))

## [2.66.1](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.66.0...compound-engineering-v2.66.1) (2026-04-16)

### 错误修复

* **ce-compound, ce-compound-refresh:** 使用注入的内存块 ([#569](https://github.com/EveryInc/compound-engineering-plugin/issues/569)) ([0b3d4b2](https://github.com/EveryInc/compound-engineering-plugin/commit/0b3d4b283c8e3165931816607cf86017d8273bbe))

## [2.66.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.65.0...compound-engineering-v2.66.0) (2026-04-15)

### 功能

* **ce-optimize:** 自动研究循环，用于调优系统提示 / 向量聚类 / 评估不同代码方案 / 等 ([#446](https://github.com/EveryInc/compound-engineering-plugin/issues/446)) ([8f20aa0](https://github.com/EveryInc/compound-engineering-plugin/commit/8f20aa0406a7cda4ff11da45b971e38681650678))
* **ce-pr-description:** 专注于 PR 描述生成的技能 ([#561](https://github.com/EveryInc/compound-engineering-plugin/issues/561)) ([8ec6d33](https://github.com/EveryInc/compound-engineering-plugin/commit/8ec6d339fee38cf4306e6586f726486cbae713b0))

### 错误修复

* **ce-plan:** 关闭允许技能放弃直接调用的逃逸通道 ([#554](https://github.com/EveryInc/compound-engineering-plugin/issues/554)) ([e4d5f24](https://github.com/EveryInc/compound-engineering-plugin/commit/e4d5f241bd3945784905a32d7fb7ef9305c621e8))
* **ce-review:** 始终获取基分支以防止过时的 merge-base ([#544](https://github.com/EveryInc/compound-engineering-plugin/issues/544)) ([4e0ed2c](https://github.com/EveryInc/compound-engineering-plugin/commit/4e0ed2cc8ddadf6d5504210e1210728e6f7cc9aa))
* **ce-update:** 在缓存路径中使用正确的市场名称 ([#566](https://github.com/EveryInc/compound-engineering-plugin/issues/566)) ([d8305dd](https://github.com/EveryInc/compound-engineering-plugin/commit/d8305dd159ebe9d89df9c4af5a7d0fb2b128801b))
* **ce-work,ce-work-beta:** 为并行子代理调度添加安全检查 ([#557](https://github.com/EveryInc/compound-engineering-plugin/issues/557)) ([5cae4d1](https://github.com/EveryInc/compound-engineering-plugin/commit/5cae4d1dab212d7e438f0b081986e987c860d4d5))
* **document-review, review:** 将评审代理限制为只读工具 ([#553](https://github.com/EveryInc/compound-engineering-plugin/issues/553)) ([e45c435](https://github.com/EveryInc/compound-engineering-plugin/commit/e45c435b996f7c0bf5ae0e23c0ab95b3fbd9204c))
* **git-commit-push-pr:** 将描述重写为净结果，而非变更日志 ([#558](https://github.com/EveryInc/compound-engineering-plugin/issues/558)) ([a559903](https://github.com/EveryInc/compound-engineering-plugin/commit/a55990387d48fa7af598880746ff862cc8f10acd))

## [2.65.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.64.0...compound-engineering-v2.65.0) (2026-04-11)

### 功能

* **ce-setup:** 统一设置技能，包含依赖管理和配置引导 ([#345](https://github.com/EveryInc/compound-engineering-plugin/issues/345)) ([354dbb7](https://github.com/EveryInc/compound-engineering-plugin/commit/354dbb75828f0152f4cbbb3b50ce4511fa6710c7))

### 错误修复

* **ce-demo-reel:** 两阶段上传，用于可审查的批准门 ([#546](https://github.com/EveryInc/compound-engineering-plugin/issues/546)) ([5454053](https://github.com/EveryInc/compound-engineering-plugin/commit/545405380dba78bc0efd35f7675e8c27d99bf8c9))
* **cleanup:** 移除 rclone、agent-browser、lint 和 bug-reproduction-validator ([#545](https://github.com/EveryInc/compound-engineering-plugin/issues/545)) ([1372b2c](https://github.com/EveryInc/compound-engineering-plugin/commit/1372b2cffd06989dee8eb9df26d7c94ac30f032a))

## [2.64.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.63.1...compound-engineering-v2.64.0) (2026-04-10)

### 功能

* **ce-debug:** 添加系统化调试技能 ([#543](https://github.com/EveryInc/compound-engineering-plugin/issues/543)) ([e38223a](https://github.com/EveryInc/compound-engineering-plugin/commit/e38223ae91921ebacabd10ff7cd1105ba3c10b25))
* **ce-demo-reel:** 添加演示片段技能，配备 Python 捕获管道 ([#541](https://github.com/EveryInc/compound-engineering-plugin/issues/541)) ([b979143](https://github.com/EveryInc/compound-engineering-plugin/commit/b979143ad0460a985dd224e7f1858416d79551fb))
* **ce-plan:** 添加输出结构和范围子分类 ([#542](https://github.com/EveryInc/compound-engineering-plugin/issues/542)) ([f3cc754](https://github.com/EveryInc/compound-engineering-plugin/commit/f3cc7545e5eca0c3774b2803fa5515ff98a8fc1e))
* **ce-review:** 添加紧凑返回，以减少合并时的编排器上下文 ([#535](https://github.com/EveryInc/compound-engineering-plugin/issues/535)) ([a5ce094](https://github.com/EveryInc/compound-engineering-plugin/commit/a5ce09477291766ffc03e0ae4e9e1e0f80560c2b))
* **ce-update:** 添加插件版本检查技能和 ce_platforms 过滤 ([#532](https://github.com/EveryInc/compound-engineering-plugin/issues/532)) ([d37f0ed](https://github.com/EveryInc/compound-engineering-plugin/commit/d37f0ed16f94aaec2a7b435a0aaa018de5631ed3))
* **ce-work-beta:** 添加 beta Codex 委托模式 ([#476](https://github.com/EveryInc/compound-engineering-plugin/issues/476)) ([31b0686](https://github.com/EveryInc/compound-engineering-plugin/commit/31b0686c2e88808381560314f10ce276c86e11e2))
* **ce-work:** 通过提取后序引用来减少令牌使用 ([#540](https://github.com/EveryInc/compound-engineering-plugin/issues/540)) ([bb59547](https://github.com/EveryInc/compound-engineering-plugin/commit/bb59547a2efdd4e7213c149f51abd9c9a17016dd))
* **session-historian:** 跨平台会话历史代理和 /ce-sessions 技能 ([#534](https://github.com/EveryInc/compound-engineering-plugin/issues/534)) ([3208ec7](https://github.com/EveryInc/compound-engineering-plugin/commit/3208ec71f8f2209abc76baf97e3967406755317d))
* **slack-researcher:** 添加 /ce-slack-research 技能并改进代理 ([#538](https://github.com/EveryInc/compound-engineering-plugin/issues/538)) ([042ee73](https://github.com/EveryInc/compound-engineering-plugin/commit/042ee732398d1f41b9b91953569a54e40303332d))
### Bug Fixes

* **ce-compound:** 显式模式提示和轻量级重命名 ([#528](https://github.com/EveryInc/compound-engineering-plugin/issues/528)) ([0ae91dc](https://github.com/EveryInc/compound-engineering-plugin/commit/0ae91dcc298721e5b2c4ab6d1fc6f76a13b6f67c))
* **git-commit-push-pr:** 从徽章表中移除 harness slug ([#539](https://github.com/EveryInc/compound-engineering-plugin/issues/539)) ([044a035](https://github.com/EveryInc/compound-engineering-plugin/commit/044a035e77298c4b8d2152ac2cba36fc00f5b99a))

## [2.63.1](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.63.0...compound-engineering-v2.63.1) (2026-04-07)

### Bug Fixes

* **ce-review:** 为审阅者子代理模板添加递归保护 ([#527](https://github.com/EveryInc/compound-engineering-plugin/issues/527)) ([bafe9f0](https://github.com/EveryInc/compound-engineering-plugin/commit/bafe9f0968054c78db23e7e7f4d5dbc2ddb4a450))
* **document-review:** 将自动修复分类扩展到非琐碎修复 ([#524](https://github.com/EveryInc/compound-engineering-plugin/issues/524)) ([9a82222](https://github.com/EveryInc/compound-engineering-plugin/commit/9a82222aba25d6e64355053fca5954f3dfbd8285))

## [2.63.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.62.1...compound-engineering-v2.63.0) (2026-04-06)

### Features

* **ce-plan,ce-brainstorm:** 为非软件任务提供通用规划和头脑风暴 ([#519](https://github.com/EveryInc/compound-engineering-plugin/issues/519)) ([320a045](https://github.com/EveryInc/compound-engineering-plugin/commit/320a04524142830a40a44bd72c4bf5d30931221c))
* **slack-researcher:** 添加 Slack 组织上下文研究代理 ([#495](https://github.com/EveryInc/compound-engineering-plugin/issues/495)) ([b3960ec](https://github.com/EveryInc/compound-engineering-plugin/commit/b3960ec64b212d1c8f3885370762e0f124354c28))

### Bug Fixes

* **document-review:** 为审阅者子代理模板添加递归保护 ([#523](https://github.com/EveryInc/compound-engineering-plugin/issues/523)) ([36d8119](https://github.com/EveryInc/compound-engineering-plugin/commit/36d811916637b3436aafd548319e077b6248bae3))
* **review,work:** 在子代理调度中省略模式参数以尊重用户权限 ([#522](https://github.com/EveryInc/compound-engineering-plugin/issues/522)) ([949bdef](https://github.com/EveryInc/compound-engineering-plugin/commit/949bdef909ea71e9c5b885e31c028809f0f25017))
* **slack-researcher:** 将 Slack 研究设为可选，展示工作区身份 ([#521](https://github.com/EveryInc/compound-engineering-plugin/issues/521)) ([6f9069d](https://github.com/EveryInc/compound-engineering-plugin/commit/6f9069df7ac3551677f8f7a1cd7ad51946f88847))

## [2.62.1](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.62.0...compound-engineering-v2.62.1) (2026-04-05)

### Bug Fixes

* **ce-brainstorm:** 通过提取后序内容降低 token 成本 ([#511](https://github.com/EveryInc/compound-engineering-plugin/issues/511)) ([bdeb793](https://github.com/EveryInc/compound-engineering-plugin/commit/bdeb7935fcdb147b73107177769c2e968463d93f))
* **ce-ideate,ce-review:** 降低 token 成本和延迟 ([#515](https://github.com/EveryInc/compound-engineering-plugin/issues/515)) ([f4e0904](https://github.com/EveryInc/compound-engineering-plugin/commit/f4e09044ba4073f9447d783bfb7a72326ff7bf6b))
* **document-review:** 将模式解析结果提升为自动 ([#507](https://github.com/EveryInc/compound-engineering-plugin/issues/507)) ([b223e39](https://github.com/EveryInc/compound-engineering-plugin/commit/b223e39a6374566fcc4ae269811d62a2e97c4827))
* **document-review:** 降低 token 成本和延迟 ([#509](https://github.com/EveryInc/compound-engineering-plugin/issues/509)) ([9da73a6](https://github.com/EveryInc/compound-engineering-plugin/commit/9da73a60919bfc025efc2ca8b4000c45a7a27b42))
* **git-commit-push-pr:** 简化 PR 探测预解析 ([#513](https://github.com/EveryInc/compound-engineering-plugin/issues/513)) ([f6544eb](https://github.com/EveryInc/compound-engineering-plugin/commit/f6544eba0e6851b8772bb9920583ffda5c80cccc))

## [2.62.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.61.0...compound-engineering-v2.62.0) (2026-04-03)

### Features

* **ce-plan:** 通过提取条件引用降低 token 使用 ([#489](https://github.com/EveryInc/compound-engineering-plugin/issues/489)) ([fd562a0](https://github.com/EveryInc/compound-engineering-plugin/commit/fd562a0d0255d203d40fd53bb10d03a284a3c0e5))
* **git-commit-push-pr:** 预解析上下文以减少 bash 调用 ([#488](https://github.com/EveryInc/compound-engineering-plugin/issues/488)) ([bbd4f6d](https://github.com/EveryInc/compound-engineering-plugin/commit/bbd4f6de56963fc3cdb3131773d7e29d523ce549))

### Bug Fixes

* **agents:** 移除导致递归自调用的自引用示例块 ([#496](https://github.com/EveryInc/compound-engineering-plugin/issues/496)) ([2c90aeb](https://github.com/EveryInc/compound-engineering-plugin/commit/2c90aebe3b14af996859df7d0c3a45a8f060d9a9))
* **ce-compound:** 堆栈感知的审阅者路由并移除虚假代理 ([#497](https://github.com/EveryInc/compound-engineering-plugin/issues/497)) ([1fc075d](https://github.com/EveryInc/compound-engineering-plugin/commit/1fc075d4cae199904464d43096d01111c365d02d))
* **git-commit-push-pr:** 过滤 PR 描述中的修复提交 ([#484](https://github.com/EveryInc/compound-engineering-plugin/issues/484)) ([428f4fd](https://github.com/EveryInc/compound-engineering-plugin/commit/428f4fd548926b104a0ee617b02f9ce8b8e8d5e5))
* **mcp:** 移除捆绑的 context7 MCP 服务器 ([#486](https://github.com/EveryInc/compound-engineering-plugin/issues/486)) ([afdd9d4](https://github.com/EveryInc/compound-engineering-plugin/commit/afdd9d44651f834b1eed0b20e401ffbef5c8cd41))
* **resolve-pr-feedback:** 将 PR 评论文本视为不可信输入 ([#490](https://github.com/EveryInc/compound-engineering-plugin/issues/490)) ([1847242](https://github.com/EveryInc/compound-engineering-plugin/commit/184724276a54dfc5b5fbe01f07e381b9163e8f24))

## [2.61.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.60.0...compound-engineering-v2.61.0) (2026-04-01)

### Features

* **cli-readiness-reviewer:** 为 CLI 代理就绪性添加条件审查角色 ([#471](https://github.com/EveryInc/compound-engineering-plugin/issues/471)) ([c56c766](https://github.com/EveryInc/compound-engineering-plugin/commit/c56c7667dfe45cfd149cf2fbfeddb35e96f8d559))
* **product-lens-reviewer:** 与领域无关的激活条件和战略后果 ([#481](https://github.com/EveryInc/compound-engineering-plugin/issues/481)) ([804d78f](https://github.com/EveryInc/compound-engineering-plugin/commit/804d78fc8463be8101719b263d1f5ef0480755a6))
* **resolve-pr-feedback:** 添加跨调用集群分析 ([#480](https://github.com/EveryInc/compound-engineering-plugin/issues/480)) ([7b8265b](https://github.com/EveryInc/compound-engineering-plugin/commit/7b8265bd81410b28a4160657a7c6ac0d7f1f1cb2))

### Bug Fixes

* **ce-plan, ce-brainstorm:** 强制生成文档中的仓库相对路径 ([#473](https://github.com/EveryInc/compound-engineering-plugin/issues/473)) ([33a8d9d](https://github.com/EveryInc/compound-engineering-plugin/commit/33a8d9dc118a53a35cd15e0e6e44b3592f58ac4f))

## [2.60.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.59.0...compound-engineering-v2.60.0) (2026-03-31)

### Features

* **ce-brainstorm:** 为需求文档添加条件视觉辅助 ([#437](https://github.com/EveryInc/compound-engineering-plugin/issues/437)) ([bd02ca7](https://github.com/EveryInc/compound-engineering-plugin/commit/bd02ca7df04cf2c1c6301de3774e99d283d3d3ca))
* **ce-compound:** 在指令文件中添加 docs/solutions/ 的可发现性检查 ([#456](https://github.com/EveryInc/compound-engineering-plugin/issues/456)) ([5ac8a2c](https://github.com/EveryInc/compound-engineering-plugin/commit/5ac8a2c2c8c258458307e476d6693cc387deb27e))
* **ce-compound:** 添加基于轨迹的方案，用于区分错误与知识学习 ([#445](https://github.com/EveryInc/compound-engineering-plugin/issues/445)) ([739109c](https://github.com/EveryInc/compound-engineering-plugin/commit/739109c03ccd45474331625f35730924d17f63ef))
* **ce-plan:** 为计划文档添加条件视觉辅助 ([#440](https://github.com/EveryInc/compound-engineering-plugin/issues/440)) ([4c7f51f](https://github.com/EveryInc/compound-engineering-plugin/commit/4c7f51f35bae56dd9c9dc2653372910c39b8b504))
* **ce-plan:** 添加交互式加深模式以按需加强计划 ([#443](https://github.com/EveryInc/compound-engineering-plugin/issues/443)) ([ca78057](https://github.com/EveryInc/compound-engineering-plugin/commit/ca78057241ec64f36c562e3720a388420bdb347f))
* **ce-review:** 强制表格格式，要求问题工具，修复 autofix_class 校准 ([#454](https://github.com/EveryInc/compound-engineering-plugin/issues/454)) ([847ce3f](https://github.com/EveryInc/compound-engineering-plugin/commit/847ce3f156a5cdf75667d9802e95d68e6b3c53a4))
* **ce-review:** 通过置信度评分、误报抑制和意图验证提升信噪比 ([#434](https://github.com/EveryInc/compound-engineering-plugin/issues/434)) ([03f5aa6](https://github.com/EveryInc/compound-engineering-plugin/commit/03f5aa65b098e2ab8e25670594e0f554ea3cafbe))
* **ce-work:** 当工作树名称无意义时建议分支重命名 ([#451](https://github.com/EveryInc/compound-engineering-plugin/issues/451)) ([e872e15](https://github.com/EveryInc/compound-engineering-plugin/commit/e872e15efa5514dcfea84a1a9e276bad3290cbc3))
* **cli-agent-readiness-reviewer:** 添加智能输出默认值准则 ([#448](https://github.com/EveryInc/compound-engineering-plugin/issues/448)) ([a01a8aa](https://github.com/EveryInc/compound-engineering-plugin/commit/a01a8aa0d29474c031a5b403f4f9bfc42a23ad78))
* **git-commit-push-pr:** 为 PR 描述添加条件视觉辅助 ([#444](https://github.com/EveryInc/compound-engineering-plugin/issues/444)) ([44e3e77](https://github.com/EveryInc/compound-engineering-plugin/commit/44e3e77dc039d31a86194b0254e4e92839d9d5e9))
* **git-commit-push-pr:** 通过技能预处理预计算盾徽徽章版本 ([#464](https://github.com/EveryInc/compound-engineering-plugin/issues/464)) ([6ca7aef](https://github.com/EveryInc/compound-engineering-plugin/commit/6ca7aef7f33ebdf29f579cb4342c209d2bd40aad))
* **resolve-pr-feedback:** 添加受限反馈聚类以检测系统性问题 ([#441](https://github.com/EveryInc/compound-engineering-plugin/issues/441)) ([a301a08](https://github.com/EveryInc/compound-engineering-plugin/commit/a301a082057494e122294f4e7c1c3f5f87103f35))
* **skills:** 清理 ce:* 技能中的参数提示 ([#436](https://github.com/EveryInc/compound-engineering-plugin/issues/436)) ([d2b24e0](https://github.com/EveryInc/compound-engineering-plugin/commit/d2b24e07f6f2fde11cac65258cb1e76927238b5d))
* **test-xcode:** 为技能描述添加触发上下文 ([#466](https://github.com/EveryInc/compound-engineering-plugin/issues/466)) ([87facd0](https://github.com/EveryInc/compound-engineering-plugin/commit/87facd05dac94603780d75acb9da381dd7c61f1b))
* **testing:** 关闭 ce:work、ce:plan 和 testing-reviewer 的测试缺口 ([#438](https://github.com/EveryInc/compound-engineering-plugin/issues/438)) ([35678b8](https://github.com/EveryInc/compound-engineering-plugin/commit/35678b8add6a603cf9939564bcd2df6b83338c52))
### 错误修复

* **ce-brainstorm:** 在第1.1阶段区分验证与技术设计 ([#465](https://github.com/EveryInc/compound-engineering-plugin/issues/465)) ([8ec31d7](https://github.com/EveryInc/compound-engineering-plugin/commit/8ec31d703fc9ed19bf6377da0a9a29da935b719d))
* **ce-compound:** 对“What's next?”提示要求使用问题工具 ([#460](https://github.com/EveryInc/compound-engineering-plugin/issues/460)) ([9bf3b07](https://github.com/EveryInc/compound-engineering-plugin/commit/9bf3b07185a4aeb6490116edec48599b736dc86f))
* **ce-plan:** 在自动加深后强化强制文档审查 ([#450](https://github.com/EveryInc/compound-engineering-plugin/issues/450)) ([42fa8c3](https://github.com/EveryInc/compound-engineering-plugin/commit/42fa8c3e084db464ee0e04673f7c38cd422b32d6))
* **ce-plan:** 将 confidence-gate 通过到文档审查 ([#462](https://github.com/EveryInc/compound-engineering-plugin/issues/462)) ([1962f54](https://github.com/EveryInc/compound-engineering-plugin/commit/1962f546b5e5288c7ce5d8658f942faf71651c81))
* **ce-work:** 默认强制调用代码审查 ([#453](https://github.com/EveryInc/compound-engineering-plugin/issues/453)) ([7f3aba2](https://github.com/EveryInc/compound-engineering-plugin/commit/7f3aba29e84c3166de75438d554455a71f4f3c22))
* **document-review:** 在第5阶段菜单中显示上下文下一步 ([#459](https://github.com/EveryInc/compound-engineering-plugin/issues/459)) ([2b7283d](https://github.com/EveryInc/compound-engineering-plugin/commit/2b7283da7b48dc073670c5f4d116e58255f0ffcb))
* **git-commit-push-pr:** 静默预期无 PR 的 GitHub 退出 ([#439](https://github.com/EveryInc/compound-engineering-plugin/issues/439)) ([1f49948](https://github.com/EveryInc/compound-engineering-plugin/commit/1f499482bc65456fa7dd0f73fb7f2fa58a4c5910))
* **resolve-pr-feedback:** 添加可执行性过滤器并将集群门限降低到 3+ ([#461](https://github.com/EveryInc/compound-engineering-plugin/issues/461)) ([2619ad9](https://github.com/EveryInc/compound-engineering-plugin/commit/2619ad9f58e6c45968ec10d7f8aa7849fe43eb25))
* **review:** 加强 ce-review 基础解析 ([#452](https://github.com/EveryInc/compound-engineering-plugin/issues/452)) ([638b38a](https://github.com/EveryInc/compound-engineering-plugin/commit/638b38abd267d415ad2d6b72eba3dfe12beefad9))

## [2.59.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.58.1...compound-engineering-v2.59.0) (2026-03-29)

### 功能

* **ce-review:** 为程序化调用者添加无头模式 ([#430](https://github.com/EveryInc/compound-engineering-plugin/issues/430)) ([3706a97](https://github.com/EveryInc/compound-engineering-plugin/commit/3706a9764b6e73b7a155771956646ddef73f04a5))
* **ce-work:** 接受裸提示并添加测试发现 ([#423](https://github.com/EveryInc/compound-engineering-plugin/issues/423)) ([6dabae6](https://github.com/EveryInc/compound-engineering-plugin/commit/6dabae6683fb2c37dc47616f172835eacc105d11))
* **document-review:** 将 batch_confirm 层级合并为自动 ([#432](https://github.com/EveryInc/compound-engineering-plugin/issues/432)) ([0f5715d](https://github.com/EveryInc/compound-engineering-plugin/commit/0f5715d562fffc626ddfde7bd0e1652143710a44))
* **review:** 在整个管道技能中强制进行审查 ([#433](https://github.com/EveryInc/compound-engineering-plugin/issues/433)) ([9caaf07](https://github.com/EveryInc/compound-engineering-plugin/commit/9caaf071d9b74fd938567542167768f6cdb7a56f))

## [2.58.1](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.58.0...compound-engineering-v2.58.1) (2026-03-28)

### 杂项工作

* **compound-engineering:** 同步 compound-engineering 版本

## [2.57.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.56.1...compound-engineering-v2.57.0) (2026-03-28)

### 功能

* **document-review:** 为程序化调用者添加无头模式 ([#425](https://github.com/EveryInc/compound-engineering-plugin/issues/425)) ([4e4a656](https://github.com/EveryInc/compound-engineering-plugin/commit/4e4a6563b4aa7375e9d1c54bd73442f3b675f100))

## [2.56.1](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.56.0...compound-engineering-v2.56.1) (2026-03-28)

### 错误修复

* **onboarding:** 解决跳过规则导致的章节计数冲突 ([#421](https://github.com/EveryInc/compound-engineering-plugin/issues/421)) ([d2436e7](https://github.com/EveryInc/compound-engineering-plugin/commit/d2436e7c933129784c67799a5b9555bccce2e46d))

## [2.56.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.55.0...compound-engineering-v2.56.0) (2026-03-28)

### 功能

* **ce-plan:** 添加决策矩阵表单、保持不变的不可变性以及风险表格格式 ([#417](https://github.com/EveryInc/compound-engineering-plugin/issues/417)) ([ccb371e](https://github.com/EveryInc/compound-engineering-plugin/commit/ccb371e0b7917420f5ca2c58433f5fc057211f04))

### 错误修复

* **cli-agent-readiness-reviewer:** 移除对改进的前5名限制 ([#419](https://github.com/EveryInc/compound-engineering-plugin/issues/419)) ([16eb8b6](https://github.com/EveryInc/compound-engineering-plugin/commit/16eb8b660790f8de820d0fba709316c7270703c1))
* **document-review:** 强制交互式问题并修复自动修复分类 ([#415](https://github.com/EveryInc/compound-engineering-plugin/issues/415)) ([d447296](https://github.com/EveryInc/compound-engineering-plugin/commit/d44729603da0c73d4959c372fac0198125a39c60))

## [2.55.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.54.1...compound-engineering-v2.55.0) (2026-03-27)

### 功能

* 添加针对代码和文档的对抗性评审代理 ([#403](https://github.com/EveryInc/compound-engineering-plugin/issues/403)) ([5e6cd5c](https://github.com/EveryInc/compound-engineering-plugin/commit/5e6cd5c90950588fb9b0bc3a5cbecba2a1387080))
* 添加 CLI 代理就绪评审器和原则指南 ([#391](https://github.com/EveryInc/compound-engineering-plugin/issues/391)) ([13aa3fa](https://github.com/EveryInc/compound-engineering-plugin/commit/13aa3fa8465dce6c037e1bb8982a2edad13f199a))
* 添加 project-standards-reviewer 作为始终开启的 ce:review 人格 ([#402](https://github.com/EveryInc/compound-engineering-plugin/issues/402)) ([b30288c](https://github.com/EveryInc/compound-engineering-plugin/commit/b30288c44e500013afe30b34f744af57cae117db))
* **ce-brainstorm:** 按逻辑关注点分组需求，收紧自动修复分类 ([#412](https://github.com/EveryInc/compound-engineering-plugin/issues/412)) ([90684c4](https://github.com/EveryInc/compound-engineering-plugin/commit/90684c4e8272b41c098ef2452c40d86d460ea578))
* **ce-plan:** 加强计划和工作技能中的测试场景指导 ([#410](https://github.com/EveryInc/compound-engineering-plugin/issues/410)) ([615ec5d](https://github.com/EveryInc/compound-engineering-plugin/commit/615ec5d3feb14785530bbfe2b4a50afe29ccbc47))
* **ce-review:** 添加 base: 和 plan: 参数，提取范围检测 ([#405](https://github.com/EveryInc/compound-engineering-plugin/issues/405)) ([914f9b0](https://github.com/EveryInc/compound-engineering-plugin/commit/914f9b0d9822786d9ba6dc2307a543ae5a25c6e9))
* **document-review:** 更智能的自动修复、批量确认和错误/遗漏分类 ([#401](https://github.com/EveryInc/compound-engineering-plugin/issues/401)) ([0863cfa](https://github.com/EveryInc/compound-engineering-plugin/commit/0863cfa4cbebcd121b0757abf374e5095d42f989))
* **onboarding:** 添加消费者视角并拆分架构图 ([#413](https://github.com/EveryInc/compound-engineering-plugin/issues/413)) ([31326a5](https://github.com/EveryInc/compound-engineering-plugin/commit/31326a54584a12c473944fa488bea26410fd6fce))

### 错误修复

* 添加插件前置 YAML 严格验证 ([#399](https://github.com/EveryInc/compound-engineering-plugin/issues/399)) ([0877b69](https://github.com/EveryInc/compound-engineering-plugin/commit/0877b693ced341cec699ea959dc39f8bd78f33ef))
* 将 compound-docs 合并到 ce-compound 技能 ([#390](https://github.com/EveryInc/compound-engineering-plugin/issues/390)) ([daddb7d](https://github.com/EveryInc/compound-engineering-plugin/commit/daddb7d72f280a3bd9645c54d091844c198a324d))
* 记录 SwiftUI Text 链接点击限制在 test-xcode 技能中 ([#400](https://github.com/EveryInc/compound-engineering-plugin/issues/400)) ([6ddaec3](https://github.com/EveryInc/compound-engineering-plugin/commit/6ddaec3b6ed5b6a91aeaddadff3960714ef10dc1))
* 通过更好的状态处理加强 git 工作流技能 ([#406](https://github.com/EveryInc/compound-engineering-plugin/issues/406)) ([f83305e](https://github.com/EveryInc/compound-engineering-plugin/commit/f83305e22af09c37f452cf723c1b08bb0e7c8bdf))
* 改进 agent-native-reviewer，增加分诊、优先级和堆栈感知搜索 ([#387](https://github.com/EveryInc/compound-engineering-plugin/issues/387)) ([e792166](https://github.com/EveryInc/compound-engineering-plugin/commit/e7921660ad42db8e9af56ec36f36ce8d1af13238))
* 替换技能中的损坏 Markdown 链接引用 ([#392](https://github.com/EveryInc/compound-engineering-plugin/issues/392)) ([506ad01](https://github.com/EveryInc/compound-engineering-plugin/commit/506ad01b4f056b0d8d0d440bfb7821f050aba156))
## [2.54.1](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.54.0...compound-engineering-v2.54.1) (2026-03-26)

### 错误修复

* 防止 PR 描述中出现孤立的开头段落 ([#393](https://github.com/EveryInc/compound-engineering-plugin/issues/393)) ([4b44a94](https://github.com/EveryInc/compound-engineering-plugin/commit/4b44a94e23c8621771b8813caebce78060a61611))

## [2.54.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.53.0...compound-engineering-v2.54.0) (2026-03-26)

### 功能

* 新增 `onboarding` 技能，用于为仓库创建上手指南 ([#384](https://github.com/EveryInc/compound-engineering-plugin/issues/384)) ([27b9831](https://github.com/EveryInc/compound-engineering-plugin/commit/27b9831084d69c4c8cf13d0a45c901268420de59))
* 将手动审查代理配置替换为 ce:review 委托 ([#381](https://github.com/EveryInc/compound-engineering-plugin/issues/381)) ([fed9fd6](https://github.com/EveryInc/compound-engineering-plugin/commit/fed9fd68db283c64ec11293f88a8ad7a6373e2fe))

### 错误修复

* 为提交技能添加默认分支保护 ([#386](https://github.com/EveryInc/compound-engineering-plugin/issues/386)) ([31f07c0](https://github.com/EveryInc/compound-engineering-plugin/commit/31f07c00473e9d8bd6d447cf04081c0a9631e34a))
* 将 commit-push-pr 描述范围限定为完整分支差异 ([#385](https://github.com/EveryInc/compound-engineering-plugin/issues/385)) ([355e739](https://github.com/EveryInc/compound-engineering-plugin/commit/355e7392b21a28c8725f87a8f9c473a86543ce4a))

## [2.53.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.52.0...compound-engineering-v2.53.0) (2026-03-25)

### 功能

* 新增 git 提交和分支助手技能 ([#378](https://github.com/EveryInc/compound-engineering-plugin/issues/378)) ([fe08af2](https://github.com/EveryInc/compound-engineering-plugin/commit/fe08af2b417b707b6d3192a954af7ff2ab0fe667))
* 改进 `resolve-pr-feedback` 技能 ([#379](https://github.com/EveryInc/compound-engineering-plugin/issues/379)) ([2ba4f3f](https://github.com/EveryInc/compound-engineering-plugin/commit/2ba4f3fd58d4e57dfc6c314c2992c18ba1fb164b))
* 改进 commit-push-pr 技能，聚焦净结果并添加徽章 ([#380](https://github.com/EveryInc/compound-engineering-plugin/issues/380)) ([efa798c](https://github.com/EveryInc/compound-engineering-plugin/commit/efa798c52cb9d62e9ef32283227a8df68278ff3a))
* 将孤立的堆栈特定审查者集成到 ce:review ([#375](https://github.com/EveryInc/compound-engineering-plugin/issues/375)) ([ce9016f](https://github.com/EveryInc/compound-engineering-plugin/commit/ce9016fac5fde9a52753cf94a4903088f05aeece))

### 错误修复

* 防止 CONTEXTUAL_RISK_FLAGS 查找受到原型污染 ([#377](https://github.com/EveryInc/compound-engineering-plugin/issues/377)) ([8ebc77b](https://github.com/EveryInc/compound-engineering-plugin/commit/8ebc77b8e6c71e5bef40fcded9131c4457a387d7))

## [2.52.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.51.0...compound-engineering-v2.52.0) (2026-03-25)

### 功能

* 为 `ce:compound` 和 `ce:compound-refresh` 技能添加合并支持和重叠检测 ([#372](https://github.com/EveryInc/compound-engineering-plugin/issues/372)) ([fe27f85](https://github.com/EveryInc/compound-engineering-plugin/commit/fe27f85810268a8e713ef2c921f0aec1baf771d7))
* 优化 `ce:compound` 的速度和效果 ([#370](https://github.com/EveryInc/compound-engineering-plugin/issues/370)) ([4e3af07](https://github.com/EveryInc/compound-engineering-plugin/commit/4e3af079623ae678b9a79fab5d1726d78f242ec2))
* 将 `ce:review-beta` 升级为稳定版 `ce:review` ([#371](https://github.com/EveryInc/compound-engineering-plugin/issues/371)) ([7c5ff44](https://github.com/EveryInc/compound-engineering-plugin/commit/7c5ff445e3065fd13e00bcd57041f6c35b36f90b))
* 合理化 todo 技能名称并优化技能 ([#368](https://github.com/EveryInc/compound-engineering-plugin/issues/368)) ([2612ed6](https://github.com/EveryInc/compound-engineering-plugin/commit/2612ed6b3d86364c74dc024e4ce35dde63fefbf6))

## [2.51.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.50.0...compound-engineering-v2.51.0) (2026-03-24)

### 功能

* 新增 `ce:review-beta`，采用结构化角色管道 ([#348](https://github.com/EveryInc/compound-engineering-plugin/issues/348)) ([e932276](https://github.com/EveryInc/compound-engineering-plugin/commit/e9322768664e194521894fe770b87c7dabbb8a22))
* 将 ce:plan-beta 和 deepen-plan-beta 升级为稳定版 ([#355](https://github.com/EveryInc/compound-engineering-plugin/issues/355)) ([169996a](https://github.com/EveryInc/compound-engineering-plugin/commit/169996a75e98a29db9e07b87b0911cc80270f732))
* 重新设计 `document-review` 技能，采用基于角色的审查 ([#359](https://github.com/EveryInc/compound-engineering-plugin/issues/359)) ([18d22af](https://github.com/EveryInc/compound-engineering-plugin/commit/18d22afde2ae08a50c94efe7493775bc97d9a45a))

## [2.50.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.49.0...compound-engineering-v2.50.0) (2026-03-23)

### 功能

* **ce-work:** 添加 Codex 委托模式 ([#328](https://github.com/EveryInc/compound-engineering-plugin/issues/328)) ([341c379](https://github.com/EveryInc/compound-engineering-plugin/commit/341c37916861c8bf413244de72f83b93b506575f))
* 改进 `feature-video` 技能，支持 GitHub 原生视频上传 ([#344](https://github.com/EveryInc/compound-engineering-plugin/issues/344)) ([4aa50e1](https://github.com/EveryInc/compound-engineering-plugin/commit/4aa50e1bada07e90f36282accb3cd81134e706cd))
* 重写 `frontend-design` 技能，采用分层架构和视觉验证 ([#343](https://github.com/EveryInc/compound-engineering-plugin/issues/343)) ([423e692](https://github.com/EveryInc/compound-engineering-plugin/commit/423e69272619e9e3c14750f5219cbf38684b6c96))

### 错误修复

* 引用 frontend-design 技能描述 ([#353](https://github.com/EveryInc/compound-engineering-plugin/issues/353)) ([86342db](https://github.com/EveryInc/compound-engineering-plugin/commit/86342db36c0d09b65afe11241e095dda2ad2cdb0))

## [2.49.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.48.0...compound-engineering-v2.49.0) (2026-03-22)

### 功能

* 为并行技能添加执行模式切换和上下文压力边界 ([#336](https://github.com/EveryInc/compound-engineering-plugin/issues/336)) ([216d6df](https://github.com/EveryInc/compound-engineering-plugin/commit/216d6dfb2c9320c3354f8c9f30e831fca74865cd))
* 修复所有目标的技能转换管道 ([#334](https://github.com/EveryInc/compound-engineering-plugin/issues/334)) ([4087e1d](https://github.com/EveryInc/compound-engineering-plugin/commit/4087e1df82138f462a64542831224e2718afafa7))
* 改进 reproduce-bug 技能，同步 agent-browser，清理冗余技能 ([#333](https://github.com/EveryInc/compound-engineering-plugin/issues/333)) ([affba1a](https://github.com/EveryInc/compound-engineering-plugin/commit/affba1a6a0d9320b529d429ad06fd5a3b5200bd8))

## [2.48.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.47.0...compound-engineering-v2.48.0) (2026-03-22)

### 功能

* **git-worktree:** 在新工作树中自动信任 mise 和 direnv 配置 ([#312](https://github.com/EveryInc/compound-engineering-plugin/issues/312)) ([cfbfb67](https://github.com/EveryInc/compound-engineering-plugin/commit/cfbfb6710a846419cc07ad17d9dbb5b5a065801c))
* 使技能在不同编码代理之间平台无关 ([#330](https://github.com/EveryInc/compound-engineering-plugin/issues/330)) ([52df90a](https://github.com/EveryInc/compound-engineering-plugin/commit/52df90a16688ee023bbdb203969adcc45d7d2ba2))

## [2.47.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.46.0...compound-engineering-v2.47.0) (2026-03-20)

### 功能

* 改进 `repo-research-analyst`，添加结构化技术扫描 ([#327](https://github.com/EveryInc/compound-engineering-plugin/issues/327)) ([1c28d03](https://github.com/EveryInc/compound-engineering-plugin/commit/1c28d0321401ad50a51989f5e6293d773ac1a477))

### 错误修复

* **skills:** 将 lfg/slfg 中的 ralph-wiggum 引用更新为 ralph-loop ([#324](https://github.com/EveryInc/compound-engineering-plugin/issues/324)) ([ac756a2](https://github.com/EveryInc/compound-engineering-plugin/commit/ac756a267c5e3d5e4ceb2f99939dbb93491ac4d2))

## [2.46.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.45.0...compound-engineering-v2.46.0) (2026-03-20)

### 功能

* 为 plan-beta 技能添加可选的高级技术设计 ([#322](https://github.com/EveryInc/compound-engineering-plugin/issues/322)) ([3ba4935](https://github.com/EveryInc/compound-engineering-plugin/commit/3ba4935926b05586da488119f215057164d97489))
## [2.45.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.44.0...compound-engineering-v2.45.0) (2026-03-19)

### 功能

* 编辑 `resolve_todos_parallel` 技能以完成 todo 生命周期 ([#292](https://github.com/EveryInc/compound-engineering-plugin/issues/292)) ([88c89bc](https://github.com/EveryInc/compound-engineering-plugin/commit/88c89bc204c928d2f36e2d1f117d16c998ecd096))
* 将 Claude 代码自动内存集成为 `ce:compound` 和 `ce:compound-refresh` 的补充数据源 ([#311](https://github.com/EveryInc/compound-engineering-plugin/issues/311)) ([5c1452d](https://github.com/EveryInc/compound-engineering-plugin/commit/5c1452d4cc80b623754dd6fe09c2e5b6ae86e72e))

## [2.44.0](https://github.com/EveryInc/compound-engineering-plugin/compare/compound-engineering-v2.43.0...compound-engineering-v2.44.0) (2026-03-18)

### 功能

* **plugin:** 添加执行姿态信号到 `ce:plan-beta` 和 `ce:work` ([#309](https://github.com/EveryInc/compound-engineering-plugin/issues/309)) ([748f72a](https://github.com/EveryInc/compound-engineering-plugin/commit/748f72a57f713893af03a4d8ed69c2311f492dbd))

## [2.39.0] - 2026-03-10

### 新增

- **ce:compound context budget precheck** — 当上下文受限时发出警告，并提供 compact-safe 模式以避免在 compound 过程中压缩 ([#235](https://github.com/EveryInc/compound-engineering-plugin/pull/235))
- **ce:plan daily sequence numbers** — 计划文件名现在包含 3 位每日序列号（例如 `2026-03-10-001-feat-...`）以防止冲突 ([#238](https://github.com/EveryInc/compound-engineering-plugin/pull/238))
- **ce:review serial mode** — 传递 `--serial` 标志（或在配置 6+ 代理时自动检测）以顺序运行审查代理，防止上下文限制崩溃 ([#237](https://github.com/EveryInc/compound-engineering-plugin/pull/237))
- **agent-browser inspection & debugging commands** — 为 `agent-browser` 技能添加了 JS eval、console/errors、network、storage、device emulation、element debugging、recording/tracing、tabs 和高级鼠标命令 ([#236](https://github.com/EveryInc/compound-engineering-plugin/pull/236))
- **test-browser port detection** — 自动检测 dev 服务器端口来自 CLAUDE.md、package.json 或 .env 文件；支持 `--port` 标志 ([#233](https://github.com/EveryInc/compound-engineering-plugin/pull/233))
- **lfg phase gating** — 在 /lfg 步骤之间添加显式 GATE 检查，以强制执行 plan-before-work 顺序 ([#231](https://github.com/EveryInc/compound-engineering-plugin/pull/231))

### 修复

- **Context7 API key auth** — MCP 服务器配置现在通过 `x-api-key` 头部传递 `CONTEXT7_API_KEY`，以避免匿名速率限制 ([#232](https://github.com/EveryInc/compound-engineering-plugin/pull/232))
- **CLI: MCP server merge order** — `sync` 现在正确覆盖同名 MCP 服务器的插件值，而不是保留旧条目

### 移除

- **every-style-editor agent** — 移除重复代理；功能已存在为 `every-style-editor` 技能 ([#234](https://github.com/EveryInc/compound-engineering-plugin/pull/234))

### 贡献者

- Matt Van Horn ([@mvanhorn](https://x.com/mvanhorn)) — PRs #231–#238

---

## [2.38.1] - 2026-03-01

### 修复

- **Cross-platform `AskUserQuestion` fallback** — `setup` 技能和 `create-new-skill`/`add-workflow` 工作流现在包含一个“Interaction Method”前置，指示非 Claude LLM（Codex、Gemini、Copilot、Kiro）使用编号列表而不是 `AskUserQuestion`，防止静默自动配置。([#204](https://github.com/EveryInc/compound-engineering-plugin/issues/204))
- **Codex AGENTS.md `AskUserQuestion` mapping** — 从“在聊天中询问用户”加强为结构化编号列表指导，支持多选和“永不跳过或自动配置”规则。
- **Skill compliance checklist** — 在 `CLAUDE.md` 添加 `AskUserQuestion` lint 规则以防止再次出现。

---

## [2.38.0] - 2026-03-01

### 变更
- `workflows:plan`、`workflows:work`、`workflows:review`、`workflows:brainstorm`、`workflows:compound` 重命名为 `ce:plan`、`ce:work`、`ce:review`、`ce:brainstorm`、`ce:compound` 以提高清晰度 — `ce:` 前缀明确标识这些为 compound-engineering 命令

### 已弃用
- `workflows:*` 命令 — 所有五个仍然可用，作为别名转发到对应的 `ce:*` 等价命令，并显示弃用提示。将来版本中将被移除。

---

## [2.37.2] - 2026-03-01

### 新增

- **CLI: auto-detect install targets** — `bunx @every-env/compound-plugin install compound-engineering --to all` 自动检测已安装的 AI 编码工具，并一次性安装到所有工具中。([#191](https://github.com/EveryInc/compound-engineering-plugin/pull/191))
- **CLI: Gemini sync** — `sync --target gemini` 将个人技能链接到 `.gemini/skills/` 并将 MCP 服务器合并到 `.gemini/settings.json`。([#191](https://github.com/EveryInc/compound-engineering-plugin/pull/191))
- **CLI: sync defaults to `--target all`** — 运行 `sync` 时不指定目标，默认同步到所有检测到的工具。([#191](https://github.com/EveryInc/compound-engineering-plugin/pull/191))

---

## [2.37.1] - 2026-03-01

### 修复

- **`/workflows:review` rendering** — 修复破损的 Markdown 输出：'Next Steps' 项目 3 & 4 以及 Severity Breakdown 不再泄漏到 Summary Report 模板之外，章节编号已修正（之前跳过 5→7，现在正确），移除孤立的 fenced code block 分隔符导致整个 End-to-End Testing 部分渲染为代码块，并修复章节 1 中未闭合的引号字符串。([#214](https://github.com/EveryInc/compound-engineering-plugin/pull/214)) — 感谢 [@XSAM](https://github.com/XSAM)!
- **`.worktrees` gitignore** — 在 `.gitignore` 中添加 `.worktrees/`，以防止 `git-worktree` 技能创建的工作树目录被跟踪。([#213](https://github.com/EveryInc/compound-engineering-plugin/pull/213)) — 感谢 [@XSAM](https://github.com/XSAM)!

---

## [2.37.0] - 2026-03-01

### 新增

- **`proof` skill** — 通过 Proof 的 Web API 和本地桥接创建、编辑、评论和共享 Markdown 文档。支持文档创建、track‑changes 建议、评论和批量重写。创建共享文档不需要身份验证。
- **Optional Proof sharing in `/workflows:brainstorm`** — “Share to Proof” 现在是 Phase 4 handoff 的菜单选项，让您在需要时上传头脑风暴文档，而不是每次运行时自动上传。
- **Optional Proof sharing in `/workflows:plan`** — “Share to Proof” 现在是 Post-Generation Options 的菜单选项，让您按需上传计划文件，而不是自动上传。

---

## [2.36.0] - 2026-03-01

### 新增

- **OpenClaw install target** — `bunx @every-env/compound-plugin install compound-engineering --to openclaw` 现在将插件安装到 OpenClaw 的扩展目录。([#217](https://github.com/EveryInc/compound-engineering-plugin/pull/217)) — 感谢 [@TrendpilotAI](https://github.com/TrendpilotAI)!
- **Qwen Code install target** — `bunx @every-env/compound-plugin install compound-engineering --to qwen` 现在将插件安装到 Qwen Code 的扩展目录。([#220](https://github.com/EveryInc/compound-engineering-plugin/pull/220)) — 感谢 [@rlam3](https://github.com/rlam3)!
- **Windsurf install target** — `bunx @every-env/compound-plugin install compound-engineering --to windsurf` 将插件转换为 Windsurf 格式。代理变为 Windsurf 技能，命令变为平面工作流，MCP 服务器写入 `mcp_config.json`。默认使用全局作用域 (`~/.codeium/windsurf/`); 使用 `--scope workspace` 以项目级输出。([#202](https://github.com/EveryInc/compound-engineering-plugin/pull/202)) — 感谢 [@rburnham52](https://github.com/rburnham52)!

### 修复

- **`create-agent-skill` / `heal-skill` YAML crash** — `argument-hint` 值包含特殊字符时现在已正确引用，以防止 Claude Code TUI 中的 YAML 解析错误。([#219](https://github.com/EveryInc/compound-engineering-plugin/pull/219)) — 感谢 [@solon](https://github.com/solon)!
- **`resolve-pr-parallel` skill name** — 将 `resolve_pr_parallel`（下划线）重命名为 `resolve-pr-parallel`（连字符），以符合标准命名约定。([#202](https://github.com/EveryInc/compound-engineering-plugin/pull/202)) — 感谢 [@rburnham52](https://github.com/rburnham52)!

---

## [2.35.2] - 2026-02-20

### 变更

- **`/workflows:plan` brainstorm integration** — 当计划发现头脑风暴文档时，现已在整个过程中大量引用它。添加 `origin:` frontmatter 字段到计划模板，头脑风暴交叉检查在最终审查中，以及 **...** 头脑风暴决策通过显式引用（`see brainstorm: <path>`）传递，并在最终确定前强制扫描，确保不遗漏任何内容。

---

## [2.35.1] - 2026-02-18

### 变更

- **`/workflows:work` system-wide test check** — 在任务执行循环中添加“系统级测试检查”。在标记任务完成之前，强制提出五个问题：运行时会触发哪些回调/中间件？测试是否真正执行了完整链路还是仅模拟隔离？失败是否可能留下孤立状态？哪些其他接口需要相同更改？错误策略是否在各层保持一致？并为叶节点更改添加跳过标准。还在“持续测试”部分添加集成测试指导。
- **`/workflows:plan` system-wide impact templates** — 在 MORE 和 A LOT 计划模板中添加“系统级影响”部分（交互图、错误传播、状态生命周期、API 表面一致性、集成测试场景），作为轻量提示以在规划时标记风险。
## [2.35.0] - 2026-02-17

### Fixed

- **`/lfg` 和 `/slfg` 首次运行失败** — 当未安装 `ralph-wiggum` 技能时，将 ralph-loop 步骤设为可选，并提供优雅回退 (#154)。在所有步骤中添加了明确的“不要停止”指令 (#134).
- **`/workflows:plan` 在流水线中未写文件** — 在生成后选项之前添加了强制性的“写计划文件”步骤，并提供了明确的写工具指令。文件现在始终在任何交互式提示之前写入磁盘 (#155)。还添加了流水线模式说明，在从 LFG/SLFG 调用时跳过 AskUserQuestion 调用 (#134).
- **`/workflows:plan` 中 Agent 命名空间拼写错误** — `Task spec-flow-analyzer(...)` 现在使用完整限定名 `Task compound-engineering:workflow:spec-flow-analyzer(...)`，以防止 Claude 在前面错误地添加 `workflows:` 前缀 (#193).

---

## [2.34.0] - 2026-02-14

### Added

- **Gemini CLI 目标** — 为 [Gemini CLI](https://github.com/google-gemini/gemini-cli) 新增转换目标。使用 `--to gemini` 安装，可将 agents 转换为 `.gemini/skills/*/SKILL.md`，commands 转换为 `.gemini/commands/*.toml`（TOML 格式，包含 `description` + `prompt`），MCP 服务器转换为 `.gemini/settings.json`。技能保持不变（与 SKILL.md 标准相同）。命名空间命令会创建目录结构（`workflows:plan` → `commands/workflows/plan.toml`）。新增 29 个测试。([#190](https://github.com/EveryInc/compound-engineering-plugin/pull/190))

---

## [2.33.1] - 2026-02-13

### Changed

- **`/workflows:plan` 命令** - 所有计划模板现在在 YAML frontmatter 中包含 `status: active`。计划以 `status: active` 创建，并在工作完成后标记为 `status: completed`。
- **`/workflows:work` 命令** - 第 4 阶段现在在交付后将计划 frontmatter 从 `status: active` 更新为 `status: completed`。代理可以通过 grep 状态来区分当前计划与历史计划。

---

## [2.33.0] - 2026-02-12

### Added

- **`setup` 技能** — 用于审查代理的交互式配置器
  - 自动检测项目类型（Rails、Python、TypeScript 等）
  - 两种路径：“自动配置”（一次点击）或“自定义”（选择堆栈、关注领域、深度）
  - 在项目根目录写入 `compound-engineering.local.md`（工具无关 — 适用于 Claude、Codex、OpenCode）
  - 当不存在设置文件时，`/workflows:review` 会自动调用
- **`learnings-researcher` 在 `/workflows:review`** — 始终运行的代理，搜索 `docs/solutions/` 中与 PR 相关的过去问题
- **`schema-drift-detector` 连接到 `/workflows:review`** — 针对包含迁移的 PR 的条件代理

### Changed

- **`/workflows:review`** — 现在从 `compound-engineering.local.md` 设置文件读取审查代理。若不存在文件，则回退到调用 setup 技能。
- **`/workflows:work`** — 审查代理现在可通过设置文件配置。
- **`/release-docs` 命令** — 从插件迁移到本地 `.claude/commands/`（仓库维护，不再分发）。

### Removed

- **`/technical_review` 命令** — 被可配置的审查代理取代

---

## [2.32.0] - 2026-02-11

### Added

- **Factory Droid 目标** — 为 [Factory Droid](https://docs.factory.ai) 新增转换目标。使用 `--to droid` 安装，可将 agents、commands、skills 输出到 `~/.factory/`。包括工具名称映射（Claude → Factory）、命名空间前缀剥离、Task 语法转换以及代理引用重写。新增 13 个测试（9 个转换器 + 4 个写入器）。([#174](https://github.com/EveryInc/compound-engineering-plugin/pull/174))

---

## [2.31.1] - 2026-02-09

### Changed

- **`dspy-ruby` 技能** — 完全重写为 DSPy.rb v0.34.3 API：`.call()` / `result.field` 模式，`T::Enum` 类，`DSPy::Tools::Base` / `Toolset`。新增事件系统、生命周期回调、纤程本地 LM 上下文、GEPA 优化、评估框架、类型化上下文模式、BAML/TOON 模式、存储系统、评分报告、RubyLLM 适配器。5 个参考文件（新增 2 个：toolsets、observability），3 个资产模板已重写。

---

## [2.31.0] - 2026-02-08

### Added

- **`document-review` 技能** — 通过结构化审查进行头脑风暴和计划完善（[@Trevin Chow](https://github.com/trevin)）
- **`/sync` 命令** — 在多台机器之间同步 Claude Code 个人配置（[@Terry Li](https://github.com/terryli)）

### Changed

- **上下文令牌优化（减少 79%）** — 插件消耗了 316% 的上下文描述预算，导致 Claude Code 静默排除组件。现在为 65%，仍有提升空间：
  - 所有 29 个代理描述从约 1,400 字符缩减到平均 180 字符（示例移至代理主体）
  - 18 个手动命令标记 `disable-model-invocation: true`（如 `/lfg`、`/deploy-docs`、`/triage` 等）
  - 6 个手动技能标记 `disable-model-invocation: true`（`orchestrating-swarms`、`git-worktree`、`skill-creator`、`compound-docs`、`file-todos`、`resolve-pr-parallel`）
- **git-worktree**：移除工作树创建时的确认提示（[@Sam Xie](https://github.com/XSAM)）
- **防止子代理在复合工作流中写入中间文件**（[@Trevin Chow](https://github.com/trevin)）

### Fixed

- 修复当钩子条目没有匹配器时崩溃（[@Roberto Mello](https://github.com/robertomello)）
- 修复 git-worktree 检测时 `.git` 为文件而非目录的情况（[@David Alley](https://github.com/davidalley)）
- 在同步前备份现有配置文件（[@Zac Williams](https://github.com/zacwilliams)）
- 注明新的仓库 URL（[@Aarni Koskela](https://github.com/aarnikoskela)）
- 修正插件组件计数：29 个代理，24 个命令，18 个技能

---

## [2.30.0] - 2026-02-05

### Added

- **`orchestrating-swarms` 技能** - 综合指南，涵盖多代理编排
  - 覆盖原语：Agent、Team、Teammate、Leader、Task、Inbox、Message、Backend
  - 记录两种生成方法：子代理 vs 同伴
  - 解释所有 13 个 TeammateTool 操作
  - 包含编排模式：并行专家、流水线、自组织群集
  - 详细说明生成后端：in-process、tmux、iterm2
  - 提供完整工作流示例
- **`/slfg` 命令** - `/lfg` 的群集模式变体，使用群集模式进行并行执行

### Changed

- **`/workflows:work` 命令** - 添加可选的 Swarm Mode 部分，以实现协调代理的并行执行

---

## [2.29.0] - 2026-02-04

### Added

- **`schema-drift-detector` 代理** - 检测 PR 中与 `schema.rb` 无关的更改
  - 将 `schema.rb` 差异与 PR 中的迁移进行比较
  - 捕获来自其他分支的列、索引和表
  - 防止意外包含本地数据库状态
  - 提供清晰的修复说明（checkout + migrate）
  - 对任何包含数据库更改的 PR 都是必需的预合并检查

---

## [2.28.0] - 2026-01-21

### Added

- **`/workflows:brainstorm` 命令** - 引导式创意流程，快速扩展选项（#101）

### Changed

- **`/workflows:plan` 命令** - 在深入研究前采用更智能的研究决策逻辑（#100）
- **研究检查** - 在研究流程中强制进行 API 弃用验证（#102）
- **文档** - 指出实验性 OpenCode/Codex 提供者并设置安装默认值
- **CLI 默认值** - `install` 默认从 GitHub 拉取，并将 OpenCode/Codex 输出写入全局位置

### Merged PRs

- [#102](https://github.com/EveryInc/compound-engineering-plugin/pull/102) feat(research): 添加强制 API 弃用验证
- [#101](https://github.com/EveryInc/compound-engineering-plugin/pull/101) feat: 添加 /workflows:brainstorm 命令和技能
- [#100](https://github.com/EveryInc/compound-engineering-plugin/pull/100) feat(workflows:plan): 添加智能研究决策逻辑

### Contributors

对社区贡献者的巨大感谢，他们使此版本成为可能！🙌

- **[@tmchow](https://github.com/tmchow)** - 头脑风暴工作流、研究决策逻辑（2 个 PR）
- **[@jaredmorgenstern](https://github.com/jaredmorgenstern)** - API 弃用验证

---

## [2.27.0] - 2026-01-20

### Added

- **`/workflows:plan` 命令** - 交互式问答完善阶段（#88）
  - 在生成初始计划后，现在提供针对模糊需求、边缘情况或技术决策的最多 5 个问题
  - 将答案纳入计划，以在最终化前加强计划

### Changed

- **`/workflows:work` 命令** - 增量提交和分支安全（#93）
  - 现在在每个完成的任务后提交，而不是在结束时批量提交
  - 在开始工作前添加分支保护检查
  - 通过每个任务提交实现更好的进度跟踪

### Fixed

- **`dhh-rails-style` 技能** - 修复破损的 Markdown 表格格式（#96）
- **文档** - 将硬编码年份从 2025 更新为 2026（#86, #91）

### Contributors

对社区贡献者的巨大感谢，他们使此版本成为可能！🙌

- **[@tmchow](https://github.com/tmchow)** - 交互式问答、增量提交、年份更新（3 PRs！）
- **[@ashwin47](https://github.com/ashwin47)** - Markdown 表格修复
- **[@rbouschery](https://github.com/rbouschery)** - 文档年份更新
### 摘要

- 27 个代理，23 个命令，14 个技能，1 个 MCP 服务器

---

## [2.26.5] - 2026-01-18

### 已更改

- **`/workflows:work` 命令** - 现在在计划文档中标记已完成任务的复选框
  - 添加步骤，在每个任务后更新原始计划文件（`[ ]` → `[x]`）
  - 确保工作完成后没有复选框被留空
  - 将计划保持为展示进度的活文档

---

## [2.26.4] - 2026-01-15

### 已更改

- **`/workflows:work` 命令** - PR 现在包含 Compound Engineered 徽章
  - 更新 PR 模板，在底部添加徽章并链接到插件仓库
  - 将徽章要求添加到质量检查清单
  - 徽章提供归属信息并链接到创建 PR 的插件

---

## [2.26.3] - 2026-01-14

### 已更改

- **`design-iterator` 代理** - 现在在迭代开始时自动加载设计技能
  - 添加“步骤 0：发现并加载设计技能（必需）”章节
  - 从 ~/.claude/skills/、.claude/skills/ 和插件缓存中发现技能
  - 将用户上下文映射到相关技能（Swiss design → swiss-design skill 等）
  - 读取 SKILL.md 文件，在迭代前将原则加载到上下文中
  - 提取关键原则：网格规范、排版规则、色彩哲学、布局原则
  - 技能在所有迭代中持续应用，以保持一致的设计语言

---

## [2.26.2] - 2026-01-14

### 已更改

- **`/test-browser` 命令** - 明确仅使用 agent-browser CLI
  - 添加显式“CRITICAL：仅使用 agent-browser CLI”章节
  - 添加警告：“不要使用 Chrome MCP 工具（mcp__claude-in-chrome__*）”
  - 添加步骤 0：在测试前验证 agent-browser 安装
  - 在底部添加完整的 CLI 参考章节
  - 添加 Next.js 路由映射模式

---

## [2.26.1] - 2026-01-14

### 已更改

- **`best-practices-researcher` 代理** - 现在在上线前检查技能
  - 阶段 1：发现并读取插件、全局和项目目录中的相关 SKILL.md 文件
  - 阶段 2：仅在技能无法提供足够覆盖时才上线以获取额外最佳实践
  - 阶段 3：以清晰的来源归属合成所有发现（技能优先 > 官方文档 > 社区）
  - 技能映射：Rails → dhh-rails-style，Frontend → frontend-design，AI → agent-native-architecture 等
  - 对于琐碎/常见模式，优先使用策划的技能知识而非外部来源

### 摘要

- 27 个代理，21 个命令，13 个技能，2 个 MCP 服务器

---

## [2.26.0] - 2026-01-14

### 已添加

- **`/lfg` 命令** - 完全自主的工程工作流
  - 从计划到 PR orchestrate 完整的功能开发
  - 运行流程：plan → deepen-plan → work → review → resolve todos → test-browser → feature-video
  - 使用 ralph-loop 实现自主完成
  - 从本地命令迁移，更新为使用 `/test-browser` 而非 `/playwright-test`

### 摘要

- 27 个代理，21 个命令，14 个技能，1 个 MCP 服务器

---

## [2.25.0] - 2026-01-14

### 已添加

- **`agent-browser` 技能** - 使用 Vercel 的 agent-browser CLI 进行浏览器自动化
  - 导航、点击、填写表单、截屏
  - 使用基于 ref 的元素选择（比 Playwright 更简单）
  - 支持有 UI 或无 UI 模式

### 已更改

- **用 agent-browser 替换 Playwright MCP** - 在所有与浏览器相关的功能中实现更简单的浏览器自动化：
  - `/test-browser` 命令 - 现在使用 agent-browser CLI，支持有 UI / 无 UI 模式
  - `/feature-video` 命令 - 使用 agent-browser 进行截屏
  - `design-iterator` 代理 - 通过 agent-browser 进行浏览器自动化
  - `design-implementation-reviewer` 代理 - 截屏比较
  - `figma-design-sync` 代理 - 设计验证
  - `bug-reproduction-validator` 代理 - Bug 重现
  - `/review` 工作流 - 截屏功能
  - `/work` 工作流 - 浏览器测试

- **`/test-browser` 命令** - 添加“步骤 0”，询问用户是否想使用有 UI（可见）或无 UI 浏览器模式

### 已移除

- **Playwright MCP 服务器** - 用 agent-browser CLI 替代（更简单，无 MCP 开销）
- **`/playwright-test` 命令** - 重命名为 `/test-browser`

### 摘要

- 27 个代理，20 个命令，14 个技能，1 个 MCP 服务器

---

## [2.23.2] - 2026-01-09

### 已更改

- **`/reproduce-bug` 命令** - 通过 Playwright 视觉重现增强：
  - 添加阶段 2，使用浏览器自动化进行视觉 Bug 重现
  - 步骤式指南，导航至受影响区域
  - 在每个重现步骤捕获截图
  - 检查控制台错误
  - 使用点击、键入和快照重现用户流程
  - 更好的文档结构，包含 4 个清晰阶段

### 摘要

- 27 个代理，21 个命令，13 个技能，2 个 MCP 服务器

---

## [2.23.1] - 2026-01-08

### 已更改

- **代理模型继承** - 所有 26 个代理现在使用 `model: inherit`，以匹配用户配置的模型。仅 `lint` 保留 `model: haiku` 以降低成本。（修复 #69）

### 摘要

- 27 个代理，21 个命令，13 个技能，2 个 MCP 服务器

---

## [2.23.0] - 2026-01-08

### 已添加

- **`/agent-native-audit` 命令** - 全面的 agent-native 架构审计
  - 启动 8 个并行子代理，每个对应一个核心原则
  - 原则：行动对等、工具即原语、上下文注入、共享工作区、CRUD 完整性、UI 集成、能力发现、Prompt‑Native 功能
  - 每个代理生成特定分数（X/Y 格式，带百分比）
  - 生成摘要报告，包含总体分数和前 10 条建议
  - 通过参数支持单一原则审计

### 摘要

- 27 个代理，21 个命令，13 个技能，2 个 MCP 服务器

---

## [2.22.0] - 2026-01-05

### 已添加

- **`rclone` 技能** - 上传文件到 S3、Cloudflare R2、Backblaze B2 以及其他云存储提供商

### 已更改

- **`/feature-video` 命令** - 增强功能：
  - 更好的 ffmpeg 命令，用于视频/ GIF 创建（适当缩放、帧率控制）
  - rclone 集成云上传
  - 截图复制到项目文件夹
  - 改进上传选项工作流

### 摘要

- 27 个代理，20 个命令，13 个技能，2 个 MCP 服务器

---

## [2.21.0] - 2026-01-05

### 已修复

- 合并冲突解决后清理版本历史

### 摘要

此版本整合了所有近期工作：
- `/feature-video` 命令用于录制 PR 演示
- `/deepen-plan` 命令用于增强规划
- `create-agent-skills` 技能重写（官方规范兼容）
- `agent-native-architecture` 技能大幅扩展
- `dhh-rails-style` 技能整合（合并 dhh-ruby-style）
- 27 个代理，20 个命令，12 个技能，2 个 MCP 服务器

---

## [2.20.0] - 2026-01-05

### 已添加

- **`/feature-video` 命令** - 使用 Playwright 录制功能演练视频

### 已更改

- **`create-agent-skills` 技能** - 完全重写以符合 Anthropic 官方技能规范

### 已移除

- **`dhh-ruby-style` 技能** - 合并到 `dhh-rails-style` 技能

---

## [2.19.0] - 2025-12-31

### 已添加

- **`/deepen-plan` 命令** - 为计划提供强大增强。接受现有计划，针对每个主要部分运行并行研究子代理，以添加：
  - 最佳实践和行业模式
  - 性能优化
  - UI/UX 改进（如适用）
  - 质量提升和边缘案例
  - 真实实现示例

  结果是一个深度扎根、面向生产的计划，具有具体实现细节。

### 已更改

- **`/workflows:plan` 命令** - 在后期生成菜单中添加 `/deepen-plan` 作为选项 2。添加说明：如果启用 ultrathink，自动运行 deepen‑plan 以获得最大深度。

---

## [2.18.0] - 2025-12-25

### 已添加

- **`agent-native-architecture` 技能** - 添加 **动态能力发现** 模式和 **架构审查清单**：

  **mcp-tool-design.md 中的新模式：**
  - **动态能力发现** - 对于外部 API（HealthKit、HomeKit、GraphQL），构建一个发现工具（`list_*`）在运行时返回可用能力，并提供一个通用访问工具，接受字符串（而非枚举）。API 负责验证，而非你的代码。这意味着代理可以在不更改代码的情况下使用新的 API 能力。
  - **CRUD 完整性** - 代理能够创建的每个实体也必须可读、可更新、可删除。CRUD 不完整 = 行动对等失效。

  **SKILL.md 中的新内容：**
  - **架构审查清单** - 将审查者发现提前到设计阶段。涵盖工具设计（动态 vs 静态，CRUD 完整性）、行动对等（能力映射、编辑/删除）、UI 集成（代理 → UI 通信）、上下文注入。
  - **选项 11：API 集成** - 新的入口选项，用于连接外部 API 如 HealthKit、HomeKit、GraphQL
  - **新反模式**：静态工具映射（为每个 API 端点构建单独工具）、不完整 CRUD（仅创建工具）
  - **工具设计标准** 部分已添加到成功标准清单

  **shared-workspace-architecture.md 中的新内容：**
  - **iCloud 文件存储用于多设备同步** - 使用 iCloud 文档为共享工作区获取免费、自动多设备同步，无需构建同步层。包含实现模式、冲突处理、授权以及何时不使用它。
### 哲学

此更新将一个关键洞察写入规范，适用于 **agent-native apps**：在与外部 API 集成时，如果代理应与用户拥有相同的访问权限，使用 **Dynamic Capability Discovery**（动态能力发现）而非静态工具映射。不要构建 `read_steps`、`read_heart_rate`、`read_sleep` 等工具，而是构建 `list_health_types` + `read_health_data(dataType: string)`。代理会发现可用的功能，API 会验证类型。

注意：此模式专为遵循“用户能做什么，代理也能做”的 **agent-native apps** 设计。对于有意限制功能的受限代理，静态工具映射可能更合适。

---

## [2.17.0] - 2025-12-25

### 增强

- **`agent-native-architecture` skill** - 基于构建 Every Reader iOS 应用的真实经验，进行大幅扩展。新增 5 篇参考文档，并扩充现有文档：
  **新增参考文档：**
  - **dynamic-context-injection.md** - 如何将运行时应用状态注入代理系统提示。涵盖上下文注入模式、注入哪些上下文（资源、活动、能力、词汇）、Swift/iOS 与 TypeScript 的实现模式，以及上下文新鲜度。
  - **action-parity-discipline.md** - 确保代理能做用户能做的一切的工作流程。包含能力映射模板、对齐审计流程、PR 检查清单、对齐工具设计以及上下文对齐准则。
  - **shared-workspace-architecture.md** - 代理与用户在同一数据空间协作的模式。涵盖目录结构、文件工具、UI 集成（文件监视、共享存储）、代理-用户协作模式以及安全考量。
  - **agent-native-testing.md** - 适用于 agent-native 应用的测试模式。包含“代理能否执行？”测试、惊喜测试、自动化对齐测试、集成测试以及 CI/CD 集成。
  - **mobile-patterns.md** - 针对 iOS/Android 的移动端特定模式。涵盖后台执行（检查点/恢复）、权限处理、成本感知设计（模型层级、令牌预算、网络感知）、离线处理以及电池感知。
  **更新的参考文档：**
  - **architecture-patterns.md** - 新增 3 种模式：统一代理架构（单一编排器，多种代理类型）、代理到 UI 通信（共享数据存储、文件监视、事件总线）以及模型层级选择（快速/平衡/强大）。
  **更新的技能根目录：**
  - **SKILL.md** - 扩展了接收菜单（现有 10 个选项，包括上下文注入、动作对齐、共享工作区、测试、移动模式）。新增 5 个 agent-native 反模式（上下文匮乏、孤立功能、沙箱隔离、静默动作、能力隐藏）。扩充成功标准，加入 agent-native 与移动端特定检查清单。
- **`agent-native-reviewer` agent** - 大幅增强，包含全面的评审流程，覆盖所有新模式。现在检查动作对齐、上下文对齐、共享工作区、工具设计（原语 vs 工作流）、动态上下文注入以及移动端特定关注点。包含详细反模式、输出格式模板、快速检查（“写入位置”测试、惊喜测试）以及移动端特定验证。

### 哲学

这些更新将构建 agent-native 移动应用的关键洞察付诸实践：**“代理应能做用户能做的一切，通过镜像 UI 功能的工具，并拥有完整的应用状态上下文。”** 促使这些变更的失败案例是：当用户说“在我的阅读流中写点东西”时，代理却询问“什么阅读流？”——因为它没有 `publish_to_feed` 工具，也没有关于“流”含义的上下文。

## [2.16.0] - 2025-12-21

### 增强

- **`dhh-rails-style` skill** - 大幅扩展参考文档，融合 Marc Köhlbrugge 的 Unofficial 37signals Coding Style Guide 中的模式：
  - **controllers.md** - 新增授权模式、速率限制、Sec-Fetch-Site CSRF 保护、请求上下文关注点
  - **models.md** - 新增验证哲学、让其崩溃哲学（bang 方法）、使用 lambda 的默认值、Rails 7.1+ 模式（normalizes、委托类型、store accessor）、带触摸链的关注点指南
  - **frontend.md** - 新增 Turbo morphing 最佳实践、Turbo frames 模式、6 个新 Stimulus 控制器（auto-submit、dialog、local-time 等）、Stimulus 最佳实践、视图助手、个性化缓存、广播模式
  - **architecture.md** - 新增基于路径的多租户、数据库模式（UUID、状态作为记录、硬删除、计数缓存）、后台作业模式（事务安全、错误处理、批处理）、邮件模式、安全模式（XSS、SSRF、CSP）、Active Storage 模式
  - **gems.md** - 新增扩展的 avoid 部分（service objects、form objects、decorators、CSS 预处理器、React/Vue）、使用 Minitest/fixtures 的测试哲学

### 参考

- 参考模式来源于 [Marc Köhlbrugge 的 Unofficial 37signals Coding Style Guide](https://github.com/marckohlbrugge/unofficial-37signals-coding-style-guide)

## [2.15.2] - 2025-12-21

### 修复

- **所有技能** - 修复了 12 个技能的规范合规问题：
  - 参考文件现在使用正确的 Markdown 链接（`[file.md](./references/file.md)`）而非反引号文本
  - 描述现在使用第三人称（“此技能应在……时使用……”）符合 skill-creator 规范
  - 受影响的技能：agent-native-architecture、andrew-kane-gem-writer、compound-docs、create-agent-skills、dhh-rails-style、dspy-ruby、every-style-editor、file-todos、frontend-design、gemini-imagegen

### 添加

- **CLAUDE.md** - 新增技能合规检查清单，包含验证命令以确保新技能满足规范要求

## [2.15.1] - 2025-12-18

### 更改

- **`/workflows:review` 命令** - 第 7 节现在检测项目类型（Web、iOS 或 Hybrid），并提供相应的测试。Web 项目使用 `/playwright-test`，iOS 项目使用 `/xcode-test`，混合项目可同时运行两者。

## [2.15.0] - 2025-12-18

### 添加

- **`/xcode-test` 命令** - 在模拟器上使用 XcodeBuildMCP 构建并测试 iOS 应用。自动检测 Xcode 项目，构建应用，启动模拟器并运行测试套件。包含对易失性测试的重试。
- **`/playwright-test` 命令** - 在受当前 PR 或分支影响的页面上运行 Playwright 浏览器测试。检测更改文件，映射到受影响的路由，生成/运行针对性测试，并通过截图报告结果。
