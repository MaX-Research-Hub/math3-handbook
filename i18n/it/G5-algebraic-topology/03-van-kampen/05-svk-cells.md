---
title: Attaccare celle
source: content/G5-algebraic-topology/03-van-kampen/05-svk-cells.md
source_hash: "2b93e7ba"
translator: agent
reviewed_by: ""
---

Il toro è la figura a otto con un disco incollato, e il suo gruppo è il gruppo libero su $a$ e $b$ con la singola relazione $a b a^{-1} b^{-1}$. Questa sezione dimostra che attaccare un disco aggiunge sempre la relazione data dalla sua parola di bordo, e che celle di dimensione superiore non cambiano niente. Così ogni gruppo è il gruppo di uno spazio.

## Un disco

Sia $X$ uno spazio connesso per archi e $\varphi \colon S^1 \to X$ un'applicazione. Attaccando un disco lungo $\varphi$ ottieni lo spazio di aggiunzione (@def:spq-adjunction)
$$ Y = X \cup_\varphi D^2 , $$
il quoziente di $X \sqcup D^2$ in cui ogni $z \in S^1$ viene incollato a $\varphi(z)$. G1 osserva che $X$ è un sottospazio di $Y$. Chiamiamo $Y$ il risultato dell'**attaccamento di una cella** lungo $\varphi$, e chiamiamo cella aperta $e$ l'immagine del disco aperto. Sia $x_0 = \varphi(1)$ e sia $[\varphi] \in \pi_1(X, x_0)$ la classe del laccio $s \mapsto \varphi(e^{2 \pi i s})$. La @fig:svk-attach-disc attacca un disco alla figura a otto.

::: figure fig:svk-attach-disc {fig=g5-svk-attach-disc width=0.9}
Un disco attaccato alla figura a otto. (a) La circonferenza di bordo del disco è divisa in quattro archi, etichettati $a$, $b$, $a^{-1}$ e $b^{-1}$. (b) L'applicazione di attaccamento manda i quattro archi una volta lungo i lacci $a$, $b$, $a$ in senso inverso e $b$ in senso inverso. (c) Il risultato è il toro. Il disco uccide la classe $[a][b][a]^{-1}[b]^{-1}$.
:::

::: theorem thm:svk-attach-cell (Attaccare un disco) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
L'inclusione $X \to Y$ induce un omomorfismo suriettivo $\pi_1(X, x_0) \to \pi_1(Y, x_0)$ il cui nucleo è la chiusura normale di $[\varphi]$. Quindi $\pi_1(Y, x_0) \cong \pi_1(X, x_0) / \langle\langle [\varphi] \rangle\rangle$.
:::

::: proof
Sia $c$ l'immagine del centro del disco, e siano $U = Y \setminus \{ c \}$ e $V = e$. Le loro controimmagini in $X \sqcup D^2$ sono $X \sqcup (D^2 \setminus \{ 0 \})$ e il disco aperto, quindi tutti e due sono aperti. L'insieme $V$ è un disco aperto, quindi è contraibile. L'omotopia radiale $(z, t) \mapsto (1 - t) z + t z / |z|$ di $D^2 \setminus \{ 0 \}$ fissa $S^1$, quindi con l'identità su $X$ rispetta l'incollaggio. La controimmagine di $U$ è aperta e satura, quindi l'applicazione quoziente si restringe a un'applicazione quoziente su $U$, come nell'@ex:htpy-punctured-torus. Per il @cor:htpy-quotient-homotopy l'omotopia dà una retrazione per deformazione di $U$ su $X$. Quindi $\pi_1(U, x_0) \cong \pi_1(X, x_0)$ per l'inclusione. L'intersezione $U \cap V$ è un disco aperto privato del suo centro, che è connesso per archi con gruppo $\mathbb{Z}$, generato da una circonferenza attorno al centro (@prop:htpy-punctured-space, @thm:fgrp-circle).

Il punto base del @thm:svk-van-kampen deve stare in $U \cap V$, quindi prendi $y_0$, l'immagine di $\frac12 \in D^2$. Sia $\lambda$ il laccio in $y_0$ che è l'immagine della circonferenza di raggio $\frac12$. Sia $\delta$ l'immagine del segmento da $\frac12$ a $1$, un cammino in $U$ da $y_0$ a $x_0$. Spingere la circonferenza di raggio $\frac12$ fino al raggio $1$ è un'omotopia in $U$ da $\lambda$ al laccio $\varphi$, il cui punto base si muove lungo $\delta$. Per la parte 1 del @thm:fgrp-homotopy-invariance, applicata a questa omotopia di applicazioni $S^1 \to U$, ottieni $[\lambda] = [\delta \cdot \varphi \cdot \bar{\delta}]$ in $\pi_1(U, y_0)$.

