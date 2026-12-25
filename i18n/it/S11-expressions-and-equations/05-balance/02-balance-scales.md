---
title: Bilance a due piatti
source: content/S11-expressions-and-equations/05-balance/02-balance-scales.md
source_hash: "65379d0d"
translator: agent
reviewed_by: ""
---

Una bilancia a due piatti confronta due pesi. Metti su un piatto una scatola di peso incognito $x$ e, accanto, delle unità da un chilogrammo. Sul piatto sinistro della @fig:bal-level ci sono due scatole e 3 unità, quindi il membro di sinistra pesa $2x + 3$. Il piatto destro contiene 9 unità. Se ogni scatola pesa 3 chilogrammi, il membro di sinistra pesa $2 \cdot 3 + 3 = 9$ e la bilancia è in equilibrio.

::: figure fig:bal-level {fig=s11-bal-level width=0.5}
La bilancia per $2x + 3 = 9$ quando ogni scatola pesa 3. Entrambi i piatti pesano 9, quindi l'asta è orizzontale.
:::

Una bilancia in equilibrio è un'equazione vera. Ogni piatto è un membro dell'equazione, e la bilancia è in equilibrio quando i due membri hanno lo stesso valore. Quindi l'equazione $2x + 3 = 9$ pone una domanda: per quale peso $x$ di una scatola la bilancia è in equilibrio?

## Un numero sbagliato inclina la bilancia

Se una scatola pesa 2 chilogrammi, il membro di sinistra pesa $7$ e il membro di destra pesa $9$. Il piatto destro, più pesante, scende. Se una scatola pesa 4 chilogrammi, il membro di sinistra pesa $11$, e il piatto sinistro scende. La @fig:bal-tilt mostra entrambe le bilance.

::: figure fig:bal-tilt {fig=s11-bal-tilt width=0.85}
La bilancia per $2x + 3 = 9$ con un peso sbagliato. In (a) ogni scatola pesa 2, e il piatto destro è più pesante. In (b) ogni scatola pesa 4, e il piatto sinistro è più pesante.
:::

Una bilancia inclinata è un'equazione falsa per quel numero. Un numero troppo piccolo e un numero troppo grande inclinano la bilancia da parti opposte. Così capisci da che parte cercare la soluzione.

## Togliere la stessa cosa da entrambi i piatti

Puoi risolvere $2x + 3 = 9$ sulla bilancia senza indovinare. La bilancia è in equilibrio. Se togli 3 unità dal piatto sinistro e 3 unità dal piatto destro, entrambi i piatti perdono lo stesso peso. Quindi la bilancia resta in equilibrio, come nella @fig:bal-take-away.

::: figure fig:bal-take-away {fig=s11-bal-take-away width=0.85}
In (a) le unità barrate vengono tolte da entrambi i piatti: 3 dal sinistro e 3 dal destro. La bilancia (b) che ne risulta è ancora in equilibrio, e mostra $2x = 6$.
:::

Ora due scatole bilanciano 6 unità. Dividi ogni piatto a metà: una scatola a sinistra, e la metà delle 6 unità, 3 unità, a destra. Una bilancia in equilibrio resta in equilibrio anche dopo che hai dimezzato i due piatti. La @fig:bal-halve mostra l'ultima bilancia, che dà $x = 3$.

::: figure fig:bal-halve {fig=s11-bal-halve width=0.85}
In (a) due scatole bilanciano 6 unità. In (b) ogni piatto è dimezzato: una scatola bilancia 3 unità, quindi ogni scatola pesa 3.
:::

La bilancia ci dà due mosse che la mantengono in equilibrio.

- Togli lo stesso peso da entrambi i piatti, oppure metti lo stesso peso su entrambi i piatti.
- Dimezza entrambi i piatti, oppure dividi entrambi i piatti nello stesso numero di parti uguali.

Ogni mossa trasforma l'equazione in una più breve. Quando su un piatto c'è una sola scatola e sull'altro ci sono solo unità, puoi leggere la risposta.

::: example ex:bal-opening (I sacchi di farina)
Risolvi il rompicapo della venditrice al mercato: $3x + 4 = x + 10$. La @fig:bal-steps mostra ogni passo su una bilancia.

Passo 1. Togli un sacco da ogni piatto. Allora $2x + 4 = 10$.

Passo 2. Togli 4 unità da ogni piatto. Allora $2x = 6$.

Passo 3. Dimezza entrambi i piatti. Allora $x = 3$.

Passo 4. Verifica nell'equazione iniziale: $3 \cdot 3 + 4 = 13$ e $3 + 10 = 13$.

Un sacco pesa 3 chilogrammi.
:::

::: figure fig:bal-steps {fig=s11-bal-steps width=0.95}
Il rompicapo della venditrice al mercato con quattro bilance in equilibrio. Gli elementi barrati di ogni bilancia vengono tolti da entrambi i piatti per ottenere la bilancia successiva. Da (c) a (d) entrambi i piatti sono dimezzati.
:::

Nel Passo 1 abbiamo tolto una scatola da entrambi i piatti. Una scatola è un peso incognito, ma è lo stesso su entrambi i piatti. Quindi possiamo togliere un'incognita, purché la togliamo da entrambi i membri.

## Dove la bilancia non arriva

Una bilancia contiene solo pesi positivi. Guarda $x + 5 = 2$. Se togli 5 unità da entrambi i piatti, il piatto destro deve perdere 5 unità, ma contiene solo 2. La soluzione è $x = -3$, perché $-3 + 5 = 2$. Nessuna scatola può pesare $-3$ chilogrammi, quindi la bilancia non può mostrarlo. Le mosse funzionano comunque sull'equazione: togliamo 5 da entrambi i membri e otteniamo $x = 2 - 5 = -3$. La bilancia è una guida alle mosse. La dimostrazione che le mosse sono corrette usa i numeri e si trova nella @sec:equivalent-equations.

::: pitfall pit:bal-one-pan (Agisci su entrambi i membri)
Uno studente risolve $2x + 3 = 9$ e alla riga successiva scrive $2x = 9$. Ha tolto 3 unità dal primo piatto e nulla dal secondo, quindi la bilancia si inclina. La nuova equazione ha una soluzione diversa, $4.5$, che non risolve $2x + 3 = 9$. Ogni mossa deve agire su entrambi i membri. Controlla la risposta nell'equazione iniziale: $2 \cdot 4.5 + 3 = 12 \ne 9$.
:::

::: check chk:bal-scales
1. Una bilancia contiene 4 scatole e 2 unità sul piatto sinistro, e 2 scatole e 8 unità sul piatto destro. Scrivi l'equazione.
2. Risolvi l'equazione della domanda 1 con mosse su entrambi i piatti. Verifica la tua risposta.
3. Per l'equazione della domanda 1, quale piatto scende se ogni scatola pesa 1?
:::
