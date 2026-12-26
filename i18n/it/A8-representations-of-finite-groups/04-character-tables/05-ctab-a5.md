---
title: La tabella di A5
source: content/A8-representations-of-finite-groups/04-character-tables/05-ctab-a5.md
source_hash: "98e69e54"
translator: agent
reviewed_by: ""
---

## Le classi

Il gruppo $A_5$ ha $60$ elementi: l'identità, $15$ prodotti di due trasposizioni, $20$ $3$-cicli e $24$ $5$-cicli. I primi tre insiemi sono classi di $A_5$, poiché i loro centralizzatori in $S_5$ contengono una permutazione dispari. Per esempio, $(1\ 2)$ commuta con $(1\ 2)(3\ 4)$, e $(4\ 5)$ commuta con $(1\ 2\ 3)$. Il centralizzatore di $g = (1\ 2\ 3\ 4\ 5)$ in $S_5$ ha $120/24 = 5$ elementi, quindi è $\langle g \rangle \subseteq A_5$. Per la @prop:alt-class-split i $5$-cicli si dividono in due classi di $12$. Sia $K$ la classe di $g$, e $K'$ la classe di $g^2 = (1\ 3\ 5\ 2\ 4)$. Questa è l'equazione delle classi, l'@eq:alt-a5-classes.

Quindi $g$ e $g^2$ non sono coniugati in $A_5$ (@ex:alt-classes-a5). Il coniugio per $(1\ 2)$ manda $A_5$ in sé stesso e $K$ in $K'$. Infatti, se mandasse $K$ in $K$, allora ogni elemento di $S_5 = A_5 \cup (1\ 2)A_5$ manderebbe $K$ in $K$, e $K$ sarebbe tutta la classe di $g$ in $S_5$. Le cinque classi danno cinque caratteri irriducibili, con $\sum \chi(1)^2 = 60$.

## Tre righe dalla geometria

Per l'@exr:alt-icosahedron-a5, il gruppo delle rotazioni dell'icosaedro regolare è isomorfo ad $A_5$. La sua azione su $\mathbb{R}^3$ è una rappresentazione di grado $3$. Una rotazione di angolo $\theta$ ha autovalori $1, e^{i\theta}, e^{-i\theta}$, quindi la sua traccia è $1 + 2\cos\theta$. La @fig:ctab-icosahedron ordina le $59$ rotazioni diverse da $1$ secondo i loro assi, come nella @fig:alt-icosahedron-classes.

::: figure fig:ctab-icosahedron {fig=a8-ctab-icosahedron width=0.95}
A sinistra: l'icosaedro con un asse di ciascun tipo, passante per due vertici opposti, per i centri di due facce opposte e per i punti medi di due spigoli opposti. A destra: le rotazioni per tipo, con i loro numeri e tracce. Le rotazioni di $\pm 2\pi/5$ hanno traccia $\varphi$, e le rotazioni di $\pm 4\pi/5$ hanno traccia $1 - \varphi$.
:::

I valori provengono dalla Sezione 4.4: $1 + 2\cos(2\pi/5) = \varphi$ e $1 + 2\cos(4\pi/5) = 1 - \varphi$. Una rotazione di $2\pi/3$ ha traccia $0$, e una rotazione di $\pi$ ha traccia $-1$. Una rotazione di ordine $5$ di $2\pi/5$ corrisponde a un $5$-ciclo. Se questo sta in $K'$, componiamo l'isomorfismo con il coniugio per $(1\ 2)$. Allora sta in $K$, e il suo quadrato, una rotazione di $4\pi/5$, sta in $K'$. Matrici coniugate hanno tracce uguali, quindi il carattere $\chi_3$ di questa rappresentazione prende i valori
$$ \chi_3 = 3, -1, 0, \varphi, 1 - \varphi $$
sulle classi di $1$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$, $K$ e $K'$. Con $\varphi^2 + (1 - \varphi)^2 = 2\varphi^2 - 2\varphi + 1 = 3$ si ottiene
$$ \langle \chi_3, \chi_3 \rangle = \frac{1}{60}\left(9 + 15 + 0 + 12 \cdot 3\right) = 1 . $$
Quindi $\chi_3$ è irriducibile.

Sia $c$ il coniugio per $(1\ 2)$. È un automorfismo di $A_5$, quindi $\chi_3' = \chi_3 \circ c$ è il carattere di una rappresentazione irriducibile di grado $3$. Scambia i valori su $K$ e $K'$:
$$ \chi_3' = 3, -1, 0, 1 - \varphi, \varphi . $$
Poiché $\varphi \ne 1 - \varphi$, è un carattere nuovo. Le due righe differiscono per il segno di $\sqrt{5}$.

Il carattere di permutazione $\pi$ di $A_5$ su $\{1, \dots, 5\}$ prende i valori $5, 1, 2, 0, 0$. Allora $\chi_4 = \pi - 1 = 4, 0, 1, -1, -1$ ha norma $\frac{1}{60}(16 + 0 + 20 + 12 + 12) = 1$, quindi è irriducibile.

## L'ultima riga

