---
title: "Tre insiemi e oltre"
source: content/S21-counting-and-probability/06-complements-inclusion-exclusion/03-inx-three.md
source_hash: "34081453"
translator: agent
reviewed_by: ""
---

Quanti numeri da 1 a 300 sono divisibili per 2, per 3 o per 5? Siano $A$, $B$ e $C$ gli insiemi dei multipli di 2, di 3 e di 5. Allora $|A| = 150$, $|B| = 100$ e $|C| = 60$. La somma $150 + 100 + 60 = 310$ è maggiore di 300, quindi conta alcuni numeri più di una volta. Sottraiamo i numeri che stanno in due degli insiemi: i multipli di 6, di 10 e di 15, che sono 50, 30 e 20. Otteniamo $310 - 100 = 210$. Ma ora i multipli di 30, che stanno in tutti e tre gli insiemi, sono scomparsi. Ciascuno è stato aggiunto tre volte e sottratto tre volte. Quindi li aggiungiamo di nuovo una volta. Sono 10, e la risposta è $210 + 10 = 220$.

## La regola per tre insiemi

::: theorem thm:inx-three (Principio di inclusione-esclusione per tre insiemi)
Siano $A$, $B$ e $C$ insiemi finiti. Allora
$$ |A \cup B \cup C| = |A| + |B| + |C| - |A \cap B| - |A \cap C| - |B \cap C| + |A \cap B \cap C|. $$
:::

::: proof
Prendiamo un elemento $x$ di $A \cup B \cup C$ e vediamo quante volte il secondo membro lo conta. L'elemento $x$ sta in uno, due o tre degli insiemi.

Se $x$ sta in un solo insieme, è contato una volta in $|A| + |B| + |C|$ e non sta in nessuna intersezione. Quindi è contato una volta.

Se $x$ sta in esattamente due insiemi, diciamo $A$ e $B$, è contato due volte in $|A| + |B| + |C|$. Sta in una delle tre intersezioni di due insiemi, $A \cap B$, quindi è sottratto una volta. Non sta in $A \cap B \cap C$. Quindi è contato $2 - 1 = 1$ volta.

Se $x$ sta in tutti e tre gli insiemi, è contato 3 volte in $|A| + |B| + |C|$, sottratto 3 volte per le tre intersezioni di due insiemi e aggiunto una volta per $A \cap B \cap C$. Quindi è contato $3 - 3 + 1 = 1$ volta.

Un elemento che non sta in nessuno degli insiemi è contato 0 volte. Quindi il secondo membro conta ogni elemento di $A \cup B \cup C$ esattamente una volta ed è uguale a $|A \cup B \cup C|$.
:::

La @fig:inx-three riporta questi conteggi nelle sette regioni di un diagramma di Venn con tre insiemi.

::: figure fig:inx-three {fig=s21-inx-three width=0.75}
Un diagramma di Venn con tre insiemi. In ogni regione, la somma indica quante volte il secondo membro del @thm:inx-three conta un elemento della regione. È $1$ nelle regioni di un insieme, $2 - 1$ nelle regioni di due insiemi e $3 - 3 + 1$ al centro. Ogni somma vale 1.
:::

::: example ex:inx-onto (Ogni lettera almeno una volta)
Quante stringhe di 5 lettere, formate con le lettere A, B e C, usano ciascuna delle tre lettere almeno una volta?

In tutto ci sono $3^5 = 243$ stringhe. Contiamo le stringhe che omettono una lettera. Sia $A$ l'insieme delle stringhe senza la lettera A e allo stesso modo siano $B$ e $C$ quelli delle stringhe senza la lettera B e senza la lettera C. Una stringa in $A$ usa solo B e C, quindi $|A| = 2^5 = 32$, e anche $|B| = |C| = 32$. Una stringa in $A \cap B$ usa solo C, quindi $|A \cap B| = 1$, e lo stesso vale per le altre due intersezioni. Nessuna stringa omette tutte e tre le lettere, quindi $|A \cap B \cap C| = 0$. Per il @thm:inx-three,
$$ |A \cup B \cup C| = 3 \cdot 32 - 3 \cdot 1 + 0 = 93. $$
Quindi $243 - 93 = 150$ stringhe usano tutte e tre le lettere.
:::

## Un numero qualsiasi di insiemi

