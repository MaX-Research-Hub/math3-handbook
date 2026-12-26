---
title: Una presentazione
source: content/A9-lie-algebras/08-weyl-group/07-wgrp-presentation.md
source_hash: "11ce29e2"
translator: agent
reviewed_by: ""
---

Le riflessioni semplici generano $W$. Quali relazioni fra loro dobbiamo conoscere perché ne seguano tutte le altre?

## Due riflessioni semplici

Per $i \neq j$ sia $m_{ij}$ l'ordine di $s_is_j$ in $W$, e sia $m_{ii} = 1$. L'ordine di $s_js_i = (s_is_j)^{-1}$ è lo stesso, quindi $m_{ij} = m_{ji}$. Lo ricaviamo dagli interi $\langle\alpha_i, \alpha_j\rangle$.

Sia $\theta$ l'angolo fra $\alpha_i$ e $\alpha_j$. Entrambe le riflessioni fissano ogni vettore ortogonale ad $\alpha_i$ e $\alpha_j$. Nel piano generato da $\alpha_i$ e $\alpha_j$ sono riflessioni rispetto a due rette, e le rette formano anch'esse l'angolo $\theta$. Quindi $s_is_j$ è una rotazione di questo piano di $2\theta$, in una delle due direzioni. Per il @lem:rsys-obtuse l'angolo non è acuto. Per la @prop:rsys-pairs, $\langle\alpha_i, \alpha_j\rangle\langle\alpha_j, \alpha_i\rangle = 4\cos^2\theta$ vale $0$, $1$, $2$ oppure $3$. Questo dà la tabella.

| $\langle\alpha_i, \alpha_j\rangle\langle\alpha_j, \alpha_i\rangle$ | $\theta$ | $2\theta$ | $m_{ij}$ |
| --- | --- | --- | --- |
| $0$ | $90^\circ$ | $180^\circ$ | $2$ |
| $1$ | $120^\circ$ | $240^\circ$ | $3$ |
| $2$ | $135^\circ$ | $270^\circ$ | $4$ |
| $3$ | $150^\circ$ | $300^\circ$ | $6$ |

