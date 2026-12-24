---
title: "Due insiemi che si sovrappongono"
source: content/S21-counting-and-probability/06-complements-inclusion-exclusion/02-inx-two.md
source_hash: "6941dc60"
translator: agent
reviewed_by: ""
---

Una classe ha 30 alunni. Di questi, 18 giocano a calcio e 15 giocano a scacchi, e 7 alunni fanno tutte e due le cose. Quanti alunni giocano ad almeno uno dei due giochi? La somma $18 + 15 = 33$ è maggiore del numero di alunni della classe. Il motivo è che i 7 alunni che giocano a tutti e due i giochi sono tra i 18 e anche tra i 15, quindi la somma conta ciascuno di loro due volte. Per contare ogni alunno una sola volta, sottraiamo una volta: $18 + 15 - 7 = 26$ alunni giocano ad almeno un gioco, e $30 - 26 = 4$ alunni non giocano a nessuno dei due.

## Unione e intersezione

::: definition def:inx-union (Unione e intersezione)
Siano $A$ e $B$ sottoinsiemi di un insieme $U$. L'**unione** $A \cup B$ è l'insieme degli elementi che stanno in $A$ oppure in $B$ oppure in tutti e due. L'**intersezione** $A \cap B$ è l'insieme degli elementi che stanno sia in $A$ sia in $B$.
:::

In matematica, «$A$ oppure $B$» include sempre il caso «tutti e due». Per la classe, sia $F$ l'insieme dei giocatori di calcio (dall'inglese *football*) e $C$ l'insieme dei giocatori di scacchi. Allora $F \cup C$ è l'insieme dei 26 alunni che giocano ad almeno un gioco, e $F \cap C$ è l'insieme dei 7 alunni che giocano a tutti e due i giochi. Quando $A \cap B$ non ha elementi, diciamo che $A$ e $B$ non si sovrappongono. Allora il [[addition-principle|principio di addizione]] dà $|A \cup B| = |A| + |B|$.

::: definition def:inx-venn (Diagramma di Venn)
Un **diagramma di Venn** dei sottoinsiemi $A$ e $B$ di $U$ rappresenta $U$ come un rettangolo e $A$ e $B$ come due dischi al suo interno che si sovrappongono. I dischi dividono il rettangolo in quattro regioni: gli elementi in $A$ e non in $B$, in tutti e due, in $B$ e non in $A$, e in nessuno dei due.
:::

La @fig:inx-two mostra il diagramma di Venn della classe, con il numero di alunni in ogni regione. Parti dal centro. L'intersezione ha 7 alunni. Allora $18 - 7 = 11$ alunni giocano solo a calcio, $15 - 7 = 8$ giocano solo a scacchi, e $30 - 11 - 7 - 8 = 4$ non giocano a nessuno dei due.

::: figure fig:inx-two {fig=s21-inx-two width=0.75}
Il diagramma di Venn di una classe di 30 alunni. Il disco $F$ contiene i 18 giocatori di calcio e il disco $C$ i 15 giocatori di scacchi. I numeri indicano gli alunni in ogni regione: 11 solo in $F$, 7 in tutti e due, 8 solo in $C$, e 4 fuori dai due dischi.
:::

## La regola per due insiemi

::: theorem thm:inx-two (Principio di inclusione-esclusione per due insiemi)
Siano $A$ e $B$ due insiemi finiti. Allora
$$ |A \cup B| = |A| + |B| - |A \cap B|. $$
:::

::: proof
Sia $a$ il numero di elementi in $A$ e non in $B$, sia $b = |A \cap B|$, e sia $c$ il numero di elementi in $B$ e non in $A$. Questi tre insiemi non si sovrappongono e insieme formano $A \cup B$. Quindi per il [[addition-principle|principio di addizione]], $|A \cup B| = a + b + c$. Allo stesso modo $|A| = a + b$ e $|B| = b + c$. Allora
$$ |A| + |B| - |A \cap B| = (a + b) + (b + c) - b = a + b + c = |A \cup B|. $$
:::

