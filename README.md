# probability.vt — Vortex Probability Distributions Library

> A single-file probability distributions library for the Vortex scripting language: normal, Poisson, exponential, and uniform distributions.

![License](https://img.shields.io/badge/License-LGPL--3.0-blue)
![Platform](https://img.shields.io/badge/Backend-interpreter%20%2B%20vtcc-green)

---

## Features

- ✅ **Normal** — `normal_pdf`, `normal_cdf` (via the Abramowitz–Stegun erf approximation)
- ✅ **Poisson** — `poisson_pmf`, `poisson_cdf` (iterative, no factorial overflow for the PMF)
- ✅ **Exponential** — `exponential_pdf`, `exponential_cdf`
- ✅ **Uniform** — `uniform_pdf`, `uniform_cdf`
- ✅ **Typed exceptions** — non-positive scale parameters and inverted bounds raise `ValueError`
- ✅ **Single file** — no build step required; just `import probability;`

---

## Quick Start

`probability.vt` is a **single-file module**; copy `src/main.vt` into your project as `probability.vt`:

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

## API Reference

### Normal Distribution

| Function | Returns | Description |
| --- | --- | --- |
| `normal_pdf(x, mu, sigma)` | `double` | Density of `N(mu, sigma²)`; `sigma > 0` |
| `normal_cdf(x, mu, sigma)` | `double` | Cumulative probability; `sigma > 0` |

```vt
print(probability.normal_pdf(0.0, 0.0, 1.0));    # 0.398942280401433
print(probability.normal_cdf(0.0, 0.0, 1.0));    # 0.5000000005
print(probability.normal_cdf(1.0, 0.0, 2.0));    # 0.691462462723994
```

### Poisson Distribution

| Function | Returns | Description |
| --- | --- | --- |
| `poisson_pmf(k, lam)` | `double` | `P(X = k)` for `k >= 0`; `lam >= 0` |
| `poisson_cdf(k, lam)` | `double` | `P(X <= k)` |

```vt
print(probability.poisson_pmf(3, 2.5));   # 0.213763017249736
print(probability.poisson_cdf(3, 2.5));   # 0.757576133133066
print(probability.poisson_pmf(0, 0.0));   # 1
```

### Exponential Distribution

| Function | Returns | Description |
| --- | --- | --- |
| `exponential_pdf(x, rate)` | `double` | `rate * exp(-rate * x)` for `x >= 0`, else `0`; `rate > 0` |
| `exponential_cdf(x, rate)` | `double` | `1 - exp(-rate * x)` for `x >= 0`, else `0` |

```vt
print(probability.exponential_pdf(1.0, 2.0));   # 0.270670566473225
print(probability.exponential_cdf(1.0, 2.0));   # 0.864664716763387
```

### Uniform Distribution

| Function | Returns | Description |
| --- | --- | --- |
| `uniform_pdf(x, a, b)` | `double` | `1 / (b - a)` inside `[a, b]`, else `0`; `a < b` |
| `uniform_cdf(x, a, b)` | `double` | Clamped `(x - a) / (b - a)` |

```vt
print(probability.uniform_pdf(0.5, 0.0, 1.0));   # 1
print(probability.uniform_cdf(0.5, 0.0, 1.0));   # 0.5
print(probability.uniform_cdf(-1.0, 0.0, 1.0));  # 0
```

### Helper

| Function | Returns | Description |
| --- | --- | --- |
| `erf(x)` | `double` | Error function approximation (max error ~`1e-7`) |

### Exceptions

| Scenario | Thrown |
| --- | --- |
| `normal_pdf` / `normal_cdf` with `sigma <= 0` | `ValueError("Probability: sigma must be positive")` |
| `poisson_pmf` / `poisson_cdf` with `lam < 0` | `ValueError("Probability: lambda must be non-negative")` |
| `exponential_pdf` / `exponential_cdf` with `rate <= 0` | `ValueError("Probability: rate must be positive")` |
| `uniform_pdf` / `uniform_cdf` with `b <= a` | `ValueError("Probability: uniform requires a < b")` |

All are typed exceptions and can be filtered with `catch (ValueError e)`.

---

## Examples

### Standard Normal Percentiles

```vt
import probability;

print(probability.normal_cdf(-1.96, 0.0, 1.0));   # 0.0249978261082239
print(probability.normal_cdf(0.0, 0.0, 1.0));     # 0.5000000005
print(probability.normal_cdf(1.96, 0.0, 1.0));    # 0.975002173891776
```

### Poisson Queue

```vt
import probability;

# Average 2.5 arrivals per interval
for (k in [0, 1, 2, 3, 4, 5]) {
    print(k, probability.poisson_pmf(k, 2.5));
}
```

### Exponential Waiting Time

```vt
import probability;

# Mean waiting time 0.4 (rate 2.5)
print(probability.exponential_cdf(0.4, 2.5));   # 0.632120558828558
```

### Error Handling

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

## Design Notes

### Numerical Method

- `normal_cdf` uses the Abramowitz–Stegun 7.1.26 rational approximation of `erf`, accurate to about `1e-7`. Consequently `normal_cdf(0, 0, 1)` returns `0.5000000005` rather than exactly `0.5`.
- `poisson_pmf` builds the term iteratively (`term *= lam / i`), so it does not form `k!` explicitly and avoids factorial overflow for moderately large `k`.
- `poisson_cdf` sums the PMF from `0` to `k`; complexity is `O(k)`.
- Exponential and uniform functions clamp to `0` / `1` outside their supports.

### Domains

- Poisson: `k < 0` returns `0.0`; `lam == 0` gives `P(0) = 1` and `0` elsewhere.
- Exponential: `x < 0` returns `0.0`.
- Uniform: values outside `[a, b]` give `0.0` (PDF) or `0.0` / `1.0` (CDF).

### Dependencies

Depends only on the built-in `math` module (`exp`, `sqrt`, `pi`). No external DLLs and no build step.

---

## License

GNU Lesser General Public License v3.0 — see [LICENSE](LICENSE).

---

## Contributing

Issues and PRs are welcome. When submitting, please:

1. Keep `src/main.vt` as a **single file**
2. Verify behaviour with the `vortex` interpreter before opening a PR
3. Keep existing function signatures stable — they are part of the public API

---

## See Also

- [Vortex main repository](https://www.github.com/i8doney/vortex)
- [Vortex language reference](https://www.github.com/i8doney/vortex/blob/main/README.md#language-reference)
- [Vortex usage guide](https://www.github.com/i8doney/vortex/blob/main/USAGE.md)
- [vortex-libs library repository](https://www.github.com/i8donkey/vortex-libs)
