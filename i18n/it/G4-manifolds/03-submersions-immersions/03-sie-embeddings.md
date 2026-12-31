---
title: Embedding
source: content/G4-manifolds/03-submersions-immersions/03-sie-embeddings.md
source_hash: "44d1b5a9"
translator: agent
reviewed_by: ""
---

Un'immersione iniettiva mette in $N$ una copia di $M$ senza spigoli e che non incontra se stessa. Può comunque non essere una buona copia. L'immagine può tornare vicina a se stessa, così che la topologia dell'immagine come sottoinsieme di $N$ non è la topologia di $M$. Questa sezione definisce il caso buono e dà due esempi del caso cattivo.

## Embedding lisci

::: definition def:sie-smooth-embedding (Embedding liscio)
Un **embedding liscio** è un'applicazione liscia $F \colon M \to N$ che è un'immersione e un [[top-embedding|embedding topologico]], cioè un omeomorfismo di $M$ sull'immagine $F(M)$ come sottospazio di $N$ (@def:tmap-embedding).
:::

::: lean def:sie-smooth-embedding
:::

Le due condizioni sono indipendenti. La cuspide $t \mapsto (t^2, t^3)$ della @sec:sie-rank è un embedding topologico di $\mathbb{R}$ in $\mathbb{R}^2$, con inversa continua $(x, y) \mapsto y^{1/3}$ sulla sua immagine, ma non è un'immersione in $0$. I due esempi seguenti sono immersioni iniettive che non sono embedding topologici.

La figura a otto $\beta(t) = (\sin 2t, \sin t)$ dell'@ex:sie-figure-eight, sull'intervallo $(-\pi, \pi)$, è un'immersione iniettiva. La sua immagine $E$ è la curva completa, con l'origine $\beta(0) = (0, 0)$ come punto di incrocio. Per $t \to \pm\pi$ il punto $\beta(t)$ ritorna all'origine, lungo l'altro ramo.

::: proposition prop:sie-figure-eight (La figura a otto non è un embedding) {lean="none: this library has not stated it yet"}
L'immersione iniettiva $\beta \colon (-\pi, \pi) \to \mathbb{R}^2$, $\beta(t) = (\sin 2t, \sin t)$, non è un embedding liscio.
:::

::: proof
L'immagine $E = \beta\big( (-\pi, \pi) \big)$ è anche l'immagine $\beta\big( [-\pi, \pi] \big)$ di un intervallo compatto, poiché $\beta(\pm\pi) = (0, 0) = \beta(0)$. Quindi $E$ è compatta. L'intervallo $(-\pi, \pi)$ non è compatto. Quindi $\beta$ non è un omeomorfismo su $E$.

Una seconda dimostrazione mostra dove sta il guaio, e la @fig:sie-figure-eight la illustra. L'insieme $I = (-0.2, 0.2)$ è aperto in $(-\pi, \pi)$. Se $\beta$ fosse un omeomorfismo su $E$, l'insieme $\beta(I)$ sarebbe aperto in $E$, quindi esisterebbe un disco $D$ attorno all'origine tale che $D \cap E \subseteq \beta(I)$. Ma $\beta(t) \to (0, 0)$ per $t \to \pi$, quindi $D$ contiene punti $\beta(t)$ con $t$ vicino a $\pi$, e questi non appartengono a $\beta(I)$ poiché $\beta$ è iniettiva.
:::

::: figure fig:sie-figure-eight {fig=g4-sie-figure-eight width=1.0}
La figura a otto non è un embedding. (a) L'immagine $E$ di $\beta(t) = (\sin 2t, \sin t)$ e un disco attorno all'origine. Il disco incontra $E$ in un breve arco attraverso $\beta(0)$ e anche in due archi che provengono dagli estremi dell'intervallo. (b) La controimmagine del disco in $(-\pi, \pi)$: tre intervalli, uno al centro e due agli estremi.
:::

Nella figura, la controimmagine di ogni disco attorno all'origine è fatta di tre pezzi di $(-\pi, \pi)$, due dei quali agli estremi. Quindi la topologia di $E$ vicino all'origine non è la topologia dell'intervallo.

## La retta densa sul toro

Il toro $T^2 = S^1 \times S^1 \subseteq \mathbb{C}^2$ è una varietà di dimensione $2$. Una retta di pendenza irrazionale si avvolge attorno ad esso e non si chiude mai, come mostra la @fig:sie-dense-line.

::: proposition prop:sie-dense-line (La retta densa) {lean="none: this library has not stated it yet"}
Sia $\alpha$ un numero irrazionale e sia $\gamma \colon \mathbb{R} \to T^2$, $\gamma(t) = \big( e^{2\pi i t}, e^{2\pi i \alpha t} \big)$. Allora $\gamma$ è un'immersione iniettiva, la sua immagine è densa in $T^2$ e $\gamma$ non è un embedding liscio.
:::

::: proof
*Immersione.* La velocità $\gamma'(t) = \big( 2\pi i e^{2\pi i t}, 2\pi i\alpha e^{2\pi i \alpha t} \big)$ non è nulla.

*Iniettiva.* Se $\gamma(s) = \gamma(t)$, allora $s - t$ e $\alpha(s - t)$ sono numeri interi. Se $s \neq t$, allora $\alpha = \alpha(s - t)/(s - t)$ è razionale, il che è falso. Quindi $s = t$.

