---
title: Unicità delle misure
source: content/N6-measure/02-sigma-algebras/06-salg-uniqueness.md
source_hash: "87124b28"
translator: agent
reviewed_by: ""
---

Quanto dobbiamo sapere di una misura per conoscerla su tutti gli insiemi? Questa sezione risponde: i suoi valori su un π-sistema che genera la σ-algebra, insieme a una condizione di finitudine. Sulla retta, i valori sugli intervalli $(a, b]$ bastano.

## Misure finite

::: theorem thm:salg-uniqueness (Unicità delle misure finite)
Sia $\mathcal{P}$ un π-sistema su $X$ e siano $\mu$ e $\nu$ misure finite su $\sigma(\mathcal{P})$ tali che $\mu(X) = \nu(X)$ e $\mu(A) = \nu(A)$ per ogni $A \in \mathcal{P}$. Allora $\mu = \nu$ su $\sigma(\mathcal{P})$.
:::

::: proof
Sia $\mathcal{D}$ la famiglia degli insiemi $E \in \sigma(\mathcal{P})$ con $\mu(E) = \nu(E)$. Contiene $\mathcal{P}$. È un sistema di Dynkin. Intanto, $X \in \mathcal{D}$. Inoltre, se $E \in \mathcal{D}$, allora per la parte 1 della @prop:salg-subadditive, con valori finiti, $\mu(E^c) = \mu(X) - \mu(E) = \nu(X) - \nu(E) = \nu(E^c)$. Infine, se gli $E_n \in \mathcal{D}$ sono disgiunti, allora $\mu\left(\bigcup_n E_n\right) = \sum_n \mu(E_n) = \sum_n \nu(E_n) = \nu\left(\bigcup_n E_n\right)$. Per il @thm:salg-pi-lambda, $\sigma(\mathcal{P}) \subseteq \mathcal{D}$.
:::

Se $X \in \mathcal{P}$, la condizione $\mu(X) = \nu(X)$ fa parte dell'ipotesi su $\mathcal{P}$. Entrambe le ipotesi sono necessarie.

- La famiglia deve essere un π-sistema. Nel caso trattato nella @sec:salg-pi-lambda, $\mu = \delta_1 + \delta_3$ e $\nu = \delta_2 + \delta_4$ coincidono su $\{1, 2\}$, $\{2, 3\}$ e $X$, e questi insiemi generano l'insieme delle parti di $\{1, 2, 3, 4\}$, ma $\mu \ne \nu$.
- Le masse totali devono coincidere quando $X \notin \mathcal{P}$. Su $X = \{1, 2\}$ con $\mathcal{P} = \{\{1\}\}$, le misure $\delta_1$ e $\delta_1 + \delta_2$ coincidono su $\mathcal{P}$ e differiscono su $\{2\}$.

## Misure σ-finite

::: proposition prop:salg-sigma-finite-uniqueness (Unicità delle misure σ-finite)
Sia $\mathcal{P}$ un π-sistema su $X$ e siano $\mu$ e $\nu$ misure su $\sigma(\mathcal{P})$ che coincidono su $\mathcal{P}$. Supponi che esistano insiemi $X_1 \subseteq X_2 \subseteq \dots$ in $\mathcal{P}$ con $\bigcup_n X_n = X$ e $\mu(X_n) < \infty$ per ogni $n$. Allora $\mu = \nu$ su $\sigma(\mathcal{P})$.
:::

::: proof
Fissa $n$ e poni $\mu_n(E) = \mu(E \cap X_n)$ e $\nu_n(E) = \nu(E \cap X_n)$ per $E \in \sigma(\mathcal{P})$. Sono misure finite su $\sigma(\mathcal{P})$: se gli $E_k$ sono disgiunti, lo sono anche gli $E_k \cap X_n$. Per $A \in \mathcal{P}$, l'insieme $A \cap X_n$ appartiene a $\mathcal{P}$, quindi $\mu_n(A) = \nu_n(A)$, e $\mu_n(X) = \mu(X_n) = \nu(X_n) = \nu_n(X)$. Per il @thm:salg-uniqueness, $\mu_n = \nu_n$. Per $E \in \sigma(\mathcal{P})$, gli insiemi $E \cap X_n$ crescono verso $E$, quindi per il @thm:salg-continuity
$$ \mu(E) = \lim_n \mu(E \cap X_n) = \lim_n \nu(E \cap X_n) = \nu(E) . $$
:::

