---
title: L'ordine di dominanza
source: content/A8-representations-of-finite-groups/08-symmetric-group/03-symr-dominance.md
source_hash: "71c2d4da"
translator: agent
reviewed_by: ""
---

Quali componenti può avere $\xi^\lambda$? La risposta utilizza un ordine parziale sulle partizioni. Una partizione è grande in questo ordine quando il suo diagramma ha righe superiori lunghe.

::: definition def:symr-dominance (Ordine di dominanza)
Siano $\lambda$ e $\mu$ partizioni di $n$. Allora $\mu$ **domina** $\lambda$, e si scrive $\mu \trianglerighteq \lambda$, se
$$ \mu_1 + \dots + \mu_i \ge \lambda_1 + \dots + \lambda_i \qquad \text{per ogni } i \ge 1 . $$
Questa relazione è l'**ordine di dominanza**. Scriviamo $\mu \triangleright \lambda$ quando $\mu \trianglerighteq \lambda$ e $\mu \ne \lambda$.
:::

::: lean def:symr-dominance
:::

La relazione è riflessiva e transitiva. È antisimmetrica, poiché le somme parziali determinano le parti. Quindi è un ordine parziale. La partizione $(n)$ domina tutte le altre, e tutte le altre dominano $(1^n)$. Per $n \le 5$ due partizioni qualsiasi sono confrontabili, ma per $n = 6$ le somme parziali di $(4, 1, 1)$ sono $4, 5, 6$ e quelle di $(3, 3)$ sono $3, 6, 6$. Nessuna delle due domina l'altra. Lo stesso vale per $(4, 1^{n - 4})$ e $(3, 3, 1^{n - 6})$, quindi l'ordine non è totale per $n \ge 6$. La @fig:symr-dominance mostra l'ordine sulle $11$ partizioni di $6$.

::: figure fig:symr-dominance {fig=a8-symr-dominance width=0.95}
Il diagramma di Hasse dell'ordine di dominanza sulle partizioni di $6$, con $(6)$ a sinistra e $(1^6)$ a destra. Un arco unisce $\mu$ a sinistra a $\lambda$ a destra quando $\mu \triangleright \lambda$ senza nulla in mezzo. Le coppie $(4, 1, 1)$, $(3, 3)$ e $(3, 1^3)$, $(2^3)$ sono una sopra l'altra, poiché non sono confrontabili. La coniugazione inverte la figura da sinistra a destra.
:::

L'ordine lessicografico estende l'ordine di dominanza. Infatti, sia $\mu \triangleright \lambda$ e sia $i$ il primo indice con $\mu_i \ne \lambda_i$. Le somme parziali coincidono prima di $i$, e $\mu_1 + \dots + \mu_i \ge \lambda_1 + \dots + \lambda_i$, quindi $\mu_i > \lambda_i$. La simmetria della @fig:symr-dominance è il risultato successivo.

::: proposition prop:symr-dominance-transpose (Dominanza e coniugazione) {lean="none: the statement is a combinatorial fact about partitions and fillings, whose proof is long and left to a later pass"}
Siano $\lambda$ e $\mu$ partizioni di $n$. Allora $\mu \trianglerighteq \lambda$ esattamente quando $\lambda' \trianglerighteq \mu'$.
:::

