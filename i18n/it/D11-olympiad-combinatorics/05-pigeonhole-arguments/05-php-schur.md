---
title: Colorazioni di numeri
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/05-php-schur.md
source_hash: "376aedd6"
translator: agent
reviewed_by: ""
---

Colorare dei numeri vuol dire metterli in cassetti, un cassetto per ogni colore. Il teorema di Schur del Capitolo 14 di D1 dice che una colorazione di $1, 2, \dots, N$ con $r$ colori contiene $x$, $y$ e $x + y$ di uno stesso colore quando $N \ge R_r(3) - 1$ (@thm:schur). Qui $R_r(3)$ è il più piccolo $n$ tale che ogni colorazione degli archi di $K_n$ con $r$ colori ha un triangolo con tre archi dello stesso colore. La dimostrazione colorava l'arco $\{i, j\}$ di un grafo completo con il colore di $\lvert i - j \rvert$. Questa sezione applica quella dimostrazione a un problema del 1978, e ogni passo è il principio dei cassetti.

## Il trucco delle differenze

La @fig:php-schur mostra il trucco in un caso piccolo. I numeri da 1 a 5 ricevono due colori e gli archi di $K_6$ sui vertici $0, \dots, 5$ ricevono i colori delle loro differenze. La colorazione dei numeri da 1 a 5 ha la somma $2 + 3 = 5$ in un solo colore, e il grafo la mostra come un triangolo.

::: figure fig:php-schur {fig=d11-php-schur}
Primo riquadro: i numeri da 1 a 5 in due colori, con 1 e 4 in arancione e 2, 3 e 5 in blu. Secondo riquadro: il grafo completo sui vertici da 0 a 5, dove l'arco $\{i, j\}$ ha il colore di $\lvert i - j \rvert$, archi arancioni tratteggiati. Il triangolo spesso $0, 2, 5$ ha le differenze blu 2, 3 e 5, e $2 + 3 = 5$.
:::

Un triangolo $i < j < k$ con tre archi dello stesso colore dà i numeri $x = j - i$, $y = k - j$ e $z = k - i$ dello stesso colore, e $x + y = z$ sempre. Se $x = y$, il triangolo dà $2x = z$. Il grafo dimentica tutto tranne le differenze, e le differenze di tre numeri formano sempre una somma.

## La società del 1978

::: proposition prop:php-society (IMO 1978, Problema 6)
Una società internazionale ha membri di sei paesi diversi. L'elenco dei membri ha 1978 nomi, numerati $1, 2, \dots, 1978$. Allora almeno un membro ha un numero che è la somma dei numeri di due membri del suo stesso paese, oppure il doppio del numero di un membro del suo stesso paese [@imo1978].
:::

Colora ogni numero da 1 a 1978 con il colore del paese di quel membro. Vogliamo $x$, $y$ e $x + y$ dello stesso colore, ammettendo $x = y$. Costruisci un grafo completo sui 1979 vertici $0, 1, \dots, 1978$ e colora l'arco $\{i, j\}$ con il colore del paese del membro $\lvert i - j \rvert$. Per il trucco delle differenze, un triangolo con tre archi dello stesso colore risolve il problema. Quindi basta trovare un triangolo così tra 1979 vertici con archi in 6 colori.

::: proof
Troviamo una successione di insiemi di vertici, ciascuno contenuto nel precedente, in cui gli archi evitano sempre più colori.

Scegli un vertice $v_1$. I suoi 1978 archi hanno 6 colori, quindi almeno $\lceil 1978/6 \rceil = 330$ di essi hanno uno stesso colore, diciamo il colore 1. Sia $S_1$ l'insieme dei 330 altri estremi di questi archi. Se un arco dentro $S_1$ ha colore 1, forma un triangolo di colore 1 con $v_1$ e abbiamo finito. Quindi supponi che gli archi dentro $S_1$ evitino il colore 1.

