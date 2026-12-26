---
title: Esercizi
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/exercises.md
source_hash: "08a0465e"
translator: agent
reviewed_by: ""
---

::: exercise exr:phj-square-hamiltonian {level=1}
Trova le caratteristiche di $u_t + (u_x)^2 = 0$ con $u(x, 0) = g(x)$, e il valore di $u$ lungo di esse. Risolvi il problema per $g(x) = x^2$ e verifica la soluzione.
:::

::: exercise exr:phj-quartic {level=1}
Sia $n = 1$ e $H(p) = \frac{p^4}{4}$. Trova $L$, e verifica con un secondo massimo che $H$ si recupera.
:::

::: exercise exr:phj-outside-disc {level=1}
Risolvi $|\nabla u| = 1$ per $|x| > 1$ nel piano con $u = 0$ sulla circonferenza unitaria per caratteristiche. Quante soluzioni di classe $C^2$ sull'insieme chiuso $|x| \ge 1$ esistono?
:::

::: exercise exr:phj-parabola-data {level=1}
Sia $H(p) = \frac12 p^2$ e $g(x) = x^2$. Dimostra che la formula di Hopf-Lax dà $u = \frac{x^2}{1 + 2t}$, anche se $g$ non è lipschitziana. Verifica l'equazione.
:::

::: exercise exr:phj-exponential {level=2}
Risolvi $u_x^2 + u_y^2 = u^2$ vicino all'asse $x$ con $u(x, 0) = 1$. Quante soluzioni ci sono? Spiega il risultato con $v = \log u$.
:::

::: exercise exr:phj-clairaut-plane {level=2}
Sia $f \in C^2(\mathbb{R}^2)$ e considera $u = xu_x + yu_y + f(u_x, u_y)$.

1. Dimostra che i piani $u = ax + by + f(a, b)$ sono soluzioni.
2. Trova il loro inviluppo per $f(a, b) = -\frac12 (a^2 + b^2)$ e per $f(a, b) = \sqrt{1 + a^2 + b^2}$.
:::

::: exercise exr:phj-smooth-duality {level=2}
Dimostra la @prop:phj-duality in un secondo modo per $H \in C^2(\mathbb{R}^n)$ superlineare con $w \cdot D^2H(p)w > 0$ per ogni $p$ e ogni $w \ne 0$. Dimostra che $DH$ è una biiezione di $\mathbb{R}^n$ con inversa $P$ di classe $C^1$, che $DL = P$, e che da qui segue la parte 3. Che relazione c'è tra $D^2L$ e $D^2H$?
:::

::: exercise exr:phj-ellipse {level=2}
Trova la curva focale dell'ellisse $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ con $a > b > 0$, per le normali rivolte verso l'interno. Dove si trova il primo punto focale, e a quale distanza? Confronta con la @fig:phj-opening.
:::

::: exercise exr:phj-lipschitz-slope {level=2}
Siano $u$ e $u_1$ le soluzioni di Hopf-Lax per la stessa $H$ e i dati lipschitziani $g$ e $g_1$.

1. Dimostra che $g \le g_1$ implica $u \le u_1$.
2. Sia $H(p) = \frac12 |p|^2$, e sia $g$ con costante di Lipschitz $K$. Dimostra che ogni punto di minimo $y$ soddisfa $|x - y| \le Kt$. Confronta $y$ con $y + \lambda(x - y)$ per $\lambda > 0$ piccolo.
:::

::: exercise exr:phj-steps {level=3}
1. Dimostra con l'@eq:phj-steps che $u(x, t)$ è il minimo di $\sum_{k=1}^m \frac tm L\big( \frac{m}{t} (y_k - y_{k-1}) \big) + g(y_0)$ su tutte le scelte di $y_0, \dots, y_{m-1}$, con $y_m = x$.
2. Ora sia $n = 1$, $L(q) = (q^2 - 1)^2$, che non è convessa, e $g(x) = 2|x|$. Definisci $u$ con l'@eq:phj-hopf-lax con questa $L$. Dimostra che $u(0, 1) = 1$, ma che due passi di lunghezza $\frac12$ danno il valore $0$. Spiega il percorso dei due passi.
:::

::: exercise exr:phj-stability {level=3}
Siano $u$ e $v$ le soluzioni di Hopf-Lax relative ai dati lipschitziani $g$ e $g_1$, con la stessa $H$ convessa e superlineare. Dimostra che $\sup |u - v| \le \sup |g - g_1|$. Poi indica dei dati, una classe di soluzioni e due distanze per cui il @thm:phj-unique rende l'@eq:phj-cauchy un problema ben posto.
:::

