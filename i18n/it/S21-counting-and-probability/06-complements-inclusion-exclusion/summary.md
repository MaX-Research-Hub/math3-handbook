---
title: Riepilogo
source: content/S21-counting-and-probability/06-complements-inclusion-exclusion/summary.md
source_hash: "870e3c0c"
translator: agent
reviewed_by: ""
---

1. Se $A$ è una parte di un insieme finito $U$, allora $|A^{c}| = |U| - |A|$. Per contare gli elementi che ti interessano, conta tutti gli elementi e sottrai quelli che non ti interessano. Questo è il conteggio con il complementare, il metodo usuale quando compaiono le parole «almeno uno».
2. «Prima scegli uno tra gli oggetti speciali, poi scegli il resto» conta più volte la stessa cosa. Si rimedia con il complementare, oppure dividi il conteggio secondo il numero esatto di oggetti speciali.
3. L'unione $A \cup B$ contiene gli elementi che stanno in $A$ oppure in $B$ oppure in tutti e due, e l'intersezione $A \cap B$ contiene gli elementi che stanno in tutti e due. Un diagramma di Venn rappresenta gli insiemi come curve chiuse sovrapposte dentro un rettangolo che rappresenta $U$.
4. Per due insiemi finiti, $|A \cup B| = |A| + |B| - |A \cap B|$. La somma $|A| + |B|$ conta due volte gli elementi che stanno in entrambi gli insiemi, quindi li sottraiamo una volta.
5. Per tre insiemi, $|A \cup B \cup C| = |A| + |B| + |C| - |A \cap B| - |A \cap C| - |B \cap C| + |A \cap B \cap C|$. Per dimostrare una regola simile, conta quante volte il secondo membro conta ciascun elemento.
6. Il principio di inclusione-esclusione: $|A_1 \cup \dots \cup A_n| = S_1 - S_2 + S_3 - \dots + (-1)^{n-1} S_n$, dove $S_k$ è la somma dei numeri di elementi delle intersezioni di $k$ degli insiemi. Quando tutte le intersezioni di $k$ insiemi hanno lo stesso numero $N_k$ di elementi, allora $S_k = \binom{n}{k} N_k$.
7. Una dismutazione di $n$ oggetti è una permutazione in cui nessun oggetto si trova al proprio posto. Ce ne sono $D_n = n!\left(1 - \frac{1}{1!} + \frac{1}{2!} - \dots + (-1)^n \frac{1}{n!}\right)$, e $D_1, D_2, \dots, D_6$ valgono 0, 1, 2, 9, 44 e 265.
8. La frazione $\frac{D_n}{n!}$ delle permutazioni che sono dismutazioni è vicina a $\frac{1}{e} \approx 0.368$ per $n$ a partire da circa 5. Con 5 o più amici, un sorteggio fallisce circa 63 volte su 100.
9. Esattamente $k$ oggetti restano al proprio posto in $\binom{n}{k} D_{n-k}$ permutazioni, con $D_0 = 1$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\lvert A \rvert$ | il numero di elementi di un insieme finito $A$ | @sec:inx-complement |
| $A^{c}$ | il complementare di $A$: gli elementi di $U$ che non stanno in $A$ | @sec:inx-complement |
| $A \cup B$ | l'unione di $A$ e $B$ | @sec:inx-two |
| $A \cap B$ | l'intersezione di $A$ e $B$ | @sec:inx-two |
| $D_n$ | il numero di dismutazioni di $n$ oggetti | @sec:inx-derange |
