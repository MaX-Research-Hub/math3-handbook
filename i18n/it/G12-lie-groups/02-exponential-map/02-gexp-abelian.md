---
title: Gruppi abeliani
source: content/G12-lie-groups/02-exponential-map/02-gexp-abelian.md
source_hash: "ddaad7a0"
translator: agent
reviewed_by: ""
---

Supponi dapprima che le parentesi di Lie si annullino. Due fatti del Capitolo 1 sono usati in tutto il capitolo (@thm:gliea-ad, @eq:gliea-ad-exp). Per $g \in G$ e $X \in \mathfrak{g}$ si ha $g \exp(X) g^{-1} = \exp(\operatorname{Ad}(g) X)$, e
$$ \operatorname{Ad}(\exp X) = e^{\operatorname{ad} X} , \qquad \operatorname{ad} X(Y) = [X, Y] . $$ {#eq:gexp-ad}

::: lemma lem:gexp-commuting (Elementi che commutano) {lean="none: Mathlib has the exponential map only for matrices and normed algebras, not for a Lie group"}
Siano $X, Y \in \mathfrak{g}$ con $[X, Y] = 0$. Allora $\exp X \exp Y = \exp(X + Y) = \exp Y \exp X$.
:::

::: proof
Per l'@eq:gexp-ad, $\operatorname{Ad}(\exp sX) Y = e^{s \operatorname{ad} X} Y = Y$ per ogni $s$. Quindi $\exp(sX) \exp(tY) \exp(-sX) = \exp(tY)$, e $\exp(sX)$ commuta con $\exp(tY)$ per ogni $s$ e $t$. Allora $\gamma(t) = \exp(tX) \exp(tY)$ è un omomorfismo da $\mathbb{R}$ a $G$. È liscio e la sua velocità in $0$ è $X + Y$. Per il @thm:lgp-exponential, $\gamma(t) = \exp(t(X + Y))$. Poni $t = 1$.
:::

In un gruppo abeliano il lemma vale per ogni $X$ e $Y$, quindi $\exp$ è un omomorfismo dallo spazio vettoriale $\mathfrak{g}$ a $G$. Il suo nucleo è un sottogruppo di $\mathfrak{g}$, e $\exp$ è iniettivo vicino a $0$, quindi il nucleo è discreto. Ci servono questi sottogruppi.

## Sottogruppi discreti di uno spazio vettoriale

Un sottogruppo $\Gamma$ di un gruppo di Lie è discreto se qualche intorno di $e$ non contiene elementi di $\Gamma$ diversi da $e$. Sia $\Gamma$ un sottogruppo discreto di $\mathbb{R}^n$. Ogni palla contiene solo un numero finito di elementi di $\Gamma$. Se ce ne fossero infiniti, due di essi sarebbero arbitrariamente vicini, e la loro differenza sarebbe un elemento corto di $\Gamma$.

::: lemma lem:gexp-discrete (Sottogruppi discreti di uno spazio vettoriale)
Sia $\Gamma$ un sottogruppo discreto di $\mathbb{R}^n$. Allora esistono vettori linearmente indipendenti $v_1, \dots, v_k$ tali che $\Gamma = \mathbb{Z} v_1 + \dots + \mathbb{Z} v_k$.
:::

::: proof
Procediamo per induzione sulla dimensione $n$ dello spazio euclideo. Se $\Gamma = \{0\}$, prendi $k = 0$. Altrimenti sia $v_1$ un vettore di $\Gamma$ diverso da $0$ di lunghezza minima. Esiste, poiché ogni palla contiene un numero finito di elementi di $\Gamma$. Sia $p$ la [[orthogonal-projection|proiezione ortogonale]] sullo spazio $W$ ortogonale a $v_1$.

*Il gruppo $p(\Gamma)$ è discreto in $W$.* Sia $\gamma \in \Gamma$ con $p(\gamma) \ne 0$. Sottrai a $\gamma$ un multiplo $m v_1$ con $m \in \mathbb{Z}$, così che la componente di $\gamma$ lungo $v_1$ abbia lunghezza al più $\frac{1}{2} |v_1|$. Questo non cambia $p(\gamma)$, e $\gamma$ è ancora diverso da $0$. Poiché $v_1$ ha lunghezza minima, $|v_1|^2 \le |\gamma|^2 \le |p(\gamma)|^2 + \frac{1}{4} |v_1|^2$. Quindi $|p(\gamma)| \ge \frac{\sqrt{3}}{2} |v_1|$.

*Una base.* Per induzione esistono $v_2, \dots, v_k \in \Gamma$ tali che $p(v_2), \dots, p(v_k)$ sono indipendenti e generano $p(\Gamma)$ su $\mathbb{Z}$. Allora $v_1, \dots, v_k$ sono indipendenti. Per $\gamma \in \Gamma$ esistono interi $m_i$ con $p(\gamma) = \sum_{i \ge 2} m_i p(v_i)$, quindi $\delta = \gamma - \sum_{i \ge 2} m_i v_i$ sta in $\Gamma \cap \mathbb{R} v_1$. Sottrai un multiplo $m_1 v_1$ di $v_1$, così che resti un vettore di lunghezza al più $\frac{1}{2} |v_1|$. Appartiene a $\Gamma$, quindi è $0$. Quindi $\gamma = \sum_{i \ge 1} m_i v_i$.
:::

::: lean lem:gexp-discrete
:::

La @fig:gexp-discrete mostra il passaggio da $v_1$ a $v_2$. Il lemma richiede che $\Gamma$ sia discreto. Il sottogruppo $\mathbb{Z} + \mathbb{Z}\sqrt{2}$ di $\mathbb{R}$ contiene $(\sqrt{2} - 1)^m$ per ogni $m \ge 1$, e questi elementi tendono a $0$. A4 dimostra che ogni sottogruppo di $\mathbb{Z}^n$ è libero di rango al più $n$ (@thm:snf-submodule-free). Qui $\Gamma$ non è dato dentro un gruppo $\mathbb{Z}^n$.

::: figure fig:gexp-discrete {fig=g12-gexp-discrete width=0.8}
Un sottogruppo discreto di $\mathbb{R}^2$. Nessun elemento diverso da $0$ sta dentro la circonferenza che passa per un vettore più corto $v_1$. Gli elementi stanno su rette parallele, e la distanza tra le rette è almeno $\frac{\sqrt{3}}{2} |v_1|$. Qualunque elemento $v_2$ sulla retta successiva completa la base.
:::

## I gruppi abeliani connessi

::: theorem thm:gexp-abelian (Gruppi di Lie abeliani connessi) {lean="none: Mathlib has no exponential map of a Lie group"}
Sia $G$ un gruppo di Lie abeliano connesso di dimensione $n$.

1. L'applicazione $\exp \colon \mathfrak{g} \to G$ è un omomorfismo su $G$, un diffeomorfismo locale in ogni punto, e il suo nucleo $\Gamma$ è discreto.
2. $G$ è isomorfo a $T^k \times \mathbb{R}^{n - k}$, dove $k$ è il numero di vettori di una base di $\Gamma$.
3. Il numero $k$ è il più grande $l$ per cui esiste un omomorfismo iniettivo di gruppi di Lie $T^l \to G$. Quindi i gruppi $T^k \times \mathbb{R}^{n - k}$ con $0 \le k \le n$ non sono isomorfi tra loro.
:::

::: proof
1. L'algebra di Lie di un gruppo abeliano ha parentesi $0$ (@cor:gliea-center), quindi $\exp$ è un omomorfismo per il @lem:gexp-commuting. La sua immagine è un sottogruppo che contiene un intorno di $e$ (@prop:lgp-exp-local). Per il @lem:lgp-generated coincide con $G$. Vicino a $0$ l'applicazione $\exp$ è un diffeomorfismo. Poiché $\exp(X_0 + X) = \exp(X_0) \exp(X)$, lo è anche vicino a ogni $X_0$. In particolare è iniettiva vicino a $0$, quindi $\Gamma$ è discreto.
2. Siano $v_1, \dots, v_k$ i vettori del @lem:gexp-discrete per $\Gamma$, e completali a una base $v_1, \dots, v_n$ di $\mathfrak{g}$. L'applicazione
$$ (e^{2\pi i t_1}, \dots, e^{2\pi i t_k}, t_{k + 1}, \dots, t_n) \longmapsto \exp(t_1 v_1 + \dots + t_n v_n) $$
è ben definita, poiché $\exp v_i = e$ per $i \le k$. È un omomorfismo su $G$. È iniettiva, perché $\sum t_i v_i \in \Gamma$ significa che $t_i \in \mathbb{Z}$ per $i \le k$ e $t_i = 0$ per $i > k$. Sia $(t_i) \mapsto (e^{2\pi i t_1}, \dots, t_n)$ sia $\exp$ sono diffeomorfismi locali, quindi lo è anche questa applicazione. Un diffeomorfismo locale biiettivo è un diffeomorfismo.
3. Sia $F \colon T^l \to T^k \times \mathbb{R}^{n - k}$ un omomorfismo iniettivo di gruppi di Lie. La proiezione della sua immagine su $\mathbb{R}^{n - k}$ è un sottogruppo compatto. È $\{0\}$, perché i multipli $mv$ di un vettore $v \ne 0$ non sono limitati. Quindi $F$ ha valori in $T^k$. Poiché $F \circ \exp = \exp \circ \, dF_e$ (@thm:lgp-homomorphism) e poiché $\exp$ è iniettiva vicino a $0$, l'applicazione $dF_e$ è iniettiva, quindi $l \le k$. L'inclusione di $T^k$ dà $l = k$.
:::

Insieme al punto e alla retta, la @fig:gexp-abelian è l'elenco completo fino alla dimensione $2$. Il gruppo $\mathbb{C}^\times$ è il cilindro: la sua applicazione esponenziale è $e^z$, con nucleo $2\pi i \mathbb{Z}$, quindi $\mathbb{C}^\times \cong S^1 \times \mathbb{R}$.

::: figure fig:gexp-abelian {fig=g12-gexp-abelian width=1.0}
I gruppi di Lie abeliani connessi di dimensione $1$ e $2$, esclusa la retta $\mathbb{R}$: la circonferenza $S^1$, il piano $\mathbb{R}^2$, il cilindro $S^1 \times \mathbb{R}$ e il toro $T^2$. Nelle ultime tre sono disegnate le immagini delle rette coordinate di $\mathfrak{g}$.
:::

Allo stesso modo ogni quoziente $\mathbb{C}/\Lambda$ per un sottogruppo discreto con due generatori indipendenti è il toro $T^2$, come gruppo di Lie reale.

Il teorema richiede un gruppo connesso: $\mathbb{R}^\times \cong \{\pm 1\} \times \mathbb{R}$ ha due componenti.

::: check chk:gexp-abelian
1. I vettori $(2, 0)$, $(1, 1)$ e $(0, 2)$ generano un sottogruppo di $\mathbb{Z}^2$. Trova un vettore di lunghezza minima e una base come nella dimostrazione del @lem:gexp-discrete.
2. Quale dei gruppi del @thm:gexp-abelian è il gruppo delle matrici diagonali $2 \times 2$ con elementi diagonali positivi?
3. È vero il viceversa del @lem:gexp-commuting? Supponi che $\exp(sX)$ e $\exp(tY)$ commutino per tutti $s, t \in \mathbb{R}$. Quanto vale $[X, Y]$?
:::
