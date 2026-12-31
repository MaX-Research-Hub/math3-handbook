---
title: Il teorema di Schur
source: content/D1-discrete-mathematics/14-ramsey/05-schur.md
source_hash: "072a493d"
translator: agent
reviewed_by: ""
---

La teoria di Ramsey non riguarda solo i grafi. Nel 1916 I. Schur studiò l'equazione $x^m + y^m = z^m$ modulo un primo $p$ [@schur1916]. Lungo la strada dimostrò un enunciato sull'equazione $x + y = z$ nei numeri interi positivi. Il teorema di Ramsey non era ancora noto allora, ma oggi dà una dimostrazione breve.

## Insiemi privi di somme

::: definition def:sum-free (Insieme privo di somme)
Un insieme $A$ di interi positivi è **privo di somme** se non esistono $x, y \in A$ con $x + y \in A$. Qui si ammette $x = y$: un insieme privo di somme non contiene mai sia $x$ sia $2x$.
:::

::: lean def:sum-free
:::

I numeri dispari formano un insieme privo di somme, poiché la somma di due numeri dispari è pari. L'insieme $\{n + 1, \dots, 2n\}$ è privo di somme, poiché la somma di due suoi elementi è almeno $2n + 2$. L'insieme $\{1, 2, 3\}$ non è privo di somme, poiché $1 + 2 = 3$, e nemmeno $\{2, 4\}$ lo è, poiché $2 + 2 = 4$.

Colora gli interi $1, \dots, N$ con $r$ colori. Allora ogni classe di colore è priva di somme esattamente quando nessun $x$, $y$ e $x + y$ hanno lo stesso colore. Riesci a dividere $\{1, \dots, N\}$ in $r$ insiemi privi di somme? Per $r = 2$ la partizione $\{1, 4\}$ e $\{2, 3\}$ funziona per $N = 4$. Per $N = 5$, non esiste nessuna partizione in due insiemi privi di somme (@chk:ram-schur). Il teorema di Schur dice che per ogni $r$, la risposta è no quando $N$ è abbastanza grande.

## Il teorema

::: theorem thm:schur (Teorema di Schur)
Sia $r \ge 1$ e $N = R_r(3) - 1$. Allora per ogni colorazione di $\{1, \dots, N\}$ con $r$ colori, esistono $x, y \in \{1, \dots, N\}$ tali che $x$, $y$ e $x + y$ abbiano lo stesso colore.
:::

::: proof
Sia $c$ una colorazione di $\{1, \dots, N\}$ con $r$ colori. Prendi il grafo completo sui $N + 1$ vertici $1, \dots, N + 1$. Assegna all'arco $\{i, j\}$ il colore $c(|i - j|)$. Questa è una colorazione degli archi di $K_{N+1}$ con $r$ colori, poiché $|i - j|$ è compreso tra 1 e $N$. Poiché $N + 1 = R_r(3)$, esiste un triangolo monocromatico $\{i, j, k\}$, diciamo con $i < j < k$. Poni $x = j - i$, $y = k - j$ e $z = k - i$. Allora $x + y = z$, e $x$, $y$, $z$ sono le differenze che, tramite $c$, danno i colori degli archi $\{i, j\}$, $\{j, k\}$ e $\{i, k\}$. Questi tre archi hanno lo stesso colore, quindi $c(x) = c(y) = c(z)$.
:::

::: lean thm:schur
:::

La dimostrazione trasforma una colorazione di numeri in una colorazione di archi con le differenze. Un triangolo monocromatico dà tre differenze, e le differenze di tre numeri soddisfano sempre $x + y = z$.

Nel linguaggio degli insiemi privi di somme: $\{1, \dots, N\}$ non può essere diviso in $r$ insiemi privi di somme quando $N \ge R_r(3) - 1$. Con $r = 2$ ottieni $N = R(3, 3) - 1 = 5$, il valore esatto. Con $r = 3$ ottieni $N = 16$ dalla @prop:ram-r333.

## Fino a dove si può arrivare?

Sia $S(r)$ il più grande $N$ tale che $\{1, \dots, N\}$ possa essere diviso in $r$ insiemi privi di somme. Per il @thm:schur, $S(r) \le R_r(3) - 2$. I primi valori sono $S(1) = 1$, $S(2) = 4$ e $S(3) = 13$. La @fig:schur-coloring mostra una partizione di $\{1, \dots, 13\}$ in tre insiemi privi di somme. Per $\{1, \dots, 14\}$ non esiste nessuna partizione.

::: figure fig:schur-coloring {fig=d1-schur-coloring width=0.95}
I numeri $1, \dots, 13$ in tre colori, con ogni classe priva di somme: $\{1, 4, 10, 13\}$, $\{2, 3, 11, 12\}$ e $\{5, 6, 7, 8, 9\}$. Ogni arco unisce due numeri della stessa classe con somma 14. Così il numero 14 non può unirsi a nessuna delle tre classi.
:::

::: example ex:ram-schur-check (Verifica delle tre classi)
Nella classe $\{5, 6, 7, 8, 9\}$, ogni somma è almeno 10, quindi è priva di somme. In $\{1, 4, 10, 13\}$, le differenze tra due elementi sono $3$, $9$, $12$, $6$, $9$ e $3$, e i doppi sono $2$, $8$, $20$ e $26$. Nessuno di questi numeri appartiene alla classe, quindi nessun $x + y$ nella classe è uguale a un altro suo elemento. La classe $\{2, 3, 11, 12\}$ ha le differenze $1$, $9$, $10$, $8$, $9$, $1$ e i doppi $4$, $6$, $22$, $24$, di nuovo nessuno nella classe.
:::

I valori successivi sono $S(4) = 44$, trovato da L. D. Baumert nel 1965 con un computer, e $S(5) = 160$. M. Heule dimostrò $S(5) = 160$ nel 2017 con un risolutore SAT, con un calcolo di 14 anni di tempo di processore [@heule2018]. Il valore $S(6)$ è sconosciuto.

Schur usò il suo teorema per le congruenze. Per ogni $m$ e ogni primo abbastanza grande $p$, dimostrò che $x^m + y^m \equiv z^m \pmod p$ ha una soluzione con $x$, $y$, $z$ non divisibili per $p$. Così l'equazione di Fermat $x^m + y^m = z^m$ non può essere esclusa lavorando modulo un singolo primo.

::: check chk:ram-schur
1. Dimostra che $\{1, \dots, 5\}$ non può essere diviso in due insiemi privi di somme. (Parti dalla classe di 1 e dalla classe di 2.)
2. Usa la funzione Go `Schur` oppure un controllo a mano per confermare che $\{1, 4, 10, 13\}$ è privo di somme.
3. Dimostra che l'insieme dei numeri $x$ con $x \equiv 1 \pmod 3$ è privo di somme.
:::
