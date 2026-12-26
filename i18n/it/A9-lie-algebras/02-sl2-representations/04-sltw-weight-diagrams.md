---
title: Diagrammi di peso
source: content/A9-lie-algebras/02-sl2-representations/04-sltw-weight-diagrams.md
source_hash: "deea7f0a"
translator: agent
reviewed_by: ""
---

## Molteplicità

Sia $V$ un modulo di dimensione finita su $\mathfrak{sl}_2$. Per $\lambda \in \mathbb{C}$ sia $n_\lambda$ la molteplicità di $\lambda$ come radice del polinomio caratteristico di $h$ su $V$, con $n_\lambda = 0$ se $\lambda$ non è una radice. Quando $h$ è [[diagonalizable|diagonalizzabile]] su $V$, si ha $n_\lambda = \dim V_\lambda$. Questo è il caso in cui $V$ è una somma diretta di moduli irriducibili, grazie alle basi del @thm:sltw-classification. La Sezione 2.7 mostra che ogni $V$ è una somma di questo tipo, quindi in definitiva i due numeri coincidono sempre.

::: proposition prop:sltw-symmetric (I pesi sono interi, simmetrici e unimodali) {lean="none: needs the classification of the modules of sl2 of finite dimension, which Mathlib does not have"}
Sia $V$ un modulo di dimensione finita su $\mathfrak{sl}_2(\mathbb{C})$. Allora $n_\lambda = 0$ a meno che $\lambda$ non sia un intero. Per tutti gli interi $\lambda$, $n_{-\lambda} = n_\lambda$, e $n_\lambda \ge n_{\lambda + 2}$ se $\lambda \ge -1$.
:::

::: proof
Se $V \ne 0$, prendiamo un sottomodulo non nullo $V_1$ di dimensione minima. È irriducibile. Ripetiamo in $V/V_1$, e così via. Si ottiene una catena di sottomoduli $0 = V_0 \subset V_1 \subset \dots \subset V_r = V$ con ogni quoziente $V_j/V_{j-1}$ irriducibile, quindi $V_j/V_{j-1} \cong V(m_j)$ per un intero $m_j \ge 0$, per il @thm:sltw-classification.

Scegliamo una base di $V_1$, estendiamola a una base di $V_2$, e così via. In questa base $h$ ha una matrice a blocchi triangolari, con la matrice di $h$ su $V_j/V_{j-1}$ come $j$-esimo blocco diagonale. Quindi il polinomio caratteristico di $h$ su $V$ è il prodotto di quelli sui moduli $V(m_j)$. Le radici di $V(m_j)$ sono $m_j, m_j - 2, \dots, -m_j$, ciascuna di molteplicità $1$. Quindi
$$ n_\lambda = \#\{ j : \lvert \lambda \rvert \le m_j \text{ e } m_j - \lambda \text{ è pari} \} $$ {#eq:sltw-count-strings}
per un intero $\lambda$, e $n_\lambda = 0$ per tutti gli altri $\lambda$. Il secondo membro non cambia quando $\lambda$ diventa $-\lambda$. Se $\lambda \ge -1$, allora $\lvert \lambda \rvert \le \lvert \lambda + 2 \rvert$, quindi ogni $j$ che conta per $\lambda + 2$ conta anche per $\lambda$.
:::

Quindi lungo i pesi pari le molteplicità crescono fino al peso $0$ e poi decrescono. Lungo i pesi dispari crescono fino a $-1$, sono uguali in $-1$ e $1$, e poi decrescono. Una sequenza finita che cresce e poi decresce, con passi uguali ammessi, si dice unimodale. Le due parità non si mescolano: in $V(4) \oplus V(1)$ le molteplicità per i pesi $4, 3, 2, 1, 0$ sono $1, 0, 1, 1, 1$.

## Leggere le somme dirette

::: definition def:sltw-weight-diagram (Diagramma di peso)
Il [diagramma di peso]{.idx} di un modulo $V$ di dimensione finita su $\mathfrak{sl}_2$ è la riga di interi con $n_\lambda$ punti impilati sopra ogni intero $\lambda$.
:::

::: lean def:sltw-weight-diagram
:::

