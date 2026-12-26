---
title: "Collegamento: lunghezza d'arco come variazione"
source: content/N3-real-analysis/12-bounded-variation/08-bv-link-n2.md
source_hash: "ac9a36ca"
translator: agent
reviewed_by: ""
---

Questa sezione confronta la variazione totale con la lunghezza d'arco delle curve in N2. I capitoli successivi non ne dipendono.

## Lunghezza d'arco e variazione {#sec:bv-arc-length link=N2}

N2 definisce la [[arc-length|lunghezza d'arco]] di una curva $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ come l'estremo superiore delle lunghezze $\ell(\boldsymbol{\gamma}, P) = \sum_i \lVert \boldsymbol{\gamma}(x_i) - \boldsymbol{\gamma}(x_{i-1}) \rVert$ dei poligoni inscritti, e chiama la curva una [[rectifiable-curve|curva rettificabile]] se questo estremo superiore è finito (@def:arc-length, @eq:cur-polygon-length, @fig:cur-inscribed-polygons). Per $n = 1$ la lunghezza di un poligono è la somma dell'@eq:bv-variation-sum, quindi la lunghezza d'arco di una funzione reale è la sua variazione totale. In $\mathbb{R}^n$ la lunghezza di un lato è compresa tra la massima variazione delle coordinate e la somma delle variazioni delle coordinate (@fig:bv-arc-length):
$$ \max_j |\Delta \gamma_{j, i}| \le \lVert \Delta \boldsymbol{\gamma}_i \rVert \le \sum_{j = 1}^{n} |\Delta \gamma_{j, i}| . $$
Sommando rispetto a $i$ e prendendo l'estremo superiore rispetto a $P$ si ottiene
$$ \max_j V_a^b(\gamma_j) \le L(\boldsymbol{\gamma}) \le \sum_{j = 1}^{n} V_a^b(\gamma_j) . $$ {#eq:bv-arc-length}
Quindi una curva è rettificabile se e solo se ciascuna delle sue coordinate ha variazione limitata.

::: figure fig:bv-arc-length {fig=n3-bv-arc-length width=0.8}
Una curva nel piano con un poligono inscritto. Un lato del poligono è disegnato con la sua variazione orizzontale $|\Delta \gamma_1|$ e la sua variazione verticale $|\Delta \gamma_2|$. Il lato è lungo almeno quanto ciascuna delle due variazioni e al massimo quanto la loro somma.
:::

I risultati di N2 sulla lunghezza d'arco sono quelli di questo capitolo, estesi alle curve. L'additività della lunghezza (@prop:cur-length-additive) è la @prop:bv-additive. L'integrale della velocità per una curva di classe $C^1$ (@thm:arc-length-integral) ha come caso $n = 1$ l'@eq:bv-variation-integral. La funzione lunghezza d'arco $t \mapsto L(\boldsymbol{\gamma}|_{[a, t]})$ è la funzione variazione della @def:bv-variation-function, ed è continua dove $\boldsymbol{\gamma}$ è continua, come nella @prop:bv-variation-continuous.

Il grafico di una funzione $f$ è la curva $t \mapsto (t, f(t))$. La sua prima coordinata è crescente, quindi per l'@eq:bv-arc-length il grafico ha lunghezza finita se e solo se $f$ ha variazione limitata. Il grafico di $x \sin(1/x)$ su $[0, 1]$ dell'@ex:bv-xsin è una curva continua di lunghezza infinita.
