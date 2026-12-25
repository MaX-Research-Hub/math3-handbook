---
title: Addizione, moltiplicazione e ordine su ℕ
source: content/F1-proofs/11-n-to-q/02-nat-arithmetic.md
source_hash: "6b8fd167"
translator: agent
reviewed_by: ""
---

In questa sezione $(\mathbb{N}, 0, s)$ è un sistema di Peano e definiamo la sua aritmetica. Ogni operazione deriva dal teorema di ricorsione e ogni regola deriva da una dimostrazione per induzione. Le dimostrazioni sono brevi, ma leggile con attenzione. In ciascuna, l'induzione avviene su una variabile, mentre le altre variabili restano fisse.

## Addizione

Fissiamo $m \in \mathbb{N}$. Il teorema di ricorsione (@thm:recursion-theorem) con $X = \mathbb{N}$, $a = m$ e $g = s$ dà esattamente una funzione $n \mapsto m + n$ tale che
$$ m + 0 = m, \qquad m + s(n) = s(m + n) \quad \text{per ogni } n \in \mathbb{N} . $$ {#eq:nq-add}
Facendo così per ogni $m$ si definisce la somma $m + n$ di due numeri naturali qualsiasi. La seconda regola dice: per aggiungere un passo, aggiungi i passi che hai e poi fai un passo in più. Ecco $3 + 2$, con $2 = s(1)$ e $1 = s(0)$:
$$ 3 + 2 = s(3 + 1) = s(s(3 + 0)) = s(s(3)) = s(4) = 5 . $$
La @fig:addition-recursion mostra la tabella delle somme compilata in questo modo, una colonna dopo l'altra.

::: figure fig:addition-recursion {fig=f1-addition-recursion width=0.55}
Le somme $m + n$ per $m, n$ da 0 a 4. La colonna ombreggiata è $m + 0 = m$. Ogni freccia è un uso della regola $m + s(n) = s(m + n)$: la cella successiva è il successore della cella che la precede. Le celle colorate sono il calcolo di $3 + 2$.
:::

Con $n = 0$ la seconda regola dà $m + 1 = m + s(0) = s(m + 0) = s(m)$. Quindi il successore di $m$ è $m + 1$, come nel Capitolo 7. Le regole dell'@eq:nq-add parlano di $m + 0$ e $m + s(n)$, con il passo a destra. Il lemma successivo sposta lo zero e il passo a sinistra.

::: lemma lem:nq-add-left (Zero e successore a sinistra)
Per ogni $m, n \in \mathbb{N}$:

1. $0 + n = n$;
2. $s(m) + n = s(m + n)$.
:::

::: proof
1. Per induzione su $n$. Per $n = 0$: $0 + 0 = 0$ per l'@eq:nq-add. Se $0 + k = k$, allora $0 + s(k) = s(0 + k) = s(k)$.

2. Fissiamo $m$ e usiamo l'induzione su $n$. Per $n = 0$: $s(m) + 0 = s(m) = s(m + 0)$. Se $s(m) + k = s(m + k)$, allora
$$ s(m) + s(k) = s(s(m) + k) = s(s(m + k)) = s(m + s(k)) , $$
dove il primo e l'ultimo passo usano l'@eq:nq-add e il passo centrale usa l'ipotesi induttiva.
:::

::: lean lem:nq-add-left
:::

::: proposition prop:nat-add-comm (L'addizione è commutativa)
Per ogni $m, n \in \mathbb{N}$, $m + n = n + m$.
:::

::: proof
Fissiamo $m$ e usiamo l'induzione su $n$. Per $n = 0$: $m + 0 = m = 0 + m$, per l'@eq:nq-add e il punto 1 del @lem:nq-add-left. Supponiamo $m + k = k + m$. Allora
$$ m + s(k) = s(m + k) = s(k + m) = s(k) + m , $$
per l'@eq:nq-add, l'ipotesi induttiva e il punto 2 del @lem:nq-add-left.
:::

L'addizione è anche associativa: $(k + m) + n = k + (m + n)$. La dimostrazione è una breve induzione su $n$ ed è l'@exr:nq-add-assoc. D'ora in poi usiamo liberamente associatività e commutatività e omettiamo le parentesi nelle somme.

::: proposition prop:nq-add-cancel (Cancellazione)
Per ogni $k, m, n \in \mathbb{N}$:

1. se $k + m = k + n$, allora $m = n$;
2. se $m + n = 0$, allora $m = 0$ e $n = 0$.
:::

::: proof
1. Per induzione su $k$. Per $k = 0$, l'enunciato è $m = n$ per il punto 1 del @lem:nq-add-left. Supponiamo l'enunciato per $k$ e sia $s(k) + m = s(k) + n$. Per il @lem:nq-add-left, $s(k + m) = s(k + n)$. Poiché $s$ è iniettiva, $k + m = k + n$, e l'ipotesi induttiva dà $m = n$.

2. Supponiamo $n \neq 0$. Per il @lem:nq-zero-or-successor, $n = s(j)$ per un certo $j$, e allora $m + n = s(m + j) \neq 0$, poiché 0 non è un successore. Quindi $n = 0$, e allora $m = m + 0 = 0$.
:::

L'annullamento è il fatto che il Capitolo 6 usava per dimostrare che la relazione della @def:int-pair è transitiva. Ora è dimostrato a partire dagli assiomi.

## Moltiplicazione

Fissiamo $m$. Il teorema di ricorsione con $X = \mathbb{N}$, $a = 0$ e $g(x) = x + m$ fornisce una funzione $n \mapsto m \cdot n$ con
$$ m \cdot 0 = 0, \qquad m \cdot s(n) = m \cdot n + m . $$ {#eq:nq-mul}
Quindi la moltiplicazione è un'addizione ripetuta: $2 \cdot 3 = 2 \cdot 2 + 2 = (2 \cdot 1 + 2) + 2 = ((2 \cdot 0 + 2) + 2) + 2 = 6$. Scriviamo $mn$ per $m \cdot n$ e, come al solito, la moltiplicazione ha priorità più alta dell'addizione.

::: proposition prop:nq-mul-rules (Le regole della moltiplicazione)
Per ogni $k, m, n \in \mathbb{N}$:

1. $0 \cdot n = 0$, $\; s(m) \cdot n = mn + n$, e $1 \cdot n = n$;
2. $k(m + n) = km + kn$;
3. $mn = nm$;
4. $(km)n = k(mn)$;
5. se $mn = 0$, allora $m = 0$ oppure $n = 0$.
:::

::: proof
Dimostriamo i punti 2 e 5. Il punto 1 è un'induzione su $n$ come la dimostrazione del @lem:nq-add-left. Il punto 3 è l'@exr:nq-mul-comm. Il punto 4 è un'induzione su $n$ che usa il punto 2.

2. Fissiamo $k$ e $m$ e usiamo l'induzione su $n$. Per $n = 0$: $k(m + 0) = km = km + 0 = km + k \cdot 0$. Supponiamo $k(m + j) = km + kj$. Allora
$$ k(m + s(j)) = k \cdot s(m + j) = k(m + j) + k = km + kj + k = km + k \cdot s(j) . $$
I passi usano l'@eq:nq-add, l'@eq:nq-mul, l'ipotesi induttiva e di nuovo l'@eq:nq-mul.

5. Supponiamo $m \neq 0$ e $n \neq 0$. Per il @lem:nq-zero-or-successor, $m = s(a)$ e $n = s(b)$ per certi $a, b$. Allora
$$ mn = m \cdot s(b) = mb + m = mb + s(a) = s(mb + a) \neq 0 . $$
:::

## Ordine

::: definition def:nq-nat-order (L'ordine su ℕ)
Per $m, n \in \mathbb{N}$, $m \leq n$ significa che $n = m + k$ per un certo $k \in \mathbb{N}$. Scriviamo $m < n$ quando $m \leq n$ e $m \neq n$.
:::

Questa è la definizione che il Capitolo 7 ha dato a parole. Ora dimostriamo che ha le proprietà che ti aspetti.

::: proposition prop:nq-nat-order (ℕ è totalmente ordinato)
La relazione $\leq$ è un ordine totale su $\mathbb{N}$ (@def:total-order). Per ogni $k, m, n \in \mathbb{N}$:

1. $m < n$ se e solo se $s(m) \leq n$;
2. se $m \leq n$, allora $m + k \leq n + k$ e $mk \leq nk$.
:::

::: proof
Riflessiva: $m = m + 0$. Transitiva: se $n = m + k$ e $p = n + l$, allora $p = m + (k + l)$. Antisimmetrica: se $n = m + k$ e $m = n + l$, allora $m + 0 = m + (k + l)$. Per l'annullamento $k + l = 0$, quindi $k = l = 0$ per la @prop:nq-add-cancel, e $m = n$.

Totale: fissa $m$ e dimostra per induzione su $n$ che $m \leq n$ oppure $n \leq m$. Per $n = 0$: $m = 0 + m$, quindi $0 \leq m$. Supponiamo che $m \leq n$ oppure $n \leq m$. Ci sono tre casi.

- Se $m \leq n$, diciamo $n = m + k$, allora $s(n) = m + s(k)$, quindi $m \leq s(n)$.
- Se $n = m$, allora $s(n) = m + 1$, quindi $m \leq s(n)$.
- Se $n < m$, allora $m = n + k$ con $k \neq 0$. Quindi $k = s(j)$ per un certo $j$, e $m = n + s(j) = s(n) + j$ per il @lem:nq-add-left. Quindi $s(n) \leq m$.

1. Se $m < n$, allora $n = m + k$ con $k \neq 0$, quindi $k = s(j)$ e $n = s(m) + j$, come nel terzo caso. Viceversa, se $n = s(m) + j$, allora $n = m + s(j)$, quindi $m \leq n$. Inoltre $n \neq m$, poiché $m + s(j) = m + 0$ darebbe $s(j) = 0$ per l'annullamento.

2. Se $n = m + j$, allora $n + k = (m + k) + j$ e $nk = mk + jk$, per il punto 2 della @prop:nq-mul-rules.
:::

Il punto 1 dice che non esiste un numero naturale strettamente compreso tra $m$ e $s(m)$. Nella @sec:rationals incontriamo un ordine dove vale il contrario: tra due numeri qualsiasi ce n'è un terzo.

::: check chk:nq-arith
1. Calcola $2 \cdot 2$ usando l'@eq:nq-mul e l'@eq:nq-add, passo per passo, usando solo $1 = s(0)$, $2 = s(1)$, $3 = s(2)$ e $4 = s(3)$.
2. Dove la dimostrazione della @prop:nat-add-comm usa il punto 2 del @lem:nq-add-left?
3. Dimostra che $m \leq m + n$ per ogni $m, n$, e che $0 \leq n$ per ogni $n$.
:::
