---
title: Il teorema di esistenza di Riemann
source: content/G6-riemann-surfaces/02-branched-coverings/06-brc-existence.md
source_hash: "98d084ad"
translator: agent
reviewed_by: ""
---

Nella Sezione 2.3 abbiamo letto da un rivestimento ramificato di $\mathbb{P}^1$ un elenco di permutazioni. Questa sezione fa il percorso inverso. Ogni elenco che soddisfa le condizioni della @prop:brc-monodromy-product proviene da una superficie di Riemann compatta, e la superficie è unica. Quindi i rivestimenti ramificati di $\mathbb{P}^1$ si possono costruire e contare con la teoria dei gruppi.

## Superfici da permutazioni

Sia $B = \{ b_1, \dots, b_m \}$ un sottoinsieme finito di $\mathbb{P}^1$, fissa $y_0 \notin B$ e i lacci standard $\gamma_1, \dots, \gamma_m$ come nella Sezione 2.3. Poiché $\pi_1(\mathbb{P}^1 \setminus B, y_0)$ è libero su $\gamma_1, \dots, \gamma_{m-1}$, un omomorfismo $\rho$ da questo gruppo a $S_n$ equivale a un elenco di permutazioni $\sigma_1, \dots, \sigma_m$ con $\sigma_1 \cdots \sigma_m = 1$, dove $\sigma_i = \rho[\gamma_i]$.

::: theorem thm:brc-existence (Teorema di esistenza di Riemann) {lean="none: Mathlib has no Riemann existence theorem, which builds a compact surface from permutations"}
Sia $\rho \colon \pi_1(\mathbb{P}^1 \setminus B, y_0) \to S_n$ un omomorfismo la cui immagine è transitiva su $\{ 1, \dots, n \}$. Esiste una superficie di Riemann compatta $X$ con un rivestimento ramificato $f \colon X \to \mathbb{P}^1$ di grado $n$, con luogo di diramazione contenuto in $B$, e una numerazione di $f^{-1}(y_0)$ per cui la monodromia di $f$ è $\rho$. Se $f' \colon X' \to \mathbb{P}^1$ è un altro, esiste un'applicazione biolomorfa $\varphi \colon X \to X'$ con $f' \circ \varphi = f$.
:::

::: proof
*Il rivestimento.* Lo spazio $Y_0 = \mathbb{P}^1 \setminus B$ è una superficie aperta connessa, quindi è connesso per archi, localmente connesso per archi e semilocalmente semplicemente connesso. Fai agire $\pi = \pi_1(Y_0, y_0)$ su $\{ 1, \dots, n \}$ a destra con $\rho$, e sia $H$ lo stabilizzatore di $1$. L'azione è transitiva, quindi $H$ ha indice $n$. Per la parte 1 del @thm:covr-classification esiste un rivestimento connesso per archi $p \colon (X_0, x_0) \to (Y_0, y_0)$ con $p_* \pi_1(X_0, x_0) = H$, e ha $n$ fogli. Per la @prop:covr-sheets l'applicazione $H [\gamma] \mapsto x_0 \cdot [\gamma]$ è una biiezione dalle classi a destra di $H$ a $p^{-1}(y_0)$, e trasforma la moltiplicazione a destra nell'azione sulla fibra. L'applicazione $H [\gamma] \mapsto 1^{\rho [\gamma]}$ è una biiezione dalle classi a destra a $\{ 1, \dots, n \}$ con la stessa proprietà. Numera $p^{-1}(y_0)$ con la composizione, in modo che la monodromia di $p$ sia $\rho$.

*Carte.* Sia $V \subset Y_0$ un disco uniformemente rivestito in una carta $w$ di $\mathbb{P}^1$. Su ogni foglio sopra $V$ usa $w \circ p$ come carta. Due carte di questo tipo differiscono per un'applicazione di transizione di $\mathbb{P}^1$, quindi formano un atlante olomorfo su $X_0$, e $p$ è olomorfa. Lo spazio $X_0$ è di Hausdorff, poiché i punti in fibre diverse stanno nelle controimmagini disgiunte di dischi disgiunti, e i punti in una fibra stanno su fogli disgiunte. Ha una base numerabile, poiché è coperto da $n$ fogli sopra ognuno di una quantità numerabile di dischi.

