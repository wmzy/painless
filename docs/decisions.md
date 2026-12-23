# 架构决策记录

自研库生态（fetch-fun / react-toolroom / react-f0rm / haze-ui / native-router）与
painless 模板之间的集成决策，逐条记录背景与决定；状态变化时在条目内更新，不删历史。

## 1. workspace 化：不做

- **背景**：painless 与六个自研库是平级独立仓库，各库独立发版（semantic-release）、
  独立消费方。monorepo/workspace 化可简化跨库联调，但会绑死发版节奏与仓库权限。
- **决定**：**明确不做**。保持每个库的独立性；跨库集成走
  「库侧 commit 推 main → semantic-release 发版 → painless 按显式版本升级」
  的常规 npm 流程，不用 link/file: 协议。

## 2. useQuery / loaderCache 胶水层上移：评估后不抽包

- **背景**：`src/util/useQuery.ts`（场景 hook 工厂 createQueryHook + 每实体缓存注册表 + localStorage
  持久化挂载）与 `src/util/loaderCache.ts`（withCache / bindRefresh 双通道共享缓存）
  是 painless 对 react-toolroom/async 的项目级组合。形态还在随视图需求演化
  （cacheTime 语义、失效扇出、持久化边界），现在固化成库 API 为时过早。
- **决定**：**暂缓**，等 API 形态稳定后再考虑抽独立包。两文件顶部已加
  「上移计划」注释指向本文件。
- **补记（2026-08-30）**：`src/util/dataLoader.ts` 的 `createDataLoader` 工厂把
  路由 data 三层管道（withCache → mockViewData → 路由 data）收敛为一次声明；
  同批把「统一 useQuery + option 对象」重构为「场景化 hook」。当前形态：
  - 三元组 **`[loader, useData, queryFn]`**：第三元素 queryFn 是**绑定 cache
    的取数函数**（`bindQueryFn(fetch, cache)`：service 函数与其实体 cache 的
    配对存模块级 WeakMap，函数本身零改动，见第 9 条）——loader/组件双通道
    共享同一 cache 寻址，mutation 写穿同源。
  - 场景 hook 组装移到应用绑定层 `src/services/dataloaders.ts`：
    `createQueryHook(config)`（`src/util/useQuery.ts`，机制部分——每实体
    缓存注册表 + 持久化挂载——原样保留）把 queryFn/staleTime/initData/mock
    全量在创建时闭合，**运行时调用点只收 args、零 option 零重载**；声明了
    initData 的场景 data 类型经条件类型收窄为非空。
  - 设计哲学：机制/库层不预测用户场景，选项在场景声明点闭合。select/retry
    等未被调用点使用的 option 按 YAGNI 裁剪未实现（传输层重试归 http 的
    withRetry）。
  - **上移形态的预演完成**：将来抽包时 API 面即「createDataLoader 三元组 +
    createQueryHook 工厂」，应用侧只保留 dataloaders.ts 的绑定声明。
  - **补记（2026-09-01）**：@native-router/react 1.11 起 README 的
    「Data loading recipe」节官方化了本配方——以 painless 的
    createDataLoader 三元组为蓝本（文中点名 "extracted from painless，
    the reference SPA template"），并给出裸 useData 消费者的对应类型工具
    `RouteDataOf<S>`。库文档与模板实现自此互为镜像；等价性论证与
    「不接 RouteDataOf」的取舍见第 15 条。
  - **补记（2026-09-01）**：上移问题已评估收口——结论「不抽包」，胶水层
    常驻模板，本条「暂缓」状态终结。预演过程、五条理由与翻案条件见
    第 13 条补记；两文件顶部的「上移计划」注释已同步改注归宿。

## 3. native-router beforeLoad context 注入：已解决

- **背景**：路由守卫需要当前用户；native-router 的 beforeLoad 没有官方的
  context 注入点，painless 此前用模块级单例 `getCurrentUser()` 绕过。
  痛点：多 router 实例（微前端/同页多 app）共享单例会串数据；测试里每个用例
  都要重置模块级状态，隔离性差。
- **决定**：**已解决**（@native-router/core 1.10 / react 1.8 的 Router
  context 发版配合）。落地形态是**值注入 + getter**：Router 组件传
  `context={{getUser: getCurrentUser}}`——auth 模块仍是登录态事实源，
  context 只包读取函数；`requireLogin` 守卫改为
  `({context}) => (context.getUser() ? undefined : '/login')`，不再直接
  import auth 模块。要点：
  - 每 router 实例一份 context（创建时的同步快照，非响应式源）——微前端
    同页多实例天然隔离，不再共享单例。
  - 测试守卫只需换一份 context（见 `src/views/index.test.tsx`），无需
    重置 auth 模块状态；当初「context 工厂」方向的担忧（注入边界、类型
    推导）由库侧 `Route` 第三泛型收口：`Route<string, any, RouterContext>`
    让守卫的 `ctx.context` 类型化，与 search 泛型同套路。

## 4. cache 持久化官方化：稳定后再考虑

- **背景**：`useQuery.ts` 里的 `attachPersistence`（localStorage 单键镜像 +
  登出擦盘）目前是模板侧实现，直接依赖 createMemoryCacheProvider 的事件订阅面。
  是否上移为 react-toolroom 官方能力（如 `persist(cache, key, opts)`），
  取决于持久化语义（序列化策略、配额、多标签页）是否已收敛。
- **决定**：**稳定后再考虑**。模板侧实现先行验证语义，避免库侧过早固化
  错误抽象。
- **补记（2026-09-04）：已果**。react-toolroom 0.23 的
  `createMemoryCacheProvider` 新增 `opts.persist`（`{key, version? 默认 1,
  enabled? 默认恒 true}`）——创建期同步 hydrate（版本门禁 + 形状粗验 +
  保留 cachedAt）、全事件镜像写盘写前 diff、跨 tab storage 收敛（别 tab
  写→清内存重拉，不回灌）、`clear` 先空表后 removeItem、存储异常全静默、
  `enabled=false` 挂起只拦磁盘不拦内存与擦盘——第 13 条补记预言的
  persist 原语落地，模板验证期收束的语义逐条被库吸收。模板侧
  `attachPersistence` 已删，`createQueryCache` 的选项改为透传
  `{key, enabled}`（详见第 13 条同日补记），本条「稳定后再考虑」状态终结。

## 5. haze-ui 通用/业务分域：暂不考虑

- **背景**：haze-ui 同时含通用组件（Button/Card）与偏业务形态的组件
  （approval-card、tool-call-card、chat-* 等），是否拆成两个包（core / biz）
  有过讨论。拆包成本：发版管线 ×2、peer 依赖矩阵复杂化、按需 CSS 的家族
  映射要跨包。
- **决定**：**暂不考虑**。单包 + 按需 CSS（painless 侧由
  `vite-plugin-haze-css.mts` 自动收集）已控制住体积；等业务组件数量显著
  膨胀再评估。

## 6. View Transition × fetch-fun OpenAPI 嫁接演示：OpenAPI 已收敛（VT 见第 14 条）

- **背景**：两个候选方向——native-router 的视图切换接 View Transition API
  （浏览器侧平滑过渡），fetch-fun 接 OpenAPI schema 生成类型化客户端。
  「嫁接演示」指在 painless 里用 OpenAPI schema 驱动 fetch-fun 管道，
  同时路由切换走 View Transition，展示组合效果。
- **决定**：**OpenAPI 已收敛**（2026-08-31，原「半已落地」状态收口）。
  View Transition 半仍待方案设计。演进与现状：
  - 类型来源：openapi-typescript（devDependency，零运行时）从 RealWorld
    官方 spec 生成纯类型。spec 随库提交在 `openapi/realworld.yml`（上游
    gothinkster/realworld 仓库 `specs/api/openapi.yml`，OpenAPI 3.1——
    注意官方路径已从旧的 `spec/openapi.json` 迁移），`npm run openapi`
    重新生成 `src/types/openapi.d.ts`，离线可复现。
  - 嫁接方式：typed helper 配方（typedUrl/typedPath/typedMethod/
    typedJsonBody/typedJson）把路径/方法/请求体/2xx 响应全部编译期约束。
    fetch-fun 0.11 起官方化为 `fetch-fun/openapi` 子入口
    （`createOpenapi<paths>()` 工厂；JsonOk 的 200|201 联合已吸收本地化
    差异）。过渡形态（本地依赖 0.10 时按官方形态手写逐行同构工厂）
    已随 0.11 升级删除（de84fee）：`article.openapi.ts` 改
    `import {createOpenapi} from 'fetch-fun/openapi'`，预演的
    「调用点零改动」兑现——五个演示端点函数一行未动。
  - **双口径统一**（收敛的主件）：手写领域类型与 spec 的已知漂移修平
    ——Author/User 的 `bio`/`image` 对齐 spec（必填、`string | null`；
    原 `bio?` / 不可 null 的 `Image`），Comment.createdAt 的 number→string
    漂移此前已修。视图 4 处 Avatar 消费经 `?? undefined` 收 null。
    两套类型自此描述同一份响应契约。
  - **spec × validate 配对**：口径统一后，「双 schema 打架」顾虑消失，
    openapi 通道补上运行时校验接线——复用手写 schema 链（生成 schema
    + envelope），逐端点挂 DEV 校验（`import.meta.env.DEV` 折叠 + 分支内
    动态 import ajv，与手写版同款生产零成本）。形态天然对齐：openapi
    通道直返 spec 原始响应形状（{article}/{tags}/{articles,articlesCount}），
    手写 schema 恰是同一 envelope 形状。
  - 边界：纯类型演示、未被视图引用，不进生产 chunk。

## 7. dev-only 运行时响应校验：ajv 动态 import，失配即抛

- **背景**：模板已有「手写类型 → JSON schema → faker mock」链
  （rollup-plugin-type-as-json-schema），缺最后一环——响应回到 schema
  的运行时校验。fetch-fun 0.10 的 validate 中间件接收 Standard Schema
  v1（鸭子探测），而我们的 schema 是 JSON Schema，需要一个适配层。
- **决定**：**已落地**。`src/util/validate.ts`（ajv，devDependency，
  只经 DEV 分支内动态 import 加载，与 faker 同款生产隔离）+
  `src/util/jsonSchema.ts`（纯函数：envelope 包裹、forResponse 剔除
  mock 口径注解）+ http 出口 opt-in（`init.schema`）+ 服务层逐函数挂
  对应 schema（`src/services/article.ts`，schema 常量整组 DEV 折叠）。
  要点：
  - 适配：http.ts 内联 Standard Schema v1 鸭子对象，validate 函数里
    动态 import 校验器；非 2xx 跳过校验（HTTPError 语义不变）。
  - 报错：抛 `ff.ValidationError`，message 一行定位「请求 + 实例指针 +
    期望 + 实际值」，issues 结构化携带 label/path/schemaPath。
  - mock 口径剔除：`@minItems/@maxItems/@unique/@faker` 是造数注解
    （「每页 10 条」），不该约束真实响应（最后一页可短），校验前剔除。
  - dev 抛错即挡（Zod `.parse` 语义）：类型与后端契约漂移在 dev 立即
    可见，是特性不是误报——第一个会被抓到的已知漂移是官方 spec 的
    bio/image 可为 null 而手写类型是 `string?`（已随第 6 条收敛批修平）。
  - 生产零成本：`import.meta.env.DEV` 折叠 + 分支内动态 import，
    构建产物已验证不含 ajv（同法验证过 faker）。
- **已知边界（原记录的深层 $ref 丢注解，2026-08-31 已修）**：原症状
  「json-schema-faker 0.6 在 $ref 深层嵌套下丢 `@faker` 注解
  （`ArticlePage.articles[].author.image` 生成 null、username 空串）」
  根因查明：jsf 默认 `maxDepth=5`，超深节点被替换成 `{type:'null'}`
  生成默认值——与 $ref 无关，纯深度截断。修复在 `util/faker` 的
  options：`maxDepth: 16`（覆盖本项目最深形状）+ `minLength: 1`（纯
  string 节点的随机长度可含 0，username 等无注解字段会零星空串）。
  修复后深层 @faker 注解恢复采样、生成数据整体通过 dev 校验
  （faker.test.ts 有 ArticlePage 回归用例）。mock 侧（`mock.ts` 的
  always 分支）校验**保持 console.error 告警不抛**——理由从
  「pre-existing 漂移打死 always 模式」改为防御性：生成器是第三方
  黑盒，未来任何造数缺陷不该让 DevTool 的 always 模式直接不可用。
  残留形态差异（记录备查、均不影响校验）：date.past 注解产出
  Date.toString() 文案（合法 string、非 ISO 形态）；nullable 的
  bio/image 经 anyOf 随机取 null（恰好覆盖新契约的 null 分支）；
  ts-json-schema-generator 对**类型别名**上的 @minItems/@maxItems 不
  生效（TagList 的 10-30 条从未进 schema，属性级注解如 ArticlePage
  的每页 10 条则正常）。

## 8. createDataLoader 的 DEV 来源校验：声明身份，不做结果指纹

- **背景**：`createDataLoader`（见第 2 条补记）的第二元素 `useXxxData` 取代视图层
  手写 `useData<T>()!` 断言后，需要一个开发期防护拦住「视图读的值不是本 loader
  resolve 的值」——这类错配（复制视图忘换 loader、路由表挂错 loader）此前只会
  表现成渲染出错误实体的静默 bug。候选方案两个：
  - **声明身份**：DEV 下校验 `matched[index]?.route.data === loader`
    （optional 时 `=== undefined` 亦合法），失配 throw 教学式错误。
  - **结果指纹**：`WeakMap<loader, result>` 记录 loader 最近一次 resolve 的值，
    校验 `useData()` 读到的值 === 指纹。
- **决定**：**声明身份**。结果指纹方案被否决，三个场景全部误报：
  1. **同 loader 不同参数的 POP 交叉**：viewStack 回放的是「当时的」值，而
     WeakMap 里是 loader「最近一次」的值——/a → /b（同 loader 不同 key）→
     back 回 /a 时指纹已是 b 的结果，校验必炸；
  2. **乐观写穿**：favorite/follow 经 `cache.mutation` 写穿后 `refresh` 重跑
     loader 纯本地命中，视图读到的（新）值 !== loader 最近 fetch 的（旧）值；
  3. **SWR 旧值先行**：stale 命中先回旧值、后台重验证 settle 后回新值，两阶段
     都可能与指纹错位。
  根因：指纹把「值相等」当「来源正确」的代理，而本仓库的双通道缓存写路径
  （mutation 写穿 / 后台重验证 / 快照回放）合法地绕过 loader 直接改缓存值。
  声明身份校验的是「路由表挂的就是这个 loader」——值怎么进缓存它不管，恰好
  与错配的真实成因（声明处写错）对齐。可行性依据：native-router 的
  resolve-view 直接调用 `route.data(ctx)` 无包装（loader 引用原样保存在
  matched 上），viewStack 的 POP 回放保留原快照的 MatchedContext——往返后
  校验依然成立（`src/util/dataLoader.test.tsx` 有专项用例）。
- **边界**：校验块整体包 `import.meta.env.DEV`（vite define 常量折叠 + 摇树，
  与 DevTool/faker/mock 同款先例），生产产物不含比较逻辑与报错文案；已被
  否决的还有「错误信息增强」等弱用法，首版只留教学式文案点名两种常见
  case（复制视图忘换 loader / 把 loader 再包一层箭头）。

## 9. useQuery 语义细则与 bindQueryFn 绑定机制

- **背景**：`createQueryHook` 收敛为场景 hook 工厂（第 2 条补记）时定下的
  几条语义取舍长期只存在于 useQuery.ts 的注释里；2026-08-30 注释按「复述
  代码的不留、库 README 已表达的不留、决策论证入本文件、只留代码读不出
  的坑与不变量」大幅删减后，论证移到这里。同批 bindQueryFn 的绑定存储从
  「Object.assign 往函数上挂 cache 属性」改为模块级 WeakMap。
- **决定**：
  - **loading 仅指初载**（per-args 观测 + SWR 语义重建）：后台重拉不置
    true，已渲染内容不闪整屏 Spinner；任意 in-flight 见 fetching。
  - **结构共享（structural sharing）刻意不做**：重验证低频（staleTime
    门槛拦截，新鲜期内连请求都不发）、页级重渲染廉价（reconcile 后通常
    无 DOM 变更），而 deep-equal 要在每次成功 fetch 付 O(payload)；热点
    组件用标量 props + React.memo 局部解决（settle 后对象 prop 恒为新
    引用，memo 边界上比较标量才有效，比较对象等于手写 deep-equal）。
  - **select 恒等投影是唯一投影**：useResultSelect 只要结果存在就会调
    select，传 undefined 会在首个结果到达时抛「select is not a
    function」；模块级常量保证 select 身份稳定（「结果 + select」双重
    身份的 memo 桶不随渲染击穿），恒等投影下输出即输入。
  - **bindQueryFn 用 WeakMap 存配对 + phantom brand**：`WeakMap<fn,
    cache>` 模块级单表，函数本身零改动（不再挂属性，身份/fn.name/可枚
   举属性都不变，也不会再被枚举出多余成员）；`QueryFn` 类型以模块私有
    unique symbol 打纯类型品牌（`declare const bound: unique symbol`，
    零运行时），普通 service 函数缺品牌、编译期就进不了
    `createQueryHook`。**换绑不同 cache 在 DEV 下早抛**（2026-09-03 修
    订：原「重复绑定后者覆盖」的症状隐蔽——先绑的场景 hook 运行时改读
    后绑的 cache，数据通道无声张冠李戴；重绑同一 cache 实例幂等放行，
    生产维持覆盖不为误写付检查成本）。品牌值收 `EntityCache<T, K>`（2026-08-31 从
    `unknown` 收回）：旧版 CacheProvider 成员为属性签名、K 上严格逆变，
    具体 QueryFn 对 `QueryFn<any, any[]>`（`QueryHookConfig.queryFn`
    的字段类型）不可赋值，被迫收 unknown；react-toolroom 0.18.3 起全
    成员改方法简写（双变，库侧同步加 types.test.ts 回归），配合模板侧
    `EntityCache.mutation` 同步方法简写化，具体元组 cache 可赋给
    `any[]` 槽位——注册表 `CacheRegistryEntry.cache` 与 `getCache`
    返回值随之从 `any` 收紧为 `any[]`。读取走导出的
    `getCache(queryFn)`；未绑定（品牌约束被 any 断链绕过时——JS 调用
    方、测试替身）**抛错**而非返回 undefined：早抛比 react-toolroom 深
    处的「cache.get is not a function」更快指向「service 函数忘经
    bindQueryFn 配对」。

## 10. 体积预算：自定义脚本口径 + CI 守门（2026-08-31 review 批）

- **背景**：模板以轻量为核心卖点（按需 CSS 90.2→22.7kB 是关键数据），但 CI
  此前只 build 不守体积，回归无门禁。业界常用 size-limit，但其 preset 对
  vite 多 chunk SPA 的量法（webpack 重新打包 entry）与本仓库真实产物脱节。
- **决定**：自写 `scripts/size-budget.mjs`（零 npm 依赖），口径名
  **「dist JS+CSS gzip 总和（zlib level 9，含懒加载 chunk）」**：逐文件
  `gzipSync(buf, {level: 9})` 求和——zlib gzip 头 MTIME 恒 0，同输入同
  Node 版本逐字节可复现；逐文件而非合并流（静态服务器按文件独立 gzip，
  合并吃到跨文件字典红利、数字失真）；含懒加载 chunk（回归藏在懒加载里
  也是回归）。CI（test job）Build 步骤后接 `pnpm run size`。阈值是棘轮：
  基线 +10% 余量只为吸收小幅正当增长，超限要么回退要么同一 commit 更新
  基线并给理由（脚本头注释承载口径与基线快照）。
- **教训承接**：体积数字报告必须挂可复现口径名（react-toolroom 曾出现无
  任何口径能复现的「+94B brotli」）。

## 11. review 批杂项决策（2026-08-31）

- **useTitle（hook + 两段 effect，不用 React 19 `<title>` JSX）**：恢复
  语义是硬需求——`<title>` 卸载只移除自己浮升的元素，不写回 index.html
  静态默认值，终究要 effect 兜底；`<title>` JSX 的核心收益在流式 SSR，
  本项目零 SSR。两段 effect 规避「[title] 变化触发 cleanup 写回上轮本页
  title」的坑；基线快照取 effect 期而非渲染期（路由换树同一次 commit，
  渲染期读到的是上一页标题）。标题口径统一「<页名> · Painless」。
- **失效粒度按「key 与写操作是否一一对应」分档**：评论写与 `[slug]` 一一
  对应 → 前缀失效 `[[commentsCache, slug]]`（其它文章的评论缓存不误清）；
  home 投影的 key 是完整 search 组合、发布/编辑改变列表形状不可本地推导
  → 整实体失效（Editor 的既有论证不变）。两档并存是刻意对比，非不一致。
- **Register 异步校验 fail-open**：`usernameAvailable` 经
  `GET /profiles/:username` 查重（200 占用 / 404 可用），网络错与 5xx
  一律放行——校验通道不阻塞注册，权威判定在提交时 422（既有
  `applyApiFieldErrors` 兜底）。`meta.signal` 透传到 fetch，被超越回合
  自动取消（react-f0rm validateDebounce）。
- **StackWarmer（initHistoryStack）接入**：HistoryRouter 组件形态下经
  `useRouter()` 在子组件 effect 里调 core 的 `initHistoryStack`，刷新后
  viewStack 尾窗预热、窗内 back/forward 零请求。已知边界（库既定语义）：
  预热经 resolve 直取快照、不经 beforeLoad 守卫——刷新后窗口含守卫路由
  且登录态已变时，POP 落预热快照不重跑守卫；loader 数据公开、写操作有
  401 兜底，当前接受，需严格语义时可在预热后置空守卫槽位。
