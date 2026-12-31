---
title: Soluzioni del test
source: content/G3-curves-and-surfaces/99-back/01-g3-answers.md
source_hash: "6e092a58"
translator: agent
reviewed_by: ""
---

## Sei pronto?

Queste sono le soluzioni della @sec:g3-are-you-ready all'inizio del libro. Dopo ogni soluzione, tra parentesi trovi la sezione di N2, A1 o A2 che spiega l'argomento. Se hai sbagliato una domanda, leggi quella sezione e poi rifai la domanda.

1. La velocità è $\boldsymbol{\gamma}'(t) = (e^t(\cos t - \sin t), e^t(\sin t + \cos t), e^t)$. I quadrati delle prime due componenti danno somma $2e^{2t}$, quindi $\lVert \boldsymbol{\gamma}'(t) \rVert^2 = 3e^{2t}$ e la velocità scalare è $\sqrt{3}\, e^t$. La lunghezza è $\int_0^1 \sqrt{3}\, e^t \, dt = \sqrt{3}(e - 1)$. (N2, Sezione 3.2.)
2. La velocità scalare è $\lVert (-\sin t, \cos t, 1) \rVert = \sqrt{2}$, quindi $s = \sqrt{2}\, t$ e $\boldsymbol{\beta}(s) = (\cos(s/\sqrt{2}), \sin(s/\sqrt{2}), s/\sqrt{2})$. Allora $\boldsymbol{\beta}''(s) = -\tfrac{1}{2}(\cos(s/\sqrt{2}), \sin(s/\sqrt{2}), 0)$, quindi $\kappa = 1/2$ e $\mathbf{N} = -(\cos(s/\sqrt{2}), \sin(s/\sqrt{2}), 0)$. La binormale è $\mathbf{B} = \mathbf{T} \times \mathbf{N} = \tfrac{1}{\sqrt{2}}(\sin(s/\sqrt{2}), -\cos(s/\sqrt{2}), 1)$, e $\mathbf{B}' = \tfrac{1}{2}(\cos(s/\sqrt{2}), \sin(s/\sqrt{2}), 0) = -\tfrac{1}{2}\mathbf{N}$. Con il segno di N2, $\mathbf{B}' = -\tau\mathbf{N}$, quindi $\tau = 1/2$. (N2, Sezioni 3.3-3.5.)
3. $\mathbf{T}' = \kappa\mathbf{N}$, $\mathbf{N}' = -\kappa\mathbf{T} + \tau\mathbf{B}$ e $\mathbf{B}' = -\tau\mathbf{N}$. La terza equazione dice che $\mathbf{B}'$ è un multiplo di $\mathbf{N}$. Per vederlo dal triedro, deriviamo $\mathbf{B} \cdot \mathbf{B} = 1$ e otteniamo $\mathbf{B}' \cdot \mathbf{B} = 0$, e deriviamo $\mathbf{B} \cdot \mathbf{T} = 0$ e otteniamo $\mathbf{B}' \cdot \mathbf{T} = -\mathbf{B} \cdot \kappa\mathbf{N} = 0$. Quindi $\mathbf{B}'$ non ha componente lungo $\mathbf{T}$ né lungo $\mathbf{B}$. (N2, Sezione 3.5.)
4. Abbiamo $h_x = 2x = 2$ e $h_y = -2y = -2$ in $(1, 1)$, e $h(1, 1) = 0$. Il piano tangente è $z = 2(x - 1) - 2(y - 1)$, cioè $2x - 2y - z = 0$. (N2, Sezione 4.6.)
5. $\nabla f = (2x, 2y, -2z)$ è $\mathbf{0}$ solo nell'origine, e $f(\mathbf{0}) = -1 \ne 0$. Quindi ogni punto dell'insieme di livello è un punto regolare, e 0 è un valore regolare. Lo spazio tangente in $(1, 0, 0)$ è il nucleo di $df$, cioè i vettori ortogonali a $\nabla f(1, 0, 0) = (2, 0, 0)$, quindi è il piano $\{(0, b, c)\}$. (N2, Sezione 8.6.)
6. $\nabla f = (2x + 3y, 3x + 2y)$ è $\mathbf{0}$ solo nell'origine. La matrice hessiana è $\begin{bmatrix} 2 & 3 \\ 3 & 2 \end{bmatrix}$ con determinante $4 - 9 = -5 < 0$, quindi l'origine è un punto di sella. (N2, Sezioni 7.3 e 7.4.)
7. $\mathbf{x}_u = (1, 0, v)$ e $\mathbf{x}_v = (0, 1, u)$, quindi $\mathbf{x}_u \times \mathbf{x}_v = (-v, -u, 1)$. In $(u, v) = (1, 2)$ è $(-2, -1, 1)$ di lunghezza $\sqrt{6}$, e la normale unitaria è $(-2, -1, 1)/\sqrt{6}$. (N2, Sezione 14.2.)
8. $\lVert \mathbf{x}_\varphi \times \mathbf{x}_\theta \rVert = \sin\varphi$. La condizione $z = \cos\varphi \ge 1/2$ significa $0 \le \varphi \le \pi/3$. L'area è $\int_0^{2\pi} \int_0^{\pi/3} \sin\varphi \, d\varphi \, d\theta = 2\pi(1 - \cos(\pi/3)) = \pi$. (N2, Sezione 14.3.)
9. L'area è $\tfrac{1}{2}\oint (x \, dy - y \, dx) = \tfrac{1}{2}\int_0^{2\pi} (ab\cos^2 t + ab\sin^2 t) \, dt = \pi ab$. (N2, Sezione 13.5.)
10. Il numero di avvolgimento è $\frac{1}{2\pi}\oint \frac{x \, dy - y \, dx}{x^2 + y^2} = \frac{1}{2\pi}\int_0^{2\pi} 2 \, dt = 2$: la curva fa due giri attorno all'origine. (N2, Sezione 12.6.)
11. $\mathbf{u} \times \mathbf{v} = (6, -3, 1)$, quindi il primo membro è $36 + 9 + 1 = 46$. Il secondo membro è $5 \cdot 10 - 2^2 = 46$. Il primo membro è il quadrato dell'area del parallelogramma su $\mathbf{u}$ e $\mathbf{v}$. (A1, Sezione 1.6.)
12. $Q = \begin{bmatrix} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{bmatrix}$. Le sue colonne sono versori ortogonali tra loro, quindi $Q^{\mathsf{T}} Q = I$, e $\det Q = \cos^2\theta + \sin^2\theta = 1$. La riflessione $\operatorname{diag}(1, 1, -1)$ nel piano $z = 0$ è ortogonale con determinante $-1$. (A1, Sezione 10.6.)
13. Il polinomio caratteristico è $(2 - \lambda)^2 - 1$, con radici 3 e 1. Gli autovettori di lunghezza $1$ sono $(1, 1)/\sqrt{2}$ per 3 e $(1, -1)/\sqrt{2}$ per 1, e sono ortogonali, come dice il teorema spettrale. (A1, Sezioni 12.1 e 12.2.)
14. $\lambda \langle \mathbf{v}, \mathbf{w} \rangle = \langle T\mathbf{v}, \mathbf{w} \rangle = \langle \mathbf{v}, T\mathbf{w} \rangle = \mu \langle \mathbf{v}, \mathbf{w} \rangle$, quindi $(\lambda - \mu)\langle \mathbf{v}, \mathbf{w} \rangle = 0$, e da $\lambda \ne \mu$ segue $\langle \mathbf{v}, \mathbf{w} \rangle = 0$. (A2, Sezione 8.6; A1, Sezione 12.1.)
15. La matrice di $q$ è $\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$, con autovalori 3 e $-1$. Quindi la firma ha un segno positivo e uno negativo, e $q$ non è definita positiva: $q(1, -1) = -2$. (A2, Sezione 10.4; A1, Sezione 12.4.)
