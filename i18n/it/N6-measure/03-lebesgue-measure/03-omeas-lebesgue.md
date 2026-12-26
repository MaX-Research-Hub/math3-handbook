---
title: La misura di Lebesgue sulla retta
source: content/N6-measure/03-lebesgue-measure/03-omeas-lebesgue.md
source_hash: "9507a668"
translator: agent
reviewed_by: ""
---

Applichiamo il teorema di Carathéodory alla misura esterna degli intervalli e mostriamo che gli insiemi misurabili comprendono gli insiemi di Borel del Capitolo 2.

::: definition def:omeas-lebesgue-measure (Misura di Lebesgue)
Un insieme $E \subseteq \mathbb{R}$ è **misurabile secondo Lebesgue** se è misurabile secondo Carathéodory rispetto alla misura esterna di Lebesgue $m^*$. Indichiamo con $\mathcal{L}$ la famiglia degli insiemi misurabili secondo Lebesgue. La restrizione $m$ di $m^*$ a $\mathcal{L}$ è la **misura di Lebesgue**.
:::

Per il @thm:omeas-caratheodory, $\mathcal{L}$ è una σ-algebra e $m$ è una misura completa su di essa. Per la @prop:omeas-null-measurable ogni insieme di misura esterna $0$ appartiene a $\mathcal{L}$, e per la @prop:omeas-countable-null ogni insieme numerabile vi appartiene. Resta da vedere se gli intervalli appartengono a $\mathcal{L}$.

## Le semirette superano il criterio

La dimostrazione taglia ogni intervallo di un ricoprimento come nel riquadro destro della @fig:omeas-split.

::: lemma lem:omeas-half-line
Per ogni $a \in \mathbb{R}$ la semiretta $(a, \infty)$ è misurabile secondo Lebesgue.
:::

::: proof
Sia $A = (a, \infty)$ e sia $E$ un insieme di prova con $m^*(E) < \infty$. Per l'@eq:omeas-caratheodory-half dobbiamo mostrare che $m^*(E \cap A) + m^*(E \setminus A) \le m^*(E)$. Fissiamo $\varepsilon > 0$ e un ricoprimento di $E$ con intervalli aperti $I_k$ con $\sum_k \ell(I_k) \le m^*(E) + \varepsilon$.

