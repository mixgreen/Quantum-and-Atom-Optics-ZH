# 《量子与原子光学》(Daniel A. Steck) 术语与排版修订规范

所有章节修订必须严格遵循以下译名、英文保留策略与 LaTeX 排版规范。

## 1. 英文名称与专有名词保留原则
在保持中文学术行文自然流畅的前提下，**量子光学、原子物理、随机过程及数值计算中通行直接使用英文的名称、人名复合术语与缩写，一律直接使用英文**（中英文之间留半角空格，如 `Jaynes–Cummings 模型`）：

### 1.1 直接保留英文的人名复合术语/模型/效应
- `Jaynes–Cummings` 模型 / 哈密顿量（替代“杰恩斯–卡明斯”）
- `Rabi` 频率 / `Rabi` 振荡 / 广义 `Rabi` 频率 / 真空 `Rabi` 分裂 / 真空 `Rabi` 双峰（替代“拉比”）
- `Bloch` 球 / 光学 `Bloch` 方程 / `Bloch–Siegert` 频移 / `Maxwell–Bloch` 方程（替代“布洛赫 / 布洛赫–西格特 / 麦克斯韦–布洛赫”）
- `AC Stark` 频移 / `Stark` 效应（替代“交流斯塔克 / 斯塔克”）
- `Zeeman` 频移 / `Zeeman` 效应（替代“塞曼”）
- `Autler–Townes` 分裂（替代“奥特勒–汤斯”）
- `Mollow` 三重峰 / `Mollow` 边带（替代“莫洛”）
- `Lorentz` 模型 / `Lorentz` 线型（替代“洛伦兹”）
- `Lorenz` 模型 / `Lorenz` 方程（替代“洛伦兹”混沌模型）
- `Landau–Zener` 交叉 / 隧穿（替代“朗道–齐纳”）
- `Stückelberg` 角（替代“斯蒂克尔伯格 / 斯图克尔伯格”）
- `Fabry–Pérot` 腔（替代“法布里–珀罗”）
- `Purcell` 效应（替代“珀塞尔”）
- `Lamb` 凹陷（替代“兰姆凹陷”）
- `Sisyphus` 冷却（替代“西西弗斯冷却”）
- `Clebsch–Gordan` 系数（替代“克莱布施–戈登”）
- `Wigner` 3-j / 6-j 符号、`Wigner–Eckart` 定理（替代“维格纳 / 维格纳–埃卡特”）
- `Casimir` 效应 / `Casimir–Polder` 力 / 势（替代“卡西米尔 / 卡西米尔–波尔德”）
- `Lindblad` 形式 / 算符 / 主方程（替代“林德布拉德”）
- `Itô` 微积分 / `Stratonovich` 微积分（替代“伊藤 / 斯特拉托诺维奇”）
- `Wiener` 过程 / `Wiener–Khinchin` 定理（替代“维纳 / 维纳–辛钦”）
- `Fokker–Planck` 方程（替代“福克–普朗克”）
- `Langevin` 方程（替代“朗之万”）
- `Feynman–Kac` 公式（替代“费曼–卡茨”）
- `Ornstein–Uhlenbeck` 过程（替代“奥恩斯坦–乌伦贝克”）
- `Black–Scholes` 模型（替代“布莱克–斯科尔斯”）
- `Faddeev–Popov` 方法（替代“法捷耶夫–波波夫”）
- `Malliavin` 导数（替代“马利亚万”）
- `Bessel` 过程、`Poisson` 分布/过程、`Weber` 方程、`Milstein` 方法、`Euler` 方法、`Runge–Kutta` 方法

### 1.2 直接保留英文的物理/计算术语与缩写
- `cavity QED`（替代“腔量子电动力学 / 腔 QED”）
- `qubit`（替代“量子比特”）
- `optical molasses`（替代“光学黏团”）
- `STIRAP`（首次可注“受激拉曼绝热布居转移（STIRAP）”，后文统一用 `STIRAP`）
- `EIT`（首次可注“电磁感应透明（EIT）”，后文统一用 `EIT`）
- `RWA`（首次可注“旋波近似（RWA）”，后文可用 `RWA`）
- `MOT`（首次可注“磁光阱（MOT）”，后文用 `MOT`）
- `SDE`（随机微分方程）、`ODE`、`FFT`、`FWHM`
- 计算机体系结构术语（第 23–27 章）：`cache` / `cache line` / `cache thrashing`、`pipeline`、`flop`、`padding`、`mantissa` 等在合适语境下优先保留英文或简明中文+英文。

### 1.3 保留通行中文译名的基础术语
- 哈密顿量、拉格朗日量、薛定谔方程、海森堡绘景、狄拉克符号、泡利算符/矩阵、爱因斯坦 $A/B$ 系数、高斯分布/光束、傅里叶变换、拉普拉斯变换、格林函数、玻尔、普朗克、费米、玻色。
- **核心区分**：
  - `population`：作概率 $P \in [0,1]$ 或密度矩阵对角元时译作**布居**或**布居概率**，避免误用“布居数”。
  - `polarizability` ($\alpha$) 译作**极化率**，`susceptibility` ($\chi$) 译作**电极化率**，首次出现保留英文区分。
  - `Two-Level Atom`：二能级原子；`Three-Level Atom`：三能级原子；`Dressed state`：缀饰态；`Bare state`：裸态；`Dark state / Bright state`：暗态 / 亮态；`Detuning`：失谐；`Coherence`：相干性 / 相干项；`Spontaneous emission`：自发辐射；`Stimulated emission`：受激辐射；`Dipole force`：偶极力；`Scattering force / Radiation pressure`：散射力 / 光压；`Hyperfine / Fine structure`：超精细 / 精细结构；`Resolvent operator`：预解算符；`Photodetection`：光电探测；`Homodyne / Heterodyne detection`：零差探测 / 外差探测；`Path integral`：路径积分；`Split-operator method`：分裂算符法；`Quantum jump / trajectory`：量子跃迁 / 量子轨迹；`Stochastic Schrödinger equation (SSE)`：随机薛定谔方程。

## 2. 语句措辞优化规范
- **消除翻译腔**：拆解过长的“……的……的……”前置定语，减少“之”“是非常方便的”“需要注意的是”“因此，这个问题我们之前已经求解过了”等欧式冗余表达。
- **忠实准确**：保留原文的物理限定条件、近似适用范围、符号约定和推断强度，不改变数学公式与物理含义。

## 3. LaTeX 排版统一规范
1. **连字符统一**：中文及中英文混排中的范围/并列短横线统一使用 Unicode en-dash `–`（例如 `原子–场相互作用`、`Jaynes–Cummings`、`Bloch–Siegert`），不要在正文中混用 `--`。
2. **引号统一**：中文正文中的引号一律使用中文全角引号 `“...”`，将混用的英文 LaTeX 引号 `` ``...'' `` 替换为 `“...”`（脚注中英文论文标题除外，英文标题可保留 `` ``...'' ``）。
3. **微分符号统一**：数学公式中的微分算符统一使用 `\dd`（`main.tex` 已定义），将 `\mathrm{d}` 替换为 `\dd`。
4. **语法安全**：仅使用 `main.tex` 中已加载的宏包与自定义宏；保留所有原有 `\label` 与 `\ref`/`\eqref`；确保括号匹配、数学环境完整、特殊字符转义正确。