Scegli un vertice $v_2$ di $S_1$. I suoi 329 archi dentro $S_1$ hanno 5 colori, quindi almeno $\lceil 329/5 \rceil = 66$ di essi hanno uno stesso colore, diciamo il colore 2. Sia $S_2$ l'insieme dei loro altri 66 estremi. Un arco di colore 2 dentro $S_2$ forma un triangolo con $v_2$, quindi supponi che gli archi dentro $S_2$ evitino i colori 1 e 2.

Prosegui allo stesso modo. Da $S_2$, un vertice ha 65 archi in 4 colori, e $\lceil 65/4 \rceil = 17$ di essi condividono il colore 3; danno $S_3$ con 17 vertici. Da $S_3$, un vertice ha 16 archi in 3 colori, e $\lceil 16/3 \rceil = 6$ condividono il colore 4; danno $S_4$ con 6 vertici. Da $S_4$, un vertice ha 5 archi in 2 colori, e $\lceil 5/2 \rceil = 3$ condividono il colore 5; danno $S_5$ con 3 vertici. Gli archi dentro $S_5$ evitano i colori da 1 a 5, quindi tutti e tre hanno colore 6, e $S_5$ è un triangolo di un solo colore. A ogni passo o appare un triangolo di un solo colore, oppure si prosegue, e l'ultimo passo ne dà uno.
:::

La dimostrazione è la dimostrazione della stima di Ramsey
$$ R_r(3) \le r \bigl(R_{r-1}(3) - 1\bigr) + 2 $$
da D1 (@eq:ram-triangle-colors), scritta esplicitamente per sei colori. Da $R_1(3) = 3$ la stima dà i valori 6, 17, 66, 327 e 1958 per $r = 2, \dots, 6$. Quindi 1958 vertici bastano, cioè i membri $1, \dots, 1957$. La società del 1978 aveva 21 membri di scorta.

Leggendo all'indietro, la catena mostra quanti vertici servono a ogni passo. L'ultimo passo richiede 3 vertici. Il passo precedente richiede un vertice con $2 \cdot 2 + 1 = 5$ archi in 2 colori, quindi 6 vertici. Il passo ancora prima richiede $3 \cdot 5 + 1 = 16$ archi in 3 colori, quindi 17 vertici, e così via. Ogni passo moltiplica per il numero di colori, quindi il conteggio cresce come $r!$, e l'@exr:php-schur-factorial lo rende preciso.

## Fin dove arrivano i colori

D1 ha definito $S(r)$, il più grande $N$ tale che $1, \dots, N$ possa essere colorato con $r$ colori senza avere mai $x$, $y$ e $x + y$ dello stesso colore. Quindi $S(r) \le R_r(3) - 2$. Per due colori, $S(2) = 4$: la colorazione della @fig:php-schur fallisce con il 5, e la colorazione $\{1, 4\}$, $\{2, 3\}$ dei numeri da 1 a 4 funziona. I valori noti sono $S(3) = 13$, $S(4) = 44$ e $S(5) = 160$ [@heule2018]. Il valore $S(6)$ è sconosciuto, quindi non si conosce la versione più forte possibile del problema del 1978.

Due idee della dimostrazione tornano spesso. Prima, una colorazione di numeri dà una colorazione degli archi per differenze. Seconda, un insieme grande con archi di un solo colore ci permette di eliminare quel colore e procedere con meno colori, come nelle dimostrazioni del teorema di Ramsey. Nei problemi di questo genere, conta prima: la stima $R_6(3) \le 1958$ ci ha detto che la dimostrazione avrebbe funzionato prima ancora di scriverla.

::: check chk:php-schur
1. Colora $1, \dots, 8$ con due colori, secondo che il resto del numero modulo 3 sia 1 oppure no. Trova $x$, $y$ e $x + y$ dello stesso colore.
2. Nella dimostrazione della @prop:php-society, perché i 329 archi uscenti da $v_2$ dentro $S_1$ hanno al più 5 colori?
3. Per tre paesi e membri $1, \dots, N$, quale $N$ serve alla catena della dimostrazione?
:::
