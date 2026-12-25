---
title: Unioni e prodotti
source: content/F1-proofs/10-cardinality/04-unions-products.md
source_hash: "5eb486b6"
translator: agent
reviewed_by: ""
---

Due alberghi come quello dell'apertura del capitolo sono entrambi pieni, ed entrambi chiudono per l'inverno. Un solo albergo può ospitare tutti gli ospiti di entrambi? Sì: metti gli ospiti del primo albergo nelle stanze pari e quelli del secondo nelle stanze dispari. E se si hanno infiniti alberghi pieni, uno per ogni numero naturale? Questa sezione mostra che la risposta è di nuovo sì, e che la dimostrazione richiede un piccolo pezzo dell'assioma della scelta.

## Prodotti e unioni finite

::: proposition prop:card-product-countable (Prodotti di insiemi numerabili)
Se $A$ e $B$ sono numerabili, allora $A \times B$ è numerabile.
:::

::: proof
Scegliamo funzioni iniettive $f \colon A \to \mathbb{N}$ e $g \colon B \to \mathbb{N}$, per la @prop:countable-iff-injection. Definiamo $h \colon A \times B \to \mathbb{N}$ ponendo $h(a, b) = \pi(f(a), g(b))$, con l'accoppiamento $\pi$ della @prop:card-pairing. Se $h(a, b) = h(a', b')$, allora $(f(a), g(b)) = (f(a'), g(b'))$ poiché $\pi$ è iniettiva, quindi $f(a) = f(a')$ e $g(b) = g(b')$, e dunque $a = a'$ e $b = b'$. Perciò $h$ è iniettiva e $A \times B$ è numerabile.
:::

::: lean prop:card-product-countable
:::

Per induzione su $k$, un prodotto $A_1 \times \dots \times A_k$ di insiemi numerabili è numerabile. Per esempio $\mathbb{Z}^3$, l'insieme dei punti dello spazio a coordinate intere, è numerabile, e così pure $\mathbb{Q}^k$ per ogni $k$.

::: proposition prop:card-union-two (Unione di due insiemi numerabili)
Se $A$ e $B$ sono numerabili, allora $A \cup B$ è numerabile.
:::

::: proof
Scegliamo funzioni iniettive $f \colon A \to \mathbb{N}$ e $g \colon B \to \mathbb{N}$. Definiamo $h \colon A \cup B \to \mathbb{N}$ ponendo
$$ h(x) = \begin{cases} 2 f(x) & \text{se } x \in A, \\ 2 g(x) + 1 & \text{se } x \in B \setminus A. \end{cases} $$
Ogni elemento di $A \cup B$ riceve esattamente un valore, poiché i due casi non si sovrappongono. Sia $h(x) = h(y)$. Se il valore è pari, allora $x, y \in A$ e $2f(x) = 2f(y)$, quindi $x = y$. Se è dispari, allora $x, y \in B$ e $2g(x) + 1 = 2g(y) + 1$, quindi $x = y$. Perciò $h$ è iniettiva.
:::

La dimostrazione è il piano invernale per i due alberghi. Per induzione, l'unione di un numero finito di insiemi numerabili è numerabile.

## Unioni numerabili

::: proposition prop:card-countable-union (Unioni numerabili di insiemi numerabili)
Sia $(A_k)_{k \in \mathbb{N}}$ una famiglia di insiemi numerabili. Allora l'unione $\bigcup_{k \in \mathbb{N}} A_k$ è numerabile.
:::

::: proof
Sia $U = \bigcup_{k} A_k$ e $K = \{k \in \mathbb{N} \mid A_k \neq \varnothing\}$. Se $K$ è vuoto, allora $U$ è vuoto e numerabile. Altrimenti, per ogni $k \in K$ scegli una funzione suriettiva $g_k \colon \mathbb{N} \to A_k$; una esiste per la @prop:countable-iff-injection. Definiamo $G \colon K \times \mathbb{N} \to U$ ponendo $G(k, n) = g_k(n)$. Ogni $x \in U$ appartiene a qualche $A_k$, quindi $k \in K$, e $x = g_k(n)$ per un certo $n$. Perciò $G$ è suriettiva. L'insieme $K \times \mathbb{N}$ è un sottoinsieme di $\mathbb{N} \times \mathbb{N}$, quindi è numerabile per la @prop:card-pairing e il @cor:card-subset-countable. Quindi $U$ è numerabile per il @cor:card-image-countable.
:::

Per gli alberghi: l'ospite $n$ dell'albergo $k$ va nella stanza $\pi(k, n)$. Ogni stanza riceve al più un ospite, e alcune stanze restano vuote quando alcuni alberghi hanno pochi ospiti.

::: remark rem:card-countable-choice (Dove entra l'assioma della scelta)
La dimostrazione sceglie una suriezione $g_k$ per ogni $k$, quindi compie infinite scelte, e nessuna regola ci dice quale suriezione prendere. Ogni insieme $A_k$ ha molte enumerazioni, e nulla nell'ipotesi ne seleziona una. Il principio secondo cui una tale successione di scelte può essere effettuata è l'assioma della scelta numerabile. È una forma debole dell'assioma della scelta del Capitolo 5. Nel 1963 Solomon Feferman e Azriel Lévy mostrarono che senza alcuna forma di scelta gli assiomi abituali degli insiemi non possono dimostrare la proposizione. Non possono nemmeno escludere che $\mathbb{R}$ sia un'unione numerabile di insiemi numerabili. Nella pratica gli insiemi di solito sono forniti con un'enumerazione, e allora nessuna scelta è necessaria. Per esempio $\mathbb{Q} = \bigcup_{b \geq 1} \{\frac ab \mid a \in \mathbb{Z}\}$, e l'enumerazione $a \mapsto \frac{z(a)}{b}$ di ogni pezzo è data da una formula. I matematici, e Mathlib di Lean, accettano l'assioma della scelta, e così pure questo libro. Quando una dimostrazione lo usa, lo diciamo.
:::

## Liste finite

::: proposition prop:card-finite-sequences (Liste finite di numeri naturali)
Sia $L$ l'insieme di tutte le liste finite $(a_1, \dots, a_k)$ di numeri naturali, di lunghezza arbitraria $k \geq 0$. Allora $L$ è infinito numerabile.
:::

::: proof
Sia $p_1 = 2$, $p_2 = 3$, $p_3 = 5, \dots$ la successione dei primi in ordine crescente. Manda la lista $(a_1, \dots, a_k)$ in
$$ c(a_1, \dots, a_k) = p_1^{a_1 + 1} \, p_2^{a_2 + 1} \cdots p_k^{a_k + 1} , $$
e la lista vuota in $c() = 1$. Supponiamo che due liste abbiano lo stesso valore $N$. Per il teorema fondamentale dell'aritmetica (il @thm:fundamental-theorem-arithmetic), $N$ ha una sola scomposizione in primi. La lunghezza della lista è il numero di primi che dividono $N$, cioè $p_1, \dots, p_k$, poiché ogni esponente $a_i + 1$ è almeno 1. L'elemento $a_i$ è l'esponente meno 1 di $p_i$. Quindi le due liste sono uguali e $c$ è iniettiva. Quindi $L$ è numerabile, ed è infinito, poiché le enumerazioni $(n)$ di lunghezza 1 formano già una copia di $\mathbb{N}$.
:::

Per esempio $c(2, 0, 1) = 2^3 \cdot 3^1 \cdot 5^2 = 600$, e il numero $90 = 2 \cdot 3^2 \cdot 5$ è $c(0, 1, 0)$. Il numero $10 = 2 \cdot 5$ non è un valore di $c$, poiché 3 non lo divide, e questo è lecito: $c$ è iniettiva, non suriettiva. Gli esponenti sono $a_i + 1$ e non $a_i$, così che un elemento nullo lascia comunque il suo primo nella scomposizione, e le liste $(1)$ e $(1, 0)$ ricevono numeri diversi, $4$ e $12$.

La proposizione ha molte conseguenze. Ogni testo finito è una lista finita di lettere, e le lettere di un alfabeto finito qualsiasi possono essere numerate. Quindi l'insieme di tutti i testi finiti in un alfabeto finito qualsiasi è numerabile. Questo comprende tutti i libri, tutte le dimostrazioni e tutti i programmi al computer che qualcuno potrà mai scrivere.

::: example ex:card-polynomials (Polinomi a coefficienti interi)
Un polinomio $c_0 + c_1 x + \dots + c_k x^k$ a coefficienti interi è determinato dalla lista $(c_0, \dots, c_k)$ dei suoi coefficienti. Con la biiezione $z \colon \mathbb{N} \to \mathbb{Z}$ dell'@ex:card-integers, queste liste corrispondono a liste di numeri naturali. Quindi l'insieme $\mathbb{Z}[x]$ dei polinomi a coefficienti interi è numerabile. L'@exr:card-algebraic-countable usa questo fatto per dimostrare che i numeri che sono radici di tali polinomi formano un insieme numerabile.
:::

::: pitfall pit:card-infinite-product
I prodotti di questa sezione hanno un numero finito di fattori. L'insieme di tutte le successioni infinite di numeri naturali, un prodotto infinito $\mathbb{N} \times \mathbb{N} \times \cdots$, non è numerabile, e nemmeno lo è l'insieme delle successioni infinite di 0 e 1. La sezione successiva lo dimostra. Le liste finite sono numerabili; le successioni infinite no.
:::

::: pitfall pit:card-union-uncountable-index
La @prop:card-countable-union riguarda una famiglia indicizzata da $\mathbb{N}$. L'unione di più che numerabili insiemi con un elemento ciascuno può essere più che numerabile: $\mathbb{R} = \bigcup_{x \in \mathbb{R}} \{x\}$.
:::

::: check chk:card-unions
1. Calcola la stanza dell'ospite 2 dell'albergo 3 nel piano invernale con un numero numerabile di alberghi.
2. Trova la lista $(a_1, \dots, a_k)$ con $c(a_1, \dots, a_k) = 2^2 \cdot 3^4 \cdot 5 = 1620$.
3. Perché l'insieme dei punti del piano a coordinate razionali è numerabile?
:::