Applica ora il @thm:svk-van-kampen a $U$ e $V$ in $y_0$. Poiché $\pi_1(V)$ è banale, il prodotto amalgamato è il quoziente di $\pi_1(U, y_0)$ per la chiusura normale dell'immagine di $\pi_1(U \cap V)$, che è generata da $[\lambda]$. Quindi $\pi_1(Y, y_0) \cong \pi_1(U, y_0) / \langle\langle [\lambda] \rangle\rangle$. Il cambio di punto base lungo $\delta$ (@thm:fgrp-basepoint) è un isomorfismo, sia per $U$ che per $Y$, e manda $[\lambda]$ in $[\varphi]$. Quindi $\pi_1(Y, x_0) \cong \pi_1(U, x_0) / \langle\langle [\varphi] \rangle\rangle$, e $\pi_1(U, x_0) \cong \pi_1(X, x_0)$.
:::

Il teorema vale anche con molti dischi contemporaneamente. Siano $\varphi_\beta \colon S^1 \to X$ per $\beta \in B$, e sia $Y$ lo spazio $X$ con un disco attaccato lungo ogni $\varphi_\beta$. Scegli un cammino $h_\beta$ in $X$ da $x_0$ a $\varphi_\beta(1)$. Allora $\pi_1(Y, x_0)$ è il quoziente di $\pi_1(X, x_0)$ per la chiusura normale delle classi $[h_\beta \cdot \varphi_\beta \cdot \bar{h}_\beta]$. Un'altra scelta degli $h_\beta$ cambia la classe con una coniugazione, quindi la chiusura normale resta la stessa. Per la dimostrazione, sia $V_\beta$ lo spazio $Y$ privato dei centri di tutti i dischi tranne quello di $\beta$. Gli insiemi $V_\beta$ sono aperti e connessi per archi, e contengono $X$. Ognuno si retrae su $X$ con il disco $\beta$, come sopra, quindi il suo gruppo è $\pi_1(X) / \langle\langle [h_\beta \cdot \varphi_\beta \cdot \bar{h}_\beta] \rangle\rangle$ per il teorema. Due o tre di loro si incontrano in $Y$ privato di tutti i centri, che si retrae su $X$. Ora il @thm:svk-van-kampen identifica, nel prodotto libero di questi quozienti, le immagini di ogni elemento di $\pi_1(X)$. Il risultato è il quoziente di $\pi_1(X)$ per tutte le classi contemporaneamente.

## Parole su un poligono

Il disco nella @fig:svk-attach-disc è attaccato lungo una parola. Sia $w = x_1^{\varepsilon_1} \cdots x_k^{\varepsilon_k}$ una parola in un insieme $S$ di lettere, con $\varepsilon_i = \pm 1$, e sia $\bigvee_S S^1$ il bouquet con una circonferenza per ogni lettera. Dividi $S^1$ in $k$ archi uguali. Il *laccio della parola* è l'applicazione $\varphi_w \colon S^1 \to \bigvee_S S^1$ che percorre l'$i$-esimo arco una volta lungo la circonferenza $x_i$, in avanti se $\varepsilon_i = 1$ e all'indietro se $\varepsilon_i = -1$. La sua classe in $\pi_1 = F(S)$ è la forma ridotta di $w$ (@prop:svk-wedge).

Etichetta i $k$ lati di un poligono con le lettere di $w$ nell'ordine di lettura. L'incollaggio dà uno spazio: i lati con la stessa lettera vengono incollati in modo che le loro frecce coincidano, dove la lettera $x^{-1}$ indica una freccia in senso contrario alla lettura. Questo è l'incollaggio del quadrato fatto in G1 (@fig:spq-gluing-words).

::: lemma lem:svk-polygon (Un poligono è un bouquet con un disco) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
Supponi che ogni lettera di $S$ compaia in $w$ e che l'incollaggio metta tutti i vertici del poligono $P$ in una sola classe. Allora il poligono incollato $P/{\sim}$ è omeomorfo a $\bigvee_S S^1 \cup_{\varphi_w} D^2$.
:::

::: proof
Identifica $P$ con $D^2$, con i suoi vertici agli estremi dei $k$ archi. L'applicazione $\varphi_w$ manda due punti di bordo nello stesso punto esattamente quando $\sim$ li incolla. Si usa l'ipotesi sui vertici, che vanno tutti nel punto del bouquet. L'applicazione $\varphi_w$ è un'applicazione continua suriettiva sul bouquet, da uno spazio compatto a uno spazio di Hausdorff, quindi è chiusa e quindi un'applicazione quoziente (@prop:spq-closed-surjection). Ora manda $P \sqcup \bigvee_S S^1$ su $P/{\sim}$ con l'applicazione quoziente su $P$, e sul bouquet con l'applicazione che $\varphi_w$ e il @thm:spq-quotient-universal danno dal bordo. Questa è costante sulle classi dello spazio di aggiunzione, quindi dà un'applicazione continua da $\bigvee_S S^1 \cup_{\varphi_w} D^2$ a $P/{\sim}$. Nella direzione opposta, l'applicazione da $P$ allo spazio di aggiunzione è costante sulle classi di $\sim$, quindi dà un'applicazione continua inversa. Le due applicazioni sono inverse l'una dell'altra.
:::