I gradi finora danno $1 + 9 + 9 + 16 = 35$, quindi l'ultimo grado è $5$. Per la Sezione 4.2, l'ultima riga è $\chi_5(g) = -\frac{1}{5}(1 + 3\chi_3(g) + 3\chi_3'(g) + 4\chi_4(g))$ per $g \ne 1$. In $(1\ 2)(3\ 4)$ è $-\frac{1}{5}(1 - 3 - 3) = 1$, e in $(1\ 2\ 3)$ è $-\frac{1}{5}(1 + 4) = -1$. Su $K$ e $K'$ è $-\frac{1}{5}(1 + 3 - 4) = 0$, poiché lì $\chi_3 + \chi_3' = 1$. Quindi $\chi_5 = 5, 1, -1, 0, 0$.

Il quadrato simmetrico dà una seconda visione di $\chi_5$. Per la @prop:chor-sym-alt, $\operatorname{Sym}^2$ di $\chi_3$ ha valori $\frac{1}{2}(\chi_3(h)^2 + \chi_3(h^2))$. Poiché $g^2 \in K'$ e $(g^2)^2 = g^4 \in K$, questo dà $6, 2, 0, 1, 1$. Il suo prodotto scalare con $1$ è $\frac{1}{60}(6 + 30 + 12 + 12) = 1$, e $\operatorname{Sym}^2\chi_3 - 1 = \chi_5$. Quindi $\chi_5$ è il carattere della rappresentazione sulle forme quadratiche su $\mathbb{R}^3$ di traccia $0$.

::: theorem thm:ctab-a5 (La tabella di A5) {lean="none: the statement is a computation with a concrete character table, which is left to a later pass"}
La tabella dei caratteri di $A_5$ è la seguente, con $\varphi = (1 + \sqrt{5})/2$.

| | $1$ | $(1\ 2)(3\ 4)$ | $(1\ 2\ 3)$ | $(1\ 2\ 3\ 4\ 5)$ | $(1\ 3\ 5\ 2\ 4)$ |
|---|---|---|---|---|---|
| dimensione | $1$ | $15$ | $20$ | $12$ | $12$ |
| $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $\chi_3$ | $3$ | $-1$ | $0$ | $\varphi$ | $1 - \varphi$ |
| $\chi_3'$ | $3$ | $-1$ | $0$ | $1 - \varphi$ | $\varphi$ |
| $\chi_4$ | $4$ | $0$ | $1$ | $-1$ | $-1$ |
| $\chi_5$ | $5$ | $1$ | $-1$ | $0$ | $0$ |
:::

::: proof
Le righe $1, \chi_3, \chi_3', \chi_4$ sono caratteri irriducibili di norma $1$, e sono a due a due distinti, come mostrato sopra. La riga $\chi_5 = \operatorname{Sym}^2\chi_3 - 1$ è un carattere, poiché $\operatorname{Sym}^2\chi_3$ contiene $1$ una volta. La sua norma è $\frac{1}{60}(25 + 15 + 20) = 1$, quindi è irriducibile, e il suo grado è diverso dagli altri. Questi sono cinque caratteri irriducibili, e $A_5$ ha cinque classi, quindi la tabella è completa per il @thm:chor-basis.
:::

La @fig:ctab-a5 mostra la tabella con le sue due simmetrie. Il coniugio per $(1\ 2)$ scambia le ultime due colonne, e scambia anche le due righe di grado $3$.

::: figure fig:ctab-a5 {fig=a8-ctab-a5 width=0.95}
La tabella di $A_5$. I quattro elementi $\varphi$ e $1 - \varphi$ sono ombreggiati. In alto, il coniugio per $(1\ 2)$ scambia le due classi di $5$-cicli. A sinistra, lo stesso scambio agisce sulle due righe di grado $3$.
:::

## Semplicità dalla tabella

La tabella mostra di nuovo che $A_5$ è semplice (@thm:alt-a5-simple). Per il @cor:ctab-simple basta che ogni riga diversa da $1$ prenda il suo grado solo in $1$. La riga $\chi_3$ prende i valori $-1, 0, \varphi, 1 - \varphi$ fuori da $1$, e nessuno di questi è $3$. Lo stesso vale per $\chi_3'$. La riga $\chi_4$ ha $0, 1, -1, -1$, e $\chi_5$ ha $1, -1, 0, 0$. Quindi ogni carattere diverso da $1$ è fedele. La dimostrazione in A3 usava le dimensioni delle classi $1, 15, 20, 12, 12$, che anche la tabella fornisce.

La tabella mostra inoltre che ogni elemento di $A_5$ è coniugato al suo inverso, poiché ogni colonna è reale. Per un $5$-ciclo questo non è ovvio, poiché $g$ e $g^2$ non sono coniugati.

::: check chk:ctab-a5
1. Verifica che $\langle \chi_3, \chi_3' \rangle = 0$.
2. Usa la colonna di $(1\ 2\ 3\ 4\ 5)$ per trovare l'ordine del suo centralizzatore in $A_5$.
3. Dimostra che la restrizione di $\chi_3$ al sottogruppo $A_4$ è il carattere $\psi$ della Sezione 4.4.
:::
