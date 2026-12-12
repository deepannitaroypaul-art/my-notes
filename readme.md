# Calculus Practice Notes

Personal study notes covering basic limits, derivatives, and integration practice problems.

## 1. Limits
**Problem:** Evaluate $\lim_{x \to 2} \frac{x^2 - 4}{x - 2}$

**Steps:**
- Factor the numerator: $x^2 - 4 = (x - 2)(x + 2)$
- Cancel the common $(x - 2)$ term: $\lim_{x \to 2} (x + 2)$
- Substitute $x = 2$: $2 + 2 = 4$

**Answer:** `4`

---

## 2. Derivatives (Power & Chain Rule)
**Problem:** Find $\frac{dy}{dx}$ for $y = (3x^2 + 5)^4$

**Steps:**
- Apply the chain rule: $\frac{dy}{dx} = 4(3x^2 + 5)^3 \cdot \frac{d}{dx}(3x^2 + 5)$
- Differentiate the inner expression: $\frac{d}{dx}(3x^2 + 5) = 6x$
- Multiply the terms together: $24x(3x^2 + 5)^3$

**Answer:** $24x(3x^2 + 5)^3$

---

## 3. Definite Integration
**Problem:** Evaluate $\int_{0}^{3} (2x + 1)\,dx$

**Steps:**
- Find the antiderivative: $x^2 + x$
- Evaluate at the upper limit ($x = 3$): $3^2 + 3 = 12$
- Evaluate at the lower limit ($x = 0$): $0^2 + 0 = 0$
- Subtract: $12 - 0 = 12$

**Answer:** `12`
