# Implicit Differentiation

**Syllabus:** 9758 — 5.1 Differentiation

**Status:** Done (started and completed 11 Nov 2026)

**Sources:** RI JC H2 Mathematics — Chapter 6A (lecture notes), Tutorial C6A

---

## 1. Notes

My handwritten notes: [implicit-notes.png](implicit-notes.png)

### Contents
- Definition and explanation
- Differentiation using the chain rule
- Rearranging to obtain dy/dx
- Derivation of the inverse trigonometric derivatives, as well as further trigonometric derivatives (cot x, cosec x and sec x)

### Key Ideas
- Implicit differentiation is used when an equation cannot easily be expressed in the form $y = f(x)$. For example, $y^3 - x + y = 0$.
- Differentiate both sides of the equation with respect to $x$.
- Terms in $x$ are differentiated as normal. Terms in $y$ follow the same rules but also undergo the chain rule:

$$\frac{d}{dx}\big(g(y)\big) = g'(y)\,\frac{dy}{dx}$$

- Collect the $\frac{dy}{dx}$ terms on one side, then factorise to isolate $\frac{dy}{dx}$.

### Standard Derivatives

| $y$ | $\frac{dy}{dx}$ | Notes |
|---|---|---|
| $e^x$ | $e^x$ | Secondary school |
| $\ln x$ | $\frac{1}{x}$ | Secondary school |
| $\sin x$ | $\cos x$ | Secondary school |
| $\cos x$ | $-\sin x$ | Secondary school |
| $\tan x$ | $\sec^2 x$ | Secondary school |
| $\cot x$ | $-\csc^2 x$ | JC, trigonometric |
| $\sec x$ | $\sec x \tan x$ | JC, trigonometric |
| $\csc x$ | $-\csc x \cot x$ | JC, trigonometric |
| $\sin^{-1} x$ | $\frac{1}{\sqrt{1-x^2}}$ | JC, inverse trigonometric, $\lvert x \rvert < 1$ |
| $\cos^{-1} x$ | $-\frac{1}{\sqrt{1-x^2}}$ | JC, inverse trigonometric, $\lvert x \rvert < 1$ |
| $\tan^{-1} x$ | $\frac{1}{1+x^2}$ | JC, inverse trigonometric, $x \in \mathbb{R}$ |

### Worked Example

$y^3 - x + y = 0$

$$3y^2\frac{dy}{dx} - 1 + \frac{dy}{dx} = 0 \quad\Rightarrow\quad \frac{dy}{dx}\left(3y^2 + 1\right) = 1 \quad\Rightarrow\quad \frac{dy}{dx} = \frac{1}{3y^2+1}$$

---

## 2. Practice

My handwritten solutions: [Questions (a)–(e)](implicit-practice-q1-5.png) · [Questions (f)–(h)](implicit-practice-q6-8.png)

| Question | Source | Answer | Result |
|---|---|---|---|
| (a) $x^2 - xy + y^2 = 4$ | Lecture notes | $\frac{y-2x}{2y-x}$ | ✓ |
| (b) $x\cos y = 3y^2$ | Lecture notes | $\frac{\cos y}{x\sin y + 6y}$ | ✓ |
| (c) $\ln(x+y) = 2\cos^2 y$ | Lecture notes | $\frac{1}{-4(x+y)\sin y\cos y - 1}$ | ✓ |
| (d) $y = x^x$ | Lecture notes | $x^x(1 + \ln x)$ | ✓ |
| (e) Derive $\frac{d}{dx}\sin^{-1}x$ | Lecture notes | $\frac{1}{\sqrt{1-x^2}}$ | ✓ |
| (f) $x + y + \sin y = 2$ | Tutorial C6A | $-\frac{1}{\cos y + 1}$ | ✓ |
| (g) $y = \sin\left((x+y)^2\right)$ | Tutorial C6A | $\frac{-\cos\left((x+y)^2\right)(2x+2y)}{\cos\left((x+y)^2\right)(2x+2y) - 1}$ | ✓ |
| (h) $\sin x\cos y = \frac{1}{2}$ | Tutorial C6A | $\cot x\cot y$ | ✓ |

**Score:** 8/8

### Work Completed
- Completed all five questions from the lecture notes. 5/5
- Completed the implicit differentiation tutorial questions. 3/3
- Practised polynomial, trigonometric, logarithmic and exponential expressions.
- Derived the derivative of inverse sine using implicit differentiation.

### Corrections and Clarifications
- **Notes, "Implicit Differentiation" section, first line:** "an equation y = x cannot be expressed" should read "an equation cannot be expressed in the form y = f(x)".
- **Question (c), lines 4 to 6:** I wrote "(x+y) − 4 sin y cos y dy/dx" where I meant the product (x+y) × (−4 sin y cos y dy/dx). The final answer is unaffected. This simplifies further to $-\frac{1}{1 + 2(x+y)\sin 2y}$.
- **Question (d):** $y = x^x$ is only defined here for $x > 0$, which is needed to take $\ln$ of both sides.
- **Question (e):** a cleaner reason for taking the positive root: the range of $\sin^{-1}x$ is $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$, so $\cos y \ge 0$.

---

## 3. Reflection

Implicit differentiation is a relatively comfortable topic. I have developed an understanding of applying the chain rule to equations involving both $x$ and $y$, as well as rearranging expressions to obtain dy/dx.

Some questions required more involved algebraic manipulation, but I was able to complete the exercises.

## Next Steps
- Tangents and normals to curves defined implicitly (part of 5.1 Applications).
