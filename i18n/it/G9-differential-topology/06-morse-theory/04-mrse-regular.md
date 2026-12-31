---
title: Tra valori critici
source: content/G9-differential-topology/06-morse-theory/04-mrse-regular.md
source_hash: "6b1f9e79"
translator: agent
reviewed_by: ""
---

L'acqua che sale senza oltrepassare punti critici non cambia niente. La dimostrazione spinge in alto la parte inferiore lungo un campo vettoriale su cui $f$ cresce. Lo stesso campo dà due dischi in ogni punto critico, e i capitoli successivi li usano continuamente.

## Campi che puntano verso l'alto

::: definition def:mrse-gradient-like (Campo vettoriale di tipo gradiente) {lean="none: Mathlib has no Morse functions"}
Sia $f$ una funzione di Morse su una varietà $X$. Un **campo vettoriale di tipo gradiente** per $f$ è un campo vettoriale liscio $\xi$ su $X$ con due proprietà.

1. $\xi f > 0$ in ogni punto che non è critico.
2. In ogni punto critico esiste una carta di Morse @eq:mrse-normal-form in cui $\xi = (-x_1, \dots, -x_\lambda, x_{\lambda+1}, \dots, x_n)$ vicino all'origine.
:::

Nella carta della proprietà 2 il gradiente di $f$ rispetto alla metrica euclidea è $2\xi$. Il gradiente rispetto a qualsiasi metrica riemanniana ha anch'esso la proprietà 1. La proprietà 2 è una comodità: con essa conosciamo esattamente il flusso vicino a un punto critico. Scrivi $\theta_t$ per il flusso di $\xi$. Vicino a un punto critico, con $\mathbf{x} \in \mathbb{R}^\lambda$ per le prime $\lambda$ coordinate e $\mathbf{y} \in \mathbb{R}^{n-\lambda}$ per le altre,
$$ \theta_t(\mathbf{x}, \mathbf{y}) = (e^{-t}\mathbf{x}, e^t \mathbf{y}) , \qquad f = c - |\mathbf{x}|^2 + |\mathbf{y}|^2 , \qquad \xi f = 2|\mathbf{x}|^2 + 2|\mathbf{y}|^2 . $$ {#eq:mrse-local-flow}

::: lemma lem:mrse-gradient-like (Esistenza dei campi di tipo gradiente) {lean="none: Mathlib has no Morse functions"}
Ogni funzione di Morse $f$ su $X$ con un numero finito di punti critici ammette un campo vettoriale di tipo gradiente.
:::

::: proof
In ogni punto critico $p_i$ prendi una carta di Morse con dominio $U_i$ e in essa una palla chiusa $B_i$ attorno a $p_i$. Rendi gli $U_i$ abbastanza piccoli da essere disgiunti. Su $U_i$ sia $\xi_i$ il campo della proprietà 2. Ogni punto non critico $q$ ha un intorno aperto $O_q$ che non incontra nessuno dei $B_i$, con un campo $\xi_q$ su $O_q$ tale che $\xi_q f > 0$. Per ottenerlo prendi una carta in cui una certa derivata parziale di $f$ in $q$ non è $0$, e il campo coordinato con il segno opportuno. Questo funziona anche nei punti di bordo. Sia $\xi$ la somma di questi campi con una partizione dell'unità subordinata a tutti gli $U_i$ e a tutti gli $O_q$ come pesi. Su $B_i$ un solo peso non è $0$, quindi lì $\xi = \xi_i$. In un punto non critico $\xi f$ è una somma di termini tutti maggiori o uguali a $0$, di cui uno è positivo.
:::

Se $f$ è costante su ogni componente di $\partial X$, allora $\xi$ non è mai tangente al bordo, poiché lì $\xi f > 0$. Così per le funzioni del @cor:mrse-cobordism il campo punta verso l'interno lungo $V$ e verso l'esterno lungo $V'$.

## La struttura a prodotto

Per una funzione $f$ su $X$ scriviamo $X_a$ per l'insieme $\{ f \leq a \}$. Se $a$ è un valore regolare, lo chiamiamo una **varietà di sottolivello**: per $\partial X = \emptyset$ è una varietà con bordo $f^{-1}(a)$ per la @prop:msrd-sublevel.

::: theorem thm:mrse-regular-interval (Nessun valore critico, nessuna variazione) {lean="none: Mathlib has no deformation of sublevel sets by a flow"}
Sia $f \colon X \to \mathbb{R}$ liscia e $a < b$. Supponi che $W = f^{-1}([a, b])$ sia compatta e non contenga alcun punto critico di $f$.

1. Sia $\partial X = \emptyset$, oppure sia $\partial X \cap W$ un'unione di componenti di $\partial X$. Nel secondo caso supponi che ognuna di queste componenti abbia una di due proprietà: $f = a$ su di essa e $f \geq a$ vicino ad essa, oppure $f = b$ su di essa e $f \leq b$ vicino ad essa. Allora esiste un diffeomorfismo $\Phi \colon f^{-1}(a) \times [a, b] \to W$ con $\Phi(q, a) = q$ e $f(\Phi(q, t)) = t$, e $X_a$ è un [[deformation-retraction|retracto di deformazione]] di $X_b$.
2. Sia $U$ un intorno di $W$ con $U \cap \partial X = \emptyset$. Allora esiste un diffeomorfismo di $X$ che manda $X_a$ su $X_b$ e coincide con l'identità fuori da $U$.

Se $\xi$ è un campo di tipo gradiente per $f$, possiamo scegliere $\Phi$ in modo che le curve $t \mapsto \Phi(q, t)$ seguano le linee di flusso di $\xi$.
:::

::: proof
Sia $\xi$ un campo di tipo gradiente, oppure qualsiasi campo con $\xi f > 0$ su $W$, per esempio un gradiente. In un intorno di $W$ si ha $\xi f > 0$, e lì poni $\eta = \xi/(\xi f)$. Allora $\eta f = 1$: lungo $\eta$ il valore di $f$ cresce con velocità $1$.

*Parte 1 con $\partial X \cap W = \emptyset$.* Prendi una funzione liscia $\beta \colon X \to [0, 1]$ con $\beta = 1$ su un intorno di $W$. Il suo supporto sia compatto e contenuto in questo intorno e dentro $X \setminus \partial X$. Il campo $\beta\eta$, prolungato per $0$, ha supporto compatto in $X \setminus \partial X$. È quindi completo (@thm:vff-compact-complete). Sia $\sigma_t$ il suo flusso. Finché una curve è in $W$, il valore di $f$ cresce con velocità $1$. Così la curva da $q \in f^{-1}(a)$ resta in $W$ per $0 \leq t \leq b - a$, e all'indietro la curva da $p \in W$ raggiunge il livello $a$ dopo il tempo $f(p) - a$. Quindi
$$ \Phi(q, t) = \sigma_{t-a}(q) , \qquad \Phi^{-1}(p) = \bigl( \sigma_{a - f(p)}(p), f(p) \bigr) $$ {#eq:mrse-phi}
sono applicazioni lisce inverse l'una dell'altra.

*Parte 1 con bordo.* L'insieme $W$ è una varietà compatta con bordo $f^{-1}(a) \sqcup f^{-1}(b)$. Vicino a un punto del bordo di $X$ questa è l'ipotesi. Vicino agli altri punti è l'argomento della @prop:msrd-sublevel. Sia $D$ il doppio di $W$ (@def:tubn-double), una varietà chiusa che contiene $W$ come sottovarietà con bordo. Con carte e una partizione dell'unità, prolunga $f|_W$ e $\eta|_W$ a una funzione liscia e a un campo liscio su $D$. Il campo è completo. In un punto di $f^{-1}(a)$ si ha $df \neq 0$ e $f \geq a$ su $W$. Quindi vicino a questo punto $W$ è l'insieme $f \geq a$ in $D$. Una curva di $\eta$ che parte da lì ha $f' = 1$ all'inizio, quindi entra in $W$. In $W$ il valore di $f$ cresce con velocità $1$, quindi la curva resta in $W$ finché raggiunge il livello $b$. All'indietro vale lo stesso con $b$ e $a$ scambiati. Quindi l'@eq:mrse-phi dà di nuovo il diffeomorfismo.

*La retrazione.* Sia $r_s(p) = p$ per $p \in X_a$ e $r_s(\Phi(q, t)) = \Phi(q, (1 - s)t + sa)$. Le due formule coincidono su $f^{-1}(a)$, e $X_a$ e $W$ sono chiusi. Quindi $r_s$ è continua. È l'identità per $s = 0$, fissa $X_a$, e $r_1$ manda $X_b$ in $X_a$.

*Parte 2.* Scegli $\beta$ come prima, con supporto anche in $U$. Lungo il flusso $\sigma_t$ di $\beta\eta$ il valore di $f$ cresce con una velocità in $[0, 1]$. Quindi $\sigma_{b-a}$ manda $X_a$ in $X_b$. All'indietro, per un punto di $W$ il valore di $f$ scende con velocità $1$ finché arriva al livello $a$, e poi $f$ non cresce. Quindi $\sigma_{a-b}$ manda $X_b$ in $X_a$. Quindi $\sigma_{b-a}(X_a) = X_b$.
:::

La compattezza di $W$ è necessaria. Togli un punto $q$ di un livello tra $a$ e $b$. Non c'è ancora nessun punto critico, ma la linea di flusso che termina in $q$ non raggiunge il livello $b$. La @fig:mrse-flow (a) mostra $W$ con le sue linee di flusso.

::: figure fig:mrse-flow {fig=g9-mrse-flow width=0.95}
Linee di flusso di un campo di tipo gradiente sul toro. (a) Tra i due punti di sella nessun valore critico cade in $[a, b]$, e le linee di flusso danno la struttura a prodotto. (b) Una carta di Morse in un punto di sella $p$, con il disco discendente, qui un segmento che termina sul livello $a$, e il disco ascendente, che termina sul livello $b$.
:::

::: example ex:mrse-cobordism-product (Un cobordismo senza punti critici)
Sia $X$ compatta con $\partial X = V \sqcup V'$, e supponi che la funzione $f$ del @cor:mrse-cobordism non abbia punti critici. Allora $W = X$ per $a = 0$ e $b = 1$, e $X$ è diffeomorfa a $V \times [0, 1]$. In particolare $V \cong V'$. Quindi per dimostrare che una varietà è un prodotto basta eliminare i punti critici di una funzione. Il Capitolo 9 lo fa.
:::

## I due dischi di un punto critico

::: definition def:mrse-discs (Disco discendente e disco ascendente) {lean="none: Mathlib has no Morse functions"}
Sia $f$ una funzione di Morse su $X$ con un campo di tipo gradiente $\xi$, e sia $p$ un punto critico di valore $c$. Sia $a < c < b$ tale che $f^{-1}([a, b])$ sia compatta, non incontri $\partial X$ oppure lo incontri solo come nella parte 1 del @thm:mrse-regular-interval, e contenga punti critici sul livello $c$ soltanto.

- Il **disco discendente** $D_-(p)$ verso il livello $a$ è l'insieme di $p$ e di tutti i $q \in f^{-1}([a, c])$ con $\theta_t(q) \to p$ per $t \to \infty$.
- Il **disco ascendente** $D_+(p)$ verso il livello $b$ è l'insieme di $p$ e di tutti i $q \in f^{-1}([c, b])$ con $\theta_t(q) \to p$ per $t \to -\infty$.
:::

::: proposition prop:mrse-discs (I dischi sono dischi) {lean="none: Mathlib has no Morse functions"}
Sia $p$ di indice $\lambda$ e sia $n = \dim X$.

1. $D_-(p)$ è l'immagine di un embedding liscio $D^\lambda \to X$ che manda il centro in $p$ e $S^{\lambda-1}$ in una sfera incorporata $S_-(p)$ in $f^{-1}(a)$. Solo i punti di $S_-(p)$ stanno sul livello $a$. Allo stesso modo $D_+(p)$ è un disco incorporato di dimensione $n - \lambda$, la cui sfera di bordo $S_+(p)$ sta in $f^{-1}(b)$.
2. I due dischi si incontrano solo in $p$, e lì sono trasversali. L'hessiana è definita negativa su $T_pD_-(p)$ e definita positiva su $T_pD_+(p)$.
3. I dischi dello stesso tipo che stanno in punti critici diversi sul livello $c$ sono disgiunti.
:::

::: proof
Prendi una carta di Morse in $p$ come nell'@eq:mrse-local-flow, e $\varepsilon > 0$ tale che essa contenga la palla $|\mathbf{x}|^2 + |\mathbf{y}|^2 \leq 2\varepsilon$ e $c - \varepsilon > a$. Una linea di flusso che tende a $p$ per $t \to \infty$ sta in questa palla da un certo istante in poi. Per l'@eq:mrse-local-flow lì ha $\mathbf{y} = \mathbf{0}$. Quindi per $f \geq c - \varepsilon$ il disco discendente è l'insieme $\{ \mathbf{y} = \mathbf{0}, |\mathbf{x}|^2 \leq \varepsilon \}$, e tutti gli altri suoi punti stanno sulle linee di flusso per la sfera $|\mathbf{x}|^2 = \varepsilon$.

Ora segui queste linee verso il basso. Per un versore $u \in \mathbb{R}^\lambda$ e $0 < s \leq \sqrt{c - a}$ sia $\Psi(su)$ il punto sulla linea di flusso per $(\sqrt{\varepsilon}\, u, \mathbf{0})$ di valore $c - s^2$, e sia $\Psi(\mathbf{0}) = p$. Per $s^2 \leq \varepsilon$ questo è il punto $(su, \mathbf{0})$ della carta, quindi $\Psi$ è un embedding liscio vicino al centro. Per $s^2 > \varepsilon/2$ si ha $\Psi(su) = \Phi\bigl(\Sigma(u), c - s^2\bigr)$, dove $\Phi$ è il diffeomorfismo del @thm:mrse-regular-interval per i livelli da $a$ a $c - \varepsilon/2$, lungo le linee di flusso di $\xi$. Qui $\Sigma(u) \in f^{-1}(a)$ è il punto sotto $(\sqrt{\varepsilon}\, u, \mathbf{0})$. L'applicazione $\Sigma$ è un embedding della sfera, poiché muoversi lungo le linee di flusso da un livello a uno più basso è un diffeomorfismo. Quindi $\Psi$ è un'immersione iniettiva di un disco compatto, quindi un embedding. La sua immagine è $D_-(p)$. Per $D_+(p)$ sostituisci $f$ con $-f$ e $\xi$ con $-\xi$.

Su $D_-(p)$ si ha $f \leq c$ e su $D_+(p)$ si ha $f \geq c$, con uguaglianza solo in $p$. Quindi la parte 2 si legge nella carta: gli spazi tangenti in $p$ sono gli spazi $\mathbf{y} = \mathbf{0}$ e $\mathbf{x} = \mathbf{0}$. Una linea di flusso ha al più un limite per $t \to \infty$, e questo dà la parte 3.
:::

Per un punto critico di indice $0$ il disco discendente è il punto $p$, e $S_-(p)$ è vuoto. Per indice $n$ è un intorno di $p$. La @fig:mrse-flow (b) mostra il caso $n = 2$, $\lambda = 1$. Il Capitolo 7 rende spesso il disco discendente, e il Capitolo 9 sposta $S_-(p)$ nel livello finché incontra la sfera ascendente di un altro punto critico in un punto.

## Due punti critici

::: theorem thm:mrse-reeb (Teorema della sfera di Reeb) {lean="none: Mathlib has no Morse functions"}
Sia $M$ una varietà chiusa di dimensione $n$ che ammette una funzione di Morse con esattamente due punti critici. Allora $M$ è omeomorfa a $S^n$.
:::

Questo è il **teorema della sfera di Reeb**.

::: proof
Per $n = 0$ la varietà $M$ è fatta di due punti, e lo stesso vale per $S^0$. Sia $n \geq 1$. Allora $f$ non è costante, quindi i punti critici sono un minimo $p$ e un massimo $q$, con $f(p) = a$ e $f(q) = b$. I loro indici sono $0$ e $n$.

In una carta di Morse in $p$ si ha $f = a + |\mathbf{y}|^2$. Il complemento del dominio della carta è compatto, e $f > a$ su di esso. Quindi per $\varepsilon > 0$ piccolo l'insieme $M_{a+\varepsilon}$ sta nella carta, ed è il disco $|\mathbf{y}|^2 \leq \varepsilon$. Allo stesso modo $\{ f \geq b - \varepsilon \}$ è un disco $D_2$. Per il @thm:mrse-regular-interval l'insieme $D_1 = M_{b-\varepsilon}$ è diffeomorfo a $M_{a+\varepsilon}$, quindi è anch'esso un disco. Quindi $M = D_1 \cup D_2$, e i due dischi (@fig:mrse-reeb) si incontrano esattamente nel loro bordo comune $f^{-1}(b - \varepsilon)$.

Siano $g_1 \colon D_1 \to D^n$ e $g_2 \colon D_2 \to D^n$ diffeomorfismi. L'applicazione $h = g_1 \circ g_2^{-1}$ su $S^{n-1}$ è un diffeomorfismo di $S^{n-1}$. Prolungala al cono: sia $H(tu) = t\,h(u)$ per $u \in S^{n-1}$ e $0 \leq t \leq 1$. Questo è un omeomorfismo di $D^n$. Allora $g_1$ su $D_1$ e $H \circ g_2$ su $D_2$ coincidono su $D_1 \cap D_2$. Consideriamo il primo disco come l'emisfera inferiore di $S^n$ e il secondo come l'emisfera superiore. Quindi le due applicazioni insieme formano una biiezione continua dello spazio compatto $M$ su $S^n$, e quindi un omeomorfismo.
:::

::: figure fig:mrse-reeb {fig=g9-mrse-reeb width=0.9}
La dimostrazione del @thm:mrse-reeb. (a) Due dischi con un diffeomorfismo $h$ tra i loro bordi. (b) Il prolungamento $H(tu) = t\,h(u)$ di $h$ al disco. Le immagini dei raggi sono rette, e in generale l'immagine della griglia ha uno spigolo al centro.
:::

L'applicazione $H$ è liscia lontano dal centro. Al centro ha una derivata solo se $h$ è la restrizione di un'applicazione lineare. Per questo il teorema dice «omeomorfa» e non «diffeomorfa», e questo non è una lacuna della dimostrazione. La Sezione 10.3 contiene funzioni con due punti critici su varietà di dimensione $7$ che non sono diffeomorfe a $S^7$. Il teorema resta valido anche se i due punti critici possono essere degeneri, ma allora il lemma di Morse non mostra che $M_{a+\varepsilon}$ è un disco, e la dimostrazione è più difficile [@milnor1963, Sezione 4].

::: check chk:mrse-regular
1. Quale campo di tipo gradiente ha $f(x, y) = x^2 - y^2$? Il gradiente di $f$ è del tipo del gradiente nel senso della @def:mrse-gradient-like?
2. Sia $M = \mathbb{R}^2 \setminus \{ \mathbf{0} \}$ e $f(x, y) = x$. Sono diffeomorfi $M_{-1}$ e $M_1$? Che cosa richiede il @thm:mrse-regular-interval e qui non è soddisfatto?
3. Quali sono i dischi discendenti dei quattro punti critici del toro in piedi, verso il livello critico inferiore successivo?
:::