La stessa idea funziona per un numero qualsiasi di insiemi. Per gli insiemi $A_1, A_2, \dots, A_n$, sia $S_k$ la somma dei numeri di elementi di tutte le intersezioni di $k$ degli insiemi. Quindi $S_1 = |A_1| + |A_2| + \dots + |A_n|$ e $S_2$ è la somma di $|A_i \cap A_j|$ su tutte le coppie $i < j$. La somma $S_k$ ha $\binom{n}{k}$ termini, uno per ogni scelta di $k$ insiemi. I segni davanti a $S_1, S_2, S_3, \dots$ sono $+, -, +, \dots$.

::: theorem thm:inx-principle (Principio di inclusione-esclusione per $n$ insiemi)
Siano $A_1, A_2, \dots, A_n$ insiemi finiti. Allora
$$ |A_1 \cup A_2 \cup \dots \cup A_n| = S_1 - S_2 + S_3 - \dots + (-1)^{n-1} S_n. $$
:::

Questa regola è il **principio di inclusione-esclusione**. Per $n = 2$ e $n = 3$ dà il @thm:inx-two e il @thm:inx-three.

::: proof
Prendiamo un elemento $x$ che sta in esattamente $m$ degli insiemi, con $m \ge 1$. In $S_k$, l'elemento $x$ è contato una volta per ogni intersezione di $k$ insiemi che lo contiene. Un'intersezione di questo tipo contiene $x$ esattamente quando i suoi $k$ insiemi sono tra gli $m$ insiemi che contengono $x$. Quindi $x$ è contato $\binom{m}{k}$ volte in $S_k$, e 0 volte quando $k > m$. Nel secondo membro, $x$ è contato
$$ \binom{m}{1} - \binom{m}{2} + \binom{m}{3} - \dots + (-1)^{m-1}\binom{m}{m} $$
volte. Ora usiamo il teorema binomiale, il @thm:bnt-binomial, con $a = 1$ e $b = -1$:
$$ 0 = (1 - 1)^m = \binom{m}{0} - \binom{m}{1} + \binom{m}{2} - \dots + (-1)^m \binom{m}{m}. $$
Poiché $\binom{m}{0} = 1$, la somma qui sopra è uguale a 1. Quindi ogni elemento dell'unione è contato esattamente una volta e il secondo membro è uguale al numero di elementi dell'unione.
:::

Spesso tutte le intersezioni di $k$ insiemi hanno lo stesso numero di elementi $N_k$. Allora $S_k = \binom{n}{k} N_k$ e la regola diventa
$$ |A_1 \cup \dots \cup A_n| = \binom{n}{1} N_1 - \binom{n}{2} N_2 + \binom{n}{3} N_3 - \dots + (-1)^{n-1}\binom{n}{n} N_n. $$

::: example ex:inx-four-letters (Quattro lettere in sei posti)
Quante stringhe di 6 lettere, formate con A, B, C e D, usano tutte e quattro le lettere?

Sia $A_i$ l'insieme delle stringhe che omettono la lettera numero $i$. Le stringhe che omettono $k$ lettere date usano le altre $4 - k$ lettere, quindi $N_k = (4 - k)^6$. Le stringhe che omettono almeno una lettera sono
$$ 4 \cdot 3^6 - 6 \cdot 2^6 + 4 \cdot 1^6 - 1 \cdot 0^6 = 2916 - 384 + 4 - 0 = 2536. $$
In tutto ci sono $4^6 = 4096$ stringhe, quindi $4096 - 2536 = 1560$ stringhe usano tutte e quattro le lettere.
:::

::: pitfall pit:inx-stop (Fermarsi troppo presto)
Kim conta i numeri da 1 a 300 divisibili per 2, 3 o 5 come $150 + 100 + 60 - 50 - 30 - 20 = 210$. Dimentica l'ultimo termine. I multipli di 30 sono stati aggiunti tre volte e sottratti tre volte, quindi nel suo conteggio mancano. La regola ha un termine per le intersezioni di 1, 2, 3 insiemi e così via, fino a tutti gli insiemi, e i segni si alternano fino alla fine.
:::

::: check chk:inx-three
1. Quanti numeri da 1 a 120 non sono divisibili per nessuno tra 2, 3 e 5?
2. In un gruppo di 60 persone, 30 parlano inglese, 25 parlano francese e 20 parlano tedesco. Di queste, 10 parlano inglese e francese, 8 parlano inglese e tedesco, 6 parlano francese e tedesco e 3 parlano tutte e tre le lingue. Quante non parlano nessuna delle tre lingue?
3. Quante stringhe di 4 lettere, formate con A, B e C, usano ciascuna delle tre lettere almeno una volta?
4. Scrivi per esteso il principio di inclusione-esclusione per quattro insiemi. Quanti termini ha?
:::
