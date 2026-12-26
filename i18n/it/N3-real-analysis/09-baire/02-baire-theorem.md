---
title: Il teorema di Baire sulla categoria
source: content/N3-real-analysis/09-baire/02-baire-theorem.md
source_hash: "b62f7fe9"
translator: agent
reviewed_by: ""
---

La dimostrazione nella @sec:cmpl-nested costruiva un punto che evita ogni termine di una successione, con palle chiuse incapsulate in uno spazio completo. La stessa costruzione, data una quantità numerabile di aperti densi, dà un punto che sta in tutti. Questo è il teorema di Baire.

::: theorem thm:baire-category (Teorema di Baire sulla categoria)
Sia $X$ uno spazio metrico completo e siano $U_1, U_2, U_3, \dots$ aperti densi di $X$. Allora l'intersezione $\bigcap_{n \ge 1} U_n$ è densa in $X$.
:::

::: proof
Sia $W$ un aperto non vuoto di $X$. Troviamo un punto di $\bigcap_n U_n$ in $W$. Indichiamo con $\overline{B}(c, r) = \{ x : d(x, c) \le r \}$ la palla chiusa. È un insieme chiuso, di diametro al più $2r$. Se la palla aperta $B(c, 2r)$ è contenuta in un aperto $V$, allora $\overline{B}(c, r) \subseteq V$.

Poiché $U_1$ è denso, interseca l'aperto non vuoto $W$, e $W \cap U_1$ è aperto e non vuoto. Quindi contiene una palla aperta $B(c_1, 2r_1)$ con $0 < r_1 \le 1$. Poniamo $B_1 = \overline{B}(c_1, r_1)$, così che $B_1 \subseteq W \cap U_1$.