Per $m_{ij} = 2$ le due riflessioni commutano. In generale la relazione $(s_is_j)^m = e$ con $m = m_{ij}$ dice
$$ \underbrace{s_is_js_i\cdots}_{m \text{ lettere}} = \underbrace{s_js_is_j\cdots}_{m \text{ lettere}} . $$ {#eq:wgrp-braid}
Infatti $(s_is_j)^m$ è una parola alternata con $2m$ lettere. Moltiplichiamo per gli inversi delle sue ultime $m$ lettere, una dopo l'altra. Poiché $s_i^2 = s_j^2 = e$, si ottiene il secondo membro dell'@eq:wgrp-braid. Il calcolo non usa altre relazioni, quindi vale in ogni gruppo generato da elementi con queste relazioni.

Il valore $m_{ij} = 6$ si presenta solo quando $\alpha_i$ e $\alpha_j$ sono la base di una parte $G_2$ di $\Phi$. Per vederlo, siano $a$ e $b$ i vettori unitari lungo $\alpha_i$ e $\alpha_j$, con $(a, b) = -\tfrac12\sqrt3$. Supponiamo che una terza radice semplice non sia ortogonale a entrambe. Possiamo supporre che non sia ortogonale ad $\alpha_j$, e sia $c$ il suo vettore unitario. Allora $(b, c) \leq -\tfrac12$ e $(a, c) \leq 0$. Sia $v = \sqrt3a + 2b + c$. Allora $(v, v) = 8 + 4\sqrt3(a, b) + 4(b, c) + 2\sqrt3(a, c) \leq 8 - 6 - 2 = 0$, quindi $v = 0$. Questo è impossibile, poiché le radici semplici sono indipendenti. Lo stesso calcolo con $a$ e $b$ scambiati esclude una radice semplice non ortogonale ad $\alpha_i$. Quindi tutte le altre radici semplici sono ortogonali ad $\alpha_i$ e $\alpha_j$. Se ce ne sono, per la dimostrazione della @prop:rsys-irreducible-base $\Phi$ è un'unione ortogonale, e una parte ha per base $\alpha_i, \alpha_j$. Per il suo angolo questa parte è $G_2$.

## Il teorema

::: theorem thm:wgrp-presentation (Una presentazione del gruppo di Weyl) {lean="none: Mathlib does not show that the Weyl group of a root system is a Coxeter group"}
Siano $s_1, \dots, s_\ell$ le riflessioni semplici di una base di $\Phi$. Allora $W$ ha la presentazione
$$ W \cong \langle x_1, \dots, x_\ell \mid (x_ix_j)^{m_{ij}} \text{ per } 1 \leq i \leq j \leq \ell \rangle , $$ {#eq:wgrp-presentation}
e $x_i$ corrisponde a $s_i$. I numeri sono $m_{ii} = 1$ e per $i \neq j$ il numero $m_{ij}$ vale $2$, $3$, $4$ oppure $6$ quando $\langle\alpha_i, \alpha_j\rangle\langle\alpha_j, \alpha_i\rangle$ vale $0$, $1$, $2$ oppure $3$.
:::

Sia $G$ il gruppo con questa presentazione (@def:pres-presentation), e indichiamo con $x_i$ anche i generatori di $G$. Il relatore con $i = j$ è $x_i^2$, quindi $x_i^{-1} = x_i$, e ogni elemento di $G$ è il prodotto di una parola negli $x_i$. Per una parola $a = (i_1, \dots, i_k)$ sia $X(a) = x_{i_1}\cdots x_{i_k} \in G$. Le relazioni valgono in $W$ per gli $s_i$. Quindi per il teorema di von Dyck (@thm:pres-dyck), che si fonda sul @thm:pres-universal, esiste un omomorfismo $\varphi : G \to W$ con $\varphi(x_i) = s_i$. È suriettivo per il @thm:wgrp-generated. Dobbiamo mostrare che è iniettivo.

::: proof
*Passo 1. Se $a$ e $b$ sono parole minime di un dato elemento di $W$, allora $X(a) = X(b)$.* Supponiamo che non sia così. Scegliamo un controesempio $a, b$ il cui numero $k$ di lettere sia il più piccolo possibile, e sia $w$ il prodotto. Allora $k \geq 1$. Due parole minime di $w$ con la stessa ultima lettera hanno lo stesso $X$. Per vederlo, omettiamo l'ultima lettera $i$. Il resto è una coppia di parole minime di $ws_i$ con $k - 1$ lettere, e per la scelta di $k$ i loro $X$ coincidono. Lo stesso vale per due parole minime con la stessa prima lettera.

Sia $a = (i_1, \dots, i_k)$, e sia $j$ l'ultima lettera di $b$. Mostriamo:
$$ a' = (i_2, \dots, i_k, j) \text{ è una parola minima di } w, \text{ e } X(a') = X(b) \neq X(a) . $$ {#eq:wgrp-rotate}
Poiché $j$ è l'ultima lettera di una parola minima di $w$, si ha $\ell(ws_j) < \ell(w)$, quindi $w\alpha_j$ è negativa. Per il punto 1 del @lem:wgrp-deletion, $ws_j$ è il prodotto di $a$ con una lettera omessa. Aggiungiamo $j$ in coda: questa è una parola di $w$ con $k$ lettere, quindi è una parola minima. Ha la stessa ultima lettera di $b$, quindi il suo $X$ è $X(b)$. Se la lettera omessa non fosse la prima, la nuova parola avrebbe la stessa prima lettera di $a$ e il suo $X$ sarebbe $X(a)$. Questo contraddice $X(a) \neq X(b)$. Quindi la lettera omessa è $i_1$, e la nuova parola è $a'$.

Poniamo $i = i_k$. Ora anche $a', a$ è un controesempio con $k$ lettere, e l'ultima lettera di $a$ è $i$. Quindi possiamo applicare l'@eq:wgrp-rotate e ottenere $a'' = (i_3, \dots, i_k, j, i)$ con $X(a'') = X(a)$. La coppia successiva è $a'', a'$, e dà $(i_4, \dots, i_k, j, i, j)$. Dopo $k$ e $k + 1$ passi le lettere di $a$ sono scomparse. Abbiamo due parole alternate in $i$ e $j$ con $k$ lettere. Una finisce con $i$ e l'altra con $j$. Sono entrambe parole minime di $w$, e i loro $X$ sono diversi. Qui $i \neq j$, poiché $a$ e $b$ non hanno la stessa ultima lettera.

Le due parole alternate hanno lo stesso prodotto in $W$. La prima parola seguita dalla seconda in ordine opposto è una parola alternata con $2k$ lettere e prodotto $e$. Quindi $(s_is_j)^k = e$, e $m_{ij}$ divide $k$. Se $k > m_{ij}$, allora $k \geq 2m_{ij}$, e ogni parola alternata contiene $2m_{ij}$ lettere vicine con prodotto $e$. Quindi non è una parola minima. Dunque $k = m_{ij}$. Allora le due parole sono i due membri dell'@eq:wgrp-braid, oppure questi membri in ordine opposto. Per le relazioni di $G$ i loro $X$ coincidono, una contraddizione.

*Passo 2. Per ogni parola $b$ esiste una parola minima $a$ con lo stesso prodotto in $W$ e $X(a) = X(b)$.* Usiamo l'induzione sul numero $k$ di lettere. Per $k = 0$ prendiamo $a = b$. Sia $b = (b', i)$ con ultima lettera $i$. Per induzione esiste una parola minima $a'$ con lo stesso prodotto $w'$ di $b'$ e $X(a') = X(b')$. Se $\ell(w's_i) = \ell(w') + 1$, allora $(a', i)$ è una parola minima, e $X(a', i) = X(b)$. Altrimenti sia $a$ una parola minima di $w's_i$. Ha $\ell(w') - 1$ lettere. Quindi $(a, i)$ è una parola minima di $w'$, e $X(a)x_i = X(a')$ per il passo 1. Dunque $X(b) = X(a')x_i = X(a)x_i^2 = X(a)$.

*Passo 3.* Sia $g = X(b)$ nel nucleo di $\varphi$. Allora la parola $b$ ha prodotto $e$ in $W$. L'unica parola minima di $e$ è la parola vuota. Per il passo 2, $g = X(b)$ è il prodotto vuoto $e$. Quindi $\varphi$ è iniettivo.
:::

La dimostrazione usa il sistema di radici in un solo punto: la proprietà di scambio. Il passo 2 mostra inoltre che ogni parola si può accorciare con le relazioni e nient'altro.

## Esempi

::: example ex:wgrp-rotate (Il passo 1 su due coppie di parole)
Seguiamo la prima mossa del passo 1, che porta da $a$ e $b$ a una nuova parola.

In $A_2$ prendiamo $a = (1, 2, 1)$ e $b = (2, 1, 2)$, quindi $j = 2$. Allora $ws_2 = s_1s_2s_1s_2 = s_2s_1$ è il prodotto di $a$ senza la sua prima lettera. Aggiungiamo $2$ in coda e otteniamo $a' = (2, 1, 2)$, nella forma dell'@eq:wgrp-rotate. Entrambe le parole sono già alternate con $k = m_{12} = 3$ lettere. Quindi i loro $X$ coincidono per la relazione $x_1x_2x_1 = x_2x_1x_2$.

In $A_3$ prendiamo $a = (2, 1, 3)$ e $b = (2, 3, 1)$, quindi $j = 1$. Allora $ws_1 = s_2s_1s_3s_1 = s_2s_3$ è il prodotto di $a$ senza la sua seconda lettera. Aggiungiamo $1$ in coda e otteniamo la parola $(2, 3, 1)$. Ha la stessa prima lettera di $a$ e la stessa ultima lettera di $b$. Per le parole minime il passo 1 vale, quindi il suo $X$ è uguale sia a $X(a)$ sia a $X(b)$. Questo è il caso che la dimostrazione esclude come controesempio. In questa coppia una sola relazione basta: $x_1x_3 = x_3x_1$.
:::

::: example ex:wgrp-presentation-a2 ($A_2$ e il piano)
Per $A_2$ la presentazione è $\langle x_1, x_2 \mid x_1^2, x_2^2, (x_1x_2)^3\rangle$. Con $r = x_1x_2$ e $s = x_2$ diventa la presentazione $\langle r, s \mid r^3, s^2, (sr)^2\rangle$ del gruppo diedrale nella @prop:pres-dihedral. Qui $x_1 = rs$, e $x_1^2 = (rs)^2$ è coniugato a $(sr)^2$. Nella @fig:wgrp-cayley-a2 la relazione $(x_1x_2)^3$ è un giro completo attorno all'esagono. Per $B_2$ e $G_2$ l'esponente $3$ diventa $4$ e $6$, e si ottengono i gruppi diedrali di ordine $8$ e $12$ (@exr:pres-two-reflections).
:::

::: example ex:wgrp-presentation-an (Il gruppo simmetrico)
Per $A_n$ le relazioni sono $x_i^2$, $(x_ix_{i+1})^3$ e $(x_ix_j)^2$ per $j \geq i + 2$. Per il teorema questa è una presentazione di $S_{n+1}$, dove $x_i$ è lo scambio dei vicini $i$ e $i + 1$. Il secondo tipo di relazione dice $x_ix_{i+1}x_i = x_{i+1}x_ix_{i+1}$, e il terzo dice che gli scambi a distanza commutano.
:::

Una presentazione rende facile definire omomorfismi. Un'applicazione dai generatori $s_i$ a un gruppo $H$ si estende a un omomorfismo $W \to H$ esattamente quando le immagini soddisfano le relazioni (@thm:pres-dyck). Per esempio, prendiamo $H = \{1, -1\}$ e mandiamo ogni $s_i$ a $-1$. Tutte le relazioni hanno un numero pari di lettere, quindi le immagini le soddisfano. L'omomorfismo è $w \mapsto (-1)^{\ell(w)} = \det w$.

I gruppi con una presentazione di questa forma hanno senso per numeri qualsiasi $m_{ij} \geq 2$ con $m_{ij} = m_{ji}$, e alcune delle relazioni possono anche mancare. Non devono essere finiti, e in generale non hanno un sistema di radici nel nostro senso. Se ne occupa il volume *Geometria di incidenza ed edifici*. Fra i gruppi generati da elementi di ordine $2$, la proprietà di scambio li caratterizza.

::: check chk:wgrp-presentation
1. Scrivi tutti i valori $m_{ij}$ per $B_3$ e per $D_4$.
2. Quali omomorfismi $W(B_2) \to \{1, -1\}$ esistono? Quali esistono per $A_2$?
3. Usa le relazioni di $S_4$ per accorciare la parola $x_1x_3x_2x_3x_2$.
:::