::: proof
Contiamo le caselle del diagramma di $\lambda$ nelle prime $j$ colonne, riga per riga. Si ottiene $\lambda'_1 + \dots + \lambda'_j = \sum_i \min(\lambda_i, j)$. Poiché $\min(a, j) = a - \max(a - j, 0)$ e la somma dei $\lambda_i$ è $n$,
$$ \lambda'_1 + \dots + \lambda'_j = n - \sum_i \max(\lambda_i - j, 0) . $$
I numeri $\lambda_i - j$ decrescono al crescere di $i$, quindi la somma delle loro parti positive è il massimo tra le somme parziali $\sum_{i \le r}(\lambda_i - j)$ al variare di $r \ge 0$. Scriviamo $\Lambda_r$ e $M_r$ per le somme delle prime $r$ parti di $\lambda$ e di $\mu$. Allora
$$ \sum_i \max(\lambda_i - j, 0) = \max_{r \ge 0}(\Lambda_r - rj) , $$
e lo stesso vale per $\mu$. Se $\mu \trianglerighteq \lambda$, allora $\Lambda_r \le M_r$ per ogni $r$, quindi il massimo per $\lambda$ è al più il massimo per $\mu$. Perciò $\lambda'_1 + \dots + \lambda'_j \ge \mu'_1 + \dots + \mu'_j$ per ogni $j$, cioè $\lambda' \trianglerighteq \mu'$. Per il viceversa applichiamo questo a $\lambda'$ e $\mu'$, e usiamo $\lambda'' = \lambda$ e $\mu'' = \mu$.
:::

Il lemma che guida tutto il capitolo confronta due riempimenti. La @fig:symr-row-column mostra il caso in cui si applica.

::: lemma lem:symr-row-column (Righe contro colonne) {lean="none: the statement is a combinatorial fact about partitions and fillings, whose proof is long and left to a later pass"}
Sia $t$ un riempimento di $\lambda$ e $s$ un riempimento di $\mu$, entrambi con i numeri $1, \dots, n$. Supponiamo che due numeri nella stessa riga di $t$ non si trovino mai nella stessa colonna di $s$.

1. Allora $\mu \trianglerighteq \lambda$.
2. Se $\mu = \lambda$, allora per ogni $i$, i numeri della riga $i$ di $t$ si trovano esattamente nelle colonne $1, \dots, \lambda_i$ di $s$, uno in ciascuna.
:::

::: figure fig:symr-row-column {fig=a8-symr-row-column width=0.95}
Un riempimento $t$ di $(3, 2, 1)$ a sinistra e un riempimento $s$ di $(3, 2, 1)$ a destra, con le righe di $t$ in tre colori. Ogni colonna di $s$ contiene al più un numero per ogni colore. Come dice il punto 2 del lemma, i numeri della riga $i$ di $t$ si trovano nelle prime $\lambda_i$ colonne di $s$, uno in ciascuna.
:::

::: proof
Fissiamo $i$. Le prime $i$ righe di $t$ contengono $\lambda_1 + \dots + \lambda_i$ numeri. La colonna $c$ di $s$ contiene al più un numero da ciascuna riga di $t$, quindi al più $i$ di questi numeri. Contiene inoltre al più $\mu'_c$ numeri in tutto. Contando le caselle nelle prime $i$ righe di $\mu$ colonna per colonna si ottiene $\sum_c \min(\mu'_c, i) = \mu_1 + \dots + \mu_i$. Perciò
$$ \lambda_1 + \dots + \lambda_i \le \sum_c \min(\mu'_c, i) = \mu_1 + \dots + \mu_i . $$ {#eq:symr-row-column}
Questo dimostra il punto 1. Ora sia $\mu = \lambda$. Allora i due membri dell'@eq:symr-row-column sono uguali per ogni $i$. Quindi per ogni $i$, la colonna $c$ di $s$ contiene esattamente $\min(\lambda'_c, i)$ numeri dalle prime $i$ righe di $t$. Sottraiamo il caso $i - 1$: la colonna $c$ contiene un numero della riga $i$ di $t$ esattamente quando $\min(\lambda'_c, i) - \min(\lambda'_c, i - 1) = 1$, cioè quando $i \le \lambda'_c$. Ciò vale esattamente quando $c \le \lambda_i$.
:::

::: check chk:symr-dominance
1. È vero che $(3, 3) \trianglerighteq (4, 1, 1)'$? Calcola prima $(4, 1, 1)'$.
2. Trova un riempimento $s$ di $(2, 2)$ e un riempimento $t$ di $(3, 1)$ senza due numeri della stessa riga di $t$ in una colonna di $s$, oppure dimostra che non esiste.
3. Dimostra che $(n - 1, 1)$ domina ogni partizione di $n$ diversa da $(n)$.
:::
