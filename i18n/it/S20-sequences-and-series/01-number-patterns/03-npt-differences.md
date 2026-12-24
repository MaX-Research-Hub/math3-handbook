---
title: "Differenze"
source: content/S20-sequences-and-series/01-number-patterns/03-npt-differences.md
source_hash: "ac92205b"
translator: agent
reviewed_by: ""
---

Per trovare la regola di uno schema, osserva i passi da ogni termine al successivo. In questa sezione trasformiamo questi passi in una nuova successione e dimostriamo ciò che ci dicono sulla formula.

## La successione delle differenze

::: definition def:npt-differences (Differenze)
Sia $a_1, a_2, a_3, \dots$ una successione. La sua **successione delle differenze** è la successione $d_1, d_2, d_3, \dots$ con
$$ d_n = a_{n+1} - a_n. $$
Le differenze della successione $(d_n)$ sono le **seconde differenze** di $(a_n)$.
:::

Una tabella mostra bene le differenze. Scrivi i termini in una riga. Scrivi ogni differenza sotto, a metà tra i due termini che la danno. La @fig:npt-table fa questo per le tessere della domanda iniziale.

::: figure fig:npt-table {fig=s20-npt-table width=0.85}
La tabella delle differenze dei numeri di tessere $1, 5, 13, 25, 41, 61$. Ciascun numero di una riga inferiore è il numero sopra a destra meno il numero sopra a sinistra. Le prime differenze crescono di 4 e tutte le seconde differenze sono 4.
:::

Le prime differenze delle tessere sono $4, 8, 12, 16, 20$ e le seconde differenze sono tutte 4. Un elenco finita di $k$ termini ha $k - 1$ differenze e $k - 2$ seconde differenze. Ogni riga della tabella ha un numero in meno della riga sopra.

La @fig:npt-rises mostra le differenze in un grafico. La differenza $d_n$ è il salto dal punto in $n$ al punto in $n + 1$. Per $3n + 1$ tutti i salti sono 3. Per $n^2$ i salti sono $3, 5, 7, 9, 11$ e crescono di 2 a ogni passo.

::: figure fig:npt-rises {fig=s20-npt-rises width=1}
Le differenze come salti. (a) I punti di $3n + 1$ salgono di 3 a ogni passo. (b) I punti di $n^2$ salgono di 3, 5, 7, 9 e 11, quindi le seconde differenze sono tutte 2.
:::

## Differenze costanti

Quando tutte le differenze sono lo stesso numero, la formula è di primo grado.

::: proposition prop:npt-linear (Differenze costanti)
Sia $(a_n)$ una successione e sia $d$ un numero. Tutte le differenze $a_{n+1} - a_n$ sono uguali a $d$ esattamente quando
$$ a_n = a_1 + (n - 1)d \quad \text{per ogni } n \ge 1. $$
:::

::: proof
Supponiamo prima che $a_n = a_1 + (n - 1)d$ per ogni $n$. Allora
$$ a_{n+1} - a_n = \left(a_1 + nd\right) - \left(a_1 + (n - 1)d\right) = d. $$

Supponiamo ora che tutte le differenze siano $d$. Scriviamo $a_n$ come il primo termine più i passi fino ad $a_n$:
$$ a_n = a_1 + (a_2 - a_1) + (a_3 - a_2) + \dots + (a_n - a_{n-1}). $$
Ciò è vero perché a destra ogni termine da $a_2$ a $a_{n-1}$ viene sommato una volta e sottratto una volta. Resta solo $a_n$. Ci sono $n - 1$ parentesi e ciascuna vale $d$. Quindi $a_n = a_1 + (n - 1)d$.
:::

La formula $a_1 + (n - 1)d$ è $dn + (a_1 - d)$, una formula di primo grado $pn + q$ con $p = d$. Nella direzione opposta, le differenze di $pn + q$ sono tutte $p$. Quindi una successione ha differenze costanti esattamente quando la sua formula è di primo grado, e la pendenza dei punti è la differenza. Il Capitolo 2 studia queste successioni, le progressioni aritmetiche (@thm:ari-linear).

## Seconde differenze costanti

I quadrati hanno seconde differenze pari a 2. Mostriamo ora che ogni formula di secondo grado ha seconde differenze costanti.

::: proposition prop:npt-quadratic (Le differenze di una formula di secondo grado)
Siano $p$, $q$ e $r$ dei numeri e sia $a_n = pn^2 + qn + r$. Allora
$$ a_{n+1} - a_n = 2pn + p + q, $$
e ogni seconda differenza di $(a_n)$ è $2p$.
:::

::: proof
Sviluppiamo $(n + 1)^2 = n^2 + 2n + 1$:
$$ a_{n+1} - a_n = p(n^2 + 2n + 1) + q(n + 1) + r - (pn^2 + qn + r) = 2pn + p + q. $$
Questa è una formula di primo grado in $n$ con pendenza $2p$. Per la @prop:npt-linear le sue differenze sono tutte $2p$.
:::

