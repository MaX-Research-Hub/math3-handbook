---
title: Il gruppo e le camere
source: content/A9-lie-algebras/08-weyl-group/05-wgrp-chambers.md
source_hash: "04b24e51"
translator: agent
reviewed_by: ""
---

Ora possiamo spiegare perché $W$ ha tanti elementi quante sono le camere.

## Azione libera e transitiva

Per la Sezione 7.6 ogni riflessione $s_\alpha$ manda le camere sulle camere e le basi nelle basi. Quindi ogni $w \in W$ fa lo stesso. Per $v \in E$ si ha $(v, w\alpha) = (w^{-1}v, \alpha)$, dunque
$$ C(w\Delta) = wC(\Delta) . $$ {#eq:wgrp-equivariant}
Quindi la corrispondenza biunivoca della @prop:rsys-chambers-bases è compatibile con $W$.

::: theorem thm:wgrp-regular (L'azione sulle camere e sulle basi) {lean="none: needs Weyl chambers, which Mathlib does not have"}
$W$ agisce liberamente e transitivamente sull'insieme delle camere di Weyl di $\Phi$, e anche su quello delle basi. In altre parole, per due camere $C'$ e $C''$ esiste esattamente un $w \in W$ con $wC' = C''$, e lo stesso vale per le basi. Dunque $\lvert W\rvert$ è il numero delle camere.
:::

::: proof
Per l'@eq:wgrp-equivariant basta trattare le camere.

*Transitiva.* Sia $C = C(\Delta)$ e $\gamma \in C$, e sia $\gamma'$ un punto di una camera $C'$. Poiché $W$ è finito, possiamo scegliere $w \in W$ tale che $(w\gamma', \gamma)$ sia il più grande possibile. Per ogni $i$ questo dà
$$ (w\gamma', \gamma) \geq (s_iw\gamma', \gamma) = (w\gamma', \gamma) - \langle w\gamma', \alpha_i\rangle(\alpha_i, \gamma) . $$ {#eq:wgrp-largest}
Qui $(\alpha_i, \gamma) > 0$, quindi $\langle w\gamma', \alpha_i\rangle \geq 0$. Il vettore $w\gamma'$ è regolare, cioè non sta su alcuno specchio. Dunque $\langle w\gamma', \alpha_i\rangle > 0$ per ogni $i$. Quindi $w\gamma' \in C$ e $wC' = C$. Se inoltre $w''C'' = C$, allora $w''^{-1}w$ manda $C'$ in $C''$.

*Libera.* Supponiamo prima che $wC = C$. Per l'@eq:wgrp-equivariant e la @prop:rsys-chambers-bases, $w\Delta = \Delta$. Quindi $w\alpha_i$ è positivo per ogni $i$, e $\ell(ws_i) > \ell(w)$ per ogni $i$ per la @prop:wgrp-length-inversions. Ma se $w \neq e$, una parola minima di $w$ ha un'ultima lettera $s_i$, e allora $\ell(ws_i) < \ell(w)$. Quindi $w = e$. Ora sia $wC' = C'$ per una camera qualsiasi $C'$. Esiste $u \in W$ con $C' = uC$, quindi $u^{-1}wu$ manda $C$ in $C$. Dunque $u^{-1}wu = e$ e $w = e$.

Se $wC' = w'C'$, allora $w^{-1}w'$ fissa $C'$, quindi $w = w'$. Così l'applicazione $w \mapsto wC$ è una biiezione da $W$ all'insieme delle camere.
:::

Quindi $A_3$ ha $24$ camere e $B_n$ ne ha $2^nn!$. Il teorema mostra anche che tutte le basi di $\Phi$ si somigliano: fra due basi c'è un elemento di $W$ che manda una nell'altra, e questo conserva lunghezze e angoli.

## Etichette delle camere

Fissata $C$, ogni camera ha un nome: l'elemento $w$ con questa camera $wC$. La @fig:wgrp-opening e la @fig:wgrp-b2-chambers mostrano i nomi per $A_2$ e $B_2$, mentre la @fig:wgrp-g2-chambers usa le parole per $G_2$.

::: figure fig:wgrp-b2-chambers {fig=a9-wgrp-b2-chambers width=0.6}
Le otto camere di $B_2$ con $\alpha_1 = \varepsilon_1 - \varepsilon_2$ e $\alpha_2 = \varepsilon_2$. La camera $wC$ ha etichetta $w$, e $C$ è tratteggiata. La camera opposta a $C$ ha la parola più lunga.
:::

::: figure fig:wgrp-g2-chambers {fig=a9-wgrp-g2-chambers width=0.62}
Le dodici camere di $G_2$. Un'etichetta come $121$ sta per $s_1s_2s_1$. I due cammini attorno all'origine da $C$ si incontrano nella camera opposta, dove $121212$ e $212121$ sono lo stesso elemento.
:::

Diciamo che due camere sono vicine se esattamente uno specchio le separa. Per la Sezione 8.3 lo specchio di $\alpha_i$ è l'unico che separa $C$ da $s_iC$. Applichiamo $w$. Allora lo specchio di $w\alpha_i$ è l'unico che separa $wC$ da $ws_iC$. Quindi $wC$ e $ws_iC$ sono vicine, e il passo da una all'altra moltiplica l'etichetta per $s_i$ a destra. Questo è diverso dall'azione della riflessione $s_i$ sul piano, che manda $wC$ in $s_iwC$ e moltiplica a sinistra.

Una parola $(i_1, \dots, i_k)$ descrive quindi un cammino di camere da $C$ a $wC$, detto galleria:
$$ C, \quad s_{i_1}C, \quad s_{i_1}s_{i_2}C, \quad \dots, \quad s_{i_1}s_{i_2}\cdots s_{i_k}C = wC . $$ {#eq:wgrp-gallery}
Leggiamo la parola da sinistra a destra lungo il cammino. Nel passo $a$ il cammino attraversa lo specchio della radice $s_{i_1}\cdots s_{i_{a-1}}(\alpha_{i_a})$.

Quanti specchi separano $C$ da $wC$? Sia $\gamma \in C$ e $\beta \in \Phi^+$. Allora $(w\gamma, \beta) = (\gamma, w^{-1}\beta)$ è negativo esattamente quando $\beta \in \operatorname{Inv}(w^{-1})$. Quindi il numero è $n(w^{-1}) = \ell(w^{-1}) = \ell(w)$.

In particolare $C$ e $uC$ sono vicine esattamente quando $\ell(u) = 1$, cioè quando $u$ è una riflessione semplice. Applichiamo $w$. Le vicine di $wC$ sono esattamente le $\ell$ camere $ws_1C, \dots, ws_\ell C$, una per ogni radice semplice.

Ora prendiamo una parola di $w$. Ogni cammino da $C$ a $wC$ deve attraversare tutti questi specchi. Se la parola è minimale, i passi sono solo $\ell(w)$. Quindi la galleria attraversa ciascuno di questi specchi una volta sola, e non attraversa alcuno specchio diverso (@fig:wgrp-gallery).

::: figure fig:wgrp-gallery {fig=a9-wgrp-gallery width=1}
Due gallerie da $C$ a $s_1s_2C$ in $A_2$. (a) La parola minima $s_1s_2$ attraversa due specchi, ciascuno una volta. (b) La parola $s_2s_1s_2s_1$ ha lo stesso prodotto e quattro attraversamenti. Attraversa lo specchio di $\alpha_2$, disegnato in grassetto, al primo e all'ultimo passo. Sono le due lettere che l'@ex:wgrp-shorten omette.
:::

## Un punto per ogni orbita

Ora facciamo agire $W$ su tutto $E$. La camera fondamentale chiusa è l'insieme
$$ \overline{C} = \{v \in E : (v, \alpha_i) \geq 0 \text{ per } 1 \leq i \leq \ell\} . $$ {#eq:wgrp-closed-chamber}

::: proposition prop:wgrp-fundamental-domain (La camera chiusa e le orbite) {lean="none: needs Weyl chambers, which Mathlib does not have"}
Ogni orbita di $W$ in $E$ incontra $\overline{C}$ in esattamente un punto.
:::

::: proof
*Almeno un punto.* Sia $v \in E$ e $\gamma \in C$. Scegliamo $w \in W$ tale che $(wv, \gamma)$ sia il più grande possibile. Come nell'@eq:wgrp-largest, $\langle wv, \alpha_i\rangle \geq 0$ per ogni $i$. Quindi $wv \in \overline{C}$.

*Al massimo un punto.* Dimostriamo qualcosa di più. Siano $v, v' \in \overline{C}$ e $wv = v'$. Affermiamo che $v = v'$ e che $w$ è un prodotto di riflessioni semplici che fissano $v$. Procediamo per induzione su $\ell(w)$. Se $\ell(w) = 0$, allora $w = e$ è il prodotto vuoto e $v = v'$. Sia $\ell(w) > 0$ e sia $s_i$ l'ultima lettera di una parola minima di $w$. Allora $\ell(ws_i) < \ell(w)$, quindi $w\alpha_i$ è negativa. Poiché $v \in \overline{C}$ e $v' \in \overline{C}$,
$$ 0 \leq (v, \alpha_i) = (wv, w\alpha_i) = (v', w\alpha_i) \leq 0 . $$ {#eq:wgrp-squeeze}
Quindi $(v, \alpha_i) = 0$ e $s_iv = v$. Allora $(ws_i)v = v'$ e $ws_i$ è più corta di $w$. Per induzione $v = v'$ e $ws_i$ è un prodotto di riflessioni semplici che fissano $v$. Quindi $w = (ws_i)s_i$ è anch'esso un prodotto di questo tipo.
:::

::: proposition prop:wgrp-stabilizer (Stabilizzatori) {lean="none: needs Weyl chambers and the generation by simple reflections; Mathlib has neither"}
Sia $v \in \overline{C}$. Lo [[stabilizer|stabilizzatore]] di $v$ in $W$ è generato dalle riflessioni semplici $s_i$ con $(v, \alpha_i) = 0$.
:::

::: proof
Queste $s_i$ fissano $v$. Viceversa, se $wv = v$, l'affermazione della dimostrazione precedente con $v' = v$ dice che $w$ è un prodotto di riflessioni semplici che fissano $v$. Una riflessione semplice $s_i$ fissa $v$ esattamente quando $(v, \alpha_i) = 0$.
:::

::: example ex:wgrp-sorting (Ordinamento)
Per $A_n$ la camera chiusa è formata dai vettori con $v_1 \geq v_2 \geq \dots \geq v_{n+1}$, e $W$ permuta le coordinate. Quindi il punto dell'orbita di $v$ in $\overline{C}$ è il vettore ordinato. È unico, ma una permutazione che ordina $v$ non è unica quando $v$ ha coordinate uguali. Lo stabilizzatore di $v = (3, 3, 1, -7)$ è $\{e, (1\ 2)\}$, generato dallo scambio di due coordinate vicine che fissa $v$. L'orbita ha $24/2 = 12$ punti.
:::

Come si trova in pratica il punto in $\overline{C}$? Cerchiamo una radice semplice con $(v, \alpha_i) < 0$ e sostituiamo $v$ con $s_iv$. Ripetiamo finché non ci sono più radici di questo tipo. Per $\gamma \in C$ ogni passo rende $(v, \gamma)$ più grande, e l'orbita è finita, quindi il processo si ferma.

::: example ex:wgrp-descent (Nella camera chiusa di $B_3$)
Qui $s_1$ e $s_2$ scambiano coordinate vicine, e $s_3$ cambia segno all'ultima. Partiamo da $v = (1, -3, 2)$ e usiamo $s_2, s_1, s_3, s_2, s_1$ in questo ordine:
$$ (1, -3, 2) \to (1, 2, -3) \to (2, 1, -3) \to (2, 1, 3) \to (2, 3, 1) \to (3, 2, 1) . $$
La prima riflessione agisce per prima, quindi è l'ultima lettera della parola: $wv = (3, 2, 1)$ con $w = s_1s_2s_3s_1s_2$.

Troviamo $\ell(w)$ senza usare questa parola. Il punto $wv$ sta in $C$. Quindi per una radice positiva $\beta$ la radice $w\beta$ è negativa esattamente quando $(wv, w\beta) = (v, \beta)$ è negativa. Così $\operatorname{Inv}(w)$ è formato dalle radici positive con prodotto scalare negativo con $(1, -3, 2)$. Sono $\varepsilon_1 - \varepsilon_3$, $\varepsilon_2 - \varepsilon_3$, $\varepsilon_2$, $\varepsilon_1 + \varepsilon_2$ e $\varepsilon_2 + \varepsilon_3$. Quindi $\ell(w) = 5$, e la nostra parola è minimale.
:::

Se $v \in C$, nessuna riflessione semplice fissa $v$. Quindi lo stabilizzatore è $\{e\}$ e, per il teorema orbita-stabilizzatore (@thm:act-orbit-stabilizer), l'orbita ha $\lvert W\rvert$ punti. Il vettore con $\langle v, \alpha_j\rangle = 1$ per ogni $j$ è di questo tipo. Per un punto su uno specchio l'orbita è più piccola, come nell'@ex:wgrp-orbit-a2.

La @fig:wgrp-permutohedron è una rappresentazione tridimensionale della @fig:wgrp-length-a3, con gli stessi $24$ vertici e $36$ spigoli. Nel Capitolo 11 i punti di $\overline{C}$ con valori interi $\langle v, \alpha_i\rangle$ etichetteranno dei moduli.

::: figure fig:wgrp-permutohedron {fig=a9-wgrp-permutohedron width=0.6}
L'orbita di $\gamma = (2, 1, 0)$ per l'azione di $W(A_3)$, nelle coordinate di $D_3$ con $\alpha_1 = \varepsilon_2 - \varepsilon_3$, $\alpha_2 = \varepsilon_1 - \varepsilon_2$, $\alpha_3 = \varepsilon_2 + \varepsilon_3$. I $24$ punti sono i vertici di un ottaedro troncato con $8$ esagoni e $6$ quadrati. I suoi spigoli uniscono $w\gamma$ e $ws_i\gamma$. I tre spigoli in $\gamma$ sono disegnati a colori, e quelli sul retro sono tratteggiati.
:::

::: check chk:wgrp-chambers
1. Nella @fig:wgrp-b2-chambers trova le due vicine della camera $s_1s_2C$. Quale camera è $s_1(s_1s_2C)$?
2. Trova il punto della camera chiusa di $B_3$ nell'orbita di $(-1, 4, -2)$.
3. Trova lo stabilizzatore di $(2, 0, 0)$ in $W(B_3)$, il suo ordine e la dimensione dell'orbita.
:::
