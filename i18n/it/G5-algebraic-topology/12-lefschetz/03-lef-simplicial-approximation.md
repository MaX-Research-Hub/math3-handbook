---
title: Approssimazione simpliciale
source: content/G5-algebraic-topology/12-lefschetz/03-lef-simplicial-approximation.md
source_hash: "de0a3551"
translator: agent
reviewed_by: ""
---

La formula di traccia di Hopf richiede un'applicazione cellulare, e il @thm:cell-approximation ne dà una a meno di omotopia, ma senza dimostrazione. Per il teorema del punto fisso serve un controllo più fine: la nuova applicazione deve restare vicina a quella di partenza. Questa sezione dimostra che un'applicazione di complessi simpliciali è vicina a un'applicazione simpliciale, dopo una suddivisione del dominio.

## Applicazioni simpliciali e stelle

Sia $\mathcal{K}$ un complesso simpliciale finito con insieme dei vertici $V = \{ 0, \ldots, m \}$, con il suo spazio $|\mathcal{K}| \subseteq \mathbb{R}^{m+1}$ (@def:shom-simplicial-complex). Un punto $x \in |\mathcal{K}|$ ha coordinate $x_v \ge 0$, con $\sum_v x_v = 1$. Il **supporto di un punto** $x$ è l'insieme $\{ v : x_v > 0 \}$, un simplesso di $\mathcal{K}$. Sia $|s|$ il simplesso chiuso, l'inviluppo convesso dei punti $e_v$ per $v \in s$. Allora $x$ sta in $|s|$ esattamente quando il suo supporto è una faccia di $s$.

::: definition def:lef-simplicial-map (Applicazione simpliciale)
Siano $\mathcal{K}$ e $\mathcal{L}$ complessi simpliciali finiti. Un'**applicazione simpliciale** $g \colon \mathcal{K} \to \mathcal{L}$ è un'applicazione dei vertici tale che $g(s) = \{ g(v) : v \in s \}$ è un simplesso di $\mathcal{L}$ per ogni simplesso $s$ di $\mathcal{K}$. Induce l'applicazione $|g| \colon |\mathcal{K}| \to |\mathcal{L}|$, $x \mapsto \sum_v x_v \, e_{g(v)}$.
:::

L'applicazione $|g|$ è la restrizione dell'applicazione lineare che manda $e_v$ in $e_{g(v)}$, quindi è continua. È affine su ogni simplesso chiuso e manda $|s|$ su $|g(s)|$, un simplesso che può avere dimensione minore. Scrivi $g$ al posto di $|g|$. Un'applicazione simpliciale è cellulare rispetto alle strutture le cui celle sono i simplessi aperti, poiché manda i $k$-simplessi nell'unione dei simplessi di dimensione al più $k$.

::: definition def:lef-star (Stella aperta) {lean="none: the definition uses the space of a simplicial complex, which Mathlib does not have"}
La **stella aperta** di un vertice $v$ di $\mathcal{K}$ è $\operatorname{St} v = \{ x \in |\mathcal{K}| : x_v > 0 \}$.
:::

La coordinata $x_v$ è continua, quindi $\operatorname{St} v$ è aperto in $|\mathcal{K}|$. È l'insieme dei punti il cui supporto contiene $v$, l'unione degli interni dei simplessi con il vertice $v$ (@fig:lef-star). Le stelle aperte di tutti i vertici ricoprono $|\mathcal{K}|$, poiché le coordinate di un punto hanno somma $1$.

::: figure fig:lef-star {fig=g5-lef-star width=0.9}
(a) Un disco triangolato e la stella aperta del vertice $v$, in ombra. Contiene i triangoli e i lati aperti in $v$ e il punto $v$, ma non i lati esterni di questi triangoli. (b) La condizione di stella: un'applicazione $f$ manda la stella aperta di $v$ nella stella aperta del vertice $g(v)$.
:::

::: lemma lem:lef-stars (Stelle che si incontrano) {lean="none: the statement uses open stars, which this library has not defined yet"}
Siano $w_0, \ldots, w_k$ vertici di $\mathcal{L}$. Un punto $y$ sta in $\operatorname{St} w_0 \cap \cdots \cap \operatorname{St} w_k$ esattamente quando $w_0, \ldots, w_k$ sono vertici del supporto di $y$. Quindi l'intersezione è non vuota esattamente quando $\{ w_0, \ldots, w_k \}$ è un simplesso di $\mathcal{L}$.
:::