A parole: somma i numeri di elementi dei due insiemi, e così ogni elemento dell'intersezione viene contato due volte; poi sottrai una volta quelli dell'intersezione. Il nome della regola dice lo stesso: includiamo gli insiemi, poi escludiamo ciò che abbiamo contato due volte. Con la @prop:inx-complement, il numero di elementi che non stanno in nessuno dei due insiemi è
$$ |U| - |A \cup B| = |U| - |A| - |B| + |A \cap B|. $$

::: example ex:inx-two-three (Multipli di 2 o di 3)
Quanti sono i numeri da 1 a 100 divisibili per 2 o per 3?

I multipli di $d$ da 1 a $N$ sono $d, 2d, 3d, \dots$ fino al più grande multiplo che non supera $N$. Quindi il loro numero è la parte intera di $\frac{N}{d}$. Sia $A$ l'insieme dei multipli di 2 e $B$ l'insieme dei multipli di 3, da 1 a 100. Allora $|A| = 50$ e $|B| = 33$, perché $\frac{100}{3} = 33.3\ldots$. Un numero è divisibile sia per 2 sia per 3 esattamente quando è divisibile per 6, quindi $|A \cap B| = 16$. Per il @thm:inx-two, $|A \cup B| = 50 + 33 - 16 = 67$. Gli altri $100 - 67 = 33$ numeri non sono divisibili né per 2 né per 3.
:::

::: example ex:inx-survey (Trovare la parte comune)
In un gruppo di 40 studenti, 25 bevono il tè e 20 bevono il caffè. Otto studenti non bevono nessuno dei due. Quanti li bevono tutti e due?

Gli studenti che bevono tè o caffè sono $40 - 8 = 32$. Per il @thm:inx-two, $32 = 25 + 20 - |T \cap K|$, dove $T$ e $K$ sono gli insiemi di chi beve il tè e di chi beve il caffè. Quindi $|T \cap K| = 45 - 32 = 13$.
:::

I due strumenti di questo capitolo funzionano bene insieme. L'esempio successivo applica il @thm:inx-two al complementare.

::: example ex:inx-seven-eight (Un 7 e un 8)
Quanti codici di 4 cifre, da 0000 a 9999, contengono almeno un 7 e almeno un 8?

I codici che non vogliamo non hanno un 7 oppure non hanno un 8. Sia $A$ l'insieme dei codici senza 7, e $B$ l'insieme dei codici senza 8. Allora $|A| = |B| = 9^4 = 6561$. Un codice in $A \cap B$ non ha né 7 né 8, quindi $|A \cap B| = 8^4 = 4096$. Per il @thm:inx-two,
$$ |A \cup B| = 6561 + 6561 - 4096 = 9026. $$
I codici che vogliamo sono il complementare di $A \cup B$, quindi ce ne sono $10\,000 - 9026 = 974$.
:::

::: pitfall pit:inx-add (Sommare insiemi che si sovrappongono)
Maia conta i numeri da 1 a 100 divisibili per 2 o per 3 come $50 + 33 = 83$. Somma due insiemi che si sovrappongono, quindi conta due volte 6, 12, 18 e gli altri multipli di 6. Prima di sommare due conteggi, chiediti se un oggetto può stare in tutti e due. Se è così, sottrai l'intersezione.
:::

::: check chk:inx-two
1. Un sondaggio interroga 50 persone. Di queste, 32 hanno un gatto, 21 hanno un cane, e 10 li hanno tutti e due. Quante persone non hanno né un gatto né un cane? Disegna il diagramma di Venn.
2. Quanti sono i numeri da 1 a 200 divisibili per 4 o per 6?
3. Gli insiemi $A$ e $B$ hanno $|A| = 12$, $|B| = 9$ e $|A \cup B| = 17$. Trova $|A \cap B|$.
4. Quante stringhe di 3 lettere, dalla A alla Z, iniziano con una vocale o finiscono con una vocale?
:::