*Riempire i buchi.* Sia $b \in B$, con una carta $w$, $w(b) = 0$, e un disco privato del centro $D^\ast = \{ 0 < |w| < \delta \}$ senza punti di $B$. La controimmagine di $D^\ast$ è un rivestimento a $n$ fogli. Per il fatto della Sezione 2.5 sui rivestimenti di un disco privato del centro, ognuna delle sue componenti ha una coordinata olomorfa $t$ con $w = t^k$ per qualche $k$. Aggiungi un punto in $t = 0$ a ogni componente, con la carta $t$, e fai questo per ogni $b \in B$. Come nella dimostrazione del @thm:brc-algebraic-function, il risultato $X$ è una superficie di Riemann compatta e connessa, e $p$ si estende a un'applicazione olomorfa $f \colon X \to \mathbb{P}^1$ che è $t \mapsto t^k$ nei nuovi punti. Le sue fibre sopra $Y_0$ hanno $n$ punti con molteplicità $1$, quindi $\deg f = n$, e non ha punti di diramazione fuori da $B$.

*Unicità.* Sia $f'$ un'altra applicazione di questo tipo, e $X'_0 = X' \setminus f'^{-1}(B)$. Le azioni sulle fibre di $X_0$ e $X'_0$ sopra $y_0$ sono tutte e due $\rho$, quindi gli stabilizzatori dei punti numerati $1$ sono tutti e due $H$. Per la parte 2 del @thm:covr-classification esiste un omeomorfismo $\varphi \colon X_0 \to X'_0$ con $p' \circ \varphi = p$. Localmente $\varphi$ è l'inversa di un foglio di $p'$ composto con $p$, quindi è olomorfa. In un nuovo punto di $X$ con carta $t$, l'applicazione $\varphi$ manda un disco privato del centro $0 < |t| < r$ su una componente della controimmagine di $D^\ast$ in $X'_0$, con una carta $t'$. Sia $t^k$ che $t'^{k'}$ uguagliano $w$, e $k = k'$ poiché tutti e due contano le foglie di questa componente. Quindi $t' \circ \varphi / t$ è una radice $k$-esima dell'unità continua su un insieme connesso, quindi una costante, e $\varphi$ si estende con $t \mapsto \zeta t$. L'applicazione estesa ha l'inversa costruita nello stesso modo da $\varphi^{-1}$.
:::

In termini delle permutazioni, il teorema dice: per ogni elenco $\sigma_1, \dots, \sigma_m$ in $S_n$ con $\sigma_1 \cdots \sigma_m = 1$ che genera un gruppo transitivo, esiste un rivestimento ramificato di $\mathbb{P}^1$ con queste monodromie locali. Per la parte 1 della @prop:brc-monodromy-product le sue molteplicità sopra $b_i$ sono le lunghezze dei cicli di $\sigma_i$, quindi il suo genere segue dall'@eq:brc-riemann-hurwitz prima ancora che la superficie sia costruita. Se rinumeri la fibra e tutte le $\sigma_i$ vengono coniugate da un'unica permutazione $\tau$. Quindi i rivestimenti ramificati di grado $n$ con luogo di diramazione contenuto in $B$, a meno di isomorfismo sopra $\mathbb{P}^1$, corrispondono agli elenchi transitivi con prodotto $1$, a meno di coniugazione simultanea. Questa è la forma del teorema di Hurwitz [@hurwitz1891a].

::: example ex:brc-existence-torus (Un toro con tre fogli)
Prendi $n = 3$, quattro punti $b_1, \dots, b_4$, e $\sigma_1 = \sigma_2 = (1 \, 2)$, $\sigma_3 = (1 \, 2 \, 3)$, $\sigma_4 = (1 \, 3 \, 2)$. Il prodotto è $1$, e $(1 \, 2)$ e $(1 \, 2 \, 3)$ generano $S_3$, che è transitivo. I tipi di ciclo danno $e = 2, 1$ sopra $b_1$ e $b_2$, e $e = 3$ sopra $b_3$ e $b_4$. Quindi $2g - 2 = 3(-2) + 1 + 1 + 2 + 2 = 0$, e il teorema dà un toro con un'applicazione di grado $3$ a $\mathbb{P}^1$, ramificata sui quattro punti.
:::

## Gruppi come monodromia

Sia $G$ un gruppo finito, con elementi $g_1, \dots, g_m$ che lo generano e soddisfano $g_1 \cdots g_m = 1$. Sia $\pi$ che agisce su $G$ a destra con $x \cdot [\gamma_i] = x g_i$. Questa azione è transitiva, poiché i $g_i$ generano $G$. Il teorema dà un rivestimento ramificato $f \colon X \to \mathbb{P}^1$ di grado $|G|$ la cui fibra sopra $y_0$ è $G$. La moltiplicazione a destra per $g_i$ ha tutti i suoi cicli di lunghezza pari all'ordine $m_i$ di $g_i$, quindi ognuno dei $|G| / m_i$ punti sopra $b_i$ ha $e = m_i$, e
$$ 2g - 2 = |G| \Big( -2 + \sum_{i=1}^{m} \Big( 1 - \frac{1}{m_i} \Big) \Big) . $$ {#eq:brc-regular-genus}

Ogni punto di $G$ ha lo stesso stabilizzatore in $\pi$, il nucleo dell'azione. Quindi per $h \in G$, la parte 2 del @thm:covr-classification con i punti base $1$ e $h$ dà una trasformazione di rivestimento di $X_0$ sopra $\mathbb{P}^1 \setminus B$ che manda $1$ in $h$. Per l'@eq:covr-deck-commutes è la moltiplicazione a sinistra per $h$ sulla fibra. Come nella parte di unicità della dimostrazione, questa si estende a un automorfismo di $X$ con $f \circ h = f$. Quindi $G$ agisce su $X$ per automorfismi, e permuta ogni fibra di $f$ transitivamente.

Per il gruppo di ordine $168$ con generatori di ordini $2$, $3$ e $7$ il cui prodotto è $1$, l'@eq:brc-regular-genus dà $2g - 2 = 168 (-2 + \frac{1}{2} + \frac{2}{3} + \frac{6}{7}) = 4$, quindi $g = 3$. Un gruppo di questo tipo esiste, e la Sezione 2.7 incontra la sua superficie, la quartica di Klein. I test del pacchetto Go costruiscono le permutazioni a $168$ punti da matrici $2 \times 2$ modulo $7$, e verificano questo conteggio con l'@alg:brc-genus.

Il teorema costruisce $X$ per via topologica. Il fatto che ogni superficie di Riemann compatta sia la superficie di una funzione algebrica, come nella Sezione 2.5, è la forma algebrica del teorema, dimostrata nel Capitolo 8.

::: check chk:brc-existence
1. Esiste un rivestimento ramificato di $\mathbb{P}^1$ con monodromie locali $(1 \, 2)$, $(1 \, 2)$, $(3 \, 4)$, $(3 \, 4)$? Perché sì o perché no?
2. Trova il genere del rivestimento con monodromie locali $(1 \, 2 \, 3 \, 4)$, $(1 \, 2 \, 3 \, 4)$, $(1 \, 2 \, 3 \, 4)$, $(1 \, 2 \, 3 \, 4)$.
3. Applica l'@eq:brc-regular-genus a un gruppo ciclico di ordine $n$ con generatore $c$, e $g_1 = c$, $g_2 = c^{-1}$. Quale superficie e quale applicazione ottieni?
:::