::: proof
La prima affermazione è la definizione: $y_{w_i} > 0$ per ogni $i$. Se $y$ sta nell'intersezione, allora $\{ w_0, \ldots, w_k \}$ è un sottoinsieme del supporto di $y$, quindi è un simplesso. Viceversa, se è un simplesso $t$, il baricentro di $|t|$ ha coordinata $1/(k+1)$ in ogni $w_i$.
:::

## Approssimazioni simpliciali

::: definition def:lef-simplicial-approximation (Approssimazione simpliciale) {lean="none: the definition uses open stars, which Mathlib does not have"}
Sia $f \colon |\mathcal{K}| \to |\mathcal{L}|$ un'applicazione. Un'**approssimazione simpliciale** di $f$ è un'applicazione $g$ dei vertici di $\mathcal{K}$ in quelli di $\mathcal{L}$ tale che
$$ f(\operatorname{St} v) \subseteq \operatorname{St} g(v) \qquad \text{per ogni vertice } v \text{ di } \mathcal{K} . $$ {#eq:lef-star-condition}
:::

::: lemma lem:lef-approximation-close (Un'approssimazione simpliciale è vicina) {lean="none: the statement uses simplicial approximation, which this library has not defined yet"}
Sia $g$ un'approssimazione simpliciale di $f \colon |\mathcal{K}| \to |\mathcal{L}|$. Allora $g$ è un'applicazione simpliciale. Per ogni $x \in |\mathcal{K}|$, i punti $f(x)$ e $g(x)$ stanno nel simplesso chiuso $|t|$ del supporto $t$ di $f(x)$. Le applicazioni $f$ e $g$ sono omotope con $h_s(x) = (1 - s) f(x) + s \, g(x)$.
:::

::: proof
Sia $x \in |\mathcal{K}|$ con supporto $s = \{ v_0, \ldots, v_k \}$. Allora $x \in \operatorname{St} v_i$ per ogni $i$, quindi $f(x) \in \operatorname{St} g(v_i)$ per l'@eq:lef-star-condition. Per il @lem:lef-stars, ogni $g(v_i)$ è un vertice del supporto $t$ di $f(x)$. Quindi $g(s) \subseteq t$ è un simplesso, e $g(x) = \sum_i x_{v_i} e_{g(v_i)}$ sta in $|t|$. Ogni simplesso di $\mathcal{K}$ è il supporto del suo baricentro, quindi $g$ è simpliciale. Il segmento da $f(x)$ a $g(x)$ sta nell'insieme convesso $|t| \subseteq |\mathcal{L}|$. La formula di $h_s$ è continua in $(x, s)$, come applicazione in $\mathbb{R}^{m'+1}$ con valori in $|\mathcal{L}|$.
:::

Un'approssimazione simpliciale può non esistere. Sia $\mathcal{S}$ il bordo di un triangolo, con vertici $0$, $1$, $2$. Identifica $|\mathcal{S}|$ con $S^1$ con l'omeomorfismo che manda ogni lato, a velocità costante, su un arco di un terzo di giro. I vertici stanno agli angoli $0$, $\frac{1}{3}$ e $\frac{2}{3}$, misurati in giri. Sia $f(z) = z^2$. La stella del vertice $0$ è l'arco aperto di angoli compresi tra $-\frac{1}{3}$ e $\frac{1}{3}$. L'arco ha lunghezza $\frac{2}{3}$ di un giro, e $f$ raddoppia le lunghezze, quindi la sua immagine fa $\frac{4}{3}$ di un giro ed è tutto $S^1$. A ogni stella aperta manca un vertice, quindi nessuna contiene questa immagine. La soluzione è rendere più piccoli i simplessi del dominio, e per questo li suddividi.

## Suddivisione

La suddivisione baricentrica $\operatorname{Sd} \mathcal{K}$ è il complesso simpliciale i cui vertici sono i simplessi di $\mathcal{K}$ e i cui simplessi sono le catene $s_0 \subsetneq s_1 \subsetneq \cdots \subsetneq s_k$. Manda un vertice $s$ nel baricentro $b(s)$ di $|s|$ e si estende affinemente su ogni simplesso. Questa applicazione $|\operatorname{Sd} \mathcal{K}| \to |\mathcal{K}|$ è continua. È una biiezione, poiché i simplessi della suddivisione di ogni simplesso lo ricoprono e due di questi si incontrano in una faccia comune, come hai visto dopo la @def:exc-subdivision. Il suo dominio è compatto e il codominio è di Hausdorff, quindi è un omeomorfismo. Con questa puoi vedere $\operatorname{Sd} \mathcal{K}$ come una triangolazione più fine dello stesso spazio. Iterando ottieni $\operatorname{Sd}^r \mathcal{K}$. La finezza (in inglese *mesh*) di $\mathcal{K}$ è il diametro massimo dei suoi simplessi chiusi. Se $\mathcal{K}$ ha dimensione $n$, il @lem:exc-diameter dà
$$ \operatorname{mesh} \operatorname{Sd}^r \mathcal{K} \le \Big( \frac{n}{n+1} \Big)^r \operatorname{mesh} \mathcal{K} , $$
che tende a $0$ al crescere di $r$.

::: theorem thm:lef-simplicial-approximation (Approssimazione simpliciale) {lean="none: the statement uses simplicial approximation, which this library has not defined yet"}
Siano $\mathcal{K}$ e $\mathcal{L}$ complessi simpliciali finiti e sia $f \colon |\mathcal{K}| \to |\mathcal{L}|$ un'applicazione. Esistono un $r \ge 0$ e un'approssimazione simpliciale $g \colon \operatorname{Sd}^r \mathcal{K} \to \mathcal{L}$ di $f$, con $g \simeq f$. Inoltre $r$ può essere qualsiasi intero tale che $\operatorname{mesh} \operatorname{Sd}^r \mathcal{K}$ sia minore di un numero di Lebesgue del ricoprimento di $|\mathcal{K}|$ dato dagli insiemi $f^{-1}(\operatorname{St} w)$.
:::

Questo è il **teorema di approssimazione simpliciale**. La dimostrazione ha quattro passi.

1. Gli insiemi $f^{-1}(\operatorname{St} w)$ formano un ricoprimento aperto con un numero di Lebesgue $\delta$.
2. Suddividi finché la finezza è minore di $\delta$.
3. Allora ogni stella aperta della suddivisione è contenuta in una palla di raggio $\delta$, quindi in un solo insieme del ricoprimento; questo determina $g$.
4. Il @lem:lef-approximation-close completa la dimostrazione.

::: proof
Passo 1. Le stelle aperte di $\mathcal{L}$ ricoprono $|\mathcal{L}|$, e $f$ è continua, quindi gli insiemi $f^{-1}(\operatorname{St} w)$ formano un ricoprimento aperto di $|\mathcal{K}|$. Lo spazio $|\mathcal{K}|$ è un'unione finita di simplessi chiusi, quindi è compatto. Uno spazio metrico compatto è sequenzialmente compatto, e il @thm:cpt-lebesgue-number dà un numero di Lebesgue $\delta > 0$: ogni palla $B(x, \delta)$ è contenuta in un $f^{-1}(\operatorname{St} w)$ (@def:cpt-lebesgue-number).

Passo 2. Scegli $r$ con $\operatorname{mesh} \operatorname{Sd}^r \mathcal{K} < \delta$ e poni $\mathcal{K}' = \operatorname{Sd}^r \mathcal{K}$.

Passo 3. Sia $v$ un vertice di $\mathcal{K}'$ e sia $x \in \operatorname{St} v$, stella aperta in $\mathcal{K}'$. Il supporto di $x$ contiene $v$, quindi $x$ e $v$ stanno in un simplesso chiuso di $\mathcal{K}'$, di diametro minore di $\delta$. Quindi $\operatorname{St} v \subseteq B(v, \delta)$, che è contenuto in un $f^{-1}(\operatorname{St} w)$. Scegli un $w$ di questo tipo e poni $g(v) = w$. Allora $f(\operatorname{St} v) \subseteq \operatorname{St} g(v)$.

Passo 4. Quindi $g$ è un'approssimazione simpliciale di $f$, e il @lem:lef-approximation-close dimostra che $g$ è simpliciale e omotopa a $f$.
:::

La dimostrazione dà di più. Ogni punto $g(x)$ sta nello stesso simplesso chiuso di $\mathcal{L}$ in cui sta $f(x)$. Quindi se $\operatorname{mesh} \mathcal{L} < \varepsilon$, allora $|f(x) - g(x)| < \varepsilon$ per ogni $x$.

## Gradi da applicazioni simpliciali

Sia $\mathcal{S}$ il bordo del simplesso su $\{ 0, \ldots, n+1 \}$, cioè l'insieme di tutti i suoi sottoinsiemi propri non vuoti, così $|\mathcal{S}| \cong S^n$. Sia $f \colon |\mathcal{S}| \to |\mathcal{S}|$ un'applicazione con approssimazione simpliciale $g \colon \operatorname{Sd}^r \mathcal{S} \to \mathcal{S}$. Fissa un $n$-simplesso $\sigma$ di $\mathcal{S}$ e il suo baricentro $y$. Un $n$-simplesso $\tau$ di $\operatorname{Sd}^r \mathcal{S}$ contiene un punto di $g^{-1}(y)$ solo se $g$ manda biiettivamente i suoi vertici su quelli di $\sigma$. Allora $g$ è un omeomorfismo affine $|\tau| \to |\sigma|$, e c'è un solo punto di questo tipo, all'interno di $\tau$. I simplessi di dimensione inferiore vanno nelle facce, che non contengono $y$. Per il @lem:cell-local-sum,
$$ \deg f = \deg g = p - q , $$ {#eq:lef-degree-count}
dove $p$ e $q$ contano i $n$-simplessi $\tau$ che $g$ manda su $\sigma$ rispettivamente conservando e invertendo l'orientamento. Qui ogni grado locale è $\pm 1$, come per un omeomorfismo (@def:cell-local-degree).

Per $f(z) = z^2$ sul triangolo $\mathcal{S}$ qui sopra, basta una suddivisione (@fig:lef-simplicial-approximation). I sei vertici di $\operatorname{Sd} \mathcal{S}$ stanno agli angoli $\frac{k}{6}$, e la stella del $k$-esimo è l'arco di angoli compresi tra $\frac{k-1}{6}$ e $\frac{k+1}{6}$. L'applicazione $f$ lo manda sull'arco tra $\frac{k-1}{3}$ e $\frac{k+1}{3}$, la stella aperta del vertice all'angolo $\frac{k}{3}$. Quindi $g$ manda il vertice $k$ di $\operatorname{Sd} \mathcal{S}$ nel vertice $k$ modulo $3$ di $\mathcal{S}$. Ogni lato di $\mathcal{S}$ è ricoperto da due lati di $\operatorname{Sd} \mathcal{S}$, tutti e due con lo stesso orientamento, quindi $\deg f = 2$.

::: figure fig:lef-simplicial-approximation {fig=g5-lef-simplicial-approximation width=0.9}
(a) La suddivisione $\operatorname{Sd} \mathcal{S}$ del bordo di un triangolo, con i vertici $0, \ldots, 5$ agli angoli $\frac{k}{6}$. Ogni lato è colorato secondo la sua immagine con $g$. (b) Il triangolo $\mathcal{S}$ con vertici $0$, $1$, $2$. L'applicazione $g$ manda il vertice $k$ in $k$ modulo $3$, e ricopre ogni lato di $\mathcal{S}$ due volte nello stesso verso, quindi $\deg g = 2$.
:::

## Applicazioni in sfere di dimensione maggiore

La Sezione 8.6 ha detto che ogni applicazione $S^k \to S^n$ con $k < n$ è omotopa a una costante (@cor:cell-spheres-homotopy), a partire dal @thm:cell-approximation, che lì è rimasto senza dimostrazione. Ecco una dimostrazione completa. Siano $\mathcal{S}^k$ e $\mathcal{S}^n$ i bordi di simplessi di dimensioni $k+1$ e $n+1$, e sia $f \colon |\mathcal{S}^k| \to |\mathcal{S}^n|$ un'applicazione. Per il @thm:lef-simplicial-approximation, $f$ è omotopa a un'applicazione simpliciale $g \colon \operatorname{Sd}^r \mathcal{S}^k \to \mathcal{S}^n$. La sua immagine è contenuta nell'unione dei simplessi di dimensione al più $k < n$, quindi le manca il baricentro $y$ di un $n$-simplesso. Lo spazio $|\mathcal{S}^n| \setminus \{ y \}$ è omeomorfo a $S^n$ meno un punto, con la proiezione radiale dal centro del simplesso grande. Quindi è omeomorfo a $\mathbb{R}^n$ e contraibile. Perciò $g$ è omotopa a una costante in questo spazio, e lo è anche $f$.

::: check chk:lef-simplicial-approximation
1. Descrivi la stella aperta di un vertice del bordo di un tetraedro, e della sua suddivisione baricentrica.
2. Sia $\mathcal{K}$ il complesso di un lato $\{ 0, 1 \}$ e dei suoi vertici. L'applicazione costante $|\mathcal{K}| \to |\mathcal{K}|$ di valore $\frac{1}{2}(e_0 + e_1)$ è un'applicazione simpliciale? Trovane un'approssimazione simpliciale.
3. Perché l'immagine di un'applicazione simpliciale $g \colon \operatorname{Sd}^r \mathcal{S}^k \to \mathcal{S}^n$ non è tutto $|\mathcal{S}^n|$ quando $k < n$?
:::