Il viceversa è la parte utile. Trasforma una tabella in una formula.

::: theorem thm:npt-second (Seconde differenze costanti)
Sia $(a_n)$ una successione le cui seconde differenze sono tutte uguali al numero $s$. Allora esistono dei numeri $q$ e $r$ tali che
$$ a_n = \frac{s}{2}\,n^2 + qn + r \quad \text{per ogni } n \ge 1. $$
:::

::: proof
Sia $b_n = a_n - \frac{s}{2}n^2$. Una differenza di $(b_n)$ è una differenza di $(a_n)$ meno una differenza di $\left(\frac s2 n^2\right)$, perché
$$ b_{n+1} - b_n = \left(a_{n+1} - a_n\right) - \left(\tfrac s2 (n + 1)^2 - \tfrac s2 n^2\right). $$
Per lo stesso motivo, una seconda differenza di $(b_n)$ è una seconda differenza di $(a_n)$ meno una seconda differenza di $\left(\frac s2 n^2\right)$. La prima vale $s$ per ipotesi, e la seconda vale $2 \cdot \frac s2 = s$ per la @prop:npt-quadratic. Quindi tutte le seconde differenze di $(b_n)$ sono 0.

Seconde differenze pari a 0 significano che tutte le prime differenze di $(b_n)$ sono lo stesso numero. Chiamiamolo $e$. Per la @prop:npt-linear, $b_n = b_1 + (n - 1)e = en + (b_1 - e)$. Quindi $a_n = \frac s2 n^2 + en + (b_1 - e)$, e basta porre $q = e$ e $r = b_1 - e$.
:::

La dimostrazione è anche un metodo. Sottrai $\frac s2 n^2$ dai termini e trova la regola lineare di ciò che resta.

::: example ex:npt-tiles (Le tessere della domanda iniziale)
I numeri delle tessere sono $1, 5, 13, 25, 41, \dots$ e le loro seconde differenze sono 4. Supponiamo che le seconde differenze restino 4. Trova la formula e il numero di tessere nella figura 100.

Qui $s = 4$, quindi sottraiamo $2n^2$. I numeri $a_n - 2n^2$ sono $1 - 2 = -1$, $5 - 8 = -3$, $13 - 18 = -5$ e $25 - 32 = -7$. Le loro differenze sono tutte $-2$, quindi $a_n - 2n^2 = -1 + (n - 1)(-2) = -2n + 1$. Quindi
$$ a_n = 2n^2 - 2n + 1, \qquad a_{100} = 20\,000 - 200 + 1 = 19\,801. $$
:::

L'esempio ha supposto che le seconde differenze restino 4. Per le tessere possiamo dimostrare la formula con un disegno. Colora le tessere della figura $n$ come una scacchiera. Le tessere del colore delle quattro tessere angolari formano un quadrato ruotato di $n$ righe di $n$ tessere. Le tessere dell'altro colore formano un quadrato ruotato di $n - 1$ righe di $n - 1$ tessere. Quindi la figura $n$ ha $n^2 + (n - 1)^2 = 2n^2 - 2n + 1$ tessere, per ogni $n$.

Un secondo metodo usa tre termini e tre incognite. Con $a_n = pn^2 + qn + r$, i primi tre termini danno tre equazioni.

::: example ex:npt-system
Una successione ha una formula di secondo grado e inizia con $3, 8, 15, \dots$. Trova la formula.

Abbiamo bisogno di $p + q + r = 3$, $4p + 2q + r = 8$ e $9p + 3q + r = 15$. Sottraiamo la prima equazione dalla seconda e la seconda dalla terza: $3p + q = 5$ e $5p + q = 7$. Sottraiamo ancora: $2p = 2$, quindi $p = 1$. Allora $q = 2$ e $r = 0$. La formula è $a_n = n^2 + 2n$ e $a_4 = 24$.
:::

Le sottrazioni nell'@ex:npt-system sono le differenze della tabella sotto un altro aspetto: $5$ e $7$ sono le prime differenze e $2 = 2p$ è la seconda differenza.

::: pitfall pit:npt-constant-check (Controlla tutta la riga)
La successione $1, 2, 4, 8, 16, \dots$ ha differenze $1, 2, 4, 8, \dots$, di nuovo gli stessi numeri. Anche le seconde differenze sono $1, 2, 4, \dots$, e nessuna riga della tabella è costante. Quindi nessuna formula di secondo grado dà le potenze di 2. Prima di usare il @thm:npt-second, controlla che tutta la riga delle seconde differenze sia costante, non solo i suoi primi due numeri.
:::

::: check chk:npt-differences
1. Scrivi le differenze e le seconde differenze di $2, 7, 14, 23, 34$.
2. Trova la formula della successione nell'esercizio 1, se le sue seconde differenze restano le stesse.
3. Le differenze di una successione sono tutte $-4$ e $a_1 = 30$. Trova $a_n$ e $a_{20}$.
4. Calcola le seconde differenze di $a_n = 5n^2 - n + 7$ senza una tabella.
:::