Sia $n \ge 2$ e sia $B_{n-1} = \overline{B}(c_{n-1}, r_{n-1})$ già scelta. La palla aperta $B(c_{n-1}, r_{n-1})$ è non vuota e aperta, e interseca l'insieme denso $U_n$. Quindi l'aperto $B(c_{n-1}, r_{n-1}) \cap U_n$ è non vuoto e contiene una palla aperta $B(c_n, 2r_n)$ con $0 < r_n \le r_{n-1}/2$. Poniamo $B_n = \overline{B}(c_n, r_n)$. Allora
$$ B_n \subseteq B_{n-1} \cap U_n , \qquad r_n \le 2^{1-n} . $$ {#eq:baire-nested}

Gli insiemi $B_n$ sono non vuoti, chiusi e incapsulati, e i loro diametri sono al più $2r_n \to 0$. Poiché $X$ è completo, hanno un punto comune $x$ per il teorema dell'intersezione di Cantor (@thm:cmpl-cantor-intersection). Per ogni $n$, $x \in B_n \subseteq U_n$ per l'@eq:baire-nested, e $x \in B_1 \subseteq W$. Quindi $W$ interseca $\bigcap_n U_n$. Poiché $W$ era un aperto non vuoto qualsiasi, $\bigcap_n U_n$ è denso.
:::

::: lean thm:baire-category
:::

La @fig:baire-nested-balls mostra la costruzione nel piano, dove ogni $U_n$ è il complementare di una curva. Le curve sono chiuse e non contengono dischi, quindi i loro complementari sono aperti densi.

::: figure fig:baire-nested-balls {fig=n3-baire-nested-balls width=0.8}
La dimostrazione del @thm:baire-category nel piano, con $U_n$ complementare della curva $C_n$. (a) La palla $B_1$ evita la curva $C_1$, e la palla $B_2$ al suo interno evita $C_2$. (b) Il quadrato tratteggiato di (a), ingrandito: $B_3$ è contenuta in $B_2$ ed evita $C_3$, e $B_4$ è contenuta in $B_3$ ed evita $C_4$. Ogni raggio è meno della metà del precedente, così le palle si restringono verso un punto che non appartiene a nessuna delle curve.
:::

Il teorema richiede entrambe le ipotesi. Nello spazio $\mathbb{Q}$, che non è completo, gli insiemi $U_q = \mathbb{Q} \setminus \{q\}$ sono aperti e densi poiché nessun razionale è isolato in $\mathbb{Q}$. Sono una quantità numerabile e la loro intersezione è vuota. Serve inoltre che gli aperti siano una quantità numerabile: in $\mathbb{R}$ gli aperti densi $\mathbb{R} \setminus \{x\}$, uno per ogni reale $x$, hanno intersezione vuota.

## Forme equivalenti

Il teorema ha diverse forme, che seguono dal @thm:baire-category e dalla @prop:baire-residual-dense-open.

::: corollary cor:baire-category (Forme del teorema di Baire sulla categoria)
Sia $X$ uno spazio metrico completo non vuoto.

1. Ogni insieme residuale di $X$ è denso in $X$. In particolare è non vuoto.
2. Nessun aperto non vuoto di $X$ è magro in $X$. In particolare $X$ non è magro in se stesso.
3. Se $X = \bigcup_{n \ge 1} F_n$ con ogni $F_n$ chiuso, allora l'aperto $\bigcup_n \operatorname{int} F_n$ è denso in $X$. In particolare qualche $F_n$ ha interno non vuoto.
:::

::: proof
1. Un insieme residuale contiene un'intersezione $\bigcap_n U_n$ di aperti densi per la @prop:baire-residual-dense-open. Questa intersezione è densa per il @thm:baire-category, e lo è ogni insieme che la contiene. Un sottoinsieme denso di uno spazio non vuoto è non vuoto.
2. Sia $U$ un aperto non vuoto e magro. Allora $X \setminus U$ è residuale, quindi è denso per il punto 1. Ma non incontra l'aperto non vuoto $U$, il che contraddice la sua densità.
3. L'insieme $A_n = F_n \setminus \operatorname{int} F_n$ è chiuso, come intersezione di $F_n$ con il chiuso $X \setminus \operatorname{int} F_n$. Il suo interno è vuoto: un aperto contenuto in $A_n$ sta in $F_n$, quindi in $\operatorname{int} F_n$, e insieme non incontra $\operatorname{int} F_n$. Quindi ogni $A_n$ è raro. Sia $V$ l'aperto $X \setminus \overline{\bigcup_n \operatorname{int} F_n}$. Ogni punto di $V$ appartiene a qualche $F_n$ e a nessun $\operatorname{int} F_n$, quindi appartiene a qualche $A_n$. Quindi $V \subseteq \bigcup_n A_n$ è magro, e $V = \varnothing$ per il punto 2. Ciò dice che $\bigcup_n \operatorname{int} F_n$ è denso.
:::

::: lean cor:baire-category
:::

Il punto 3 è la forma usata nella maggior parte delle applicazioni. Nelle sezioni successive gli insiemi chiusi $F_n$ si scelgono con una maggiorazione che dipende da $n$, e poi il punto 3 dà una palla su cui la maggiorazione vale.

## Spazi di Baire

La conclusione del @thm:baire-category parla solo di aperti e di insiemi densi. Vale anche in alcuni spazi che non sono completi, e conviene darle un nome.

::: definition def:baire-space (Spazio di Baire)
Uno spazio metrico $X$ è uno **spazio di Baire** quando ogni intersezione numerabile di aperti densi di $X$ è densa in $X$.
:::

::: lean def:baire-space
:::

Quindi il @thm:baire-category dice che ogni spazio metrico completo è uno spazio di Baire. Le dimostrazioni della @prop:baire-residual-dense-open e del @cor:baire-category usano solo questa proprietà, quindi il corollario vale in ogni spazio di Baire non vuoto.

::: example ex:baire-spaces (Spazi di Baire)
1. Gli spazi $\mathbb{R}^n$, $C[a, b]$ con la distanza uniforme (@cor:cmpl-continuous-functions), gli spazi di Banach del Capitolo 7 e i sottoinsiemi chiusi di questi spazi sono completi (@thm:cmpl-closed-subspace). Quindi sono spazi di Baire.
2. Lo spazio $\mathbb{Q}$ non è uno spazio di Baire, come mostrato sopra. È magro in se stesso (@ex:baire-meagre).
3. L'intervallo $(0, 1)$ con la distanza $|x - y|$ non è completo. L'applicazione $h(t) = \tan(\pi t - \tfrac{\pi}{2})$ è una biiezione continua su $\mathbb{R}$ con inversa continua. Manda aperti in aperti e insiemi densi in insiemi densi, in entrambe le direzioni. Quindi $(0, 1)$ è uno spazio di Baire, poiché $\mathbb{R}$ lo è.
:::

Il terzo esempio mostra che la proprietà di Baire è una proprietà degli aperti, mentre la completezza dipende dalla metrica.

## Categoria e grandezza

Nel linguaggio di Baire, un insieme magro è di prima categoria, e un insieme che non è magro è di seconda categoria. Il teorema dice che uno spazio completo non vuoto è di seconda categoria in se stesso, e questo spiega il suo nome. Un insieme magro è piccolo, e un insieme residuale è grande, in un senso diverso da quello che si basa sul conteggio. Il Capitolo 13 introduce un terzo senso, gli insiemi di misura nulla. Questo senso e quello della categoria non coincidono, e il libro di Oxtoby li confronta [@oxtoby1980].

::: check chk:baire-theorem
1. Nella dimostrazione del @thm:baire-category, perché si usano le palle chiuse $B_n$ e non le palle aperte $B(c_n, r_n)$?
2. Sia $F_n = [\tfrac1n, 1]$ per $n \ge 1$, insieme a $F_0 = \{0\}$. Questi insiemi chiusi coprono $[0, 1]$. Quanti di essi hanno interno non vuoto?
3. L'insieme $\mathbb{N}$ con la distanza $|m - n|$ è uno spazio di Baire?
:::