*Densa.* Per un intero $k$ sia $\{k\alpha\}$ la parte frazionaria di $k\alpha$. I numeri $\{k\alpha\}$ per $k \in \mathbb{Z}$ sono distinti, per lo stesso ragionamento. Fissa $N \ge 1$. Tra gli $N + 1$ numeri $\{k\alpha\}$ per $0 \le k \le N$, due cadono nello stesso intervallo $[j/N, (j+1)/N)$, per il principio dei cassetti. La loro differenza dà un intero $q$ con $0 < |q| \le N$ e $\{q\alpha\}$ in $(0, 1/N)$ oppure $(1 - 1/N, 1)$. Quindi i multipli di $q\alpha$ modulo $1$ hanno passi più corti di $1/N$ e incontrano ogni intervallo di lunghezza $1/N$. Ora prendi un punto $(e^{2\pi i a}, e^{2\pi i b})$ di $T^2$. I punti $\gamma(a + k)$ per $k \in \mathbb{Z}$ sono $(e^{2\pi i a}, e^{2\pi i (\alpha a + \alpha k)})$, e i secondi angoli $\alpha a + \alpha k$ si avvicinano a $b$ modulo $1$ di meno di $1/N$. Poiché $N$ è arbitrario, il punto è un limite di punti di $\gamma(\mathbb{R})$.

*Non è un embedding.* Sia $I = (-1/2, 1/2)$. Allora $\gamma(I)$ non è aperto nell'immagine $\gamma(\mathbb{R})$. Ogni intorno di $\gamma(0)$ in $T^2$ contiene punti $\gamma(t)$ con $|t| \ge 1/2$. Per l'argomento di densità applicato con $a = 0$, $b = 0$, esistono interi $k \ne 0$ con $\alpha k$ vicino a un intero quanto si vuole, e allora $\gamma(k)$ è vicino a $\gamma(0)$.
:::

::: figure fig:sie-dense-line {fig=g4-sie-dense-line width=1.0}
La retta $\gamma(t)$ di pendenza $\alpha = \sqrt{2}$ sul toro, disegnata nel quadrato $[0, 1)^2$ degli angoli divisi per $2\pi$, per $0 \le t \le 3$, $10$ e $40$. I segmenti si avvicinano man mano che $t$ cresce, e l'immagine incontra ogni piccola cella del quadrato.
:::

L'immagine di $\gamma$ ha gli stessi punti di un sottoinsieme denso di $T^2$, ma come varietà è una retta. La topologia di $T^2$ non se ne accorge, poiché ogni insieme aperto di $T^2$ incontra l'immagine in infiniti brevi archi.

## Immersioni iniettive proprie

La compattezza, o più in generale l'essere propria, esclude tutti e due gli esempi. Ricorda che un'applicazione continua è [[proper-map|propria]] quando la controimmagine di ogni insieme compatto è compatta (@def:tcpt-proper).

::: theorem thm:sie-proper-embedding (Le immersioni iniettive proprie sono embedding)
Sia $F \colon M \to N$ un'immersione iniettiva. Se $F$ è propria, allora $F$ è un embedding liscio e $F(M)$ è chiuso in $N$. In particolare, ogni immersione iniettiva di una varietà compatta è un embedding liscio.
:::

::: proof
Una varietà è di Hausdorff e localmente compatta. Un'applicazione propria in uno spazio di Hausdorff localmente compatto è chiusa, per la @prop:tcpt-proper-closed. Quindi $F$ manda insiemi chiusi in insiemi chiusi, e $F(M)$ è chiuso. L'applicazione $F \colon M \to F(M)$ è una biiezione continua, e manda gli insiemi chiusi di $M$ in insiemi chiusi in $N$, quindi chiusi in $F(M)$. Quindi la sua inversa è continua, e $F$ è un omeomorfismo su $F(M)$. Se $M$ è compatta, la controimmagine di un insieme compatto $K$ è un sottoinsieme chiuso di $M$, perché $K$ è chiuso nello spazio di Hausdorff $N$, quindi è compatta e $F$ è propria.
:::

::: lean thm:sie-proper-embedding
:::

L'iniettività è necessaria. L'applicazione $S^1 \to \mathbb{R}^2$, $e^{it} \mapsto (\sin 2t, \sin t)$, è un'immersione di una varietà compatta, ma non è iniettiva, poiché $e^{i0}$ e $e^{i\pi}$ vanno tutti e due all'origine. L'applicazione $(e^{iu}, e^{iv}) \mapsto X(u, v)$ da $S^1 \times S^1$ a $\mathbb{R}^3$, con $X$ il toro dell'@eq:sie-upright-torus, è iniettiva, ed è un'immersione perché $\partial X/\partial u$ e $\partial X/\partial v$ sono indipendenti. Per il @thm:sie-proper-embedding è un embedding liscio.

Essere propria è una condizione sufficiente, non necessaria. L'inclusione dell'intervallo aperto $(0, 1)$ in $\mathbb{R}$ è un embedding liscio, poiché $(0, 1)$ ha la topologia di sottospazio. Non è propria: la controimmagine di $[0, 1]$ è $(0, 1)$, che non è compatto.

::: check chk:sie-embeddings
1. L'applicazione $t \mapsto (t, |t|)$ è un embedding liscio di $\mathbb{R}$ in $\mathbb{R}^2$?
2. L'applicazione $t \mapsto (\cos t, \sin t)$ da $(0, 2\pi)$ a $\mathbb{R}^2$ è un embedding liscio? È propria?
3. Nella @prop:sie-dense-line, che cosa succede se $\alpha = 1/2$?
:::
