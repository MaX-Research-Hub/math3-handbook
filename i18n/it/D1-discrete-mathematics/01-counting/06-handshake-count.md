---
title: Il conteggio delle strette di mano
source: content/D1-discrete-mathematics/01-counting/06-handshake-count.md
source_hash: "e755e7c2"
translator: agent
reviewed_by: ""
---

A una riunione alcune coppie di persone si scambiano una stretta di mano. Ciascuno conta le mani che ha stretto e si sommano i conteggi. Il totale è sempre pari. Questa sezione lo dimostra con il doppio conteggio e lo usa per mostrare che alcune riunioni non possono verificarsi.

## Strette di mano

Sia $P$ un insieme finito di persone e sia $H$ un insieme di strette di mano, dove una stretta di mano è un insieme $\{p, q\}$ di due persone distinte. Per $p \in P$, sia $\deg(p)$ il numero di strette di mano che contengono $p$. Il Capitolo 9 chiama $P$ e $H$ un grafo e $\deg(p)$ il [grado]{.idx} di $p$; qui servono solo le parole.

::: proposition prop:handshake-count (Conteggio delle strette di mano)
Con $P$, $H$ e $\deg$ come sopra,
$$ \sum_{p \in P} \deg(p) = 2 \lvert H \rvert . $$ {#eq:cnt-handshake}
:::

::: proof
Sia $R$ l'insieme delle coppie $(p, h)$ con $p \in P$, $h \in H$ e $p \in h$. Conta $R$ per persone. La persona $p$ è in $\deg(p)$ strette di mano, quindi $\lvert R \rvert = \sum_p \deg(p)$. Conta $R$ per strette di mano. Ogni stretta di mano ha esattamente due persone, quindi $\lvert R \rvert = 2 \lvert H \rvert$. Per il @thm:double-counting i due conteggi coincidono.
:::

::: lean prop:handshake-count
:::

::: corollary cor:cnt-odd-handshakes (I conteggi dispari vengono in coppie)
In una qualsiasi riunione, il numero di persone che hanno stretto un numero dispari di mani è pari.
:::

::: proof
Spezza la somma nell'@eq:cnt-handshake nelle persone con $\deg(p)$ pari e nelle persone con $\deg(p)$ dispari. Il totale è pari, e la prima parte è una somma di numeri pari, quindi è pari. Così la seconda parte è pari. Una somma di numeri dispari è pari solo se ha un numero pari di termini.
:::

::: lean cor:cnt-odd-handshakes
:::

::: example ex:cnt-nine-three (Una riunione impossibile)
Possono 9 persone stringersi ciascuna esattamente 3 mani? Allora la somma dei conteggi è $9 \cdot 3 = 27$, che è dispari. Questo contraddice la @prop:handshake-count, quindi una riunione così non esiste. Con 10 persone il test di parità passa, e l'@exr:cnt-handshake-parity ne costruisce una.
:::

Il corollario è un enunciato su ogni riunione, e per saperlo non serve esaminare nessuna riunione. È la forza di un ragionamento di conteggio: dà un fatto che vale per tutti i casi in una volta sola, e così può mostrare che un caso non esiste.

## Facce, spigoli e vertici

Lo stesso doppio conteggio funziona per i solidi. Un pallone da calcio è cucito con 12 pentagoni e 20 esagoni. Ogni cucitura è uno spigolo condiviso da esattamente due facce, e a ogni vertice si incontrano esattamente tre facce.

::: example ex:cnt-soccer-ball (Il pallone da calcio)
Sia $R$ l'insieme delle coppie (faccia, spigolo) con lo spigolo sul bordo della faccia. Per facce, $\lvert R \rvert = 12 \cdot 5 + 20 \cdot 6 = 180$. Per spigoli, $\lvert R \rvert = 2e$, dove $e$ è il numero di spigoli. Quindi $e = 90$. Ora sia $R'$ l'insieme delle coppie (faccia, vertice) con il vertice sulla faccia. Per facce, $\lvert R' \rvert = 180$ di nuovo. Per vertici, $\lvert R' \rvert = 3v$. Quindi ci sono $v = 60$ vertici. Come verifica, $v - e + f = 60 - 90 + 32 = 2$, che è in accordo con la formula di Eulero per i solidi, che il Capitolo 13 dimostra per i grafi piani.
:::

::: example ex:cnt-squares-triangles (Un solido di quadrati e triangoli)
Un solido ha solo facce quadrate e triangolari, con 4 facce in ciascuno dei suoi 24 vertici e 2 facce in ogni spigolo. Quanti spigoli ha? Conta le coppie (vertice, spigolo) con il vertice a un estremo dello spigolo. Ogni vertice ha 4 spigoli, poiché in un vertice le facce e gli spigoli si alternano, e ogni spigolo ha 2 estremi. Quindi $2e = 24 \cdot 4 = 96$ e $e = 48$.
:::

Eulero enunciò il conteggio delle strette di mano nel suo articolo sui ponti di Königsberg [@euler1741]. Gli serviva per mostrare che la passeggiata che gli abitanti della città chiedevano non esiste, e il Capitolo 9 racconta quella storia.

::: pitfall pit:cnt-count-each-once (Conta ogni stretta di mano una volta sola)
Un elenco delle strette di mano come coppie $(p, q)$ con un ordine contiene ogni stretta di mano due volte: come $(p, q)$ e come $(q, p)$. Questo è il fattore 2 nell'@eq:cnt-handshake. Se lo dimentichi, il numero delle strette di mano viene il doppio del giusto.
:::

::: check chk:cnt-handshake
1. Sei persone si scambiano tutte una stretta di mano con le altre. Usa l'@eq:cnt-handshake per trovare il numero di strette di mano.
2. Possono 7 persone stringersi le mani in modo che i loro conteggi siano $1, 1, 2, 2, 2, 2, 1$?
3. Un solido ha solo facce triangolari e 12 spigoli, e ogni spigolo appartiene a esattamente 2 facce. Quante facce ha?
:::
