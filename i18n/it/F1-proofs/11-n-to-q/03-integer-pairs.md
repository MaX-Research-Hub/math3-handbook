---
title: Gli interi come quoziente
source: content/F1-proofs/11-n-to-q/03-integer-pairs.md
source_hash: "23936144"
translator: agent
reviewed_by: ""
---

In $\mathbb{N}$ l'equazione $x + 5 = 2$ non ha soluzione. Il Capitolo 6 ha costruito gli interi per rimediare a ciò (@def:int-pair): una coppia $(a, b)$ di numeri naturali rappresenta la differenza $a - b$, e $(a, b) \sim (c, d)$ significa $a + d = b + c$. Gli interi sono le classi, e $\mathbb{Z}$ è l'insieme quoziente $(\mathbb{N} \times \mathbb{N})/{\sim}$. Il Capitolo 6 ha dimostrato che l'addizione
$$ [(a, b)] + [(c, d)] = [(a + c, b + d)] $$
è ben definita, e che le classi $[(m, 0)]$ formano una copia di $\mathbb{N}$ (@prop:int-from-pairs). Le dimostrazioni lì usavano le regole dell'addizione e dell'annullamento in $\mathbb{N}$, e la @sec:nat-arithmetic ha ora dimostrato queste regole a partire dagli assiomi. Questa sezione aggiunge gli opposti, la moltiplicazione e l'ordine, ed enuncia le regole di $\mathbb{Z}$.

## Opposti

Definiamo $-[(a, b)] = [(b, a)]$. La regola è ben definita: se $a + b' = b + a'$, allora $b + a' = a + b'$, il che dice $(b, a) \sim (b', a')$. Inoltre
$$ [(a, b)] + [(b, a)] = [(a + b, a + b)] = [(0, 0)] , $$
la classe di 0. Quindi ogni intero $x$ ha un opposto $-x$ con $x + (-x) = 0$. Ora ogni equazione $x + y = w$ in $\mathbb{Z}$ ha la soluzione $x = w + (-y)$, e scriviamo $w - y$ per $w + (-y)$. La sottrazione funziona sempre in $\mathbb{Z}$. L'equazione $x + 5 = 2$ ha la soluzione $x = [(2, 5)] = [(0, 3)]$, che è $-3$.

## Moltiplicazione