::: exercise exr:phj-semiconcave-data {level=3}
Sia $H$ convessa e superlineare, e sia $g$ lipschitziana e semiconcava con costante $C$. Dimostra che $u(\cdot, t)$ è semiconcava con la stessa costante $C$ per ogni $t > 0$.
:::

::: exercise exr:phj-oscillator {level=3}
Sia $n = 1$ e $H(p, x) = \frac12 (p^2 + x^2)$. Risolvi l'@eq:phj-hamilton, e trova la soluzione di $u_t + H(u_x, x) = 0$ con $u(x, 0) = 0$ per $0 \le t < \frac\pi2$. Che cosa accade per $t = \frac\pi2$?
:::

::: exercise exr:phj-many-solutions {level=3}
Considera $u_t + (u_x)^2 = 0$ con $u(x, 0) = 0$.

1. Per ogni $m > 0$ trova una soluzione lipschitziana quasi ovunque con pendenze $0$, $m$ e $-m$.
2. Dimostra che ogni soluzione lipschitziana quasi ovunque soddisfa $u \le 0$.
:::

::: exercise exr:phj-hamilton1828 {level=4 source=hamilton1828}
La memoria di Hamilton del 1828 parte dai raggi che vengono da uno specchio. Sia $\nu$ un campo di versori di classe $C^1$ su una palla aperta $U \subseteq \mathbb{R}^3$, le direzioni di una famiglia di raggi.

1. Dimostra che $\nu = \nabla V$ per qualche $V \in C^2(U)$ se e solo se la matrice $D\nu$ è simmetrica. Dimostra che allora $|\nabla V| = 1$, e che le rette nella direzione $\nu(x)$ per $x$ sono le caratteristiche.
2. Supponi che tutti i raggi partano da un punto $O$, e che uno specchio liscio $S$ li rifletta. Sia $V(x)$ la lunghezza del percorso da $O$ a $S$ a $x$. Dimostra che $\nabla V$ è la direzione del raggio riflesso in $x$, dove $V$ è di classe $C^1$. La legge della riflessione dice che $e - e'$ è normale a $S$ per le direzioni $e$ e $e'$ prima e dopo la riflessione.
3. Leggi l'inizio della memoria. Come enuncia Hamilton questo risultato?
:::

::: exercise exr:phj-hopf1965 {level=4 source=hopf1965}
Hopf costruisce soluzioni a partire da piani. Sia $H$ convessa e superlineare, sia $g$ convessa, lipschitziana e di classe $C^1$, e sia $G(p) = \sup_y (p \cdot y - g(y))$, che può essere $\infty$.

1. Verifica che $p \cdot x - G(p) - tH(p)$ risolve l'equazione per ogni $p$ con $G(p) < \infty$.
2. Dimostra che la soluzione di Hopf-Lax è $u(x, t) = \max_p \big( p \cdot x - G(p) - tH(p) \big)$.
3. Il secondo membro ha senso per ogni $H$ continua se $g$ è convessa e lipschitziana. Scopri nell'articolo di Hopf che cosa dimostra a questo proposito.
:::

::: exercise exr:phj-points {level=2 compute=true}
Calcola la distanza dai tre punti $(0.2, 0.3)$, $(0.8, 0.4)$, $(0.4, 0.9)$ sul quadrato unitario con l'@alg:phj-sweeping, per $h = \frac{1}{20}, \frac{1}{40}, \frac{1}{80}, \frac{1}{160}$. Confronta con la distanza esatta. Come si comportano l'errore e il numero di giri? Dove è più grande l'errore?
:::

::: exercise exr:phj-lean {level=2 lean=true}
In Lean con Mathlib, dimostra la disuguaglianza di Young $p \cdot q \le \frac12 |p|^2 + \frac12 |q|^2$ per vettori in uno spazio reale con prodotto scalare.
:::

## Approfondimenti

- Il fuoco dell'apertura segue il percorso più breve. Si dice che la luce segua il percorso più rapido. Ricava la legge di Snell da un minimo sul punto in cui il raggio attraversa la retta.
- Un compagno dice che due soluzioni che soddisfano l'equazione in quasi ogni punto dovrebbero essere uguali. Usa la @fig:phj-two-solutions per discutere che cosa non va.
- Spiega la formula di Hopf-Lax a qualcuno che pianifica consegne: molti magazzini $y$ con un tempo di attesa $g(y)$, e un costo per la velocità.
- Progetto: fotografa la curva luminosa che una lampada produce in una tazza o in un anello. Calcola la curva focale di una circonferenza per raggi paralleli, e confronta.
