# Parametric Differentiation

**Syllabus:** 9758 — 5.1 Differentiation

**Status:** Done (started and completed 11 Nov 2026)

**Sources:** RI JC H2 Mathematics — Chapter 6A (lecture notes), Tutorial C6A

---

## 1. Notes

My handwritten notes: [parametric-notes.png](parametric-notes.png)

### Contents
- Parametric equations
- Differentiating x and y with respect to a parameter
- Finding dy/dx using parametric differentiation
- Applying the chain rule
- Conditions for parametric differentiation

### Key Ideas
- **Parametric equations** involve a third variable (often $t$), called a parameter. The coordinates of a point $(x, y)$ are expressed in terms of this independent variable: $x = f(t)$, $y = g(t)$, $t \in \mathbb{R}$.
- **Cartesian equations** relate $x$ and $y$ directly, with no parameter.
- **Why use parametric equations?** They track time and motion. A Cartesian equation tells you a baseball travelled in a parabolic arc; parametric equations tell you exactly where the baseball is at any time $t$. In the same way, a Cartesian equation shows a circle, but parametric equations show a point moving around it.

### Key Formula

$$\frac{dy}{dx} = \frac{dy}{dt} \times \frac{dt}{dx} = \frac{dy/dt}{dx/dt}, \qquad \text{provided } \frac{dx}{dt} \neq 0$$

### Worked Example

$x = t$, $y = 1 + t - 5t^2$ are parametric equations. Substituting $x = t$ eliminates the parameter, giving the Cartesian equation $y = 1 + x - 5x^2$.

---

## 2. Practice

My handwritten solutions: [Questions (a)–(d)](parametric-practice-q1-4.png) · [Questions (e)–(f)](parametric-practice-q5-6.png)

| Question | Source | Answer | Result |
|---|---|---|---|
| (a) $x = \frac{1}{1+t},\ y = \frac{t^2}{1+t}$ | Lecture notes | $-t^2 - 2t$ | ✓ |
| (b) $x = \sin 2\theta,\ y = \cos 4\theta$ | Lecture notes | $-4\sin 2\theta$ | ✓ |
| (c) $x = \ln t,\ y = \sin^{-1} t$ | Lecture notes | $\frac{t}{\sqrt{1-t^2}}$ | ✓ |
| (d) $x = a(\theta - \sin\theta),\ y = b(1 - \cos\theta)$ | Lecture notes | $\frac{b\sin\theta}{a(1-\cos\theta)}$ | ✓ |
| (e) $x = \frac{2-3t}{1+t},\ y = \frac{3+2t}{1+t}$ | Tutorial C6A | $\frac{1}{5}$ | ✓ |
| (f) $x = \frac{1}{2}(e^t - e^{-t}),\ y = \frac{1}{2}(e^t + e^{-t})$ | Tutorial C6A | $\frac{e^t - e^{-t}}{e^t + e^{-t}}$ | ✓ |

**Score:** 6/6

### Work Completed
- Completed all four questions from the lecture notes. 4/4
- Completed both parametric differentiation questions from Tutorial C6A. 2/2
- Practised differentiating polynomial, trigonometric, logarithmic and exponential parametric equations.
- Applied the chain rule and quotient rule to find dy/dx.
- Practised simplifying derivatives using algebraic and trigonometric identities.

### Corrections and Clarifications
- **Notes:** the condition $\frac{dx}{dt} \neq 0$ is not written in my handwritten notes. It is now included in the key formula above.
- **Question (b):** cancelling $\cos 2\theta$ requires $\cos 2\theta \neq 0$.
- **Question (c):** valid for $0 < t < 1$ ($\ln t$ needs $t > 0$, and $\sin^{-1} t$ needs $\lvert t \rvert < 1$ for the derivative).
- **Question (d):** this can be simplified further to $\frac{b}{a}\cot\frac{\theta}{2}$ using half-angle identities.

---

## 3. Reflection

Parametric differentiation is relatively straightforward conceptually, once the relationship between dy/dx, dy/dt and dx/dt is understood.

However, the questions tend to involve more steps and algebraic manipulation than implicit differentiation. This makes it easier to overlook a differentiation step, lose a factor or make a mistake during simplification.

Overall, I found the topic manageable, with the main challenge being accuracy and keeping track of the multiple steps involved.

## Next Steps
- Tangents and normals to curves defined parametrically (part of 5.1 Applications).