- **haze-ui 1.12 token 作用域修复**：1.12 起 tokens.css 把
  spacing/radius/typography token 挂到独立作用域类（不再是主题类的
  一部分），根部只挂 `lightTheme/darkTheme` 时全应用
  `--haze-space-*/--haze-radius-*` 不解析（haze 组件 padding/radius 实际
  为 0，颜色 token 不受影响故集成时未被发现）。修复：根 className 合并
  `spacing`/`typography` 导出（挂根一次全树继承）。
- **About Feed 渐进增强**：browserslist 目标含无 IntersectionObserver 的
  环境（KaiOS 2.5），哨兵做特性检测降级——无 IO 时自动续拉静默、哨兵区
  改渲染 Load more 手动按钮；eslint compat 的 polyfills 声明补
  `IntersectionObserver`（引用处有降级路径，非硬依赖）。
- **DevTool `x-if` 死语法清除**：`babel-plugin-transform-jsx-condition`
  只配置在 babel.config.js，vite 管道不消费它——`x-if={show}` 从未生效
  （条件不渲染、React 报 non-boolean attribute 警告），改显式
  `{show && …}`。

## 12. mock 双通道分层与持久化镜像的 always 挂起

- **背景**：mock 有两条通道，分层语义刻意相反。**loader 通道**
  （`dataLoader.ts` 的 `mockViewData`）包在 `withCache` 外层——只有透传的
  真实数据进缓存，faker 造数不污染缓存；**组件通道**（`createQueryHook`
  内的 `useMock`）垫在 `useCache` 内层——mock 命中数据会 settle 进缓存，
  这是 DevTool 面板 Refresh / always / empty 模式生效的前提（垫在缓存
  外层会「缓存命中时 mock 失效、mock 命中时结果又进不了缓存」，论证见
  `QueryHookConfig.mock` 注释）。
- **缺陷**：内层垫法的代价在持久化实体上显形——tagsCache 是唯一持久化
  实体（`painless.cache.tags`），always 期间组件通道的 faker tags settle
  进缓存并经 `attachPersistence` 的 subscribe 镜像落盘；刷新后
  mockConfig（内存态）重置 off，盘上 faker 数据在模块加载时被 hydrate
  回来（早于任何面板条目重建）：侧栏显示假 tags，脱离 mock 面板管理。
- **决定**：**always 激活期间挂起镜像写入**——subscribe 写盘回调开头检查
  `getMockConfigs()`，任一 key `when === 'always'` 即跳过本次写。要点：
  - 只拦镜像落盘：内存缓存照常更新（DevTool 缓存视图与组件消费不受
    影响）；登出擦盘（`persistWipes` 的 removeItem）不经 subscribe
    路径，不受影响。
  - 粗粒度「任一 always 即全挂起」而非按 key 精确拦：mock key 与 cache
    实体没有声明式映射，精确拦要为唯一持久化实体 tags 单建映射关系，
    收益为零。「宁可少写不写脏」：挂起窗口漏写的真实数据只是丢一次
    镜像，内存正确、下次写盘即补上（代价至多一次冷启动重拉）；写脏
    则刷新后永久呈现。
  - 关闭 always 即恢复写盘：DevTool 切 when 本就先 `clearAllCaches()`，
    清内存的 delete 事件在 always 已解除时把空表写回盘（覆掉挂起前的
    旧镜像），真实数据随后 settle 重新落盘。
  - `empty` 模式不拦：它是「真实请求空手而归才造数兜底」，产物在语义上
    与真实空态同权重地进缓存展示，且仅在真实侧确认空时产生；而
    always 是无条件替代，关闭面板后缓存里的假数据即纯污染——两者的
    「假」不可同日而语。
- **`mock-config.ts` 抽模块**：mockConfig 状态（变量 +
  get/getAll/set/change 订阅）自 `mock.ts` 抽出，`mock.ts` re-export 保持
  DevTool 等消费方路径不破；`useQuery.ts` 从状态模块 import
  `getMockConfigs`——直接反向 import `mock.ts` 会与其 `clearAllCaches`
  依赖构成 useQuery↔mock 循环，状态模块零项目依赖是干净解。

## 13. 胶水层上移 API 冻结清单（第 2 条收口的前置基线）

- **背景**：第 2 条暂缓上移的 useQuery / loaderCache / dataLoader 胶水层，
  形态已随三元组 + 场景 hook 收敛（第 2 条补记）。本条把「已冻结面」
  显式列成契约基线：以下签名与语义不变量即上移包的 API 面，改动它们
  等于改动未来库的公开 API，须先修订本条再动代码。
- **已冻结面**（签名 + 语义不变量，出处标注源文件）：
  - `createDataLoader({fetch, cache, keyOf, staleTime?, mock?})` →
    `[loader, useData, queryFn]` 三元组（`util/dataLoader.ts`）：
    - `loader` 内层包装序固定 withCache → mockViewData（mock 最外层，
      faker 造数不进共享缓存——第 12 条 loader 通道语义）；
    - `useData` 的重载体语义：无参返回 T（路由声明了 loader，进组件前
      必已 resolve）；`{optional: true}` 返回 T | undefined（共用组件的
      无 data 路由合法）。DEV 声明身份校验 `route.data === loader`
      （第 8 条）随之冻结；
    - `queryFn` 恒为 `bindQueryFn(fetch, cache)` 产物，第三元素即组件
      通道入口（`createQueryHook` 的唯一合法入参）。
  - **补记（2026-09-02，第 16 条批次修订）**：`keyOf` 的 ctx 参数从
    `any` 收紧为泛型 `Ctx`（约束 `LoaderCtx`，默认宽松）——调用方按
    路由实际形状注解（如 `{params: {title: string}}`，非可选、无非空
    断言），精确形状流进工厂内部接线（keyOf 返回元组对 cache 的 K、
    fetch 的参数元组都是编译期检查）；loader 的公开类型保持宽松
    `DataLoader<T> = (ctx: LoaderCtx) => Promise<T>`，Ctx → 宽 ctx 在
    返回处一次断言收拢（实测 1.13 的 createRoutes 参数交集中宽松
    Route 成员以 `Record<string, string>` params 逆变换检查，窄 ctx
    形状通不过——连字面量内注解窄 ctx 的回调同样被拒，路由表级闭合
    对工厂产物不可达）。
  - `createQueryHook({queryFn, staleTime?, initData?, mock?})`
    （`util/useQuery.ts`）：选项创建时闭合、运行时调用点只收 args 零
    option 零重载；声明 initData 的场景 data 类型收窄为非空。
    `QueryResult` 字段集冻结：`data / loading / fetching / error /
    failureCount / stale / refetch / dataUpdatedAt`，各字段语义见第 9 条
    （loading 仅初载、失败保留 dataUpdatedAt、select 恒等投影等）。
  - `withCache(cache, keyOf, fn, {staleTime?, maxAge?})`（`util/loaderCache.ts`）：
    新鲜命中直返零请求 / stale 旧值先行后台重验证 / miss 走 load 三分支
    语义；同参数并发共享 in-flight；key 的 hash 归一（剥 signal 与
    undefined 键）是两通道同寻址的前提。**maxAge 硬过期**（2026-09-03
    新增，默认不启用）：条目 cachedAt 距今超过 maxAge 时按 miss 处理
    （走 load / pendingComponent，不再旧值先行）——补 loader 通道
    stale 命中后台重验证持续失败时旧值被无限端出且无感知的缺口。**补记（2026-09-02，同上修订）**：
    `keyOf` 的 ctx 同步泛型化（`C` 约束 `LoaderCtx`，与 `F` 的约束联动），
    `fn`/`keyOf` 的 any 注解消失；`cache.peek`/`cache.load` 的非空断言
    改 `bind(cache)` 一次收窄（缺失即挂载点早抛，取代首请求处的
    TypeError——`createQueryCache` 恒由 `createMemoryCacheProvider` 创建
    的不变量不变）；三分支/in-flight/hash 归一语义逐条不动。
  - `bindRefresh`（内部；测试接缝 `bindCacheRefresh`）：cache set 事件
    → 微任务去抖 refresh 最近使用它的 router；判据是「视图已见过的 key
    换了值」（引用 diff，结构共享等价物）；delete/clear 不订阅。
    **补记（2026-09-02，seen-map 语义修订）**：seen 从「随快照整体替换
    的当前键集」改为「每 key 保留最后所见值」——set 事件合并写入，
    delete/clear 不摘 key。原实现所有事件都整体替换 seen，delete 事件
    会把 key 摘出 seen，后续同 key 重拉 set 新值被判成「新 key 的
    miss settle」不触发 refresh——「失效即刷路由」静默失效（refetch
    的 delete→set 链、DevTool Refresh / 登出清场的 clear→set 链均在
    列，此前属未文档化不变量）。修订后 delete→set(新值) 恢复触发
    refresh；代价是清场后的首轮 set 会多排一次 refresh，由既有收敛性
    兜底（refresh 重跑 loader 新鲜命中只读不写，链即终止），无害。
    **同批修正（e2e 反例）**：整实体 clear 不能与单键 delete 同语义
    ——清场（登出/DevTool Clear）常伴随导航，随后导航 loader 的 miss
    settle 写入若被 seen 残留判成「已见 key 换值」，排出的 refresh 会
    supersede 这条在飞导航链（URL 不落、视图停留原地，e2e「401 自动
    登出后回 Home」实测复现）。而 provider 的 clear() 与 delete() 发
    同形 delete 事件（元组多寡不可判），分家在模板自己的组合点做：
    `createQueryCache` 包装 `clear()` 调 `resetRefreshSeen`（整实体清空
    = seen 代际归零，后续 set 按新 key 处理），单键 delete 保留最后
    所见值（refetch 契约不受影响）。测试接缝 `bindCacheRefresh` 的
    显式重绑定随之改为整体重置（seen 以调用时刻快照为基线）——seen
    保留语义下测试每用例重建订阅需要干净基线；`withCache` 内部的
    常规重绑（每次 loader 运行）仍只改 router 指向，不洗单键 delete
    保留的最后所见值。
  - `bindQueryFn(fetch, cache)` / `getCache(queryFn)`（`util/useQuery.ts`）：
    WeakMap 配对、函数身份零改动、phantom brand 编译期门槛、未绑定
    早抛、换绑不同 cache DEV 早抛（重绑同实例幂等；生产维持覆盖，
    第 9 条）。
  - `createQueryCache(name, cacheTime?, {persist?})` + `allCaches` 注册表
    + `clearAllCaches`（登出清场顺序：先清内存后擦盘）。
  - `attachPersistence`（内部）：载荷版本门禁 `{v, data}`、hydrate 保留
    cachedAt（重启后按真实年龄 SWR）、跨 tab storage 事件清内存不 hydrate
    字节、mock always 挂起镜像写入（第 12 条）。
- **验收测试清单**（上移时随包带走，用例组名即契约文档；改冻结面必须
  先改这些组）：
  - `useQuery.test.ts`：`createQueryHook（场景 hook）` 全组（initData
    初载、SWR 旧值先行、refetch、failureCount、signal abort、hash 归一、
    断网恢复三态、持久化 round-trip、跨 tab 同步、mock always 挂镜像）
    + `bindQueryFn / getCache（fetch × cache 配对）`。
  - `loaderCache.test.ts`：`withCache`（三分支、后台失败保旧、值引用
    不变不 refresh、并发 miss 单飞）+ `mock 面板与 loader 缓存的交互
    （DevTool Refresh 语义）` + `key 归一（hash 剥 undefined 键）`。
  - `dataLoader.test.tsx`：`createDataLoader：DEV 来源身份校验`（含
    错配/再包箭头/optional 对偶五例）+ `createDataLoader：POP 往返
    （viewStack 快照回放）` + `createDataLoader：queryFn + 场景 hook
    （组件通道）`。
- **上移前置条件**：
  - ✅ react-toolroom ≥0.18.3 已发版（`npm view` 核实，gitHead 对应
    a40c39c）——CacheProvider 成员改为方法签名，具体元组实例化可赋值
    给宽泛槽位（method-shorthand 类型修复；EntityCache 的 K 逆变收窄
    依赖它）。painless lockfile 已随升级批切 0.18.4（de84fee）。
  - ✅ fetch-fun 0.11 升级已落地（de84fee，第 6 条 openapi 子入口转正
    同批完成，调用点零改动兑现）——本清单该前置已清。
  - 剩余阻碍（非阻塞、逐项决策后再动）：①mock/DevTool 与
    `attachPersistence` 的耦合（always 挂镜像）上移时需决定——进包
    （带上 mock 语义）或留在模板（包只暴露 persist 挂点与订阅面）；
    ②`services/dataloaders.ts` 绑定层已验证「应用侧只留声明」，上移时
    作为包的 README 示范形态。
- **补记（2026-09-01）：上移评估完成，结论「不抽包」**。完整抽包预演已
  做完（独立仓库 react-scenario-query，48 条契约测试随拆分全绿，因 npm
  认证阻断未发版），评估后叫停，胶水层常驻模板。理由：
  - **组合层不是通用原语**：createQueryCache / createQueryHook /
    createDataLoader 是「painless 对 react-toolroom × native-router 的
    组合意见」——换一个业务就是另一个组合。模板被 clone 的意义就是
    改造组合：胶水在树内是可改性，打成依赖等于把「本该被使用者改造
    的意见」冻结成「必须绕开或 fork 的约束」。
  - **单消费者包只剩仪式成本**：跨仓库升级批编排、semantic-release
    协同、npm 认证——每一项都是本生态反复支付的真实成本，零复用收益。
  - **分发模型已选定且一致**：native-router README 的「Data loading
    recipe」节以 painless 为活参考实现（配方走文档 + 参考实现分发，
    不走 npm install，见第 2 条补记），指针长期指向本仓库源码。
  - **真正通用的部分另有归宿**：persist 挂载语义（`{v,data}` 版本
    门禁、hydrate 保留 cachedAt、跨 tab 只清不 hydrate）收敛后上移为
    react-toolroom 的 `persist()` 原语（第 4 条原计划），不归胶水包。
  - **mock 恢复模板内直连**：预演中验证的机制/策略边界（mock 探针
    垫层、persist 写盘 veto 挂点）不再引入模板——解耦形态只在包边界
    下有意义，模板内第 12 条原语义更简单。
  - **本条冻结清单继续有效**，语义从「上移包的 API 面」改读为「模板
    内胶水的契约面」：改冻结面仍须先修订本条再动代码，验收测试清单
    仍即契约文档。
  - **翻案条件**：第二个项目复现同一组合时再抽。代码与冻结面都在
    本仓库与本条清单中，届时成本不变。
  - 预演仓库 github.com/wmzy/react-scenario-query 保留作过程记录
    （未发版，可归档）。
- **补记（2026-09-04）：两处冻结面随库官方化收缩**（react-toolroom
  0.22/0.23，模板接入与本补记同批）：
  - **`attachPersistence` → 库 `opts.persist`**（0.23，第 4 条补记）：
    `createQueryCache` 第三参的 `{persist?: string}` 改为透传
    `{persist?: PersistOptions}`（`{key, version?, enabled?}`），版本
    门禁、形状粗验、cachedAt 保留、写前 diff、跨 tab 收敛、clear 擦盘
    语义整体上移——冻结清单中 `attachPersistence` 条目与
    `clearAllCaches` 的「先清内存后擦盘」顺序约束（擦盘已内建在库版
    clear）随之失效，模板侧只剩 `persistEnabled` 回调承载第 12 条的
    mock always 挂起（判据不变：`getMockConfigs()` 任一 `when ===
    'always'` 即全挂起，粗粒度语义原样）。已知语义差异一处：库
    `enabled=false` 时创建期 hydrate 也跳过（模板原实现只拦写盘）——
    mockConfig 是内存态、刷新即重置，创建期 enabled 恒真，真实 mock
    流程行为无差异。旧盘载荷 `{v:1,...}` 与库默认 `version 1` 兼容，
    存量用户无感迁移。`persistWipes`/`BASELINE_WIPES` 等模板侧擦盘
    记账随删。
  - **模板本地 `stripVolatile` → 库导出**（0.22 起
    `react-toolroom/async` 具名导出）：`hashArgs` 改
    `stableHash(stripVolatile(args))` 组合库版。语义差异一处：库对
    `Map`/`Set` 透传（模板旧实现无此分支，会把它们空对象化）——模板
    参数域是 slug 元组与 HomeSearch 纯对象，无 Map/Set，行为等价；
    循环引用两者均不设防（args 元组天然无环，同旧版）。既有 hashArgs
    契约用例零改动全绿（钉的是行为不是实现）。
- **补记（2026-09-11）：QueryResult 冻结面扩展 `keepPrevious` /
  `placeholder`**。`QueryHookConfig` 增 `keepPrevious?: boolean`（默认
  false——默认语义零变化是硬约束，既有全部场景 hook 与用例零改动仍绿），
  `QueryResult` 增 `placeholder: boolean`。开启时的分页保旧值语义
  （TanStack `placeholderData: keepPreviousData` 的对位物）：args 切到
  无自身数据的新 key 且本 hook 实例此前观察过任一 key 的 data →
  `data` 保留上一 key 的值、`placeholder=true`、`loading=false`
  （in-flight 由 `fetching` 表达）；新 key settle → `placeholder=false`
  换新值；新 key 失败 → `placeholder=false`、`data` 诚实让位
  `undefined`、`error` 置位（消费方 AsyncSection 走 error 分支，不拿
  旧 key 的值装无事）；切回有数据的 key 直接命中无 placeholder。
  `dataUpdatedAt`/`error`/`refetch`/`stale` 仍 per-key 不变，initData
  与 mock 路径不回归（初载窗口无保留值，语义原样）。实现口径：场景
  hook 闭包保留「最后一次有主 data + 来源 key hash」，渲染时当前
  key 无 per-args 数据且 hash 不符则合成返回；保留值取 per-args 槽
  （`useArgsStatus` 的 provenance-gated data）而非共享 store——记录的
  值必属于记录时的 key，同 key 重拉天然不进窗口。动机：Profile feed
  分页翻页闪 loading，是「已渲染列表不闪回 spinner」既有哲学
  （AGENTS.md Async data 段，loading 仅初载的 SWR 口径）在 args 维度
  上的最后一处冲突——Home 分页走路由 loader 早已吃到「旧视图保持到
  新链 resolve」的导航语义，组件 query 通道里 Profile feed 是唯一
  闪烁面，故 `keepPrevious: true` 只声明在 useProfileFeedQuery
  （`dataloaders.ts`），其余场景维持「诚实重入 loading」默认。

## 14. View Transition：库管时序、CSS 管范围（2026-08-31 VT 批）

- **库/模板分工**：`@native-router/react` 1.10 起 Router 系组件的
  `viewTransition` prop 只管**时序**——`document.startViewTransition`
  的调用、commit gate（过渡打开期间挂起新视图提交，由过渡回调内
  flushSync 一次性提交，否则 onLoadingChange 重渲染与 POP 后的窗口
  同步 replace 会在浏览器截帧前抢先提交令过渡被判无变化而跳过）、
  action→types 映射（push/pop/replace）。**不给 DOM 挂
  view-transition-name、不注入全局 CSS**——动画范围与视觉完全是
  使用方 CSS 的事（`view-transition-name` 本就是 CSS 属性）。
- **两套 CSS 配方**（库 README「View Transitions」节给全）：整页
  模式（router 管全文档，root 快照零配置即所需）；局部模式
  （MemoryRouter/嵌套 router：出口容器挂**全文档唯一** name +
  `::view-transition-group(root)`/old/new 三者 `animation: none`
  冻结 root 组）。本模板用整页模式（`src/view-transition.css`）；
  局部模式顺带解决 portal 内容进快照的问题（圈外内容两边都不沾）。
- **谓词双开 push/pop，偏离库默认**：库默认仅 push 动画（pop 走
  viewStack 快照恢复，动画拖慢返回），模板显式
  `viewTransition={(info) => info.action !== 'replace'}` 双开以展示
  方向感（`:active-view-transition-type(push/pop)` 消费，160ms 位移
  + 淡入淡出）；replace/守卫重定向链终点不动画（e2e 钉了零调用
  断言）。
- **降级链**：无 `startViewTransition`（旧浏览器/jsdom）直接提交；
  types 选项不支持（Chrome <129 / Safari <18.2）经一次性行为探测
  （`{update(){}, types:[]}` + 立即 `skipTransition`）回退 callback
  形态——无方向感但过渡仍生效；`prefers-reduced-motion` 由 CSS
  `animation: none` 兜底。
- **滚动恢复时序缺陷（已修，钉版本）**：react 1.10.0 的 VT ×
  ScrollRestoration 有两条确定性坏路径——VT 路径 pop 恢复的
  scrollTo 落在 gate 持有的旧矮 DOM 上被钳到 0；非 VT 路径同步提交
  使文档先收缩、浏览器钳制发生在保存读取之前（保存值即坏）。
  1.10.1 修复（恢复挂起至 VT 提交后经 afterViewCommit 触发 + 离开
  偏移在首个历史事件同步读取 + 探针/正式过渡 ready/finished 补
  catch 止 unhandled rejection 泄漏）。**依赖下限因此是
  ^1.10.1**，e2e 用「出站页矮时 back 后滚动位置恢复」守回归（含
  完整证据链注释）。