Quale prodotto dovrebbe essere $[(a, b)] \cdot [(c, d)]$? Se le coppie rappresentano $a - b$ e $c - d$, allora l'algebra scolastica dà
$$ (a - b)(c - d) = (ac + bd) - (ad + bc) , $$
e nel membro di destra non ci sono segni meno dentro le parentesi. Questo suggerisce la definizione
$$ [(a, b)] \cdot [(c, d)] = [(ac + bd, ad + bc)] . $$ {#eq:nq-int-mul}
L'algebra qui sopra è solo una guida: non possiamo usarla come dimostrazione, poiché gli interi non esistono ancora quando diamo la definizione. Ciò che dobbiamo dimostrare è che la regola è ben definita.

::: proposition prop:nq-int-mul (La moltiplicazione degli interi è ben definita)
Se $(a, b) \sim (a', b')$ e $(c, d) \sim (c', d')$, allora
$$ (ac + bd, ad + bc) \sim (a'c' + b'd', a'd' + b'c') . $$
:::

::: proof
Cambiamo una coppia alla volta. Prima sia $(a, b) \sim (a', b')$, quindi $a + b' = a' + b$. Chiamiamo questo numero $t$. Dobbiamo mostrare
$$ (ac + bd) + (a'd + b'c) = (ad + bc) + (a'c + b'd) . $$
Raggruppa i termini con $c$ e i termini con $d$. Il membro di sinistra è $(a + b')c + (a' + b)d = tc + td$. Il membro di destra è $(a + b')d + (a' + b)c = td + tc$. Quindi i due membri sono uguali. La formula @eq:nq-int-mul non cambia quando si scambiano le due coppie, poiché la moltiplicazione in $\mathbb{N}$ è commutativa. Quindi lo stesso ragionamento cambia la seconda coppia. Fare i due cambiamenti uno dopo l'altro dà la tesi, per transitività.
:::

::: lean prop:nq-int-mul
:::

Ora possiamo calcolare con i segni. Con $2 = [(2, 0)]$, $-2 = [(0, 2)]$ e $-3 = [(0, 3)]$:
$$ 2 \cdot (-3) = [(2 \cdot 0 + 0 \cdot 3, \; 2 \cdot 3 + 0 \cdot 0)] = [(0, 6)] = -6, \qquad (-2) \cdot (-3) = [(0 \cdot 0 + 2 \cdot 3, \; 0 \cdot 3 + 2 \cdot 0)] = [(6, 0)] = 6 . $$
Meno per meno dà più perché il prodotto delle seconde componenti, $2 \cdot 3$, finisce nella prima componente del risultato. Non è una regola aggiuntiva. Segue dalla definizione, e la definizione è l'unica che mantiene la proprietà distributiva (@exr:nq-minus-times-minus).

## Ordine

Per gli interi, $[(a, b)] \leq [(c, d)]$ significa $a + d \leq b + c$ in $\mathbb{N}$. L'idea è $a - b \leq c - d$, con i segni meno spostati dall'altra parte. L'@exr:nq-int-order ti chiede di dimostrare che questo è ben definito. Sulla copia di $\mathbb{N}$ è il vecchio ordine: $[(m, 0)] \leq [(n, 0)]$ significa $m + 0 \leq 0 + n$, cioè $m \leq n$.

::: proposition prop:nq-int-rules (Le regole di ℤ)
Siano $0 = [(0, 0)]$ e $1 = [(1, 0)]$. Per tutti gli interi $x, y, w$:

1. $x + y = y + x$, $(x + y) + w = x + (y + w)$, $x + 0 = x$, e $x + (-x) = 0$;
2. $xy = yx$, $(xy)w = x(yw)$, $x \cdot 1 = x$, e $x(y + w) = xy + xw$;
3. $0 \neq 1$, e se $xy = 0$, allora $x = 0$ oppure $y = 0$;
4. $\leq$ è un ordine totale; se $x \leq y$, allora $x + w \leq y + w$; e se $0 \leq x$ e $0 \leq y$, allora $0 \leq xy$;
5. L'applicazione $\mathbb{N} \to \mathbb{Z}$, $m \mapsto [(m, 0)]$, è iniettiva, e conserva somme, prodotti e l'ordine.
:::

::: proof
Ogni regola si trasforma in una regola di $\mathbb{N}$ quando scriviamo gli interi come classi di coppie. Dimostriamo tre regole, e le altre procedono allo stesso modo.

Commutatività del prodotto: $[(c, d)] \cdot [(a, b)] = [(ca + db, cb + da)]$, e questo è $[(ac + bd, ad + bc)]$ per la commutatività di $+$ e $\cdot$ in $\mathbb{N}$.

Nessun divisore dello zero: per il punto 1 della @prop:int-from-pairs, ogni intero è $[(m, 0)]$ oppure $[(0, m)]$ con $m \in \mathbb{N}$. Per l'@eq:nq-int-mul, il prodotto di due tali classi è $[(mn, 0)]$ oppure $[(0, mn)]$. È 0 solo se $mn = 0$, e allora $m = 0$ oppure $n = 0$ per la @prop:nq-mul-rules.

L'immagine di un prodotto: $[(m, 0)] \cdot [(n, 0)] = [(mn + 0, m \cdot 0 + 0 \cdot n)] = [(mn, 0)]$.
:::

Un insieme con un'addizione e una moltiplicazione che soddisfano i punti 1 e 2 è un anello commutativo. Il punto 3 rende $\mathbb{Z}$ un dominio d'integrità, e l'A1 studia tali strutture. D'ora in poi identifichiamo il numero naturale $m$ con l'intero $[(m, 0)]$, come consente il punto 5. Scriviamo gli interi come $\dots, -2, -1, 0, 1, 2, \dots$ e dimentichiamo le coppie.

::: check chk:nq-int
1. Calcola $[(1, 4)] \cdot [(5, 2)]$ con l'@eq:nq-int-mul. Quale intero è?
2. Dimostra che $-(-x) = x$ per ogni intero $x$.
3. Perché la definizione di $[(a, b)] \leq [(c, d)]$ usa $a + d \leq b + c$, e non $a \leq c$? Trova due coppie che mostrano il problema con $a \leq c$.
:::
