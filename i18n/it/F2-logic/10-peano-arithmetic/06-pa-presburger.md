---
title: Aritmetica di Presburger
source: content/F2-logic/10-peano-arithmetic/06-pa-presburger.md
source_hash: "68f9906d"
translator: agent
reviewed_by: ""
---

Senza la moltiplicazione il quadro cambia. La teoria dei numeri naturali con l'addizione ha un insieme semplice di assiomi che decide ogni enunciato. Il Capitolo 9 ne ha enunciato l'eliminazione dei quantificatori e descritto gli insiemi definibili (@prop:dfn-presburger-periodic). Questa sezione dà gli assiomi e ne trae le conseguenze.

::: definition def:pa-presburger (Aritmetica di Presburger)
Sia $\mathcal{L}_+ = \{0, S, +, <\}$. L'**aritmetica di Presburger** $\mathsf{Pr}$ è l'insieme degli enunciati di $\mathcal{L}_+$ formato dagli assiomi da Q1 a Q5 e Q8 della @def:pa-robinson e dagli assiomi di induzione $\mathrm{I}_\varphi$ per tutte le formule $\varphi$ di $\mathcal{L}_+$.
:::

La struttura $\mathfrak{N}_+ = (\mathbb{N}, 0, S, +, <)$ è un modello di $\mathsf{Pr}$. Le dimostrazioni dei punti da 1 a 3 della @prop:pa-add-commutative e dei punti da 1 a 4 della @prop:pa-order usano solo questi assiomi. Quindi $\mathsf{Pr}$ dimostra queste leggi, e con esse la divisione per ogni numero standard $\bar{m}$, seguendo la dimostrazione della @prop:pa-division con la somma di $m$ copie di $q$ al posto di $y \cdot q$.

::: theorem thm:pa-presburger-complete (Teorema di Presburger, enunciato)
La teoria $\mathsf{Pr}$ è completa, quindi $\operatorname{Cn}(\mathsf{Pr}) = \operatorname{Th}(\mathfrak{N}_+)$. Esiste un programma che decide, per ogni enunciato $\sigma$ di $\mathcal{L}_+$, se $\mathfrak{N}_+ \models \sigma$.
:::

Il teorema risale a M. Presburger, che lo dimostrò con l'eliminazione dei quantificatori [@presburger1929]. Il metodo è quello della @sec:dfn-quantifier-elimination. Si aggiungono le congruenze $x \equiv_m y$ per $m \geq 2$, ciascuna definita in $\mathsf{Pr}$ tramite $\exists z \, (x = y + m z \vee y = x + m z)$, dove $m z$ è una somma di $m$ termini $z$. Allora ogni formula è equivalente in $\mathsf{Pr}$ a una formula senza quantificatori. Un enunciato senza quantificatori confronta numerali, e $\mathsf{Pr}$ lo decide come nella @prop:pa-numerals. L'eliminazione è un programma, quindi dà il metodo di decisione. La completezza ne dà un altro: gli assiomi di $\mathsf{Pr}$ si possono elencare, quindi si applica il @rem:dfn-complete-decidable.

Per esempio, l'enunciato $\forall x \, \exists y \, (x = y + y \vee x = S(y + y))$ è vero in $\mathfrak{N}_+$. Quindi $\mathsf{Pr}$ lo dimostra e ogni modello di $\mathsf{Pr}$ lo soddisfa. In ogni modello non standard di $\mathsf{Pr}$ ogni elemento è pari o dispari.

La dimostrazione del @thm:pa-order-type usava solo le leggi dell'addizione, l'ordine e la divisione per $\bar{2}$. Quindi vale anche per $\mathsf{Pr}$: anche un modello non standard numerabile di $\mathsf{Pr}$ ha tipo d'ordine $\mathbb{N} + \mathbb{Q} \times \mathbb{Z}$.

## La moltiplicazione non è definibile

I sottoinsiemi definibili di $\mathbb{N}$ in $\mathfrak{N}_+$ sono gli insiemi definitivamente periodici (@prop:dfn-presburger-periodic). La @fig:pa-presburger-sets ne mostra alcuni. È una restrizione forte, ed esclude la moltiplicazione.

::: figure fig:pa-presburger-sets {fig=f2-pa-presburger-sets width=0.95}
Sottoinsiemi di $\{0, 1, \dots, 29\}$, uno per riga, con i membri disegnati come quadrati pieni. Le prime tre righe sono i numeri pari, i numeri che lasciano resto $1$ o $2$ nella divisione per $5$, e un insieme finito insieme a tutti i numeri da $20$ in poi. Ciascuno è definitivamente periodico, quindi è definibile in $\mathfrak{N}_+$. I quadrati no: gli intervalli tra loro crescono.
:::

::: proposition prop:pa-mul-not-definable (La moltiplicazione non è definibile con l'addizione)
Nessuna formula $\varphi(x, y, z)$ di $\mathcal{L}_+$ definisce l'insieme $\{ (x, y, z) \in \mathbb{N}^3 : x \cdot y = z \}$ in $\mathfrak{N}_+$.
:::

::: proof
Supponiamo che $\varphi$ lo faccia. Allora $\exists x \, \varphi(x, x, z)$ definisce l'insieme dei quadrati $\{0, 1, 4, 9, \dots\}$. Supponiamo che sia periodico da $N$ con periodo $p$. Prendiamo $n \geq \max(N, p)$. Allora $n^2 \geq N$ e $n^2$ è un quadrato, quindi $n^2 + p$ è un quadrato. Ma $n^2 < n^2 + p < n^2 + 2n + 1 = (n + 1)^2$, quindi non lo è. Questa è una contraddizione con la @prop:dfn-presburger-periodic.
:::

::: lean prop:pa-mul-not-definable
:::

Quindi $\mathfrak{N}_+$ è una struttura più debole di $\mathfrak{N}$. Aggiungendo la moltiplicazione, gli insiemi definibili comprendono i numeri primi, le potenze di $2$ e, come mostra il Capitolo 11, ogni insieme che un programma può elencare. Il prezzo è la completezza. $\operatorname{Th}(\mathfrak{N})$ non è decidibile, e nessun insieme di assiomi che un programma può elencare decide ogni enunciato di $\mathcal{L}_A$. Il Capitolo 11 enuncia questi teoremi.

::: check chk:pa-presburger
1. L'insieme $\{ x : x \equiv_3 1 \}$ è definibile in $\mathfrak{N}_+$? Dai una formula di $\mathcal{L}_+$.
2. L'insieme dei numeri primi è definibile in $\mathfrak{N}_+$? Usa la @prop:dfn-presburger-periodic.
3. Perché la dimostrazione della @prop:pa-mul-not-definable ha bisogno di $n \geq p$?
:::