- **体积**：VT 批 +1.64 KB（115.50 → 116.56 KB，size-budget 口径）
  ——主要是 CSS 与 react-dom 的 flushSync 引入；预 traded 的
  `Element.startViewTransition` 提案落地或 React stable 通道出
  `<ViewTransition>` 组件时，prop API 形态不变、库内实现可平移。

## 15. 三库发版能力接入批（2026-09-01）

- **版本**：@native-router/core ^1.12.0 + @native-router/react ^1.12.0
  （自 1.11.0/1.10.1）、react-f0rm ^0.8.0（自 0.7.0），npm 显式版本
  安装（第 1 条流程），无双实例/类型骤变（tsc 首轮即绿）。
- **useCanSubmit 替换手组**：Login/Register 的提交按钮 disabled 原由
  `useIsSubmitting(form) || useHasErrors(form)` 两个订阅 hook 手组
  （0.6 时代无复合 flag 的过渡形态），0.8 的 `useCanSubmit(form)`
  （= !isSubmitting && !hasErrors，布尔快照仅翻转重渲染）取代之——
  按钮 disabled 行为逐字节不变，21 个表单单测全绿零改动断言。Article
  的评论提交只挂 isSubmitting（无 hasErrors 门）、Editor 组的是
  isSubmitting × isDirty——语义不同型，均非替换对象。
- **searchDeps 接线（保守起步）**：只接 Home 链——布局层
  `searchDeps: []`（不消费 search）+ Home 叶子层
  `['tag', 'offset', 'limit']`（HomeSearch 全量键：loader 经 keyOf 消费
  整个 search 组合，且 schema 对三键严格校验——快路径跳过 resolve 期
  schema，严格校验的键漏声明会让非法值落 URL 无人检查）。收益：该链上
  无关 search 键变化 / 同 search 重复导航 / 纯 hash 变化 → 快照复用
  零重跑（守卫/loader/懒加载全跳）；声明键变化（翻页/切 tag）照常整链
  重解析。**其余路由（article/help/about/login/register/editor×2）刻意
  不声明**：链覆盖全有或全无，叶子补 `[]` 的收益是「这些链上重复导航/
  纯 hash 变化零重跑」，但每条链都要独立核对「search schema 严格校验的
  键全量声明 + 守卫不读未声明键」两个前置——当前这些路由无 search
  schema 无守卫、收益仅剩重复点击导航栏的场景，viewStack（POP 零重跑）
  已覆盖主要动线；等某条链真出现「无关键变化触发多余重取」的实际痛点
  再逐链接入（届时套 Home 链的两条前置核对即可）。行为锚点：
  `src/views/index.test.tsx` 的 searchDeps 组（含未声明链的对照用例），
  e2e `searchDeps: Home 同 search 重复导航零请求，翻页照常重取`
  钉真实路由表。
- **RouteDataOf 评估：不接**。库侧类型工具 `RouteDataOf<typeof loader>`
  服务的是裸 `useData<T>()` 消费者（把手写泛型换成从 loader 引用推导）；
  painless 的 createDataLoader 工厂里 T 从 fetch 声明直接流进
  `UseData<T>`，视图零泛型标注——已验证
  `RouteDataOf<typeof homeLoader>` 与工厂的 T（ArticlePage）逐类型
  等价（双向可赋值编译实验），且工厂额外绑定「声明身份」（第 8 条 DEV
  校验，RouteDataOf 只保类型不保来源）。回退到 `useData<RouteDataOf<…>>`
  形态等于放弃工厂换弱保证，不接。
- **react-f0rm 0.8 其余能力**：form 级 `validate/validateDebounce`
  （>0 窗口归并 + round gate + 在途轮 abort）评估不接——Register 的
  异步校验在字段级（FormItem validateDebounce 透传 useField），form 级
  校验（密码一致性）是同步的，无 form 级 debounce 消费场景。
- **随批修复（前置基线缺口）**：949ea22（haze-ui 1.12.2 接入）把视图
  控件换成 InputCore/TextareaCore/TagInputCore 但漏登记
  vite-plugin-haze-css.mts 的 FAMILY——kebab 直拼 input-core.css 等
  不存在，`npm run build` 在本批升级前就已必挂（该提交只跑了 tsc/
  vitest，build 缺口未暴露）。按插件自身约定（家族归并以 .haze-<X>__
  类实际落点为准，已核 1.12.2 dist/css：haze-InputCore__* 在 input.css
  等）补三条同名家族映射，build 复绿。
- **体积**：116.95 KB（size-budget 口径：dist JS+CSS gzip 总和，zlib
  level 9，含懒加载 chunk），对 VT 批口径数字 116.56 KB +0.39 KB——
  增量来自三个库升级自身（core 1.11→1.12 的 searchDeps 快路径 +
  react 1.10.1→1.12 + f0rm 0.7→0.8），模板侧接线零增（searchDeps 是
  声明式选项、useCanSubmit 是替换不是叠加）。预算 126.00 KB 内
  （7.2% 余量），棘轮基线不动。

## 16. 三库新 API 接入批（2026-09-02）

- **版本**：react-toolroom ^0.19.0（自 0.18.4）、react-f0rm ^0.10.0
  （自 0.8.0）、@native-router/core ^1.13.0 + @native-router/react
  ^1.13.0（自 1.12.0）、haze-ui ^1.16.1（自 1.16.0——纯 peer 放宽
  `react-f0rm <0.11.0`，无 API 变化无消费面）。npm 显式版本安装 +
  pnpm dedupe（无双实例），tsc 首轮即绿。
- **writeSchema 消样板**：`src/types/search.ts` 的手写写侧 schema
  （先按读契约 coerce 再抹等于缺省键的投影 + 显式
  `StandardSchemaV1<unknown, HomeSearchInput>` 注解）删除，改
  `writeSchema(homeSearchSchema, {offset: 0, limit: DEFAULT_LIMIT})`
  （core 1.13）——写侧投影语义（值先经读契约 validate、再抹等于缺省
  与 undefined 的键、被抹后的 URL 读回还原同一值）上移为库原语，往返
  不变量由库背书；输出类型 `WriteSearchOutputOf` 自动推断。HomeSearchInput
  保留：TypedLink/pageSearch 的链接契约仍按读 schema 的 Input 位判别
  （写侧 Output 已是推断的可选化投影，两口径不再共用）。调用点
  （Tags/Home 的 `useSetSearch`）零改动；URL 干净度由既有单测（Home
  取消 tag → `setSearch({})`、分页 href 断言）与 e2e 守卫。Login 无
  写侧 search（写入口只在 Home 链），无替换对象。
- **params 类型链消断言**：1.13 的 createRoutes 闭合（SearchRoutesOf
  增加 RawP/GuardP 累积——data ctx.params 由匹配前缀的路由段类型流
  入、并从 loader 声明的 ctx 反推）让 keyOf 的精确形状注解有了库侧
  依据：`dataloaders.ts` 三处 `{params: {title?: string}}` + 非空断言
  改 `{params: {title: string}}`（/editor/:slug 的 `{slug: string}`
  同）。接线走工厂泛型（keyOf 参数 `Ctx`、withCache 联动 `C`），
  `keyOf`/`fn` 的 ctx any、peek/load 的非空断言全部消失——冻结面修订
  与「路由表级闭合对工厂产物不可达」的实测边界见第 13 条补记。
- **Register validateDeps**：`useForm` 加
  `validateDeps: ['password', 'confirmPassword']`（react-f0rm 0.10）
  ——两字段的用户变更重跑 form 级一致性校验，且每轮先清上一轮 form
  validate 写下的错误（round-scoped ownership：字段级 validator、
  setServerErrors、手动 setError 的错误永不被动）。消掉此前注释自认
  的显示局限「mismatch 挂上后改 password 不清错」（form.test.tsx 新
  用例钉住：提交挂 mismatch → 改 password → 错误消失、按钮弹起）。
  门控走变更字段的 mode + form 的 reValidateMode（默认 onChange，
  submit-then-fix 流）；提交永远重跑 form 级校验，安全边界不变。
- **useQuery 消 as Error**：`useArgsStatus<AF, E = Error>`（react-toolroom
  0.19）把 error 从 any 收紧为 `E | undefined`——createQueryHook 组装
  层的 `as Error | undefined` 断言删除，直接透传。
- **useMutation status 不接**：0.19 给 useMutation 返回新增
  `status: 'idle' | 'pending' | 'success' | 'error'`（与 isMutating
  同钟，scope 排队即 pending）——模板 mutation 消费点（favorite/follow/
  评论/编辑）的 UI 只需要 in-flight 门与 catch 侧错误呈现，无终态
  分支渲染场景，接了就是死代码；等某个 mutation 真需要「失败后常驻
  错误态 / 成功后短暂反馈」再接（与第 15 条 RouteDataOf 同款取舍：
  库发了新能力不等于消费方要接）。
- **体积**：117.99 KB（size-budget 口径：dist JS+CSS gzip 总和，zlib
  level 9，含懒加载 chunk），对上批 116.95 KB +1.04 KB——增量来自
  四包升级自身（core 1.13 的 writeSchema 运行时 + react 1.12→1.13 +
  f0rm 0.8→0.10 的 validateDeps 门控 + toolroom 0.18.4→0.19），模板侧
  净减（手写写侧 schema 删除、类型收紧零运行时）。预算 126.00 KB 内
  （6.4% 余量），棘轮基线不动。

## 17. 六库修复批集成（2026-09-02）

- **版本**：@native-router/core ^1.14.0（自 1.13.0）、react-toolroom
  ^0.20.0（自 0.19.0）、react-f0rm ^0.11.0（自 0.10.0）、fetch-fun
  ^0.11.1（自 0.11.0）、@for-fun/event-emitter ^1.0.2（自 1.0.1）、
  haze-ui ^1.17.1（自 1.16.1；1.17.1 纯 peer 放宽，产物与 1.17.0
  逐字节同——npm pack 解包 diff 仅 package.json）；@native-router/react 保持 ^1.13.0
  （本批无改动）。npm 显式版本安装 + pnpm dedupe（无双实例），tsc
  首轮即绿。core 实发 1.14.0 而非编排预期的 1.15.0——a3ed26d（fix）
  与 bd5571a（feat）同批推送，semantic-release 取最高档一次发版，
  gitHead=bd5571a 已核两 commit 均含于 v1.14.0。
- **fetch-fun 0.11.1 三修（唯一改模板断言的库）**：退避期 abort 停止
  重试循环——用户中止在旧版会被 retry 策略当瞬态错误重放（1+2 趟全部
  立即失败），现在退避 sleep 察觉 signal 已中止即终止循环，单次调用以
  AbortError 落定；身份断言（不被误标 TimeoutError）不变，仅调用数
  断言 3→1（http.test 注释同步改写新契约）。Request 输入读取重试方法
  （Request 实例作输入时 body 可重读供重试）与中间件排序/组链记忆化
  （纯 perf）对模板零可观察影响（http 层传路径与 options 对象，不传
  Request 实例）。
- **core 1.14.0 两项零影响**：ranked 匹配修复兄弟短路 + 匹配器记忆化
  ——平铺路由表无同前缀兄弟竞争模式（/editor 与 /editor/:slug 由参数
  段区分、非静态竞争），匹配结果集不变，265 单测 + 28 e2e 路由断言
  零改动全绿；预取有界并发 FIFO abort（preloadConcurrency 默认 4）
  ——StackWarmer 尾窗预热与 PrefetchLink 单路由预取的并发远低于上限，
  有界化的可观察收益是「预取风暴不再无限并发」，模板无需配置。
- **react-toolroom 0.20.0**：usePolling tick 失败记入错误通道——模板
  未消费 usePolling（轮询场景不存在），零影响；useRun 并发同参共享
  （无缓存路径去重）——组件通道的 useCache 路径本就经 provider.load
  去重（README 口径不变），新去重覆盖的是 Feed 的 useInfinite 首页
  驱动这类「无缓存直跑」路径，模板零改动全绿（预期风险点未兑现）。
- **react-f0rm 0.11.0 未消费**：useFieldArrayItem per-item leaf 订阅
  纯新增能力，模板无字段数组场景（Editor tagList 走 TagInput 非数组
  表单域），不接。
- **haze-ui 1.17.0**：FormItem input 桥接 raw DOM（eventToValue 适配
  器）——桥现已接受原生受控组件（不经 useControl 的裸 input/select），
  模板四表单全部用 haze 自家 Control 系组件（InputCore/TextareaCore/
  TagInputCore），新桥接面无消费点，属「库发了能力、消费方暂不接」
  （同第 16 条 useMutation status 取舍）。
- **@for-fun/event-emitter 1.0.2**：emit 空订阅早退（纯 perf），模板
  用于 auth 变更与 mock 配置事件，零可观察变化。
- **haze-ui peer 上限与 react-f0rm 0.11 的声明冲突（如实记录）**：
  haze-ui 1.17.0 的 peerDependencies 仍声明 `react-f0rm >=0.7.0
  <0.11.0`，与本批安装的 0.11.0 冲突（pnpm peers check 报 unmet；
  typescript/eslint 两条 peer 警告为存量工具链项，与本批无关）。实际
  风险评估：react-f0rm 0.10→0.11 全量 diff 仅 useFieldArrayItem 新增
  （context/form 各有小改，无 API 删除），haze-ui FormItem 桥消费的
  useForm/getValueByPath/setValueByPath/useValueByPath/setServerErrors
  面未动，且模板 265 单测（四表单全覆盖）+ 28 e2e 实测通过——de facto
  兼容。收口（同日完成）：haze-ui 4213bdc 放宽 peer 至
  `react-f0rm >=0.7.0 <0.12.0` 发 1.17.1（gitHead 已核），本仓随收
  ^1.17.1——peers check 归零（typescript/eslint 两条存量工具链警告
  与本批无关，仍存）。
- **随批模板侧修复（本地四 commit，074e258/04e1056/d786647/6eaecae，
  本条一并随推）**：bindRefresh seen-map 语义修订（每 key 保留最后
  所见值 + 整实体 clear 代际归零，e2e「401 登出后回 Home」反例修正，
  详见第 13 条补记）；QueryHookConfig initData 泛型收紧（错形状声明
  点即编译错）；useMock 面板 Refresh 改单 key 粒度删除；http label
  只大写 method、URL 原样保留；401 处置链升级为登出+回跳
  （bindUnauthorizedRedirect 挂 Router 树内，冷刷新首个请求也有人
  接）；StackWarmer 未登录守卫缓解（历史窗含守卫路由整窗跳过预热）；
  工具链两小项（vitest 删 passWithNoTests、size-budget 头注释基线
  同步）。
- **体积**：118.94 KB（size-budget 口径：dist JS+CSS gzip 总和，zlib
  level 9，含懒加载 chunk；实测 121794 B / 34 文件），对脚本头注释
  记录的上批实测 120825 B（117.99 KB）+0.95 KB——增量全部来自六库
  升级自身（core ranked 匹配器 + preload 队列、toolroom 去重层、
  f0rm leaf 订阅、fetch-fun 组链记忆化、haze 桥适配），模板侧源码
  零改动（唯一编辑是测试断言，不进产物）。预算 126.00 KB 内（5.6%
  余量），棘轮基线不动。

## 18. typescript/eslint 存量 peer 警告收口（2026-09-02）

- **背景**：第 17 条遗留的两条工具链 peer 警告（typescript 6 / eslint 10
  工具链升级起存在），本批清偿。
- **实测定性（先证伪「已消失」）**：删 node_modules 后按既有 lockfile 完整
  重装零警告输出——是假象：pnpm 仅在 resolution 阶段打印 peer 警告，
  lockfile 未变即跳过 resolution（此前「本地 install 未再现警告」的观测
  即此掩盖）。删 lockfile 全量重解析即复现 `[WARN] Issues with peer
  dependencies`，`pnpm peers check` 退出码 1，列明仅两条：
  - openapi-typescript@7.13.0 声明 peer `typescript ^5.x` vs 实装 6.0.3；
  - eslint-plugin-react@7.37.5（经 tools-config 0.3.1 引入）声明 peer
    `eslint ^3 || ^4 || ^5 || ^6 || ^7 || ^8 || ^9.7` vs 实装 10.9.1。
- **升级路径不存在（registry 实证，2026-09-02）**：两声明方均已是 npm
  latest 且 latest 的 peer 区间即如上（dist-tags 的 next 是更老的 rc：
  eslint-plugin-react 7.8.0-rc.0 / openapi-typescript 7.0.0-rc.1）；
  tools-config 已钉 `eslint-plugin-react ^7.37.5`，放宽范围也无版本可解。
  另 eslint-plugin-import@2.32.0 的 peer 同封顶 ^9，但其 eslint 声明为
  optional peer，pnpm 不告警，不属本条。
- **de facto 兼容实证**：eslint 10 全链路实跑（lint:ci 全绿，react /
  import / typescript-eslint 规则集真实执行）；openapi-typescript 现环境
  实跑 codegen 55.5ms、产物与库内 src/types/openapi.d.ts 逐字节同；
  typecheck（TS 6 编译全仓含生成类型）全绿——两条均为上游元数据迟滞，
  非实际不兼容。
- **决定**：用 pnpm 官方豁免机制显式收口——pnpm-workspace.yaml 增
  `peerDependencyRules.allowedVersions`（eslint `^10` / typescript
  `^6`，窄区间：仅豁免现装大版本，未来 eslint 11 / TS 7 出现新区间
  冲突照常告警）。机制经对照实验钉住：同依赖图无规则 → 重解析 WARN +
  peers check 退出 1；有规则 → 重解析零 peer 警告 + peers check 退出 0
  （pnpm 11.22 的 peers check 同读该规则）。
- **移除条件**：eslint-plugin-react 发版接受 eslint 10、或
  openapi-typescript 发版接受 typescript 6 时，删除 pnpm-workspace.yaml
  该节；此后新出现的 peer 警告一律当真处理。
- **验证**：typecheck + 265 单测（24 文件）+ build + size 118.94 KB /
  126.00 KB（棘轮基线不动）+ lint:ci + 全量重解析安装零 peer 警告 +
  `pnpm peers check` 退出 0，全绿。
- **随记**：全量重解析相对既有 lockfile 另有时间窗漂移
  （typescript-eslint 8.68.0→8.69.0、tsc-alias 1.9.2→1.9.3、
  @cacheable/memory 2.0.9→2.2.0 等 minimumReleaseAge 窗口移动所致）与
  一条 deprecated 子依赖提示（glob@7/8、inflight@1，长期存在项）——均
  与本收口无关，不捎带，留周期性升级冒烟（upgrade-smoke）处理。

## 19. 两库新发版集成批（2026-09-02）

- **版本**：react-f0rm ^0.11.1（自 0.11.0）、haze-ui ^1.18.0（自
  1.17.1）。npm 显式版本安装 + pnpm dedupe（全树无双实例），tsc 首轮
  即绿。gitHead 双核：react-f0rm@0.11.1 = ce8e1af、haze-ui@1.18.0 =
  71a8d94，均与本批上游推送 commit 一致。
- **react-f0rm 0.11.1（bug 修复，模板零可观察变化）**：leaf 读改为
  跟随整分支写入、不再回退 initialValues 快照——根因三层：getValueByPath
  代际回退（旧代快照遮蔽新写入）、setValueByPath 后代键遮蔽、数字
  segment 数组腐化。模板四表单（Login/Register/Editor/Article 评论）的
  `FormItem` control 经 `useValueByPath` 订阅 + `reset(form, {...})` 整值
  写入正是该修复硬化的路径，但既有场景本就落在正确行为侧：265 单测与
  28 e2e 断言零改动全绿（预期影响面兑现——模板表单行为无变化）。上游
  566/566、perf 中性、leaf 订阅粒度不变；模板不接新 API、无断言修订。
- **haze-ui 1.18.0（纯新增能力，零接触）**：TransferCore/UploadCore
  值直出核心变体（经 FormItem input 桥零适配接入表单），Transfer/Upload
  外壳公开面不变（上游 860/860）。模板无 Transfer/Upload 消费场景，
  属「库发了能力、消费方暂不接」（同第 16 条 useMutation status /
  第 17 条 FormItem raw DOM 桥取舍）；dist 全文检索零命中（transfer
  字样仅为 dataTransfer/transferSize 平台 API），按需导入下零字节
  进包体。
- **peer 检查**：升级重装零 peer 警告，`pnpm peers check` 退出 0——
  第 18 条 eslint ^10 / typescript ^6 窄区间豁免仍适用，无新增豁免
  需求（haze-ui 1.18.0 的 react-f0rm peer 区间 `<0.12.0` 覆盖 0.11.1）。
- **体积**：119.03 KB（size-budget 口径：dist JS+CSS gzip 总和，zlib
  level 9，含懒加载 chunk；实测 121890 B / 34 文件），对上批实测
  121794 B（118.94 KB）+0.09 KB——增量全部来自 react-f0rm 0.11.1 修复
  运行时；haze-ui 新组件 tree-shake 零贡献。预算 126.00 KB 内（5.5%
  余量），棘轮基线不动（BASELINE_BYTES 与阈值代码不动，脚本头注释随批
  同步本批实测）。
- **验证**：typecheck + lint:ci + 265 单测（24 文件）+ build + size +
  28 e2e 全绿。

## 20. f0rm 1.0 路径收紧 + haze peer 收口集成批（2026-09-02）

- **版本**：react-f0rm ^1.0.0（自 0.11.1）、haze-ui ^1.18.2（自
  1.18.0）。npm 显式版本安装 + pnpm dedupe（全树无双实例），tsc 首轮
  即绿。gitHead 双核：react-f0rm@1.0.0 = c4fa94e（feat! 2fb54db 的直接
  子代 docs 提交——两提交同批推送，semantic-release 以 push 头打 tag，
  feat! 已包含、docs 不另发版；且 feat! 经默认 commit-analyzer 直升
  major，1.0.0 是既定行为、非 0.12.0 预期落空）、haze-ui@1.18.2 =
  02fdf05，均与本批上游推送头一致。