La @fig:sltw-weight-diagram mostra un esempio. Supponiamo che $V$ sia una somma diretta di moduli irriducibili, e sia $a_m$ il numero di addendi isomorfi a $V(m)$. Allora l'@eq:sltw-count-strings con un $j$ per ogni addendo dà $n_m = a_m + a_{m+2} + a_{m+4} + \dots$ per $m \ge 0$, quindi
$$ a_m = n_m - n_{m+2} \qquad (m \ge 0) . $$ {#eq:sltw-multiplicity}
In particolare i numeri $a_m$ dipendono solo da $V$, non dal modo in cui è scritto come somma.

::: figure fig:sltw-weight-diagram {fig=a9-sltw-weight-diagram width=0.8}
Il diagramma di peso di un modulo di dimensione $14$. Le molteplicità per i pesi da $-4$ a $4$ sono $1, 0, 3, 1, 4, 1, 3, 0, 1$. I punti pieni sopra $0$ e $1$ sono quelli che conta il @cor:sltw-count.
:::

::: corollary cor:sltw-count (Il numero di addendi) {lean="none: needs the decomposition of a module of sl2 into irreducible parts, which Mathlib does not have"}
Sia il modulo $V$ di dimensione finita su $\mathfrak{sl}_2(\mathbb{C})$ una somma diretta di moduli irriducibili. Il numero di addendi è $\dim V_0 + \dim V_1$.
:::

::: proof
I pesi di $V(m)$ sono $m, m - 2, \dots, -m$, ciascuno con molteplicità $1$. Se $m$ è pari, $0$ è un peso di $V(m)$ e $1$ non lo è. Se $m$ è dispari, $1$ è un peso e $0$ non lo è. Quindi ogni addendo aggiunge esattamente $1$ a $\dim V_0 + \dim V_1$.
:::

::: example ex:sltw-read-diagram (Tagliare un diagramma)
Per il diagramma della @fig:sltw-weight-diagram, $n_4 = 1$, $n_3 = 0$, $n_2 = 3$, $n_1 = 1$ e $n_0 = 4$. La formula dell'@eq:sltw-multiplicity dà
$$ a_4 = 1, \qquad a_3 = 0, \qquad a_2 = 3 - 1 = 2, \qquad a_1 = 1 - 0 = 1, \qquad a_0 = 4 - 3 = 1 . $$
Quindi gli addendi sono $V(4)$, $V(2)$ due volte, $V(1)$ e $V(0)$ (@fig:sltw-strings). Le dimensioni si sommano a $5 + 3 + 3 + 2 + 1 = 14$, e il numero di addendi è $n_0 + n_1 = 4 + 1 = 5$.
:::

::: figure fig:sltw-strings {fig=a9-sltw-strings width=0.8}
Il diagramma della @fig:sltw-weight-diagram tagliato in stringhe, una riga per ogni addendo. C'è $1$ stringa di lunghezza $5$, $2$ di lunghezza $3$, $1$ di lunghezza $2$ e $1$ di lunghezza $1$. Il modulo è $V(4) \oplus V(2) \oplus V(2) \oplus V(1) \oplus V(0)$.
:::

Possiamo anche togliere prima la stringa più lunga. Questo permette di scoprire quando un elenco di numeri non appartiene a nessun modulo.

::: algorithm alg:sltw-decompose (Gli addendi dai pesi)
Ingressi: le molteplicità $n_\lambda$, per interi $\lambda$, solo un numero finito di esse diverse da $0$. Uscita: i numeri $a_m$ di addendi $V(m)$, oppure la risposta che nessun modulo ha queste molteplicità.

1. Sia $M$ il più grande $\lvert \lambda \rvert$ con $n_\lambda \ne 0$, oppure $0$ se non ce ne sono.
2. Per $m = M, M - 1, \dots, 0$: poni $a_m = n_m$. Se $a_m < 0$, rispondi no e fermati. Sottrai $a_m$ da $n_m, n_{m-2}, \dots, n_{-m}$.
3. Se qualche $n_\lambda$ è ancora diverso da $0$, rispondi no. Altrimenti, dai i numeri $a_m$.
:::

```go file=examples/A9/sl2/decompose.go region=decompose
for m := top; m >= 0; m-- {
    n := left[m] // the number of summands V(m)
    if n < 0 {
        return nil, false
    }
    if n > 0 {
        out[m] = n
    }
    for w := m; w >= -m; w -= 2 {
        left[w] -= n // take off n strings
    }
}
```

Le molteplicità di un qualsiasi modulo sono una somma di stringhe, per l'@eq:sltw-count-strings. Per un tale input, quando il passo 2 raggiunge $m$, le stringhe con peso massimo più grande sono già state eliminate, e quello che resta in $m$ è il numero di stringhe che iniziano lì. Dopo $m = 0$ tutte le stringhe sono state eliminate, e il passo 3 non trova nulla. Quindi l'algoritmo non risponde no, e la risposta no è corretta. Se l'algoritmo termina con numeri $a_m \ge 0$, l'input è il diagramma della somma diretta di $a_m$ copie di $V(m)$ su tutti gli $m$.

::: check chk:sltw-weight-diagrams
1. Una somma diretta di moduli irriducibili ha le molteplicità $1, 2, 2, 2, 1$ per i pesi $4, 2, 0, -2, -4$. Trova gli addendi.
2. Esiste un modulo di dimensione finita i cui pesi siano $3, 1, 1, -1, -3$?
3. Quanti addendi ha $V(5) \oplus V(4) \oplus V(4)$? Verifica con il @cor:sltw-count.
:::