::: example ex:svk-torus-cell (Di nuovo il toro)
Il quadrato con la parola $a b a^{-1} b^{-1}$ incolla tutti e quattro gli angoli in un solo punto, come si è verificato nel Capitolo 1. Per il @lem:svk-polygon il toro è la figura a otto con un disco attaccato lungo il laccio di $a b a^{-1} b^{-1}$, come nella @fig:svk-attach-disc. Per il @thm:svk-attach-cell e l'@ex:svk-figure-eight,
$$ \pi_1(T^2) \cong \langle a, b \mid a b a^{-1} b^{-1} \rangle \cong \mathbb{Z}^2 , $$
che è in accordo con la formula del prodotto del Capitolo 2 (@prop:fgrp-product, @prop:pres-z2).
:::

## Celle di dimensione superiore

::: proposition prop:svk-higher-cells (Celle di dimensione 3 e superiore) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
Sia $n \ge 3$, sia $\varphi \colon S^{n-1} \to X$ un'applicazione in uno spazio connesso per archi, e siano $Y = X \cup_\varphi D^n$ e $x_0 = \varphi(1, 0, \dots, 0)$. Allora l'inclusione induce un isomorfismo $\pi_1(X, x_0) \cong \pi_1(Y, x_0)$. Lo stesso vale per qualsiasi famiglia di celle di dimensione almeno $3$.
:::

::: proof
Prendi $U$, $V$, $y_0$ e $\delta$ come nella dimostrazione del @thm:svk-attach-cell. Ora $V$ è una palla aperta, e $U \cap V$ è una palla aperta privata del suo centro, che ha tipo omotopico $S^{n-1}$. Per $n \ge 3$ la sfera $S^{n-1}$ è semplicemente connessa (@prop:fgrp-sphere). Quindi sia $\pi_1(V)$ che $\pi_1(U \cap V)$ sono banali, e il @thm:svk-van-kampen dà $\pi_1(Y, y_0) \cong \pi_1(U, y_0)$. Cambia il punto base lungo $\delta$ e usa la retrazione di $U$ su $X$. Per una famiglia, usa gli insiemi $V_\beta$ come sopra.
:::

Per $n = 2$ l'intersezione ha gruppo $\mathbb{Z}$, ed è da lì che viene la relazione. Quindi il gruppo di uno spazio costruito con celle dipende solo dalle sue celle di dimensione $0$, $1$ e $2$. Il Capitolo 5 costruisce questi spazi, i complessi CW, e usa questo fatto.

## Ogni gruppo è un gruppo fondamentale

::: theorem thm:svk-every-group (Ogni gruppo è un gruppo fondamentale) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
Per ogni gruppo $G$ esiste uno spazio $X_G$, costruito da un bouquet attaccando dischi, tale che $\pi_1(X_G) \cong G$. Se $G$ ha una presentazione finita, allora $X_G$ ha un numero finito di circonferenze e dischi.
:::

::: proof
Per la @prop:pres-every-group, $G$ ha una presentazione $\langle S \mid R \rangle$. Prendi $R$ finita quando $G$ ha una presentazione finita, ed elimina la parola vuota da $R$, così che $r \neq 1$ come parola per ogni $r \in R$. Sia $X_G$ il bouquet $\bigvee_S S^1$ con un disco attaccato lungo il laccio $\varphi_r$ di ogni parola $r \in R$. Il gruppo del bouquet è $F(S)$ (@prop:svk-wedge), e $[\varphi_r]$ è la forma ridotta di $r$. Per il @thm:svk-attach-cell per molti dischi, con i cammini costanti $h_r$, ottieni $\pi_1(X_G) \cong F(S) / \langle\langle R \rangle\rangle = G$.
:::

::: example ex:svk-cyclic (Un gruppo ciclico)
Attacca un disco alla circonferenza lungo il laccio $z \mapsto z^n$, il laccio della parola $a^n$. Il risultato ha gruppo $\langle a \mid a^n \rangle \cong \mathbb{Z}/n$. Per $n = 1$ è il disco, e per $n = 2$ è il piano proiettivo, come in G1. L'@exr:svk-pseudo-projective esamina il caso $n \ge 3$.
:::

La dimostrazione del @thm:svk-every-group costruisce lo spazio a partire da una presentazione. Presentazioni diverse di uno stesso gruppo danno spazi diversi. Per esempio, $\langle a \mid \varnothing \rangle$ e $\langle a, b \mid b \rangle$ presentano tutti e due $\mathbb{Z}$, e danno la circonferenza e la circonferenza con un disco su una seconda circonferenza, che hanno lo stesso tipo omotopico. Decidere se due presentazioni finite danno lo stesso gruppo è in generale impossibile con un algoritmo, cosa che A3 incontra nella @sec:pres-word-problem.

::: check chk:svk-cells
1. Trova il gruppo dello spazio costruito dal bouquet di due circonferenze attaccando un disco lungo il laccio di $a^2 b^3$, e la sua abelianizzazione.
2. Quale gruppo dà alla sfera $S^2$, vista come un punto con un disco attaccato lungo il laccio costante, il @thm:svk-attach-cell?
3. Sia $Y = S^1 \cup_\varphi D^3$ per una qualche applicazione $\varphi \colon S^2 \to S^1$. Quanto vale $\pi_1(Y)$?
:::