- **react-f0rm 1.0.0（feat!: 路径语法收紧，模板零可观察变化）**：
  parsePath 对纯数字的点分标识段（items.0 / items.0.name / 顶层 0）抛
  TypeError 并在报错文案中给出 bracket 拼写（items.0 → items[0]）；
  items[0] 与 items["0"] 语义不变；FieldPath<T> 类型层同步不再枚举
  点数字段段（编译期即拦）；getErrors/getDirtyFields/getTouchedFields
  输出侧仍为 dotted 展示字符串、不受影响。模板兼容面预检（grep 全量
  字段绑定）：四表单字段名全为平面字符串（title/description/body/
  tagList/email/password/username/confirmPassword），tagList 整体寻址
  无索引拼写，applyApiFieldErrors 字段清单同为平面名——零点数字段
  路径，收紧对合法拼写零影响；265 单测与 28 e2e 断言零改动全绿兑现。
- **haze-ui 1.18.2（纯 peer 元数据收口，零产物字节）**：1.18.0→1.18.2
  三连发均止于 package.json 层——1.18.1 放宽 react-f0rm peer 至
  <0.13.0（按当时 0.12.0 预期写下），f0rm 实发 1.0.0 后区间不覆盖，
  1.18.2 再放宽至 >=0.7.0 <2.0.0；上游 devDependencies 同步
  ^0.8.0→^1.0.0 并以全量 860 测试 + tsc --noEmit + build 实证兼容后
  才声明（证据链见 02fdf05 提交）。demo CacheProvider 泛型修复与
  typecheck CI 门禁（61b1d6c，chore 不计版本）均不入产物。本模板
  dist 与 haze 1.18.1 中间态逐字节同（122005 B），即 1.18.0→1.18.2
  对包体零字节。
- **peer 检查**：升级重装零 peer 警告，`pnpm peers check` 退出 0——
  f0rm 1.0.0 与 haze 1.18.1 的区间冲突经上游正式发版收口，而非本仓
  豁免（与第 18 条「上游确实无法声明兼容」的豁免前提不同，故不动
  peerDependencyRules）；第 18 条 eslint ^10 / typescript ^6 窄区间
  豁免仍适用、无新增。
- **体积**：119.15 KB（size-budget 口径：dist JS+CSS gzip 总和，zlib
  level 9，含懒加载 chunk；实测 122005 B / 34 文件），对上批实测
  121890 B（119.03 KB）+0.11 KB——增量全部来自 react-f0rm 1.0.0
  parsePath 收紧的抛错分支与错误树字符串段处理；haze-ui 纯元数据
  发版零贡献。预算 126.00 KB 内（5.4% 余量），棘轮基线不动（阈值与
  BASELINE_BYTES 代码不动，脚本头注释随批同步本批实测）。
- **验证**：typecheck + lint:ci + 265 单测（24 文件）+ build + size +
  28 e2e 全绿。

## 21. 生态评审修复批：七库修复 + 模板加固集成（2026-09-04）

- **背景**：对模板 + 七个自研库（native-router / react-toolroom /
  fetch-fun / react-f0rm / haze-ui / react-use-control / @for-fun/
  event-emitter）的全面评审（对比 TanStack / ky / mitt / RHF / Radix）
  产出 P0-P3 修复清单；库侧由 CI semantic-release 发版、模板从 npm
  集成（不用 workspace link），共 7 库 35 commit + 模板 9 commit。
- **版本**：@native-router/core ^1.15.0 + @native-router/react ^1.14.0
  （回摆竞态/零 delta veto/getParams 窗口外 undefined/setSearch 兜底四
  fix；route 级 context 合并注入、Router notFound、pendingDelayMs 应用
  内导航骨架、createRoute 工厂编写时类型化、initHistoryStack 并发限流
  五 feat——模板暂未消费新 API，仅升级锁定兼容面，后续按需采用）、
  react-toolroom ^0.21.0（useRetry abort 纪律 + 抖动、focus/reconnect
  重验证 staleTime 门控 + rejection 兜底、per-key stale）、react-f0rm
  ^1.1.0（字段卸载精确事件、trigger 作用域等待、字段级 validateDeps、
  getValues 缓存、初值 render 期 seed 等九项）、fetch-fun ^0.12.1
  （timeout 能力降级、beforeRetry 钩子、Retry-After、mapError 语义、
  openapi 2xx/typedQuery；0.12.1 修跨 realm 超时判别，见下）、
  haze-ui ^1.19.0（Popover 键盘可达、FormItem asProps 优先级、Toast
  WCAG 2.2.1 暂停/上限/位置、tier-2 视口翻转、子路径 exports、axe
  基线）、react-use-control ^1.5.1（watch 副作用出 updater、受控切换
  DEV warn、字符串 brand 双副本互识）、@for-fun/event-emitter ^1.1.0
  （off/removeAllListeners、emit 异常隔离、DEV maxListeners；semantic-
  release 单 push 聚合发一版，1.1.0 已含全部）。
- **fetch-fun 0.12.0→0.12.1 集成期修复**：0.12.0 的超时判别用
  `instanceof Error`，在 vitest 内嵌 jsdom 的双 realm 环境失效（其
  DOMException 原型链上的 Error 与本模块 realm 的 Error 非同一对象，
  instanceof 恒 false）→ 降级包装不触发、DOMException 裸漏；0.12.1 改
  name 鸭子判别（自有信号中止范围限定内）修复。连带修正本仓
  http.test 超时用例：原 mock 将 30s 总预算与 10s 单次预算共用同一
  signal——旧断言 10000ms 是 0.11.x 外层 totalTimeout 判别失效（同一
  realm bug）从不认领的副产物；0.12.1 起外层合法认领（30000ms），用例
  改为区分两个预算 signal（同 totalTimeout 用例模式）后断言 10000ms
  成立，语义与真实管线一致。
- **模板侧同批加固**（与库发版并行，独立成 commit）：bindQueryFn 换绑
  不同 cache DEV 早抛（第 9 条不变量升级为运行时守护，重绑同 cache 幂
  等放行）；loaderCache 多 router 覆盖 DEV 告警；hashArgs 递归剥嵌套
  signal（stripVolatile 与递归剥 undefined 对称）；get() init 类型收
  Omit<..., 'method'> + 运行时后置合并兜底；withCache 新增 maxAge 硬
  过期（默认不启用，第 13 条冻结面已补记）；三条契约测试（跨 tab
  storage 互写收敛 / mock always 期间持久化挂起核实 / e2e 文章 404 →
  errorComponent）；resetAllCaches 测试工具收拢清场样板。
- **体积**：121.54 KB（实测 124454 B / 34 文件），对上批 122005 B
  （119.15 KB）+2.39 KB——增量主要来自 react-f0rm 1.1.0（字段级
  validateDeps/初值 render 期 seed）与 react-toolroom 0.21.0（per-key
  stale/abort 纪律）的运行时新增；预算 126.00 KB 内（3.5% 余量），棘
  轮基线不动（BASELINE_BYTES 与阈值代码不动，脚本头注释随批同步本批
  实测）。
- **验证**：typecheck + 275 单测（24 文件，净增 10 条）+ build + size +
  29 e2e（新增 404 → NotFound 一条）全绿。

## 22. 评审后置项实施批：七库修复 + 模板加固 + 三能力上移（2026-09-04）

- **背景**：第 21 条生态评审修复批同日的二次评审（模板 + 七库对照
  TanStack 系）产出 18 项改进清单；本批按「库侧推送 → CI semantic-
  release 发版 → 模板 npm 显式版本集成（不 link）」流水线全量落地，
  多 agent 并行分仓实施。
- **库侧（各仓 origin/main，CI 已发版）**：haze-ui 1.20.0/1.21.0
  （Dialog 背景点击 onClose 双触发收敛到原生 close 单出口；新组件
  AsyncSection——loading/error/正常三分支；useTitle 上移主桶；dist
  ESM 发布契约守卫测试）、react-toolroom 0.22.0/0.23.0（stableHash
  symbol 按 description/注册键折叠 + undefined 值键折叠、useInfinite
  fetchNext/Prev 在飞 no-op、stripVolatile 导出 + stableHash 丢
  undefined 键——多通道 key 归一契约官方化；createMemoryCacheProvider
  opts.persist——本模板 attachPersistence 的官方化，见第 4 条补记）、
  @native-router/core 1.15.1（取消/被取代的导航链由「永不 settle」改
  reject NavigationCancelledError——veto=用户拒绝属正常完成 resolve、
  cancel/supersede=链失败 reject 的语义二分；模板 6 处 void navigate +
  3 处 void refresh 统一挂 .catch(()=>undefined) 吞除，auth 401 契约
  用例钉住）、native-router/react（from-tanstack-router.md 的「声明
  序先中即赢」陈旧匹配描述改为特异性打分制实况，README 双语同步；
  docs/test commit 不触发发版）、react-f0rm 1.1.1（pathCache FIFO
  上界 1e4，动态拼 key 场景内存兜底）。
- **模板侧 bug 修复**：sanitizeRedirect 补反斜杠拒绝（/\evil.com 经
  WHATWG 归一成协议相对跳转的 SPA open redirect）；Loading portal
  pending 期卸载残留（cleanup 补 remove，rAF 持 id 取消）；readStor-
  edUser 补 username/image 形状校验（半坏登录态不再恢复成已登录）。
- **模板侧加固**：Router 采纳 notFound prop（未匹配路径专用 404 视图
  取代 errorHandler→裸 stack），RouterError 的 stack 仅 DEV 渲染（生产
  信息泄露收口）；StackWarmer 守卫前缀从手写常量改为路由表推导（新
  增守卫路由自动入选，删手工同步注释）；RealWorld 错误契约双份解析
  下沉 src/util/apiError.ts（http 文案与表单回填共用 parseApiError）；
  CommentList 时间戳 locale 英文化对齐全站文案。
- **能力上移的模板收敛**：useTitle 删本地实现改 haze-ui 导出（9 调用
  点；vite-plugin-haze-css NO_CSS 增补防 css 直拼）；Tags/CommentList/
  Feed 三处三分支换 AsyncSection；attachPersistence 整段删除换
  opts.persist（persistEnabled 回调保留 mock always 挂起语义；旧盘载荷
  {v:1} 与库默认 version 1 兼容无感迁移；库 enabled=false 连创建期
  hydrate 也跳过与模板原「只拦写盘」的差异经 mock 配置内存态论证为
  不可达）；stripVolatile 本地实现删除换库导出（第 13 条冻结面两处
  收缩随 commit 补记）。
- **测试基建**：Tags 直测建立（aria-pressed/三分支/Retry 行为断言）并
  摘 Home 侧栏 stub（「.schema 无法解析」的 stub 理由已陈旧——vitest
  管线早已注册同款插件）；mutations 直测建立（favorite 双层独立回滚、
  follow peek-merge，真实 createQueryCache 驱动）；vitest 移除
  server.deps.inline ['haze-ui']（1.11.1 起 dist 纯 ESM 零 css 说明符，
  净室探针已证）；AuthorLine/TagList/useRequireAuth 收敛三处作者行、
  两处 tag 列表与两处未登录写闸门。
- **CLAUDE.md 漂移修复**：Async data 段按 createQueryCache/bindQueryFn/
  createQueryHook/createDataLoader 现行 API 重写（旧文仍描述已删除的
  useQuery(fn,args,opts) 形态）；Loader↔query 段的 keyOf 位置改
  dataloaders.ts 并补 maxAge/persist；Key Libraries 表版本与能力全线
  同步（fetch-fun ^0.12.1/f0rm 1.1/haze 1.21/core 1.15.1/toolroom
  0.23）；DevTool 段既有重复残句顺手修复；Testing/Forms/Layout 段按
  本批实况更新。
- **已知遗留**（下批候选）：native-router TypedLink 仍不透传 prefetch
  （PreviewLink 停留无类型 PrefetchLink）；params 守卫侧类型自动推导
  （对齐 search 的 SearchRoutesOf）；devtools（路由树/匹配观察面）；
  ToolroomPersist agent 报告 react-toolroom main 上 5 条存量 lint 红
  （no-use-before-define 等，先于本批存在）与 haze-ui CI lint 存量红
  ——库仓需单独小修；GUARDED 前缀推导的动态段截断策略对「只挂动态
  路由的守卫」取静态前缀，目录嵌套守卫场景需回访。
- **验证**：typecheck + lint:ci（0 error，1 条既有 `_schema` 警告与
  上批同源）+ 298 单测（26 文件，净增 23 条）全绿；build + size
  120.47 KB（实测 123361 B / 32 文件，较上批 -1.07 KB——本地实现上移
  的净收缩，预算 126 KB 内、棘轮基线不动）+ e2e 29 条全绿。

## 23. 生态优化批：五包升级 + 四能力采纳集成（2026-09-05）

- **背景**：第 21/22 条两轮评审的收尾批——库侧按「能力补齐 → CI
  semantic-release 发版 → 模板 npm 显式版本集成（不 link）」流水线
  产出五个新版本，模板侧同批落地写操作重试边界、haze-css manifest
  机制化、Popover 收敛三笔（21e0672/7e8a8c5/5febc94，先行推送）与
  本批的四项能力采纳；文档站（painless-docs 本地仓，无 remote）
  同步 9 页 + platform 立场页（660df7f）。
- **版本**（npm 显式安装 + pnpm dedupe 单实例，peers check 退出 0，
  #18 豁免面未新增；gitHead 双核均验）：@native-router/core ^1.16.0
  （e445e8e：导航可观察性——`router.onDebug(l)→unsubscribe`（幂等）
  /`router.getDebugInfo()`，独立函数导出同构；DebugEvent 联合
  nav-start/commit/supersede/cancel/error，nav-start.to=请求目标、
  nav-commit.to=守卫重定向后落点，POP 命中 viewStack 快照的回放单发
  nav-commit（replay:true、无 nav-start）；blocker veto 不发事件、
  监听者异常被吞——纯观察零干预）、@native-router/react ^1.15.0
  （08b5ccb，peer 收紧 core ^1.16.0：TypedLink/TypedNavLink/
  TypedPrefetchLink 新增可选 `prefetch`，声明时内部按 PrefetchLink
  渲染、未声明走原路径逐字节不变；`useRouteDebug()` =
  useSyncExternalStore 版 onDebug+getDebugInfo，每个导航事件后重渲染）、
  react-toolroom ^0.24.0（0c62458：双入口导出 `hashArgs` =
  stableHash(stripVolatile(args))——本模板组合定义的上移，附
  no-structural-sharing recipe）、react-use-control ^1.6.0（bf1f84e：
  纯 DEV 报错增强（组件栈），产物字节等价，零行为面）、haze-ui
  ^1.22.0（a173e92：exports 子路径 `haze-ui/css-manifest.json`——
  {families: 157 导出→css 文件, noCss: 4} 全覆盖）。
- **TypedLink prefetch 采纳（消掉第 22 条已知遗留第一项）**：
  PreviewLink 从无类型 PrefetchLink 换 `TypedLink<AppPaths>`
  （props = `TypedLinkProps<AppPaths> & visible control`），Home 卡片
  调用点从运行时字符串拼接 `` `/article/${slug}` `` 改字面量
  `to='/article/:title' params={{title: slug}}`（路径联合 + 动态段
  params 编译期判别，运行时拼接从此进不了类型检查）；prefetch 缺省
  'viewport' 收进组件声明（本组件唯一调用语义，卡片滚入视口即预取），
  调用点可显式覆盖；hover/focus 预览（span + Preview/visible control）
  逻辑零变化，e2e 既有 PreviewLink 行为用例（hover 预览/viewport 预取
  /竞态点击）零改动全绿。测试补编译期反向用例（@ts-expect-error 钉
  运行时字符串必须编译期报错）。
- **路由可观察性面板（DevTool 第三面板）**：cache/request 之后的
  Routes/viewStack 视图——上半 getDebugInfo 快照（to/index/
  stackDepth/baseIndex/snapshots/resolving，在飞链或 idle），下半
  onDebug 导航事件时间线（最近 8 条，nav-start/commit（含 replay 标
  志——「back 为何零请求」的直接证据）/supersede/cancel/error 带
  duration，状态着色同 RequestLog）。实例通道：面板在 Router 树外
  （角标由根级 DevTool 渲染，useRouter() 无 context），树内 DEV 门控
  null 探针 `RouterHost`（views/index.tsx，StackWarmer 同款挂法）把
  实例登记进 `util/routerHost.ts`（无副作用模块，生产随 DEV 常量
  折叠被整体摇掉——dist 零命中已验）；订阅优先实例方法、独立函数
  onDebug(router,l) 兜任意 router 对象，面板关即退订（同既有两视图）。
  useRouteDebug() 本体依赖 Router context，树外面板按其实现同构接线
  （onDebug 通知 + getDebugInfo 快照），语义一致。DevTool.test 补 4
  条：快照字段渲染/事件追加（duration+replay）/关面板退订/idle 态。
- **hashArgs 上移采纳**：useQuery.ts 删本地组合定义
  （`stableHash(stripVolatile(args))`），改 `import {hashArgs} from
  'react-toolroom/async'`——签名相同，调用点零改动；既有 hash 归一
  契约用例（键序无关/嵌套 signal 剥离/undefined 键折叠/persist 载荷
  key 形态）零改动全绿即证等价。
- **haze-css manifest 路径激活复验**（机制 7e8a8a5 已先行，本批随
  1.22 安装自动切换映射源）：BUILD_DEMO=false 构建绿；tokens 家族
  （lightTheme/darkTheme/spacing/typography 四导出同归 tokens.css）
  幂等——全 dist 恰一份 tokens 内容、无重复注入无报错；InputCore→
  input/TextareaCore→textarea/TagInputCore→tag-input 等映射经 manifest
  正确落点（产物 css 内类名核对）——1.21 兜底时代未进 FAMILY 表的
  *Core 导出理论上会走 kebab 猜测注入不存在的 css，manifest 全覆盖
  后该缺陷面消除（fail-fast 四要素报错保留）。
- **CLAUDE.md 同步**：Routing 段 PreviewLink 描述（1.7.x→1.15.x 顺带
  修正）与 Home 卡片预取句；HTTP 段补 toggle 重试例外一句
  （createApiClient/toggleClient/postRetryable/delRetryable，主 client
  POST 永不重放仍成立）；Async data 段 hashArgs 出处（≥0.24 上移）；
  Key Libraries 表三行（native-router prefetch 透传 + onDebug/
  getDebugInfo、toolroom hashArgs、haze 1.22 manifest 唯一映射源）；
  DevTool 段补路由面板。README：Coming from TanStack 表 queryKey 行
  （hashArgs）与 Query Dev Tools 行（三面板）、PreviewLink 示例代码
  同步为 TypedLink 形态。
- **Preview 浮层定位修复（5febc94 的 e2e 欠账）**：Popover 收敛批把
  Preview 的 portal div 换裸实现时丢了旧本地 Popover 的 role=dialog
  属性，而该批未重跑 e2e——5 条用例（hover 预览/viewStack back/
  favorite 500/竞态点击/a11y 扫描）在 origin/main 上即红（本批全量
  e2e 首跑暴露，非 TypedLink 迁移引入——链接 href 与预取行为均正常，
  仅浮层定位选择器失靶）。修法：浮层加 data-testid=
  'preview-overlay' 测试钩子（裸 div 的诚实定位面——role=dialog 本
  是借来的弹层假语义，aria-hidden 在场时角色属性不进无障碍树，语义
  零变化），e2e 六处选择器与注释随之更新（testid 唯一，消掉与
  ToastContainer 宿主撞 [role=dialog] 才需要的 .first()）。
- **体积**：121.27 KB（实测 124176 B / 32 文件），较上批 123361 B
  （120.47 KB）+0.80 KB——增量几乎全部来自库运行时（core 1.16 导航
  链事件簿记 + react 1.15 TypedLink prefetch 分支），另含浮层
  data-testid 测试钩子 25 B；DevTool 路由面板与 RouterHost 探针经
  import.meta.env.DEV 折叠零生产字节（dist 逐文件 grep 无
  RouteView/getPublishedRouter 命中已验）；预算 126 KB 内（3.8%
  余量），棘轮不动，脚本头注释随批同步实测。
- **已知遗留更新**：第 22 条遗留清单——TypedLink prefetch 透传已消
  （本批）；toolroom 存量 lint 红已被 0.24 批顺手修复（a427196）；
  其余三项（params 守卫侧类型自动推导、GUARDED 动态段截断策略、
  haze-ui CI lint 存量红）仍开放。
- **验证**：typecheck + lint:ci（0 error，1 条既有 `_schema` 警告与
  上批同源）+ 308 单测（26 文件，净增 4 条）+ BUILD_DEMO=false build
  + size 121.27 KB + e2e 29 条全绿（首跑 5 红——5febc94 的浮层定位
  欠账，见上；修复后全量复跑通过）。

## 24. React Compiler spike：门禁全绿但体积超标，不采纳（2026-09-05）

- **背景**：第三轮生态评审（对照 TanStack 系）的评估项。React 19.2 已在
  依赖，模板现行 memo 纪律是「react-toolroom 场景 hook + scalar props
  `React.memo`」（见 Architecture 的 no-structural-sharing 条目）——
  React Compiler 理论上可把这套纪律自动化。spike 目标：官方 vite 接入
  方式全量接线，跑门禁 + 量体积，数据说话决定去留。