Tagliamo ogni $I_k$ in $a$: $I_k' = I_k \cap (a, \infty)$ e $I_k'' = I_k \cap (-\infty, a]$. Entrambi sono intervalli, eventualmente vuoti, e $\ell(I_k) = \ell(I_k') + \ell(I_k'')$. Gli $I_k'$ ricoprono $E \cap A$ e gli $I_k''$ ricoprono $E \setminus A$. Possono non essere aperti, ma per il @thm:omeas-interval $m^*(I) = \ell(I)$ per ogni intervallo, quindi la subadditività dà
$$ m^*(E \cap A) + m^*(E \setminus A) \le \sum_k \ell(I_k') + \sum_k \ell(I_k'') = \sum_k \ell(I_k) \le m^*(E) + \varepsilon. $$
Fai tendere $\varepsilon$ a $0$.
:::

::: proposition prop:omeas-borel-measurable
Ogni sottoinsieme di Borel di $\mathbb{R}$ è misurabile secondo Lebesgue, e $m(I) = \ell(I)$ per ogni intervallo $I$.
:::

::: proof
$\mathcal{L}$ è una σ-algebra che contiene ogni semiretta $(a, \infty)$ per il @lem:omeas-half-line. Quindi contiene i complementari $(-\infty, a]$, gli intervalli $(a, b] = (a, \infty) \cap (-\infty, b]$, e gli intervalli aperti $(a, b) = \bigcup_{n} (a, b - \frac1n]$. Ogni insieme aperto $U \subseteq \mathbb{R}$ è un'unione numerabile di intervalli aperti: ogni $x \in U$ appartiene a un intervallo con estremi razionali contenuto in $U$, e questi intervalli sono una famiglia numerabile. Quindi $\mathcal{L}$ contiene ogni insieme aperto, e perciò la σ-algebra da essi generata, che è la σ-algebra di Borel. La misura di un intervallo è $m(I) = m^*(I) = \ell(I)$ per il @thm:omeas-interval.
:::

Questa è metà della risposta al problema del Capitolo 1: una lunghezza su molti insiemi, sebbene non su tutti. Che sia l'unica misura di questo tipo si vedrà nella @sec:omeas-extension.

::: example ex:omeas-first-measures
1. $m(\mathbb{Q} \cap [0, 1]) = 0$, quindi gli irrazionali di $[0, 1]$ hanno misura $m([0, 1]) - 0 = 1$.
2. Un insieme aperto $U \subseteq \mathbb{R}$ è l'unione delle sue componenti connesse, che sono intervalli aperti disgiunti e al più numerabili. Quindi $m(U)$ è la somma delle loro lunghezze. Per esempio $m\big(\bigcup_{n \ge 1} (n, n + 2^{-n})\big) = \sum_n 2^{-n} = 1$.
3. Sia $r_1, r_2, \dots$ un elenco dei razionali di $[0, 1]$ come nella @fig:omeas-rationals, e sia $U$ l'unione degli intervalli aperti di lunghezza $\varepsilon 2^{-n}$ attorno a $r_n$. Allora $U$ è aperto e denso in $[0, 1]$, ma $m(U) \le \varepsilon$. Il suo complementare $[0, 1] \setminus U$ è chiuso, non contiene alcun razionale, quindi non contiene alcun intervallo, e ha misura almeno $1 - \varepsilon$.
:::

Quindi un insieme aperto denso può essere piccolo, e un insieme con interno vuoto può essere grande.

## Traslazioni e dilatazioni

Le uguaglianze dell'@eq:omeas-translate per la misura esterna valgono anche per gli insiemi misurabili.

::: proposition prop:omeas-translate-line
Se $E \in \mathcal{L}$, $x \in \mathbb{R}$ e $r \ne 0$, allora $E + x$ e $rE$ appartengono a $\mathcal{L}$, con $m(E + x) = m(E)$ e $m(rE) = |r| \, m(E)$.
:::

::: proof
Sia $\phi(y) = ry + x$. È una biiezione di $\mathbb{R}$ con $m^*(\phi(S)) = |r| \, m^*(S)$ per ogni insieme $S$, per l'@eq:omeas-translate. Sia $F$ un insieme di prova. Allora $F = \phi(S)$ con $S = \phi^{-1}(F)$, e $\phi$ manda $S \cap E$ su $F \cap \phi(E)$ e $S \setminus E$ su $F \setminus \phi(E)$. Quindi
$$ m^*(F \cap \phi(E)) + m^*(F \setminus \phi(E)) = |r| \big( m^*(S \cap E) + m^*(S \setminus E) \big) = |r| \, m^*(S) = m^*(F). $$
Quindi $\phi(E)$ supera il criterio.
:::

## L'insieme di Cantor

L'insieme di Cantor (@def:cpt-cantor-set) è l'intersezione degli insiemi $C_n$ della @fig:omeas-cantor. Ciascun $C_n$ è l'unione di $2^n$ intervalli chiusi di lunghezza $3^{-n}$, e $C_{n+1}$ si ottiene da $C_n$ eliminando il terzo aperto centrale di ogni intervallo.

::: figure fig:omeas-cantor {fig=n6-omeas-cantor width=0.9}
Le tappe $C_0, \dots, C_4$ dell'insieme di Cantor. I pezzi tratteggiati della riga $n$ sono i $2^{n-1}$ terzi aperti centrali eliminati alla tappa $n$, di lunghezza totale $2^{n-1}/3^n$. A destra la somma di queste lunghezze è $1$.
:::

::: proposition prop:omeas-cantor
L'insieme di Cantor $C$ è un insieme compatto con tanti punti quanti $\mathbb{R}$, e $m(C) = 0$. Ogni sottoinsieme di $C$ è misurabile secondo Lebesgue e ha misura $0$.
:::

::: proof
$C$ è compatto e ha tanti punti quanti $\mathbb{R}$ per il @thm:cpt-cantor-set. È chiuso, quindi di Borel, quindi misurabile. Per ogni $n$, $C \subseteq C_n$ e $m(C_n) = 2^n 3^{-n} = (2/3)^n$, quindi $m(C) \le (2/3)^n$ per ogni $n$ e $m(C) = 0$. I sottoinsiemi di $C$ hanno misura esterna $0$, quindi sono misurabili per la @prop:omeas-null-measurable.
:::

Quindi un insieme di misura $0$ non è necessariamente numerabile. Tutti i sottoinsiemi di $C$ appartengono a $\mathcal{L}$, quindi $\mathcal{L}$ ha tanti elementi quanti la famiglia di tutti i sottoinsiemi di $\mathbb{R}$, mentre gli insiemi di Borel sono solo tanti quanti i numeri reali. Quindi la maggior parte dei sottoinsiemi di $C$ non è di Borel; l'@exr:omeas-non-borel ne costruisce uno.

L'insieme di Cantor «grasso» $S$ (@prop:leb-fat-cantor) elimina alla tappa $k$ da ciascuno di $2^{k-1}$ intervalli un intervallo centrale di lunghezza $4^{-k}$ soltanto. La somma delle lunghezze eliminate è $\sum_k 2^{k-1} 4^{-k} = \frac12$, quindi $m(S) = \frac12$. L'insieme $S$ è chiuso e non contiene alcun intervallo, ma ha misura positiva.

::: remark rem:omeas-l-not-all
Non tutti gli insiemi sono misurabili secondo Lebesgue: un insieme di Vitali non lo è (@rem:omeas-vitali-fails). Quindi le inclusioni sono strette:
$$ \mathcal{B}(\mathbb{R}) \subsetneq \mathcal{L} \subsetneq \mathcal{P}(\mathbb{R}). $$
In effetti ogni insieme misurabile secondo Lebesgue differisce da un insieme di Borel per un sottoinsieme di un insieme di Borel di misura $0$, quindi $\mathcal{L}$ è il completamento della σ-algebra di Borel rispetto a $m$. Lo dimostriamo nella @sec:omeas-regularity.
:::

::: check chk:omeas-lebesgue
1. Trova $m\big(\bigcup_{n \ge 1} [n, n + \frac{1}{n^2}]\big)$.
2. L'insieme dei numeri in $[0, 1]$ con sviluppo decimale che usa solo le cifre $0$ e $9$ è numerabile? Qual è la sua misura?
3. Nella dimostrazione del @lem:omeas-half-line, perché serve il @thm:omeas-interval per gli intervalli che non sono aperti?
:::
