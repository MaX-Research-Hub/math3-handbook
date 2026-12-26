---
title: La disuguaglianza di Harnack
source: content/N5-complex-analysis/08-harmonic/05-harm-harnack.md
source_hash: "0b1df593"
translator: agent
reviewed_by: ""
---

Una funzione armonica positiva non può variare molto su un disco. I suoi valori sono vincolati al valore nel centro, con stime che dipendono solo dalla distanza dal centro.

## La disuguaglianza

::: theorem thm:harm-harnack (Disuguaglianza di Harnack)
Sia $u$ armonica su $D(a, R)$ con $u \ge 0$. Allora per $|z - a| = r < R$,
$$ \frac{R - r}{R + r} \, u(a) \le u(z) \le \frac{R + r}{R - r} \, u(a) . $$ {#eq:harm-harnack}
:::

::: proof
Sia $r < \rho < R$. La funzione $w \mapsto u(a + \rho w)$ è armonica in un intorno di $\bar{\mathbb{D}}$. Scrivi $z = a + re^{i\theta}$ e applica il @thm:harm-poisson-formula nel punto $(r/\rho) e^{i\theta}$:
$$ u(z) = \frac{1}{2\pi} \int_0^{2\pi} P_{r/\rho}(\theta - t) \, u(a + \rho e^{it}) \, dt . $$
Per il punto 1 della @prop:harm-kernel-properties, $\frac{\rho - r}{\rho + r} \le P_{r/\rho} \le \frac{\rho + r}{\rho - r}$. I valori di $u$ non sono negativi, quindi possiamo sostituire queste stime nell'integrale. La media di $u$ sulla circonferenza è $u(a)$ per il @thm:harm-mean-value. Dunque $\frac{\rho - r}{\rho + r} u(a) \le u(z) \le \frac{\rho + r}{\rho - r} u(a)$. Fai tendere $\rho$ a $R$.
:::

::: lean thm:harm-harnack
:::

Questa è la **disuguaglianza di Harnack**. Le stime non si possono migliorare. La funzione $u(z) = P_r(\theta)$ per $z = re^{i\theta}$, cioè $\operatorname{Re} \frac{1 + z}{1 - z}$, è positiva e armonica su $\mathbb{D}$ con $u(0) = 1$. Raggiunge la stima superiore sull'asse reale positivo e quella inferiore sull'asse reale negativo. La @fig:harm-harnack mostra le due stime.

::: figure fig:harm-harnack {fig=n5-harm-harnack width=0.6}
Le stime di Harnack $\frac{1 - |x|}{1 + |x|}$ e $\frac{1 + |x|}{1 - |x|}$ per $-0.8 \le x \le 0.8$ sull'asse reale, per funzioni armoniche positive su $\mathbb{D}$ con $u(0) = 1$ (tratto pieno). Tra le due curve stanno $u = 1 + \frac{x}{2}$ (tratteggiato) e $u = \operatorname{Re} \frac{1 + z}{1 - z}$ (tratteggiato), che raggiunge la stima superiore per $x > 0$ e quella inferiore per $x < 0$.
:::

## Un teorema di Liouville

::: corollary cor:harm-liouville (Teorema di Liouville per le funzioni armoniche)
Una funzione armonica su $\mathbb{C}$ limitata inferiormente è costante. Lo è anche una funzione armonica su $\mathbb{C}$ limitata superiormente.
:::

::: proof
Sia $u \ge -c$. Allora $u + c \ge 0$ è armonica su ogni disco $D(0, R)$. Fissato $z$ con $|z| = r$, l'@eq:harm-harnack dà $\frac{R - r}{R + r}(u(0) + c) \le u(z) + c \le \frac{R + r}{R - r}(u(0) + c)$ per ogni $R > r$. Quando $R \to \infty$ entrambi gli estremi tendono a $u(0) + c$, quindi $u(z) = u(0)$. Per una funzione limitata superiormente, applica il risultato a $-u$.
:::

::: lean cor:harm-liouville
:::

C'è una seconda dimostrazione. Su $\mathbb{C}$, $u = \operatorname{Re} f$ per una funzione intera $f$ (@thm:harm-conjugate-exists). Se $u \ge -c$, allora $|e^{-f}| = e^{-u} \le e^{c}$, quindi $e^{-f}$ è una funzione intera limitata. Per il [[liouville-theorem|teorema di Liouville]] è costante, e allora $u$ è costante.

## Il principio di Harnack

La disuguaglianza di Harnack controlla le successioni crescenti di funzioni armoniche.

::: theorem thm:harm-harnack-principle (Principio di Harnack) {lean="none: Mathlib has no theorem on locally uniform limits of harmonic functions; the proof is long"}
Sia $U$ una regione e $u_1 \le u_2 \le \cdots$ funzioni armoniche su $U$. Allora o $u_n \to \infty$ localmente uniformemente su $U$, oppure $u_n$ converge localmente uniformemente su $U$ a una funzione armonica.
:::

::: proof
Per $m \ge n$ la funzione $u_m - u_n$ è armonica e non negativa. Sia $\bar D(a, 2\rho) \subseteq U$. Per $|z - a| \le \rho$ l'@eq:harm-harnack, con $R = 2\rho$ e $r \le \rho$, dà
$$ \tfrac{1}{3} \big( u_m(a) - u_n(a) \big) \le u_m(z) - u_n(z) \le 3 \big( u_m(a) - u_n(a) \big) . $$
Sia $A$ l'insieme dei punti $a \in U$ per cui $\lim u_n(a)$ è finito. Se $a \in A$, la disuguaglianza di destra mostra che $(u_n)$ è di Cauchy uniformemente su $\bar D(a, \rho)$, quindi $A$ è aperto. Se $a \notin A$, la disuguaglianza di sinistra con $n = 1$ mostra che $u_m \to \infty$ uniformemente su $\bar D(a, \rho)$, quindi $U \setminus A$ è aperto. Poiché $U$ è connesso, $A = U$ oppure $A$ è vuoto.

Ogni compatto è ricoperto da un numero finito di dischi $D(a, \rho)$ di questo tipo, quindi la convergenza, a un limite finito o a $\infty$, è localmente uniforme. Nel primo caso sia $u$ il limite, e sia $\bar D(a, \rho) \subseteq U$. Per il @thm:harm-poisson-formula su questo disco, ogni $u_n$ è l'integrale di Poisson dei suoi valori sulla circonferenza. Questi convergono uniformemente, quindi $u$ è l'integrale di Poisson dei suoi valori sulla circonferenza. Per l'@eq:harm-herglotz, $u$ è armonica su $D(a, \rho)$.
:::

Questo è il **principio di Harnack**. È l'analogo, per le funzioni armoniche, del fatto, visto in N1, che una successione di numeri limitata e crescente converge. Basta un limite finito in un solo punto. La dimostrazione mostra anche che un limite localmente uniforme di funzioni armoniche è armonico.

Il metodo di Perron per il problema di Dirichlet su una regione generale (@exr:harm-perron) si basa sul principio di Harnack. Prende l'inviluppo superiore di una famiglia di funzioni che stanno sotto i valori al bordo, e il principio mostra che l'inviluppo è armonico.

::: check chk:harm-harnack
1. Sia $u$ positiva e armonica su $\mathbb{D}$ con $u(0) = 2$. Tra quali valori sta $u(1/2)$?
2. Dimostra che $\log |z|$ su $\mathbb{C} \setminus \{0\}$ non è limitata né superiormente né inferiormente. Perché non si applica il @cor:harm-liouville?
3. Sia $u_n(z) = \operatorname{Re} \sum_{k = 0}^{n} z^k / 2^k$ su $\mathbb{D}$. La successione è crescente? Trova il limite.
:::