- **接入方式（本工具链上的官方路径）**：任务书原写
  `babel-plugin-react-compiler` + babel 选项——但该路径在 vite 8 +
  plugin-react 6.1.1 上已被上游取代：plugin-react 6 **移除了 `babel`
  选项**（vite 8 的 JSX/TS 转换走 oxc，不走 babel），React Compiler
  官方接入是 6.1.0 新增的原生 `compiler` 选项（PR #1419，引擎
  `oxc-transform-react`——React Compiler 的 Rust 移植，编译→TS
  strip→JSX 一体）。实测接线：`pnpm add -D oxc-transform-react@^0.145.0`
  （peer 精确 ^0.145.0——0.x caret 锁 minor，latest 0.148.0 不满足，
  装错版本 `pnpm peers check` 会红）+ vite.config.mts
  `react({exclude: ['node_modules/**'], compiler: {logDiagnostics: true}})`
  + vitest.config.mts 镜像同款 react 插件（vitest 配置独立，不镜像则
  测试管线不经编译器）。babel 引擎路径（`reactCompilerPreset` 自组
  @rolldown/plugin-babel）在本仓无「与既有 babel 插件共存」问题可言
  ——**vite 8 管道无任何活动 babel 链**：babel.config.js 的
  transform-jsx-condition/class 无消费者（x-if 从未生效见第 21 条前
  记录；本次实证 x-class 同样死配置——转换产物里 `"x-class":
  "<linaria 类名>"` 作为未知 DOM 属性原样传给 _jsxDEV，类名从未并入
  className）。
- **门禁数据（compiler 全开，logDiagnostics: true）**：typecheck ✓ /
  lint:ci ✓（0 error，1 条既有 `_schema` 警告同源）/ test:run ✓
  **308/308（26 文件）** / build ✓ exit 0 / **size ✗ 131633 B =
  128.55 KB > 129024 B（126 KB 硬门禁）exit 1**——CI 会红。
- **体积（逐文件 gzip level 9 求和口径）**：同树 A/B（唯一变量
  compiler 开关）：开 131633 B vs 关 125207 B = **+6426 B（+6.28 KB，
  +5.1%）/ 32 文件不变**；对第 23 条记录基线 124176 B 差 +7457 B，其中
  +1031 B 是今晨 6fc7a8a 依赖更新的上游漂移（净树实测 125207 B 已复
  算确认，与 compiler 无关；size-budget 头注释的「最近实测 124176 B」
  随该批过时，下批顺手同步）。增量归因：逐 chunk 成比例散布在所有含
  组件的 chunk（Home +1365 B / Article +1031 B / Editor +734 B /
  About +710 B / Register +507 B / Login +416 B / Layout +411 B，
  纯视图 chunk 无库变化照样涨），CSS 零增量——每个被编译组件/hook 的
  memo-cache 槽脚手架（`_c()` 缓存 + memo 化临时值）固有字节，非工具
  链互作、无配置可压（`compilationMode: 'annotation'` 可近零增量但
  等于只编译手写 `'use memo'` 的组件——自动化 memo 的价值就不存在了）。
- **Rules of React 诊断（12 条，全部「跳过优化」级，零致命，未豁免
  任何一条）**：①`react-compiler(Globals)` ×8 全在
  `src/views/index.test.tsx`——测试探针惯用法（`const Probe = () =>
  { router1 = useRouter(); ... }` 外层 let 捕获），测试专用非应用代码；
  ②`react-compiler(Todo)` ×2 在 `src/util/mock.ts:135,139`——回调内
  动态 `import('./faker')`，Rust 移植 HIR 暂不支持 import 表达式
  （babel 版同为此类 Todo），编译器能力缺口非应用违规；③
  `react-compiler(Hooks)` ×1 在 `src/util/mock.ts:110`——`useInject`
  以 use 前缀被当 hook 且 `if (import.meta.env.PROD) return;` 早退在
  源码形态上是条件调用：实际是构建期常量分支折叠 + useInject 非
  React hook（源码注释明言），约定误报；④`react-compiler(Refs)` ×1
  在 `src/util/theme.tsx:56`——`mapSetter` mapper 写
  `manualRef.current`，mapper 实际只在用户写入（事件语境）执行，
  render 期不访问，编译器保守跳过。结论：应用代码无真实 Rules 违规，
  308 单测在编译产物上全绿（含 mutations 双层回滚 / loaderCache /
  blocker 等时序敏感用例）。
- **结论：不采纳，配置与依赖全量 revert**（本条是唯一留痕）。理由：
  ①体积判定线（min 增量 ≤1 KB 量级）实测 +6.28 KB，超标 6 倍且直接
  撞破 126 KB 硬门禁（exit 1）；②增量是编译器输出固有（脚手架字节
  随组件数线性增长），无调优空间；③模板的 memo 纪律已被
  react-toolroom 场景 hook（provider 层订阅粒度）+ scalar props
  `React.memo` 边界覆盖热点，换 6.28 KB 常驻字节买不到对应收益——与
  「轻量优先」立场一致；④官方路径自身标记 @experimental（plugin-react
  `compiler` 选项与 oxc Rust 移植均是）。revert 后验证：净树 308/308
  全绿、size 122.27 KB 过门禁、工作区零 compiler 残留（package.json/
  lockfile/vite 配置均还原）。
- **翻案条件**：①编译器脚手架字节显著瘦身（React 团队输出压缩或 oxc
  移植转正后复测同树 A/B）；②模板规模增长到手工 memo 纪律成为实际
  维护负担；③若只想给少数热点组件上保险，`annotation` 模式是体积近零
  的中间态（代价是手写 `'use memo'`，与自动化的初衷不同型）。
- **顺带发现（本批不动，候选下批清理）**：babel.config.js 与
  devDeps 里 transform-jsx-condition/class、babel-runtime-jsx-plus（含
  vite.config.mts `optimizeDeps.include`）在 vite 8 管道全部无消费者
  ——DevTool.tsx 3 处 `x-class` 实际未转换（dev 面板对应行 flex 布局
  缺失 + React 未知属性警告），babel 链退役可一并清掉。

## 25. 第三轮 review 落地批：core 1.16.1 + toolroom 1.x 集成（2026-09-05）

- **背景**：第三轮生态 review 落地批的最后一步——库侧按「修复 → CI
  semantic-release 发版 → 模板 npm 显式版本集成（不 link）」流水线
  产出两个新版本，本批完成模板侧安装与门禁收口。同批主仓先行两笔：
  566e40a（CI 冻结安装——ci.yml/pages.yml 的 pnpm install 收紧为
  --frozen-lockfile，改 package.json 不提交 lockfile 的 PR 直接红，
  供应链可复现性缺口收口）；eff2f6b（CLAUDE.md loader→view typing
  段落与 createDataLoader 声明点闭合的现状同步，与文档站表述对齐）。
  第 24 条 React Compiler spike 同日结论不采纳（+6.28 KB 撞破 126 KB
  硬门禁，配置与依赖已全量 revert），与本批无纠缠。
- **版本**（npm 轮询确认可见后显式安装 + pnpm dedupe；npm dist
  gitHead 与库仓 commit 双核验）：@native-router/core ^1.16.0→
  ^1.16.1——b19a8ae（searchDeps 快路径——声明投影未变即复用视图
  快照——此前无输入侧校验，未声明键的非法值会静默落进 URL；现复用
  前对目标 raw search 跑全部命中层级的已声明 schema，拒绝即走完整
  解析）+ b04db58（逐层 params 累积原先在层 schema 运行前铺 raw
  string，更深的无 schema 层重声明同名段会把浅层已 coerce 的值打回
  原始字符串；现保留 coerce 结果）——两笔都是库文档「已知局限」的
  正确性收案；react 包 docs-only 不发版，@native-router/react 维持
  ^1.15.0。react-toolroom ^0.24.0→^1.1.0：semantic-release 按 fix!
  走 major，两连发——1.0.0（gitHead 5e6a0c7：0b71608 fix!
  createMemoryCacheProvider 默认 cacheTime 由 Infinity 改 5min，对齐
  TanStack gcTime、消除 loader 预写条目永久驻留；dist 实核 0.24.0
  `cacheTime=1/0` → 1.1.0 `3e5`）与 1.1.0（gitHead cf20913：
  useInfinite resetOn；useKeyedResult 随 5e6a0c7 进 1.0.0）。
- **模板语义影响：零行为变化，全为正确性收案**。core 两笔对现用
  路径是收紧而非改义——快路径校验只影响「未声明键非法值」这一此前
  无守护的边角（模板 homeSearch 声明齐全，合法输入路径不变）；
  coerce 保留需要「更深层无 schema 重声明同名段」，模板唯一 params
  schema（/editor/:slug）单层声明，场景不成立。toolroom 默认值变化
  被 wrapper 完全隔离：createQueryCache 自带 DEFAULT_CACHE_TIME=5min
  显式下传、tagsCache 显式 1h——库默认值从未被模板读取，改前改后
  等价。useKeyedResult（useResult 收窄到单 args key 的溯源门控读取
  ——data 仅在「确由这组 args 取回」时可见、loading/error 按 key
  隔离，与模板场景层 createQueryHook 已实现的 keyed 语义同型）与
  resetOn（'rerun' 默认；'args' 模式下重跑不清空已翻页聚合）是可选
  新 API，模板暂不消费：前者待「一个 injectable 同屏多 key」的真实
  场景再上移（届时可替场景层手写 keyedLoading/keyedData 组合），
  后者 feed.ts 现用默认语义（源码注释明言手动直调按重置聚合处理），
  不动。
- **体积（逐文件 gzip level 9 求和口径）**：终态 **125439 B / 32
  文件**（size 门禁 122.50 KB / 126.00 KB 通过，余量 3.50 KB 2.8%，
  raw 364.92 KB）——对第 23 条基线 124176 B 差 +1263 B；同 lockfile
  A/B（唯一变量双库版本，双向两次复测）：旧组合（core 1.16.0 +
  toolroom 0.24.0）127844 B → 新组合 125439 B = **净 −2405 B，升级
  本身缩包**。逐 chunk：context +4238（toolroom 1.x keyed 机制与
  类型面）对 Router −3917 / auth −2805（core 1.16.1 模块变更引发的
  chunk 重组，字节搬家非净增），视图 chunk ±20 B 散布。新 API 摇树
  实核：useKeyedResult 符号 dist 零命中（独立 hook 被 tree-shake）；
  resetOn 实现字节随 useInfinite 入包——feed.ts 本就消费该 hook，
  属既有依赖面，非新增入口。备注：第 24 条记录的升级前净树 125207 B
  本次无法精确复现（同 spec 复测 127844 B；haze 1.22 组合 126754 B；
  wyw-in-js 2.4.4/2.5.1 产物等价——疑其复算时的本地环境残余），本批
  结论不依赖该数，以可复现 A/B 双测为准。
- **验证清单（终态全量，均 exit 0）**：pnpm install
  --frozen-lockfile（提交 lockfile 与 package.json 一致）/ pnpm
  peers check（无问题，#18 豁免面未新增）/ typecheck / lint:ci
  （0 error，1 条既有 `_schema` 警告同源）/ test:run **308/308（26
  文件）** / build / size **122.50 KB 过** / test:e2e **29/29**；
  pnpm why 双库各 Found 1 version（全树单实例）。
- **文档同步**：CLAUDE.md Key Libraries 表两行——core 行补 ≥1.16.1
  两修复一句（correctness fixes, template behavior unchanged）、
  toolroom 行补 useKeyedResult（≥1.1，未消费）与 useInfinite
  resetOn（≥1.1 可选项）及 createMemoryCacheProvider cacheTime ≥1.0
  默认 5min（breaking from never-expire，模板 wrapper 显式传值不受
  影响）。README 不动：TanStack 对照表「cacheTime defaults to 5
  min」描述的是模板 wrapper 语义，升级前后均准确。

## 26. 部署断裂修复批：Pages 绝对 base + 404 回退 + favicon + 账本同步（2026-09-05）

- **背景**：第四轮评审（对照 TanStack，六库能力面侦查）实证发现线上
  demo 完全不可用：`https://wmzy.github.io/painless/` 返回 200 但 SPA
  渲染自身 404 视图（H1 "Page not found"），深链 `/painless/article/x`、
  `/painless/help` 直接 HTTP 404。三层根因：①`src/views/index.tsx` 的
  router `baseUrl` 被注释（core 的 match 按 baseUrl 长度剥 pathname
  前缀，空串时 `/painless/` 对不上 `/` → NotFoundError → notFound 视图）；
  ②GitHub Pages 不读 `public/_redirects`/`_headers`（Netlify/Cloudflare
  语法），而 CI（pages.yml）实际部署目标就是 Pages——SPA 回退与安全头
  均未生效；③favicon 引用 `/src/favicon.svg` 而该文件在仓库中不存在
  （dev 下同样 404）。e2e 全跑 dev server 根路径（playwright.config.ts
  baseURL localhost:4273），此断裂无法被既有门禁捕获。同轮另发现两处
  账本漂移（P2）：size-budget 头注释「最近实测 124176 B」对 #25 终态
  125439 B 过时；README 体积表六库列仍标 0.18.x/1.10.x 时代的旧数字。
- **决定**：
  - **vite base 环境驱动**（`vite.config.mts`）：`base = process.env
    .VITE_BASE ?? './'`。默认相对 base 保持可移植静态部署形态；Pages
    构建传 `VITE_BASE=/painless/`。相对 base 下深链回退页的 `./assets`
    会相对深路径解析（`/painless/article/assets/...`），404.html 回退
    必须配绝对 base——两者是同一决策的两半。
  - **router baseUrl 同源推导**（`src/views/index.tsx`）：`import.meta
    .env.BASE_URL` 绝对（`/painless/`）→ 剥尾斜杠作前缀（core 的 match
    剥前缀、toLocation 补前缀双向对称）；相对（dev 与可移植部署的
    `'/'` 或 `'./'`）→ 空串。生产构建 BASE_URL 被 vite 内联为字面量。
  - **404.html 回退进构建链**（`scripts/make-404.mjs`，`package.json`
    build 链尾）：`dist/index.html` 复制为 `dist/404.html`。GitHub
    Pages 对未命中路径以 404 状态回退 404.html，SPA boot 后由
    HistoryRouter 按 location.pathname 落目标路由；真 404 由应用内
    notFound 视图呈现。对 Netlify/Cloudflare（_redirects 先行拦截）与
    其它「未命中回退 404.html」的静态托管（S3 error document）均无害。
  - **pages.yml 接线**：Build 步骤传 `env: VITE_BASE: /painless/`；
    deploy 后追加 smoke 步骤——首页 200（`--retry-all-errors` 等部署
    传播）+ favicon 200 + 深链正文含 `id="root"` 与 `<script>`（HTTP
    404 但必是 SPA HTML——Pages 回退语义）。此断言是线上形态的唯一
    守门（dev-server e2e 拦不住 baseUrl/回退断裂）。
  - **favicon**：新建 `public/favicon.svg`（几何 P 标），index.html
    引用改 `/favicon.svg`（vite 按 base 重写公共资源引用；子路径托管
    下不再裸绝对路径 404）。
  - **deploy 脚本去死变量**：`BUILD_DEMO=true` 全仓零消费者（grep
    实证），删除；deploy 改 `cross-env VITE_BASE=/painless/ pnpm
    build`（经 build 链自动带出 404.html）。
  - **README 体积表重测**（esbuild 口径原样：`--bundle --minify`，
    peer external / regular 含入，gzip level 9；used = 当前 src
    import 图实际拉取的生产符号集，full = 整入口）：toolroom
    6.0→**7.0**（full 8.1）、f0rm 6.3→**7.6**（full 9.7）、fetch-fun
    5.5→**4.5**（full 6.1）、router 11.0→**18.0**（core 5.6 + react
    12.4）。对照列不重测：npm latest 四包与原表测量版本逐一相同
    （query 5.102.8 / form 1.33.5 / router 1.170.32 / ky 2.1.0）。
    fetch-fun 下降源于 0.10→0.12 的摇树面变化；router 增长即 #21–#25
    各批记录的运行时新增（导航簿记、TypedLink prefetch 等）——
    18.0 vs 34.8 仍是 48% 差距。
  - **文档同步**：README Platform-Agnostic Deployment 段补深链回退
    说明；AGENTS.md 的 deploy 命令行与 Routing 段 baseUrl 句同步。
- **验证**：本地 Pages 仿真（临时脚本，未入库）——node 静态服务器
  复刻 Pages 语义（`/painless/` 前缀内文件 200、未命中回退 404.html
  且状态 404）+ Playwright 驱动：①首页 H1 "Welcome to Painless."
  （修复前为 "Page not found"）②深链 HTTP 404 回退页 boot 后渲染目标
  文章标题 ③favicon 200。typecheck + 308 单测全绿；`VITE_BASE=
  /painless/ pnpm build` 产物资源全带 `/painless/` 前缀、404.html 与
  index.html 逐字节同、含 root 挂载点。线上站点待 push 后由 pages.yml
  的 smoke 步骤终验（本仓无法直接部署）。
- **已知边界**：①仿真服务器只复刻 Pages 的前缀/回退语义，Pages 的
  CDN 缓存传播（部署后旧 404 短暂残留）由 smoke 的 retry 缓冲；
  ②`pnpm deploy`（gh-pages 分支部署）与 pages.yml（artifact 部署）
  两条 Pages 通道并存，本批两者都接了 VITE_BASE 与 404.html，未做
  通道统一（超范围）；③usb/`file://` 形态深链天然无回退，README
  平台段已按「根路径 + 相对 base」口径描述。

## 27. 第五轮 review P0/P1 落地批：登录清场链 + core 1.16.2 预取失效集成（2026-09-06）

- **背景**：第五轮生态 review（对照 TanStack 系，四 scout 并行深挖模板 +
  七库源码）产出 P0×1 / P1×5 改进清单；本批四 agent 按独占文件边界并行
  实施（auth / 表单+Editor / 构建配置 / 文档+Home）。
- **P0 登录清场（正确性）**：`login()`/`register()` 此前只 `setUser`，
  匿名期 settle 的缓存（per-user 投影：favorited/following 恒 false）会在
  登录后 staleTime 窗口内被 loader 新鲜命中——logout 有「先清后 set」而
  登录没有，清场不对称。修法两层：auth 层 `login`/`register` 在
  `setUser` 前调 `clearAllCaches()`（对称 logout，覆盖换账号再登录）；
  Login/Register 视图提交成功后、navigate 前 `invalidate(router)`（清
  viewStack 会话快照，防登录后同文档 back 重放匿名视图）。auth.test 补
  「登录/注册清场（含 tagsCache 擦盘）」与「readStoredUser 缺 email 按
  未登录」契约用例；既有 logout 清场用例适配（预置改登录后置入——
  logout 契约是「登出时刻在场即清，与写入时点无关」）。
- **集成期发现并修复库侧缺口（core invalidate × preloadCache）**：上述
  修法落地后 e2e `favorite 500` 稳定红。插桩定位（事件级日志）根因双层
  ①登录清空 query 缓存后，文章视图的数据来自 router `preloadCache` 里
  **匿名期 viewport 预取**解析的条目（30s TTL）——commit 预取条目不重跑
  守卫/加载器，登录后的 viewStack/queryCache 清场对它无效（bfcache >
  viewStack > queryCache 之外的第四层，无人失效）；②`cache.mutation`
  miss-bail——articleCache 被清空后 favorite 乐观写静默 no-op，DOM 永不
  翻转、无任何缓存事件。即第三轮 review RouterCompare 报告的 L1
  （invalidate 不清 preloadCache）的实证：库侧修复走流水线——
  `invalidate()` 现同步清空 preloadCache 并按并发上限逐出的同款语义
  abort 在飞预取（FIFO 逐出先例：无人观测的后台噪音），core 仓
  da0daf3（`fix(core)` → semantic-release **1.16.2**，npm dist gitHead
  双核验）+ 两条 core 测试（失效后 preload 重跑守卫 / 在飞预取被 abort）
  ；painless 显式版本集成 `@native-router/core@^1.16.2`，pnpm why 单实
  例。集成后原红用例直绿。
- **P1 批**（四 agent 并行，文件独占互不相交）：
  - **表单提交链**（FormSubmit）：四表单（Login/Register/Editor/Article
    评论）handleSubmit 首行 `setError(null)`——重提交窗口不再显示上次
    的顶部过期错误；Editor 编辑态保存后导航 `/article/<encoded slug>`
    （saveArticle 返回的权威 slug；新建态维持回首页）——「编辑→保存→看
    结果」最短路径；e2e edit 用例落点断言同步。
  - **生产泄漏**（BuildConfig）：`persistEnabled` 是 tagsCache
    persist.enabled 的生产运行时调用方，把 mock-config 模块态拽进生产
    chunk（构建实测：auth chunk 内
    `()=>!Object.values(E()).some(e=>e.when==='always')` 闭包）——改
    `import.meta.env.DEV` 三元，生产折叠为常量真值后 getMockConfigs
    引用消失、mock-config 整模块摇出（复验 dist 零命中）；DEV 行为不变
    （persistEnabled 契约测试仍绿）。
  - **类型/配置**：vite.d.ts 的空 `type ImportMetaEnv`（type 别名无法与
    vite/client 声明合并）改 interface 合并 + `VITE_API_URL?: string`，
    http.ts 断言删除；`bindUnauthorizedRedirect(router: unknown)` 收
    `RouterInstance<any>`（删内部断言，routerHost.ts 同款口径）；
    DevTool MockView 三枚 radio 补 fieldset+legend 分组语义（读屏成组
    播报）+ `refresh` 断言换类型谓词守卫；vitest `pool: 'vmThreads'`
    （jsdom 每文件重建 26 次占 38% 时间 → 全量 3.4s，两次全绿保留）。
  - **文档漂移**（DocHome）：AGENTS.md「Comment refresh」段改精确前缀
    失效 `[[commentsCache, article.slug]]`（原描述整实体失效——照做即
    退化）+ 双粒度论证；「Editor form pitfalls」「Textarea/Input value
    semantics」「Forms」三段 render-prop/control 时代表述改为现行声明式
    `input={Core}` 桥；Auth chain 段补双向清场（本批行为）。
  - **Home 交互**：tag 筛选写入（Tags 点选 + 取消）传 `{replace: true}`
    ——过滤面非导航面，back 不逐条回放筛选态（分页 TypedLink 保持
    push，两种语义刻意并存）；`pageSearch` 非缺省 limit 显式携带（手工
    `?limit=5` 翻页不再静默回落 10）。