## Misure sulla retta

La @fig:salg-uniqueness mostra il caso più importante. Per una misura finita $\mu$ su $\mathcal{B}(\mathbb{R})$ poni $F(x) = \mu((-\infty, x])$. Il riquadro (b) mostra una $F$ di questo tipo: cresce e una massa puntuale la fa saltare. La misura di $(a, b]$ è l'incremento $F(b) - F(a)$ del grafico.

::: figure fig:salg-uniqueness {fig=n6-salg-uniqueness width=0.95}
(a) Tre semirette $(-\infty, x_1]$, $(-\infty, x_2]$, $(-\infty, x_3]$. Formano un π-sistema che genera gli insiemi di Borel. (b) La funzione $F(x) = \mu((-\infty, x])$ di una misura con una parte continua e una massa puntuale, dove $F$ salta. La misura di $(a, b]$ è l'incremento $F(b) - F(a)$.
:::

::: corollary cor:salg-line (Misure sulla retta)
Siano $\mu$ e $\nu$ misure su $\mathcal{B}(\mathbb{R})$ tali che $\mu((a, b]) = \nu((a, b]) < \infty$ per ogni $a < b$. Allora $\mu = \nu$. Se $\mu$ e $\nu$ sono finite e $\mu((-\infty, x]) = \nu((-\infty, x])$ per ogni $x$, allora $\mu = \nu$.
:::

::: proof
Gli intervalli $(a, b]$ con $a < b$, insieme a $\emptyset$, formano un π-sistema che genera $\mathcal{B}(\mathbb{R})$ (@prop:salg-borel-generators), e $X_n = (-n, n]$ cresce verso $\mathbb{R}$. Applica la @prop:salg-sigma-finite-uniqueness. Per la seconda affermazione, le semirette formano un π-sistema che genera $\mathcal{B}(\mathbb{R})$, e $\mu(\mathbb{R}) = \lim_n \mu((-\infty, n]) = \nu(\mathbb{R})$ per il @thm:salg-continuity. Applica il @thm:salg-uniqueness.
:::

Quindi esiste al più una misura su $\mathcal{B}(\mathbb{R})$ tale che $\mu((a, b]) = b - a$ per ogni $a < b$. Il Capitolo 3 mostra che esiste, la misura di Lebesgue, e più generalmente esiste una misura con $\mu((a, b]) = F(b) - F(a)$ per ogni funzione crescente $F$ continua a destra.

La finitudine nel @cor:salg-line è necessaria. Sia $\mu$ la misura di conteggio su $\mathcal{B}(\mathbb{R})$ e $\nu = 2 \mu$. Ogni intervallo $(a, b]$ con $a < b$ è infinito, quindi $\mu((a, b]) = \nu((a, b]) = \infty$. Ma $\mu(\{0\}) = 1$ e $\nu(\{0\}) = 2$.

Nel piano e in $\mathbb{R}^n$ le scatole $(a_1, b_1] \times \dots \times (a_n, b_n]$ svolgono il ruolo degli intervalli. L'intersezione di due di queste scatole è una scatola o è vuota, quindi formano un π-sistema e generano $\mathcal{B}(\mathbb{R}^n)$ per la @prop:salg-dyadic. Dunque una misura su $\mathcal{B}(\mathbb{R}^n)$ finita sulle scatole limitate è determinata dai suoi valori sulle scatole. In particolare esiste al più una misura che assegna a ogni scatola il suo volume.

::: check chk:salg-uniqueness
1. Siano $\mu$ e $\nu$ misure di probabilità su $\mathcal{B}(\mathbb{R})$ tali che $\mu([x, \infty)) = \nu([x, \infty))$ per ogni $x$. Dimostra che $\mu = \nu$.
2. Trova due misure diverse su $\mathcal{B}(\mathbb{R})$ che coincidono su tutti gli intervalli aperti.
3. Sia $F(x) = \mu((-\infty, x])$ per una misura finita $\mu$. Esprimi $\mu(\{a\})$ tramite $F$.
:::
