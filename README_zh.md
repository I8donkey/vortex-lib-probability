# probability.vt — Vortex 概率分布库

> 面向 Vortex 脚本语言的单文件概率分布库：正态、泊松、指数与均匀分布。

![License](https://img.shields.io/badge/License-LGPL--3.0-blue)
![Platform](https://img.shields.io/badge/Backend-interpreter%20%2B%20vtcc-green)

---

## 特性

- ✅ **正态分布** — `normal_pdf`、`normal_cdf`（基于 Abramowitz–Stegun 的 erf 近似）
- ✅ **泊松分布** — `poisson_pmf`、`poisson_cdf`（迭代计算，避免阶乘溢出）
- ✅ **指数分布** — `exponential_pdf`、`exponential_cdf`
- ✅ **均匀分布** — `uniform_pdf`、`uniform_cdf`
- ✅ **类型化异常** — 非正的尺度参数与倒置区间抛出 `ValueError`
- ✅ **单文件** — 无需构建，`import probability;` 即可使用

---

## 快速开始

`probability.vt` 是一个**单文件模块**：把 `src/main.vt` 复制到你的工程中并命名为 `probability.vt`：

```
my_project/
    main.vt
    probability.vt
```

```vt
import probability;

print(probability.normal_pdf(0.0, 0.0, 1.0));    # 0.398942280401433
print(probability.normal_cdf(1.96, 0.0, 1.0));   # 0.975002173891776
print(probability.poisson_pmf(3, 2.5));          # 0.213763017249736
print(probability.exponential_cdf(1.0, 2.0));    # 0.864664716763387
print(probability.uniform_cdf(0.5, 0.0, 1.0));   # 0.5
```

---

## API 参考

### 正态分布

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `normal_pdf(x, mu, sigma)` | `double` | `N(mu, sigma²)` 的密度；`sigma > 0` |
| `normal_cdf(x, mu, sigma)` | `double` | 累积概率；`sigma > 0` |

```vt
print(probability.normal_pdf(0.0, 0.0, 1.0));    # 0.398942280401433
print(probability.normal_cdf(0.0, 0.0, 1.0));    # 0.5000000005
print(probability.normal_cdf(1.0, 0.0, 2.0));    # 0.691462462723994
```

### 泊松分布

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `poisson_pmf(k, lam)` | `double` | `k >= 0` 时的 `P(X = k)`；`lam >= 0` |
| `poisson_cdf(k, lam)` | `double` | `P(X <= k)` |

```vt
print(probability.poisson_pmf(3, 2.5));   # 0.213763017249736
print(probability.poisson_cdf(3, 2.5));   # 0.757576133133066
print(probability.poisson_pmf(0, 0.0));   # 1
```

### 指数分布

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `exponential_pdf(x, rate)` | `double` | `x >= 0` 时 `rate * exp(-rate * x)`，否则 `0`；`rate > 0` |
| `exponential_cdf(x, rate)` | `double` | `x >= 0` 时 `1 - exp(-rate * x)`，否则 `0` |

```vt
print(probability.exponential_pdf(1.0, 2.0));   # 0.270670566473225
print(probability.exponential_cdf(1.0, 2.0));   # 0.864664716763387
```

### 均匀分布

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `uniform_pdf(x, a, b)` | `double` | `[a, b]` 内为 `1 / (b - a)`，否则 `0`；`a < b` |
| `uniform_cdf(x, a, b)` | `double` | 截断后的 `(x - a) / (b - a)` |

```vt
print(probability.uniform_pdf(0.5, 0.0, 1.0));   # 1
print(probability.uniform_cdf(0.5, 0.0, 1.0));   # 0.5
print(probability.uniform_cdf(-1.0, 0.0, 1.0));  # 0
```

### 辅助函数

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `erf(x)` | `double` | 误差函数近似（最大误差约 `1e-7`） |

### 异常

| 场景 | 抛出 |
| --- | --- |
| `normal_pdf` / `normal_cdf` 且 `sigma <= 0` | `ValueError("Probability: sigma must be positive")` |
| `poisson_pmf` / `poisson_cdf` 且 `lam < 0` | `ValueError("Probability: lambda must be non-negative")` |
| `exponential_pdf` / `exponential_cdf` 且 `rate <= 0` | `ValueError("Probability: rate must be positive")` |
| `uniform_pdf` / `uniform_cdf` 且 `b <= a` | `ValueError("Probability: uniform requires a < b")` |

它们都是类型化异常，可用 `catch (ValueError e)` 精确捕获。

---

## 示例

### 标准正态分位点

```vt
import probability;

print(probability.normal_cdf(-1.96, 0.0, 1.0));   # 0.0249978261082239
print(probability.normal_cdf(0.0, 0.0, 1.0));     # 0.5000000005
print(probability.normal_cdf(1.96, 0.0, 1.0));    # 0.975002173891776
```

### 泊松到达

```vt
import probability;

# 每个区间平均到达 2.5 次
for (k in [0, 1, 2, 3, 4, 5]) {
    print(k, probability.poisson_pmf(k, 2.5));
}
```

### 指数等待时间

```vt
import probability;

# 平均等待时间 0.4（速率 2.5）
print(probability.exponential_cdf(0.4, 2.5));   # 0.632120558828558
```

### 异常处理

```vt
import probability;

try {
    probability.normal_pdf(0.0, 0.0, 0.0);
} catch (ValueError e) {
    print("caught:", e);        # caught: Probability: sigma must be positive
}

try {
    probability.uniform_pdf(0.5, 1.0, 1.0);
} catch (ValueError e) {
    print("caught:", e);        # caught: Probability: uniform requires a < b
}
```

---

## 设计说明

### 数值方法

- `normal_cdf` 使用 Abramowitz–Stegun 7.1.26 的 `erf` 有理近似，精度约 `1e-7`；因此 `normal_cdf(0, 0, 1)` 返回 `0.5000000005` 而非精确的 `0.5`。
- `poisson_pmf` 迭代计算（`term *= lam / i`），不显式构造 `k!`，中等规模的 `k` 不会阶乘溢出。
- `poisson_cdf` 从 `0` 到 `k` 累加 PMF，复杂度 `O(k)`。
- 指数与均匀函数在支撑集之外截断为 `0` / `1`。

### 定义域

- 泊松：`k < 0` 返回 `0.0`；`lam == 0` 时 `P(0) = 1`，其余为 `0`。
- 指数：`x < 0` 返回 `0.0`。
- 均匀：`[a, b]` 之外，PDF 返回 `0.0`，CDF 返回 `0.0` / `1.0`。

### 依赖

仅依赖内置 `math` 模块（`exp`、`sqrt`、`pi`）。没有外部 DLL，也没有构建步骤。

---

## 许可证

GNU Lesser General Public License v3.0 — 见 [LICENSE](LICENSE)。

---

## 贡献

欢迎提交 Issue 与 PR。提交时请：

1. 保持 `src/main.vt` 为**单文件**
2. 提交前用 `vortex` 解释器验证行为
3. 保持现有函数签名稳定（属于公共 API）

---

## 另见

- [Vortex 主仓库](https://www.github.com/i8doney/vortex)
- [Vortex 语言参考](https://www.github.com/i8doney/vortex/blob/main/README.md#language-reference)
- [Vortex 使用指南](https://www.github.com/i8doney/vortex/blob/main/USAGE.md)
- [vortex-libs 库仓库](https://www.github.com/i8donkey/vortex-libs)