- **体积**：124.46 KB / 126.00 KB 过（余量 1.54 KB）；相对 #26 批
  （124.35）净 +0.11 KB——persistEnabled 摇出的收缩被 fieldset/
  invalidate 接线/isRefreshFn 等新增抵消后微增。
- **验证**：typecheck + lint:ci（0 error，1 条既有 `_schema` 警告同源）
  + **317/317** 单测（26 文件，净增 9 条：auth 4 / Login 1 / Register 1
  / Editor 1 / Home 1 / DevTool 1）+ build + size + **e2e 29/29**（含
  core 1.16.2 集成后的 favorite 500 复绿）+ 构建产物 grep（mock-config
  闭包零命中）。vmThreads 两轮全绿后保留。
- **遗留（下批候选）**：Login/Register 近复制未收敛（AuthShell 抽象，
  本批只做 setError 收敛的最小面）；review 报告的库侧 backlog（react-
  toolroom persistence listener 无退订 / useMutation 回调不隔离 /
  ArgsStatus any，fetch-fun pipe 按名替换，react-f0rm reset 缺省陷阱、
  required 短路，native-router PrefetchLink 失败不重试、TypedPrefetchLink
  缺参静默、redirect 无 replace 型）——均已在第五轮 review 产出中留档。

## 28. RealWorld 规范视图批次：/profile/:username、/settings、删除文章/评论（2026-09-06）

- **背景**：RealWorld 规范视图此前缺口：无档案页（GET /profiles/:username +
  文章列表维度）、无设置页（PUT /user）、无删除文章/评论入口（DELETE
  /articles/{slug}、DELETE /articles/{slug}/comments/{id}）。本批补齐三面，
  全部落地在既有机制上（createDataLoader 三元组、每实体缓存、cache.mutation
  乐观管道、FormItem 表单桥、ConfirmDialog），无新抽象。
- **档案实体服务拆分**：`fetchProfile` 自 `services/auth.ts` 移入新建的
  `services/profile.ts`（档案实体服务——Profile 路由 loader 与 Register
  用户名查重共用同一数据源；auth 模块回归纯身份链）。dataloaders 增
  `profileLoader`/`useProfileData`（`profileCache[[username]]`，新增实体
  缓存）与 `queryProfileFeed`/`useProfileFeedQuery`（`profileFeedCache
  [[ProfileFeedQuery]]`——scope×username×分页全组合，`queryProfileFeed`
  投影到 GET /articles 的 author/favorited 维度）。两个新缓存实体进
  allCaches 注册表（登出清场/DevTool 面板自动纳入）。
- **profileLoader 刻意不挂 DevTool mock**：mock 管道的 'empty' 模式在 API
  错误时用 faker 造数兜底——404 会被假档案掩掉，路由级 errorComponent
  （Profile/NotFound 的 404 分支，规范要求的可观测行为）在 dev/e2e 永不可
  达。与 articleLoader/editorLoader 同款取舍（e2e 实测：挂 mock 时
  /profile/nobody-here 渲染 faker 档案而非 NotFound）。profileFeed 组件
  通道保留独立 'profileFeed' mock 数据集（与 homeLoader 的 'articlePage'
  分家——两通道刷新语义不同，面板条目不互相覆盖）。
- **Profile 页内状态**：tab 经 useControl 绑定 haze Tabs（受控形态），分页
  状态挂 tab 维度（换维度渲染期回第一页，不产生「新 tab × 旧 offset」的
  中间查询；切回原维度页位仍在——缓存里的页本来就在）。tab/分页是页内
  浏览态，刻意不落 URL（与 Home 的 search 过滤面语义并存）。follow 经
  `followOnProfile`（profileCache 写穿，key=[username] 与 loader 同寻址）；
  列表收藏经 `favoriteOnProfileFeed`（favoriteOnHome 同构的两层组合——
  article 实体层 + profileFeed 投影层）。
- **useControl null 种子坑（react-use-control 运行时）**：
  `useControl(null, initial)` 的第二参被忽略——运行时分派
  `controlOrInitial === undefined ? maybeInitial : controlOrInitial` 把显式
  null 当初始值本身。种子用值形态 `useControl<T>('x')` 或 undefined。
  类型层无提示（`Control<T> | Nullish` 合法），症状是 tab 恒 undefined、
  Tabs 面板全隐藏。已记录进 AGENTS.md 的 useControl 节。
- **设置页**：/settings 挂 requireLogin，无路由 data（表单初值读
  getCurrentUser）。`updateUser`（auth 服务，PUT /user）走 login/register
  同款「先清后 set」链——身份不变但 username/bio/image 嵌在各缓存实体里，
  旧值不得当新鲜命中；视图提交后 invalidate + navigate 到
  /profile/<服务端权威 username>（Login/Register 同款清场链）。bio/image
  空串归一 null（契约可 null 语义），密码空串省略键。Layout 与 Settings 的
  登出三段链收敛为 `logoutAndNavigate(router, to)`（401 处置链条件分支不同，
  不收敛）。
- **删除面**：`deleteArticle`/`deleteComment` 走 http.del 默认重试白名单
  （DELETE 幂等、重放收敛：二次删除 404，无害）。文章删除非乐观：
  useMutation invalidates [articleCache, homeCache, profileFeedCache,
  [commentsCache, slug]]（删除改变列表形状不可本地推导，整实体清——Editor
  保存同理，本批把 profileFeedCache 补进其 invalidates）+ ConfirmDialog
  确认 + await 后 navigate('/')；评论删除在 CommentList：只渲染本人评论的
  删除入口（auth change 订阅，同 Article 视图的作者权判定），ConfirmDialog
  确认后走评论写同款前缀失效 [[commentsCache, slug]]。Edit Article 入口
  （TypedLink → /editor/:slug）随删除按钮一起只在作者可见。
- **导航**：登录态导航栏用户名改 TypedNavLink 到本人档案（RealWorld 惯例），
  新增 Settings 链接；isGuardedPath 的表推导自动纳入 /settings（守卫前缀
  注释与 StackWarmer 说明同步更新）。
- **测试**：新增 profile.test.ts（fetchProfile 传输契约自 auth.test 平移）、
  auth.test 补 updateUser 与 logoutAndNavigate 链（invalidate 先于 navigate）、
  article.test 补 queryProfileFeed 投影与删除传输契约、mutations.test 补
  followOnProfile 与 favoriteOnProfileFeed 语义（含两层独立回滚）、
  params.test 补 profileParamsSchema、Profile/index.test.tsx（banner/tabs/
  分页/follow，tab 触发的重取必须 waitFor——useRun 的 rerun 在 effect 内异
  步发起）、Settings/form.test.tsx（初值预填/校验/载荷归一/422 回填/登出）、
  Article 测试补文章删除与评论删除五用例、Layout 测试补登录态导航与登出
  委托、Profile/NotFound.test.tsx、useQuery 注册表基线断言扩到六实体。
  e2e 补 5 条（profile 页含 404 双通道、settings 守卫+更新落点、删除评论/
  文章全链、Profile/Settings a11y 扫描）+ mockApi 扩展 profiles/PUT user/
  DELETE 端点与 userArticle fixture；「login → browse」登出断言改用 link
  角色定位导航栏用户名（userArticle 卡片作者行渲染同一 username）。
- **体积**：128.26 KB，超旧阈值 126 KB（#27 批 124.46 KB 过，余量
  1.54 KB）——
  增长为两个懒加载视图 + 删除面的正当成本（零新依赖，同 lockfile），size
  基线棘轮按契约上移：基线 128.26 KB / 阈值 141 KB（scripts/size-budget.mjs
  头注释同步理由）。
- **验证**：typecheck + lint:ci（0 error）+ 单测 **369/369**（30 文件，
  相对第 27 批的 317 净增 52 条）+ build + size + e2e **34/34**。

## 29. tags staleTime 对齐 + revalidate 新鲜门控（2026-09-07）

- **背景**：review 发现两处浪费：①tagsCache 的 cacheTime 已放长到 1h
  （盘侧生命周期），但 useTagsQuery 的 staleTime 仍是 2s 缺省——每次
  focus>2s 都后台重拉这套近乎静态的全局标签，cacheTime 的意图未传导到
  新鲜判定；②createQueryHook 的 focus/断网重验证只传 `{args}`（无
  cacheProvider），事件触发时经注入链做「cache 命中 → emitResult 广播
  同值」——新鲜期内网络零请求，但订阅广播一次不缺，连 dataUpdatedAt
  （最近一次真实取数时间戳）都被刷新成事件时刻。
- **决定**：
  - **tags staleTime = cacheTime = 1h**：`TAGS_CACHE_TIME`（60×60×1000）
    导出自 useQuery.ts，tagsCache 的 cacheTime 与 useTagsQuery 的
    staleTime 同源共用，两处不漂移。近乎静态实体的新鲜窗口表达在场景
    声明点——窗口 = 缓存生命周期，窗口内 focus/断网事件与挂载 SWR 零
    重拉，超窗照常后台补拉；持久化 hydrate 保留真实 cachedAt（库语义），
    冷启动镜像超窗同样只补拉一次。
  - **revalidate 门控上移**：createQueryHook 把 `cacheProvider: cache`
    + `staleTime` 一并传给 useFocusRevalidate / useReconnectRevalidate
    （react-toolroom ≥0.21 RevalidateOptions 门控，TanStack
    refetchOnWindowFocus 语义）——事件 hook 自己读条目年龄，新鲜期内
    整段跳过调用；stale/miss 照旧重验证。所有场景 hook 免费获得「新鲜
    期内焦点事件零广播」，tags 的长窗口由此闭环。
- **测试**：useQuery.test 增「焦点重验证：新鲜期内 focus 事件零广播，
  dataUpdatedAt 不动」——受控时钟下 focus 事件后断言 fn 零重拉且
  dataUpdatedAt 保持真实取数时刻（旧接线实测该断言失败：广播路径把
  时间戳刷成事件时刻，正反双证）。e2e 断网恢复组按新契约重写：tags
  用例改负向（新鲜窗口内 reconnect 零重拉、omega 缺位、计数停 1），
  重验证的正向端到端证明移至评论场景（useCommentsQuery，staleTime
  缺省 2s 短窗：等满窗口后 offline→online，第二条评论上屏 + 计数 2）。
- **验证**：typecheck + lint:ci（0 error）+ 单测 **371/371**（30 文件）+
  build + size **128.37 KB / 141 KB** 过（相对 #28 基线 +0.11 KB，门控
  接线的正当成本）+ e2e **35/35**。

## 30. http 出口改派生链参数：init 退役，schema 静态烘焙 + phantom 品牌（2026-09-08）

- **背景**：http.ts 的 `init`（`RequestInitish`，signal/headers/schema）
  实际只有 signal + schema 两个消费方——`applyInit` 手拼 fetch-fun 词汇、
  一个通用参数装着两个专用指令，且 schema 的 label（`GET <url>`）必须在
  method+url 同时可见处合成。fetch-fun 升 0.13.0：`validate` 新增 factory
  形态（校验时收到合并链，可读任意晚挂选项）、`Options.context` 业务槽，
  label 改由现场派生成为可能。
- **决定**：
  - **请求函数第三参 = 派生链**：`get/post/put/del` 默认 `api`，
    `postRetryable/delRetryable` 默认 `toggleApi`；`RequestInitish`/
    `applyInit`/`withSchema` 全删。`api`/`toggleApi` 带 phantom symbol
    品牌（`readonly [apiBrand]: never`，铸点唯一、经 unknown 中转一次，
    之后品牌随 pipe 的 `this: T` 泛型流转）——`ff.create(...)` 裸链在
    编译期被拒，auth/401/retry/timeout/mapError 整链不变量从约定升级
    为类型保证。
  - **`withDevValidation(o, schema)`**：DEV 响应校验烘焙进链，label 由
    validate factory 在 fetch 时读合并链的 url/method 现场合成——同一
    烘焙链可服务多个 URL，调用点不再手写 label。生产折叠后恒等返回 o
    （prod bundle 中 `painless/json-schema` 为 0 字节）。
  - **`withSignal(o, signal?)`**：每请求瞬态信号挂点（显式存 undefined
    保调用点契约形状稳定）。
  - **服务层静态烘焙**：schema 是每端点静态配置——article.ts 模块级
    `clients` 表（api 基 5 条 + toggleApi 基 2 条），调用点只剩
    `withSignal(clients.x, signal)`。openapi 演示的孪生 `devValidate`
    删除，复用 withDevValidation（派生 label 与手写静态 label 逐字一致，
    既有 message 断言不变）。
- **环境**：haze-ui 升 1.26.0 后其 optional peer `@tanstack/react-table`
  （DataTable 顶层 import）缺失——pnpm 默认不装 optional peers，dev
  server 与 13 个视图测试文件解析 barrel 即失败；已显式安装为
  dependency（9.2.4）。
  - **状态更新（2026-09-12）**：haze-ui 1.29 把全部五个 optional
    peer（`@dnd-kit/{core,sortable,utilities}`、`@tanstack/react-table`、
    `recharts`）收进自身 `dependencies`（peer 收敛为 react/react-dom）
    ——模板侧五个显式 dependency 随之移除，barrel 解析改经 haze-ui 的
    安装闭包（`pnpm why -r` 各单实例），typecheck + 单测 393/393 +
    build/size 全绿。
- **测试**：http.test 迁移到派生链形态（headers 走 `api.pipe(ff.header)`、
  signal 走 withSignal、校验走 withDevValidation）；「schema 不散进
  Options」用例退役（指令活在 middleware 闭包，结构上不可能漏进 fetch）；
  「方法语义固定」用例改证运行时兜底——client 参数放行 method 进链，
  get 后置 pipe 覆盖。article.test/profile.test 的 vi.mock 工厂改
  importOriginal：只 mock 出口函数，api/withSignal/withDevValidation
  保持真实、服务层链派生照实执行；断言收窄为
  `expect.objectContaining({signal})` 钉透传。
- **验证**：typecheck + lint:ci（0 error）+ 单测 **369/369**（30 文件，
  相对 #29 的 371 净 -2：退役 1 条 schema-strip 用例、合并 1 条方法
  语义用例）+ build + size **131.54 KB / 141 KB** 过（增长 +3.17 KB
  来自 haze-ui 1.26 升级，本次重构 DEV 折叠后零生产字节）。
- **补记（同日）**：validate 挂载点上移共享基链（withDevValidation →
  withSchema）。原方案逐端点烘焙校验中间件（schema 静态进链）；新方案
  validate 与 withLogging 同法在 DEV 接进共享基链（`validated`，生产折叠
  恒等 logged），调用点只经 `withSchema(o, schema)` 把 schema 写入
  `Options.context` 业务槽（fetch-fun 文档钦点的 validate-factory 用法），
  factory 在 fetch 时从完全合并链读回 schema、由 url/method 现场合成
  label。收益：烘焙点从「每端点一条链」收敛为「基链一处」，toggle 与
  openapi 通道自动获得校验；无 schema 端点（auth/删除）走恒等
  passthrough schema——factory 按库契约必须返回 Standard Schema，恒等
  schema 让校验槽位零行为（http.test「未带 schema」用例钉住）。行为
  等价：validate 槽位由 data 中间件在最终 2xx 响应上消费一次、非 HTTP
  错误不进重试白名单，挂接位置不参与中间件排序。withSchema 与同批退役
  的 init 通道成员同名不复——语义已是「声明响应 schema」，不再是散装
  指令槽位。
- **补记（次日，库侧上游化回接）**：两处 workaround 提为库能力后回接——
  fetch-fun 0.14.1：`validate` factory 返回 `undefined`/`null` 跳过校验
  （「可选校验端点」一等表达），模板侧恒等 passthrough schema 删除，factory
  无 schema 直接返回 undefined（其他非 schema 值仍 TypeError，库既有
  用例钉住）；0.15.0：`context` 条件返回型——默认 unknown 槽位折叠为
  `T & {context: C}` 可回赋泛型 T，`withSchema` 无断言委托 `ff.context`
  （手写展开退役，此前 TS2322 不可回赋），窄类型声明保留 Omit 替换语义。
  两版各自带库侧测试（集成「undefined 跳过」+ 类型「泛型回赋/窄替换」），
  441/441 绿后单推 main 由 semantic-release 发版。模板验证：typecheck +
  lint + 373/373 + build + size 132.38 KB（净零）+ dist 无 ajv/passthrough
  痕迹。

## 31. API 宿主切换 + spec 2.0 契约对齐（2026-09-08）

- **背景**：线上站点（wmzy.github.io/painless）全面跨域报错——`https://api.realworld.io/api/`
  已下线（Cloudflare 530，错误页无 CORS 头，浏览器呈现为 preflight 无
  ACAO）。官方新演示后端 `https://api.realworld.show/api`（realworld-apps/realworld
  issue #1647，spec 2.0.0）上线且 CORS 按 Origin 回显（含错误响应）。
  切换后 DEV 运行时校验暴露既有契约漂移：spec 2.0 的列表响应（GET
  /articles、?author=、?favorited=）不含 `body`（仅 detail 有），comment
  无 `slug` 且 `id` 是整数——旧契约（spec 1.x）下校验失败后 mock
  `empty` 分支回填 faker 数据，首页卡片全是假 slug、点击必 404。
- **决定**：
  - **默认 base 改 api.realworld.show**：http.ts `BASE_URL` 默认值单行
    切换；`VITE_API_URL` 覆盖通道不变。openapi/realworld.yml 已随上游
    指向 .show，无需动。
  - **`ArticleSummary` 类型**：列表投影条目 = Article 去 `body`；
    `ArticlePage.articles: ArticleSummary[]`（home/profileFeed 同享），
    detail 仍 `Article`（含 body）。两型字段重复是刻意的——schema 生成
    插件不支持交叉类型/Omit，各自完整声明。`ArticlePreview` 的 props 收
    窄为 `ArticleSummary`，feed.ts 聚合返回同步收窄。
  - **`Comment` 契约对齐 spec 2.0**：`id: Uint`（后端整数，原 `string`
    是漂移）、删 `slug`（后端已不返回；删除定位本就用路由 title +
    id）。`deleteComment(slug, id: Uint)` 同步收窄。
  - **e2e/单测 fixture 同步**：评论 fixture id 全改数字、去 slug；
    openapi 列表 fixture 去 body（生成 schema 带
    additionalProperties:false，旧 fixture 反而失配）。
- **验证**：typecheck + lint:ci（0 error）+ 单测 **369/369**（30 文件）+
  build + 真机核验：incognito 浏览器全链路（首页渲染真实 slug 与后端
  列表逐一吻合 → 详情页打开 → 注册 201 → 发评论 201 且上屏 → 收藏 200
  计数 +1），全程 0 CORS 拦截；prod bundle 中 `api.realworld.io` 引用为
  0。线上需重跑 `pnpm deploy` 生效。

## 32. useSetSearch 双拼 baseUrl：本地 useSetHomeSearch 替代（2026-09-08）

- **背景**：线上（wmzy.github.io/painless）点 tag 后 URL 变
  `/painless/painless/?tag=api`，路由失配渲染 notFound。根因在库：
  `useSetSearch`（react 1.16）用 `history.location.pathname`（raw
  pathname，含 baseUrl 前缀）拼 search 后再喂 `toLocation`（core
  1.17，`parsePath(baseUrl + to)`）——baseUrl 被拼两次。dev 相对 base
  （''）下无感，绝对 base（Pages 的 /painless/）下必现；e2e 与单测
  都跑 dev 形态拦不住。上游 1.16/1.17 无修复（npm 最新即所装版本）。
- **决定**：
  - **本地 hook `useSetHomeSearch`**（src/views/Home/useSetHomeSearch.ts，
    Home tag 取消 + Tags tag 点选两处消费）：用同一批 core 导出原语
    （parseSearchSync/writeSchema 管线 + navigate/toLocation/
    reusableEntry/resolveEntry/commitReplace）重放库的写管道，导航目标
    改绝对 '/?' 拼装（app 的 baseUrl 已剥尾斜杠存 '/painless'，
    '/painless' + '/?tag=api' 单段前缀）。react 包内部的
    stringifySearch（非公开导出）六行同形复刻。
  - **回归单测**（useSetHomeSearch.test.tsx 4 条）：钉「push 目标无
    双前缀 / 空载荷为 '/' / 缺省抹除 / replace 经 commitReplace 且
    location 单段前缀」——toLocation 与 parseSearchSync 走真实现，
    fake router 只给 baseUrl。
  - **部署形态验证**：VITE_BASE=/painless/ 构建 + vite preview 同 env
    挂载，浏览器实测 tag 点击 `/painless/` → `/painless/?tag=api`
    （aria-pressed 生效、无 notFound），再点取消回 `/painless/`，文章
    链接与点击穿透正常。
- **验证**：typecheck + lint:ci（0 error）+ 单测 **373/373**（31 文件，
  +4 回归）+ e2e **35/35** + build。

### 32 增补：回迁库版 useSetSearch（2026-09-12）

- **背景**：上游修复已发版——@native-router/react **1.16.1**（commit
  3c0669d）：`setSearch` 目标改 app 空间组装（`pathname.slice(baseUrl
  .length)` 剥前缀后拼 search），「toLocation 补前缀」恰好一次，绝对
  base 下无双段路径。上游自带回归测试（baseUrl '/painless'，`/?tag=a`
  翻 tag → `/painless/?tag=b`）。
- **决定**：本地 workaround 整体退役——删 `useSetHomeSearch.ts` 与其
  回归钉 `useSetHomeSearch.test.tsx`；Tags tag 点选与 Home Chip 取消
  两处消费回迁 `useSetSearch(homeSearchWriteSchema)`（签名同形：
  `(input, {replace}) => Promise<void> | void`，调用点零改动）；两处
  测试的写入口 mock 并入 `'@native-router/react'` 模块 mock 的
  `useSetSearch` 键。依赖升 `^1.16.1`。
- **验证**：typecheck（0 error）+ lint:ci（0 error）+ 单测 **393/393**
  （33 文件，-4 随 workaround 删除——该行为改由上游测试套件钉死，
  不再属本项目契约）+ 部署形态浏览器实测（/painless/ 构建 + preview：
  tag 点击 → `/painless/?tag=api` 无双前缀、无 notFound，再点取消回
  `/painless/`）。

## 33. 依赖升级：react-f0rm 1.3.0 + tools-config 0.5.0（2026-09-10）

- **背景**：手动升级 react-f0rm 1.2→1.3、tools-config 0.4→0.5、@types/node 补丁。
  两库 tarball 级 diff：react-f0rm 1.3 主入口 API 纯增量——setValue 支持
  updater、新增 setStatus/useStatus/useTransform/isFieldDirtyByPath/
  isSubmitted（FormState）/SetErrorOptions、字段规则 validate/asyncAlways/
  validateOnMount/valueAsNumber/valueAsDate、required 语义扩到空数组、
  minLength/maxLength 扩到数组；revalidateFormOnChange 保留（新增
  runFormValidate 为独立导出）。可观察行为变化集中在声明式规则路径与
  <Field> 不受控 DOM 同步（focusRef）；本工程消费面（Form/useForm/
  useIsSubmitting/useCanSubmit/isDirty/reset/setInitialValues/setServerErrors）
  零变更、自定义 validators 不走内置规则、<Field> 路径未使用——无可观察
  影响。tools-config 0.5 仅 base tsconfig 声明 noEmit: true；eslint
  type-checked 入口（projectService 定位）与其余配置零 diff。
- **决定**：
  - **代码零适配**：升级批不需要任何 src 变更。
  - **tsconfig 去重**：本地 noEmit: true 移除（0.5 base 已声明，tsc
    只做类型检查、产物由 vite 产出），注释同步 allowImportingTsExtensions
    的 noEmit 前置条件由 base 满足。
  - **体积棘轮不动**：实测 136195 B = 133.00 KB（39 文件，raw 395.61
    KB），较基线 131335 B（128.26 KB）净 +4.75 KB——升级批唯一运行时
    依赖是 react-f0rm（tools-config/@types/node 均 dev-only，不进产物）。
    同口径 esbuild A/B（当前导入集，react external，event-emitter
    打包）1.2→1.3 used 集 +701 B（9496→10197 B gzip9）。增量在 10%
    棘轮余量内（余 8.00 KB），BASELINE_BYTES 与阈值不动，脚本头注释
    同步本批实测。
  - **README 体积表同步**：forms 行重测（1.3.0、当前导入集）：used
    ~10.0 kB / full ~12.9 kB（旧 7.6/9.7 为 1.1.1 + 当时导入集）；
    对手项 react-router 最新 1.170.34（仅补丁、未重测），测量说明句
    同步。AGENTS.md react-f0rm 版本标注 1.1.x → 1.3.x。
- **验证**：typecheck + lint:ci（0 error）+ 单测 373/373（31 文件）+ build
  + 体积预算通过（133.00/141.00 KB）。

## 34. 视觉重设计：Editorial Ink 编辑部风格 + 提交按钮皮肤收敛（2026-09-10）

- **背景**：全站沿用 haze-ui 默认 token（蓝紫主色、纯白底、系统字体、6px
  圆角），实测问题：首页 feed 列 334px vs 标签侧栏 690px（主次倒挂）、
  文章标题链接浏览器默认蓝 rgb(0,0,238)、文章正文把 markdown 当纯文本渲染
  （"## " 字面量显示）、五个表单的提交按钮是原生裸按钮（#efefef 底、
  21px 高）、表单卡片通栏 1024px（输入框 1010px 宽）、字段零间距、404
  无导航 chrome 且内容贴左上角、页面无 footer 戛然而止。
- **决定**：
  - **方向**：编辑部/墨纸风（暖纸白底 + 墨色文字 + 衬线标题 + 深墨蓝
    主色 + 朱红收藏强调，克制圆角、柔和暖调阴影）。
  - **覆写机制**：新建 src/theme.css（index.tsx 在 tokens.css 之后导入），
    以「双类自连接」选择器（.haze-colors__lightTheme.haze-colors__lightTheme
    等）覆写 --haze-* 变量，组件级微调用「作用域类 + 组件类」锚定——两个
    都是顺序无关特异性方案（组件 css 由 vite 插件按模块图注入，顺序随
    导入拓扑漂移）。
  - **零 webfont**：标题衬线用系统衬线栈（Iowan/Palatino/Georgia/Noto
    Serif/Liberation Serif），不发包字体——lightweight 是模板身份，字体
    字节（可变衬线 woff2 ≈ 100KB+）违背设计原则，且体积棘轮余量只有
    8KB。权衡：Linux 桌面回退 Liberation Serif，观感略逊 macOS/Windows，
    换零字节。
  - **正文 markdown 渲染**：article.body 从 split('\n') 纯文本改为
    haze-ui MarkdownRenderer；其正则解析只转义代码块，正文注入
    dangerouslySetInnerHTML 对 API 用户生成内容构成 XSS 面——新建
    src/util/markdown.ts sanitizeMarkdown：围栏代码块整体保留（渲染器
    自行转义），非代码区原始 HTML 标签一律剥离，配套单测钉死安全契约。
  - **提交按钮**：haze-ui Button 硬编码 type='button'（类型上剥离 type），
    五个表单的裸提交按钮统一收敛为 src/components/SubmitButton.tsx
    （token 驱动主色皮肤、fullWidth 语义）；其 primarySkin 同时是
    ErrorPage 主行动链接的皮肤（单一观感定义）。
  - **错误页收敛**：Router notFound / 路由级 errorComponent / 全局
    errorHandler 三处渲染在 Layout 之外——共用 src/components/ErrorPage.tsx
    居中满屏外壳（kicker 大字衬线 + 标题 + 说明 + 操作行），不再裸 Card
    贴角。
  - **结构性修正**：Home 双栏 feed flex:1 + aside 定宽 260（实测 732/260
    取代 334/690）；表单卡片收敛 480/560/720/860（登录/设置/编辑器/文章）；
    字段纵向 gap 16px；导航 sticky + 毛玻璃 + 右簇（主题开关/账号动作）；
    页脚；卡片 hover 抬升；日期入卡（Intl 零依赖）；Core 家族补
    box-sizing: border-box（textarea 实测溢出表单 26px）。
  - **体积棘轮不动**：实测 141359 B = 138.05 KB（43 文件，raw 412.58
    KB），较上批 136195 B 净 +5.04 KB——全部为设计系统 css（theme.css
    ≈3 KB gz 进 index css）+ MarkdownRenderer 拉入 + 新组件少量逻辑。
    在 10% 棘轮余量内（余 2.95 KB），BASELINE_BYTES 与阈值不动，脚本头
    注释同步本批实测。
  - **测试适配**：Home 夹具补 createdAt（合同必填字段，日期渲染暴露的
    夹具缺口）；Tags stale 断言从「className 为空」改为「类数量 1→2」
    （布局类恒在，stale 增挂半透明类）；Layout footer 整句一个文本节点
    （品牌词不与导航品牌文本查询相撞）。
- **验证**：typecheck + lint:ci（0 error）+ 单测 378/378（32 文件）+
  build + 体积预算通过（138.05/141.00 KB）+ 浏览器实测几何回归（列宽
  732/260、卡片白底暖边、标题链接 0 个默认蓝、markdown h2 渲染、
  submit 主色 480×37、暗色主题 paper 底、404 居中、hover transform
  translateY(-2px)、textarea 与按钮右缘对齐）。

### 34 增补：hover 预览浮层锚定化（同批，2026-09-10）

- **改动**：Preview 从「视口右下角 0.2 倍缩印」改为锚定面板——钉在触发
  标题链接正下方（10px 间距），下方放不下翻到锚点上方，水平贴锚点左缘
  并向视口内夹（12px 留白）；面板 ≤560×400，内部跑「100vw 画布 +
  scale(k)」等比缩印（k = 面板宽/窗口宽），高度收进 400 超出裁掉（预览
  是「页首一瞥」）；scroll（capture，window 处捕到任何滚动容器）与
  resize 驱动重定位；入场 140ms 淡入微升（prefers-reduced-motion 关闭）。
- **三个非显然坑（实测）**：
  - **嵌套 inert 触发 Chromium 渲染进程崩溃**：外层面板与内层画布都挂
    inert 时 hover 即 renderer crash（detached frame，非 JS 异常）。
    inert 只挂外层面板一层（e2e 的 [data-testid][inert] 契约也在外层）；
    单测改钉 data-testid 断言外层。
  - **portal 目标必须留在主题作用域内**：面板皮肤全用 --haze-* 变量，
    直挂 document.body（作用域 div 之外）时变量全部解析失败——背景/边框/
    阴影透明，内容与页面文字叠印（视觉模型审查抓到的缺陷）。host 取锚点
    closest('.haze-typography__typography')（index.tsx 挂根的常驻作用域
    类）；作用域 div 无 transform/filter，fixed 不被改锚（卡片 hover 的
    transform 波及不到——面板是作用域 div 的子级而非卡片的子级）。
  - **卡片列宽破坏 e2e 的 heading 中心 hover**：加宽后 h2 中心落在行尾
    空区（334px 卡时代中心恰在标题文本上），Playwright 的
    getByRole('heading').hover() 不再触发 mouseenter。e2e 交互全部改钉
    link 角色（标题文本所在的可点面），`.first()` 去重不再需要——浮层
    aria-hidden 不进 a11y 树，同名副本无歧义。35/35 e2e 全绿。
- **验证**：typecheck + lint + 单测 378/378 + build + 预算 142089 B =
  138.76 KB（+0.7 KB 为 Preview 重写）通过 + e2e 35/35 + 浏览器实测
  （下方 10px / 翻转上方 10px / 窄视口夹紧 / 暗色皮肤变量解析）。

### 34 增补 2：预览浮层页标题静默（2026-09-11）

- **问题**：Preview 浮层挂载的是 usePrefetch 解析出的完整目标视图
  （Article 视图本体）——其 useTitle 照常执行，悬停首页文章卡片即把
  标签页标题改成 `<文章标题> · Painless`，移出才恢复。预览是装饰性
  复制品，页标题是导航层状态，两者耦合是缺陷而非特性。
- **改动**：复活 src/util/useTitle.ts（此前经 haze-ui 1.21 收敛删除的
  本地实现）为项目统一页标题入口：与 haze-ui 版同构（快照/两段 effect，
  #11 的选型理由不变），多一个 TitleWriteContext 闸门——默认 true，
  Preview 浮层以 provider value={false} 包住视图复制品，其标题写静默
  （context 经 React 树透传，portal 不截断；嵌套 provider 也只在
  浮层，正常页不感知）。12 个视图 + 2 个 NotFound 组件的 useTitle
  导入从 haze-ui 收敛回 @/util/useTitle（haze-ui 版的「库本体承担页
  标题契约」随浮层用例出现失效——库 hook 无禁用位，抑制只能放项目层）。
- **测试**：PreviewLink.test.tsx 增回归用例——悬停渲染真实 useTitle
  探针视图，document.title 悬停期间与移出后均保持入口值（修复前该
  用例即失败）；视图测试的 haze-ui mock 摘除 useTitle 真实现转接
  （页标题契约改由真 @/util/useTitle 承担，不在 mock 内）。
- **验证**：lint:ci + 单测 379/379（32 文件）通过。

## 35. 模板侧改进批：typed navigateTo + keepPrevious + saveData 守卫 + ErrorPage 焦点 + e2e 三件套（2026-09-11）

- **背景**：TanStack 对照系历轮评审（第 21/22/27 条）后仍开放的模板侧
  差距本批收口五项，另带 e2e 基建三件套；全部为模板侧改动，零库升级。
  五项分别对应：命令式导航调用点仍是运行时字符串拼接（TypedLink 第 23
  条只收口了声明式侧）、组件 query 通道的分页翻页闪回 spinner（「已渲染
  列表不闪回 spinner」哲学在 args 维度的最后一处冲突，语义全文见第 13
  条补记）、saveData 用户被照常投放投机预取、错误/404 页无焦点管理
  （SPA 视图切换不动焦点）、e2e 只有 dev-server 单一形态（第 26 条
  「dev 绿、prod 死」断裂整类风险无守门）。
- **typed navigateTo（`src/views/navigateTo.ts`）**：命令式导航的类型化
  收口，TypedLink 的命令式侧对应物。签名
  `navigateTo<P extends AppPaths>(router, path, ...args: NavigateArgs<P>): void`，
  类型设计两个非显然点：
  - **rest 条件元组判别 params 必填**：静态 pattern（`Record<never,
    never> extends RouteParams<P>` 成立）只收可选 `{search}`，参数化
    pattern 强制 `{params, search?}`——「opts 整体可省与否取决于 P」
    编码在元组长度上（可选参数无法表达这一依赖），判别式与库内
    TypedLinkMember（types.d.ts）同款；`RouteParams` 从
    @native-router/react 主桶复用。
  - **`NoInfer<RouteParams<P>>` 防联合污染**：rest 元组里的
    `RouteParams<P>` 会成为 P 的推断候选源，把 path 侧的字面量收窄
    污染成整个 AppPaths 联合（判别随之坍缩到静态臂）；NoInfer 阻断
    该推断源后 P 只从 path 字面量收窄。
  - **插值与库字节对齐**：库 link-behavior 的 interpolatePath 未作为
    公共 API 导出（exports map 封锁深路径），本地按库源码逐行为同构
    实现（`:name` 取 string、`*name` 取 string[] 以 '/' 连接、逐值
    encodeURIComponent、`\` 转义段原样保留、缺失/空值抛错）；对齐
    验证法是调用点断言「迁移后 href 与迁移前 encodeURIComponent
    手拼字节等价」（`navigateTo.test.ts` 的 Settings/Editor 落点
    两例）。同一路径「点链接」与「命令式跳转」产生同一 href。内部
    `void navigate(...).catch(() => undefined)` 吞
    NavigationCancelledError——fire-and-forget 惯用法收敛进封装，
    调用点不再各自记挂。
  - **迁移 5 处 / 保留 2 处**：Settings（`/profile/:username`）、
    Editor 两臂（`/article/:title` 与 `'/'`）、Article 删除后（`'/'`）、
    Register（`'/'`）、`_shared/useFavorite`——原拼完整 `/login?…`
    字符串的 loginRedirect 重构为 `loginRedirectSearch(location)`
    返回 query 段，编码责任显式化。刻意保留 raw navigate 两处：
    `services/auth.ts`（logoutAndNavigate / bindUnauthorizedRedirect——
    依赖方向：auth 被 views import，反向 import AppPaths 成环，服务层
    也不该认识视图层路由表）与 Login 的 sanitizeRedirect 产物（目标
    是用户控制的任意站内路径，白名单校验过，本就不是 AppPaths 的
    字面量联合成员）。测试 6 例运行时行为 + 3 枚 @ts-expect-error
    编译期反向用例（非联合成员路径 / 参数化缺 params / 静态路径塞
    params——探针函数永不执行，「缺 params」形态运行时必抛）。
- **keepPrevious / placeholder（`src/util/useQuery.ts`，语义三分支全文
  见第 13 条 2026-09-11 补记）**：`QueryHookConfig` 增 `keepPrevious?:
  boolean`（默认 false，既有场景与用例零改动），`QueryResult` 增
  `placeholder: boolean`。TanStack `placeholderData: keepPreviousData`
  的对位物。声明点开启——仅 `useProfileFeedQuery`
  （`src/services/dataloaders.ts`）：Home 分页走路由 loader 的「旧视图
  保持到新链 resolve」导航语义，组件 query 通道里 Profile feed 是唯一
  翻页闪烁面，其余场景维持「诚实重入 loading」默认。Profile feed 列
  容器挂 `aria-busy={fetching}`（`src/views/Profile/index.tsx`）：保旧
  值窗口里 AsyncSection 内建占位态不再出现，屏幕阅读器的「区域更新
  中」信号改由此承载（AsyncSection/TabPanel 均不透传 aria 属性，挂列
  容器是不加节点约束下的落点）。
- **saveData 预取守卫（`src/components/PreviewLink.tsx`）**：
  `navigator.connection.saveData === true` 时把 prefetch 置 undefined
  ——拦的是投机流量全量面：缺省 'viewport' 与调用点显式传入同样拦
  （显式传入也只是模板作者意图而非用户意图），置 undefined 后
  TypedLink 走普通链接渲染、不经 PrefetchLink（零 router.preload）。
  hover 预览不拦——显式用户意图。本地窄化类型 `ConnectionLike =
  {saveData?: boolean}`（NetworkInformation 不在 TS dom lib 保证范围，
  不引依赖）；无 connection API 的旧环境 saveData 天然 undefined 不拦
  （同 About feed 哨兵 IntersectionObserver 的特性检测降级惯例）。
  PreviewLink.test +4 用例（拦缺省 / 拦显式 / saveData=off 不拦 /
  无 API 不拦）。
- **ErrorPage 焦点管理（`src/components/ErrorPage.tsx`）**：主标题
  `tabIndex={-1}` + 挂载 effect `focus({preventScroll: true})`。SPA
  路由切换不自动移动焦点（WAI-ARIA APG 对 SPA 视图切换的建议）——
  键盘/屏幕阅读器用户到达错误/404 页时焦点还停在触发导航的旧元素上
  （往往已随旧视图卸载），对新内容零感知。preventScroll 的理由：错误
  页是整屏替换视图且标题必在首屏，让浏览器执行焦点滚动只会与 view
  transition / 滚动恢复的时序互相打架。标题从 haze-ui Title 换原生
  h1：Title 的 props 被解构丢弃 ref 与 tabIndex（TitleProps 亦无此
  二项），传了静默失效；字号字重等仍走 --haze-* token（与 Title
  level 1 产物一致），主题继续跟随。作用域刻意只 ErrorPage——错误/
  404 是「内容整体替换、无任何交互入口预告」的最强需求面，正常路由
  的焦点管理待真实诉求再议。新建 `ErrorPage.test.tsx` 3 例（挂载
  焦点落 h1 / tabIndex=-1 不进 Tab 序 / 卸载重挂焦点再次落回）。
- **e2e 基建三件套（`e2e/`）**：
  - **fixtures 抽取 `e2e/helpers.ts`（15 导出）**：smoke.spec.ts 内嵌
    的 verbatim fixture 集（用户/文章/评论/mockApi/login 等）抽为共享
    模块，prod 与 visual 两个新 spec 复用同一份网络层 mock——被测的
    是页面链路不是后端，fixture 单源避免三份漂移。smoke.spec.ts 35
    条零改动全绿即证抽取等价。
  - **prod 项目（`playwright.config.ts` webServers 数组化）**：dev
    4273 之外增 prod webServer（`pnpm build && vite preview --port
    4274`），新 `prod` 项目 testMatch 圈定 `e2e/prod.spec.ts` 3 条：
    产物渲染链路（懒加载 chunk + loader + CommentList）/ UI 登录落地
    （表单 + token 持久化 + 导航栏订阅）/ **DevTool 角标不存在**——
    import.meta.env.DEV 折叠从页面外可观察的唯一证据，此前每批手工
    grep dist 确认 dev-only 零泄漏，此处自动化替代；角标若出现即
    dev-only 代码漏进产物（体积回归 + 面板暴露给最终用户）。守的是
    第 26 条同型「dev 绿、prod 死」断裂：DEV 折叠/摇树/产物化转换
    只在构建产物里显形。chromium 项目 testIgnore 补 prod/visual 两个
    spec（默认 testMatch 会把它们收进 dev 项目——prod spec 打 4273
    全错、visual 缺快照必红）。CI 的 e2e job 跑 `test:e2e` 即
    chromium+prod 两项目（visual 未注册，天然不跑）。
  - **A11Y_TAGS 增 wcag22a/wcag22aa**：本仓锁定的 axe-core 4.13 上
    实证（读 axe.js 源 + 实测）——wcag22aa 唯一携带规则 target-size
    （WCAG 2.5.8 目标尺寸；规则默认 enabled:false，但 runOnly 按 tag
    选择不受该默认阻拦），9 个扫描态真执行且零违例；wcag22a 暂无
    任何规则携带（axe 后续补 2.2 A 级自动规则时此 tag 自动生效，
    前向保留）。升级 axe 后如 2.2 覆盖变宽，新违例按既有分流约定
    处置。
  - **视觉回归（`e2e/visual.spec.ts`）**：visual 项目仅 `VISUAL=1`
    注册（`pnpm test:visual`，cross-env），CI 默认不跑。5 张快照：
    Home 明/暗、Article 详情、Login、NotFound。稳定性口径：context
    级 reducedMotion:'reduce' 灭 View Transitions（第 14 条的 CSS
    兜底面）+ toHaveScreenshot animations:'disabled' + 每张等到真实
    内容渲染后再拍（骨架态不进快照）+ fixture 固定时间戳；暗色走
    test.use colorScheme:'dark' 命中 useAppTheme 的 matchMedia 初值
    （在任何应用 JS 之前 media query 命中，首渲染即暗色根，绕开
    toggle 的翻转过渡帧）；非 fullPage 客区快照（毒长全页对字体
    度量差更敏感）。快照平台绑定是刻意取舍：零 webfont 系统衬线栈
    （第 34 条）的字体度量随 OS/渲染后端漂移，跨机比对必然红——
    CI 跑视觉要么恒红要么恒过，都无信息量；本地门禁 + 换机
    `--update-snapshots` 重生基线（`e2e/visual.spec.ts-snapshots/`
    已入库）。复跑 ×3 稳定。
- **体积**：实测 **157162 B = 153.48 KB / 43 文件**（raw 461.57 KB；
  门禁 153.48 / 169.00 KB 通过，余量 15.52 KB），相对基线 156501 B
  净 **+661 B**——typed navigateTo（五视图共享，rollup 抽出独立 chunk
  navigateTo-*.js）+ keepPrevious 保留窗口分支 + PreviewLink saveData
  守卫 + ErrorPage 原生 h1 皮肤的运行时增量；10% 棘轮余量内，基线与
  阈值不动（脚本头注释随批同步实测）。
- **文档同步**：AGENTS.md 就地织入（Commands 增 test:e2e/test:visual、
  CI 行补 typecheck/size/e2e job、Routing 段 navigateTo 与保留 raw 的
  两处、Async data 段 keepPrevious/placeholder、Testing 段 e2e 双项目/
  wcag22/visual 本地门禁、ErrorPage 焦点与 PreviewLink saveData 各一
  句）；README「Coming from TanStack」表增 `placeholderData:
  keepPreviousData` → `keepPrevious`/`placeholder` 一行；
  `scripts/size-budget.mjs` 头注释本轮实测行更新（基线来历压缩保留）。
- **验证**：typecheck + lint:ci（0 error；收口中新代码的 7 处 lint 红
  就地修复：import-x/order ×4 与 array-type ×1 由 `eslint --fix` 收
  整，no-meaningless-void-operator / no-generated-empty-object-type
  ×2 以 disable + 理由注记保留刻意形态——编译期探针的 void 引用侧
  写、`Record<never, never>` 与库判别式逐字对齐）+ 单测 **397/397
  （34 文件）** + build + size + e2e **38/38**（chromium 35 + prod 3）
  + visual 复跑绿（5 快照零 diff）。

## 36. PreviewLink 切表形态：search 载荷编译期受检（2026-09-12）

- **背景**：TypedLink 家族的表形态（`TypedLinkProps<typeof routes>`，
  search 按目标模式 schema 的 Input 位判别）此前只用于 Home 分页与
  Article/Profile 的 ButtonLink 组合；PreviewLink 仍收
  `TypedLinkProps<AppPaths>`——调用点 search 载荷停留在宽松
  SearchInput。库侧（native-router/react 类型测试）已审计钉死表形态经
  as/prefetch/ref 组合的判别保持，模板侧跟进收口最后一个链接组件。
- **改动（`src/components/PreviewLink.tsx`）**：props 从
  `TypedLinkProps<AppPaths>` 换 `TypedLinkProps<AppRoutes>`，渲染
  `TypedLink<AppRoutes>`——to/params 判别不变（同源一张表），search
  升级为按模式 schema Input 位判别：当前唯一调用模式 /article/:title
  无 schema、保持宽松，任何后续挂 schema 的模式（含 PreviewLink 指向
  '/' 类目标）自动收紧，无需再动组件。hover/focus 预览、prefetch 缺省
  'viewport'、saveData 守卫零变化；AppPaths 联合继续服务 navigateTo/
  TypedNavLink/错误页等纯字符串场景（两者并存配方见库 README）。
- **测试**：PreviewLink.test.tsx 编译期探针更新——既有反向用例
  （运行时拼接路径）改述表形态；新增 search 判别对（正向
  HomeSearchInput 载荷 + @ts-expect-error 拼错字段），钉「判别穿透
  props 包装层——`& {visible}` 交叉不拆判别联合」。
- **验证**：typecheck + lint:ci（0 error）+ 单测 393/393（33 文件）。

## 37. CI 复绿：vitest pool vmThreads→forks（react-use-control ESM-in-CJS）（2026-09-12）

- **背景**：haze-ui 1.26→1.28 批把 react-use-control 带上 ^1.6.0 后
  CI `test (22.x)` 连续两轮全红（单测 10 文件 0 收集、SyntaxError:
  Cannot use import statement outside a module），本地 Node 24 却全绿
  ——根因两层：① react-use-control 1.6.0 的 dist 是 ESM 语法却按 CJS
  发布（无 "type": "module"、exports 无 require/import 条件）；②
  vitest `pool: 'vmThreads'` 的同线程 vm CJS 求值器没有 Node 加载器的
  模块语法探测，外部化原生加载路径（vi.mock importActual 链触发）对
  此类包直接 SyntaxError——与 Node 版本无关（Node 22/24 均复现，
  删 node_modules/.vite 优化器缓存后本地即重现 CI 红；此前本地绿是
  陈旧 optimizer 缓存掩蔽）。排查中否掉的路径：vitest 5 已删
  `server.deps.inline`（改 `deps.optimizer`，对 importActual 链无效，
  client/web 两模式皆试过）、顶层 `ssr.noExternal` 无效、pnpm
  patchedDependencies 加 "type": "module" 本是最对因修法，但 lockfile
  `patchedDependencies` 段格式 pnpm 9（`{hash, path}`）与 pnpm 11
  （`name@version: hash`）互不兼容，冻结安装双方必有一方
  ERR_PNPM_LOCKFILE_CONFIG_MISMATCH——弃。
- **改动（`vitest.config.mts`）**：`pool: 'vmThreads'` → `'forks'`。
  forks 进程内外部化 CJS 走原生 Node require（22.12+ 的 require(esm)
  自带模块语法探测），缺陷不暴露。vmThreads 的启动开销优势（~38%）
  换正确性；每文件独立 worker 的隔离语义不变（forks 隔离更强）。
- **验证**：Node 22.23.2 与 Node 24 各全量单测 393/393（33 文件，删
  缓存后）；typecheck + lint:ci 0 error；CI 三连绿（test 全步骤
  + e2e + deploy）。

## 38. #37 收口：上游 react-use-control 1.6.1 修复打包形态，vmThreads 回迁（2026-09-12）

- **背景**：#37 的 forks 回退是 workaround——根因在 react-use-control
  1.6.0 的打包缺陷（dist ESM 语法却按 CJS 发布）。上游修复：
  package.json 加 `"type": "module"`（Node 加载器层面把包归类为 ESM，
  vmThreads 的外部化加载路径不再走 vm CJS 求值器；babel.config.js 同步
  改 .cjs——babel 以 CJS 语义加载配置，type:module 下 `module.exports`
  的 .js 配置会让 rollup 构建炸），已发 1.6.1（上游 CI React 18/19
  双矩阵绿、semantic-release 发布）。
- **改动**：模板侧 react-use-control ^1.6.0 → ^1.6.1；vitest pool
  forks → vmThreads（#37 回退撤销，启动开销优势 ~38% 恢复）；
  AGENTS.md 测试段同步。
- **验证**：复现探针（vitest 5 + vmThreads + jsdom + importActual 链
  经 haze-ui 1.29 barrel）1.6.0 在 Node 22/24 皆 SyntaxError、1.6.1
  皆过；painless 删 optimizer 缓存后 Node 22.23.2 与 Node 24 全量
  393/393（33 文件）；typecheck + lint:ci 0 error。

## 39. vite-plugin-haze-ui 独立包落地：本地插件删除改依赖 npm 包（含 1.0.0→1.0.1 上游修复）（2026-09-15）

- **背景**：`vite-plugin-haze-css.mts` 文件头声明的「独立包计划」兑现——
  `vite-plugin-haze-ui` 独立发布（1.0.0，MIT，同作者），painless 改为
  依赖 npm 包。集成即发现 1.0.0 缺陷：插件 `enforce: 'pre'` 先于 vite
  内置 TS/JSX 转换看到原始源码，es-module-lexer 无法解析 JSX（点号标签/
  属性表达式等形态抛 ParseError，且宽容与否依赖语句形态——文本子件的
  简单 JSX 反而能过），`pnpm build` 在 src/index.tsx 即炸（Parse error
  58:25，`<DevTool>` 处）。
- **上游修复（vite-plugin-haze-ui 1.0.1，commit 502eff7）**：① 移除
  `enforce: 'pre'`——normal 顺序下插件到达时已是纯 ESM JS（vite 5–7 的
  vite:esbuild 按 tsconfig 的 jsx 选项、vite 8 的 oxc 编译 JSX；读 vite
  5.4.19 dist 源码确认 esbuild 侧行为）；② lexer 抛 ParseError 时降级为
  stripComments + 正则扫描（与旧项目内实现同款）并 warn——覆盖 tsconfig
  `"jsx": "preserve"` 的 vite 5–7 项目与未来 lexer 未及的新语法，降级
  模式下字符串里形似 import 的文本可能被误识别（文档化边界）；③ 上游
  测试新增三条：enforce 契约（undefined）、post-transform ESM 走 lexer
  主路径零警告、原始 JSX 触发降级（注入成功 + 警告）；release smoke 的
  enforce 断言同步。上游 26/26 测试绿（含 HAZE_UI_PATH 指向本地 haze-ui
  的真实契约冒烟），semantic-release 发布 1.0.1（push main 触发）。
- **改动（painless 侧）**：vite.config.mts 改 import
  `vite-plugin-haze-ui`（^1.0.1，devDependency）；删除
  `vite-plugin-haze-css.mts`；eslint.config.mjs 忽略清单移除该文件；
  tsconfig.json 移除 `allowImportingTsExtensions`（唯一使用理由——配置
  内 .mts 导入——随删除消失）；src/index.tsx 注释与 AGENTS.md（haze-ui
  表格行 + 新增插件行）同步。
- **验证**：typecheck + lint:ci 0 error；`pnpm build` 产出与替换前等价
  （tokens.css 先行、按需组件 css 注入、懒加载视图独立 css chunk——About/
  Login 等小 chunk 仅含本视图 Linaria 样式，共享组件 css 按模块图去重进
  入口 chunk）；体积预算通过（158.62/169.00 KB）；e2e 38/38 全绿
  （chromium 驱动 dev server + prod 驱动真实构建，覆盖两条 transform
  管线）。

## 40. haze-ui 1.29→1.30 + react-f0rm 1.4→1.5 升级评审：使用面零适配（2026-09-15）

- **背景**：随 #39 批一起安装的 haze-ui ^1.30.0（3 个 feat commit：
  ConfigProvider/brand themes/SortableTree/Menu 变体、data-slot 全库铺开/
  forced-colors/Form/Grid 改进、streaming a11y/calendar adapters/motion
  presets）与 react-f0rm ^1.5.0（ErrorSummary、useForm resetOptions、
  fieldArray focus ops、rules messages、zod、devtools subs、codemods；
  内部 AnyPath 联合去重重构 + validating mark dispose 释放修复）。
- **评审（逐项对 painless 使用面核对 1.29↔1.30 / 1.4↔1.5 的 dist 与
  上游 diff）**：全部纯增量，无破坏性变更，代码零改动。要点：
  ① data-slot 只加 DOM 属性；② forced-colors 只加 CSS；③ FormItem 新增
  layout/labelWidth/labelAlign，默认 'vertical' 渲染「精确的历史 DOM」；
  ④ Toast 新增 loading 变体与 action/title 选项，既有
  `toast(msg, {variant})` 形状不变；⑤ Button/ButtonLink 引入
  ConfigProvider 尺寸三层（prop → provider → 'md'），无 provider 时与旧
  行为字节一致；⑥ tokens.css 的 --haze-* token 集合 1.29↔1.30 零增删
  （theme.css 覆写面不受影响）；⑦ css-manifest families 245→256、
  noCss 37→48（AGENTS.md 的 157/4 为 1.22 旧数，随装更新）；⑧
  SortableTree 也经 barrel 可达 @dnd-kit 三件套，但 painless 不导入
  Sortable* 任何名字——dist 无 dnd/sortable chunk，树摇结论保持；
  ⑨ react-f0rm 公共类型面只增不改（painless 用到的 Form/useForm/
  useIsSubmitting/isDirty/reset/setInitialValues/setServerErrors/
  useCanSubmit/FormInstance 全部原样），validating mark dispose 修复是
  纯收益（cancel 漏 unmark 类缺陷消失）。
- **改动**：仅文档——AGENTS.md haze-ui 行（manifest 装数、1.30 注记）、
  react-f0rm 行（1.5 注记）、vite-plugin-haze-ui 行（enforce 表述订正）。
- **验证**：typecheck + lint:ci 0 error；vitest 393/393（33 文件，表单
  测试走真实 react-f0rm 链）；e2e 38/38（1.30/1.5 真实运行时）；build +
  体积预算通过（158.62/169.00 KB），dist 无 dnd 产物。

## 41. s200 后端起步层 + 全栈开发脚本（2026-10-05）

- **背景**：模板从纯前端 SPA 扩展为「前端 + s200 后端」全栈起步
  （方案 B：前端仍纯静态 SPA、后端独立进程，*frontend is not the
  backend* 原则不变）。s200 从 npm 安装（`^0.1.0`；fresh 发包，
  列入 `pnpm-workspace.yaml` 的 `minimumReleaseAgeExclude`）——
  本地 `../s200` 是框架源码仓，与本仓库运行无关，框架改动需上游
  发版后升级依赖版本。
- **改动**：新增 `server/`——`index.mts`（`createServerApp()`
  组合序：请求日志中间件 → API 插件 → `server/public` 静态 →
  仅当 `dist/index.html` 存在时挂 `dist` 静态带 `spa: true`
  深链回退；`api.mts` 走动态 import + `typeof import` 钉类型，
  是 bundler 无扩展名解析与 Node ESM 显式 `.mts` 扩展名两头堵
  的最小解）、`api.mts`（health/hello/echo 示范路由）、`smoke.mjs`
  （`PORT=0` 拉起真实服务打真实 HTTP，dist 有无两态断言一致）、
  `public/ok.txt`；根目录 `scripts/dev-full.mjs`（vite + 后端
  双拉起、前缀化去色输出、detached 进程组双杀）与三个
  package.json 脚本（`dev:full`/`server`/`server:smoke`）；
  `server/README.md` 按 registry 口径书写。
- **评审修复**（本批 review 发现并随批修入）：① dev-full 的 10s
  兜底定时器原在顶层武装——`unref()` 只让定时器「不维持」事件
  循环，而子进程 stdio 管道会维持，等于运行 10s 自杀并孤儿化
  两个子进程；移入 `firstExit` 武装（仅 shutdown 后生效），并
  对超时未退子进程 `SIGKILL` 升级。② 子进程被信号杀死时 exit
  事件 `code` 为 `null`，原 `?? 0` 把崩溃掩盖成成功，改
  `?? 1`。③ ANSI 去色正则 `/[[0-9;]*[A-Za-z]/` 不含 ESC 字节，
  剥离后残留孤儿转义字节且误食 `[vite]` 类方括号文本，改
  `/\x1B\[[0-9;?]*[A-Za-z]/`。（dev:full 已由 #42 的同端口
  方案取代、随批删除——本条留作 #41 时点的历史记录。）
- **验证**：`pnpm server:smoke` 13/13 绿（dist 有/无两态各跑
  一次）；SPA 回退按 s200 语义仅对 GET + `Accept: text/html`
  生效（浏览器深链刷新 OK，`*/*` 得 404 JSON 属设计内）；
  dev-full 生命周期实测：运行 >10s 监督进程仍存活（修复前
  10s 自毁）、SIGINT 后两子进程退净且端口释放、退出码沿首退
  子进程传播；typecheck（`server/*.mts` 被 tsconfig 覆盖）与
  lint:ci 通过。

## 42. 开发环境前后端同端口：s200 API 挂进 vite dev server（2026-10-05）

- **背景**：#41 落地的 `dev:full` 是双进程方案（vite :5173
  + s200 :4300）——开发要同时起两个端口、两个进程。参考
  anthology 的 `vite.config.ts`（`honoApiPlugin` 模式）改
  为 dev server 内挂：开发环境前后端同端口。
- **改动**：
  ① `server/api.mts` 新增 `createApiApp()`——仅 API 路由的
  s200 应用；独立服务 `server/index.mts` 在 `apiRoutes`
  基础上自行组合日志中间件与静态面，路由定义保持单一来源；
  ② `vite.config.mts` 新增 `s200ApiPlugin`：`configureServer`
  主体注册 `/api` 中间件（vite 8 `createServer` 先跑
  `configureServer` 钩子、再装内置管线——transform/static/
  html fallback 在其后，故 `/api` 请求不进前端管线、直达
  s200 分发），适配器语义对齐 s200/node 的 `dispatch`：
  rawHeaders 成对保留重复头、非 GET/HEAD 请求体走
  `Readable.toWeb` + `duplex: 'half'`、响应体流式回写；
  ③ 删除 `scripts/dev-full.mjs` 与 `dev:full` 脚本——同端口
  后双进程监督失去存在理由，独立后端场景由 `pnpm server`
  覆盖。
- **取舍**：
  ① `.mts` 跨文件导入沿用动态 import + `typeof import` 钉
  类型（server/index.mts 同款约束：bundler 解析不做值侧
  显式扩展名导入，Node ESM 又只认显式扩展名）；vite 打包
  配置时把 `import.meta.url` 重写为原配置文件 URL
  （`bundleConfigFile` 的 define 注入），相对解析不受配置
  束临时位置影响；
  ② API 模块随 vite 配置打包——改 API 路由重启 dev server
  生效；接受此取舍（单进程单端口、启动期即暴露导入错误，
  `configureServer` 为 async 钩子，vite await 之），放弃
  独立进程 `--watch` 的 API 热重启；
  ③ 生产无此挂载：部署形态不变（静态产物 + s200 后端，
  或任意静态托管 + s200）。
- **验证**：dev server 实测——`GET /api/health` 200 JSON、
  `GET /api/hello?name=` 及缺省值、`POST /api/echo` 流式
  请求体往返、`GET /api/nope` 404 JSON；同服 `GET /` 200
  text/html、`GET /src/views/index.tsx` 200 text/javascript
  （前端 transform/SPA 管线未受影响）；`pnpm server:smoke`
  独立路径仍 13/13 绿（dist 有/无两态）；typecheck +
  lint:ci 通过。e2e 新增 `e2e/dev-api.spec.ts`（request
  fixture 直连 dev server，chromium 项目专属收集——prod
  preview 无此挂载）钉住同端口契约，防 vite 中间件装配序
  变化类回归。

## 43. CI 复绿：typescript 7.0.2 回退 6.0.3（typescript-eslint 不支持 TS 7）（2026-12-23）

- **背景**：PR #10（Weekly Upgrade Smoke 的 `deps/weekly-upgrade`，
  分支头停在 10-19）把 typescript ^6.0.3 → ^7.0.2，12-22 合入 main
  后 CI `test (22.x)` 在 `lint:ci` 即红：`typescript-eslint does not
  support TS 7.0.`——`typescript-eslint/dist/index.js` 模块加载期硬抛，
  eslint 未跑起来（typecheck 步在 TS 7.0.2 下通过；e2e job 与 Deploy
  job 绿）。
- **定性**：无升级路径。typescript-eslint 实装 8.71.2 与 npm latest
  8.77.0 的 peer 同为 `typescript >=4.8.4 <6.1.0`，对 TS 7.0 显式硬抛
  （上游 issue #10940 追踪 TS ≥7.1 支持）；tools-config 0.5.0 的 peer
  也只到 `^5.0.0 || ^6.0.0`。typescript-eslint 经 tools-config 传递
  引入，不在本仓直接依赖里。
- **缺口**：upgrade-smoke 的四道门禁（typecheck/test/build/size）不含
  lint，TS 7 只炸 lint，四门全绿即开 PR。
- **决定**：`typescript` 回到 `^6.0.3`（6.x 线 latest 即 6.0.3）。
  lockfile 以 CI 同款 pnpm 9.15.9 重解析，diff 仅 typescript 条目：
  20 个 `@typescript/typescript-<platform>@7.0.2` 原生二进制 optional
  包移除 + `(typescript@7.0.2)` peer 后缀统一改名 `(typescript@6.0.3)`，
  其余解析零漂移。
- **移除条件**：typescript-eslint 发版 peer 含 TS 7（且 tools-config
  peer 同步放宽）后，由周期性升级冒烟升上去。在此之前每周冒烟仍会把
  typescript 顶到 latest——合并 `deps/weekly-upgrade` PR 前先看
  package.json diff 的 typescript 行。（Weekly Upgrade Smoke 自 11-02
  起 schedule run 持续 failure，与本案无关，另案。）
- **验证**：本地复刻 CI 两 job 全绿——pnpm 9.15.9
  `install --frozen-lockfile --lockfile-only` 退出 0；typecheck、
  lint:ci、vitest 33 文件 393 用例、build、size 166.74 KB / 169.00 KB；
  e2e 39 passed。
