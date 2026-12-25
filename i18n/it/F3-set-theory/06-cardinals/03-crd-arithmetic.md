---
title: Addizione e moltiplicazione
source: content/F3-set-theory/06-cardinals/03-crd-arithmetic.md
source_hash: "9b3f3af1"
translator: agent
reviewed_by: ""
---

La somma di due numeri naturali conta insieme gli elementi di due insiemi disgiunti, e il prodotto conta le coppie. Le stesse definizioni valgono per due cardinali qualsiasi. Questa sezione le dà, dimostra le loro proprietà e mostra che $\aleph_0 + \aleph_0 = \aleph_0 \cdot \aleph_0 = \aleph_0$ con una biiezione esplicita.

## Le definizioni

Due insiemi $A$ e $B$ possono avere elementi in comune, quindi prima li rendiamo disgiunti. Gli insiemi $A \times \{0\}$ e $B \times \{1\}$ sono copie di $A$ e $B$ senza elementi in comune, come mostra la @fig:crd-disjoint-union.

::: figure fig:crd-disjoint-union {fig=f3-crd-disjoint-union width=0.85}
La somma $\kappa + \lambda$ come cardinalità di un'unione disgiunta. Gli insiemi $A$ e $B$ condividono il punto $c$, quindi la loro unione ha 6 punti. Le copie $A \times \{0\}$ e $B \times \{1\}$ sono disgiunte e la loro unione ha $3 + 4 = 7$ punti.
:::

::: definition def:crd-sum (Somma di due cardinali)
Per cardinali $\kappa$ e $\lambda$, la somma è

$$
\kappa + \lambda = |(\kappa \times \{0\}) \cup (\lambda \times \{1\})|.
$$

Questa operazione è l'**addizione tra cardinali**.
:::

::: lean def:crd-sum
:::

::: definition def:crd-product (Prodotto di due cardinali)
Per cardinali $\kappa$ e $\lambda$, il prodotto è $\kappa \cdot \lambda = |\kappa \times \lambda|$. Questa operazione è la **moltiplicazione tra cardinali**.
:::

::: lean def:crd-product
:::

Entrambi gli insiemi ammettono un buon ordinamento senza usare l'assioma della scelta. L'insieme $(\kappa \times \{0\}) \cup (\lambda \times \{1\})$ è la somma ordinata del Capitolo 5, che mette la copia di $\kappa$ per prima. Il prodotto $\kappa \times \lambda$ ha l'ordine lessicografico della @prop:wo-lex-product. Quindi i due cardinali esistono. Come ordinali, questi buoni ordinamenti hanno i tipi $\kappa + \lambda$ e $\lambda \cdot \kappa$ del Capitolo 5, e i cardinali sono le cardinalità di questi ordinali.

::: pitfall
In questo capitolo, $+$ e $\cdot$ tra cardinali sono le operazioni della @def:crd-sum e della @def:crd-product, e $\kappa^\lambda$ è la potenza della @def:crd-power. Le operazioni tra ordinali del Capitolo 5 danno risultati diversi sugli stessi insiemi. Come ordinali, $\omega + 1 \ne 1 + \omega$, mentre come cardinali $\aleph_0 + 1 = 1 + \aleph_0 = \aleph_0$. Quando una formula coinvolge operazioni tra ordinali, il testo lo specifica.
:::

Le definizioni non dipendono dagli insiemi che si usano. Se $A \approx \kappa$ e $B \approx \lambda$, e $A$ e $B$ sono disgiunti, allora una biiezione su ciascuna parte dà $A \cup B \approx (\kappa \times \{0\}) \cup (\lambda \times \{1\})$. Quindi $|A \cup B| = \kappa + \lambda$. Allo stesso modo, $|A \times B| = \kappa \cdot \lambda$.

Per cardinali finiti le operazioni coincidono con quelle dei numeri naturali. La dimostrazione è per induzione su $n$: $m + 0 = m$, e aggiungere un elemento a un insieme di cardinalità $m + n$ dà un insieme di cardinalità $m + n + 1$. Il prodotto segue dalla somma, poiché $m \times (n + 1)$ è l'unione disgiunta di $m \times n$ e $m \times \{n\}$.

## Le proprietà

::: proposition prop:crd-laws (Proprietà dell'aritmetica cardinale)
Per tutti i cardinali $\kappa$, $\lambda$ e $\mu$:

1. $\kappa + \lambda = \lambda + \kappa$ e $\kappa \cdot \lambda = \lambda \cdot \kappa$;
2. $(\kappa + \lambda) + \mu = \kappa + (\lambda + \mu)$ e $(\kappa \cdot \lambda) \cdot \mu = \kappa \cdot (\lambda \cdot \mu)$;
3. $\kappa \cdot (\lambda + \mu) = \kappa \cdot \lambda + \kappa \cdot \mu$;
4. $\kappa + 0 = \kappa$, $\kappa \cdot 1 = \kappa$ e $\kappa \cdot 0 = 0$;
5. se $\kappa \le \kappa'$ e $\lambda \le \lambda'$, allora $\kappa + \lambda \le \kappa' + \lambda'$ e $\kappa \cdot \lambda \le \kappa' \cdot \lambda'$.
:::

::: proof
Ogni punto stabilisce una biiezione o un'iniezione tra gli insiemi delle definizioni.

1. L'applicazione $(x, 0) \mapsto (x, 1)$, $(y, 1) \mapsto (y, 0)$ è una biiezione tra le due unioni disgiunte. L'applicazione $(x, y) \mapsto (y, x)$ è una biiezione da $\kappa \times \lambda$ a $\lambda \times \kappa$.
2. Entrambe le somme sono la cardinalità dell'unione di tre copie disgiunte di $\kappa$, $\lambda$ e $\mu$. Entrambi i prodotti sono la cardinalità dell'insieme delle terne, poiché $((x, y), z) \mapsto (x, (y, z))$ è una biiezione.
3. L'insieme $\kappa \times (B \cup C)$, con $B$ e $C$ disgiunti, è l'unione disgiunta di $\kappa \times B$ e $\kappa \times C$.
4. L'insieme vuoto non aggiunge nulla, $\kappa \times 1 = \kappa \times \{0\}$ è una copia di $\kappa$, e $\kappa \times \emptyset = \emptyset$.
5. Qui $\kappa \subseteq \kappa'$ e $\lambda \subseteq \lambda'$, quindi ogni insieme per $\kappa$ e $\lambda$ è un sottoinsieme dell'insieme corrispondente per $\kappa'$ e $\lambda'$. Il punto 2 della @prop:crd-compare conclude la dimostrazione.
:::

::: lean prop:crd-laws
:::

Due proprietà dei numeri naturali non valgono. Non vale la cancellazione: $1 + \aleph_0 = 2 + \aleph_0$ mentre $1 \ne 2$. E le disuguaglianze strette non si conservano: $1 < 2$, ma $1 + \aleph_0 = 2 + \aleph_0$. Quindi per i cardinali infiniti non esistono né la sottrazione né la divisione.

## Somme e prodotti numerabili

I numeri pari e i numeri dispari sono due copie disgiunte di $\omega$, con unione $\omega$. Quindi $\aleph_0 + \aleph_0 = \aleph_0$. Per il prodotto, serve una biiezione da $\omega \times \omega$ a $\omega$. F1 contò $\mathbb{N} \times \mathbb{N}$ per diagonali. L'algoritmo seguente dà quel conteggio come formula.

::: algorithm alg:crd-cantor-pairing (Funzione di accoppiamento di Cantor)
1. dati: una coppia $(x, y)$ di numeri naturali
2. sia $d = x + y$, la diagonale della coppia
3. restituisci $d(d + 1)/2 + y$
:::

Le diagonali $0, 1, \dots, d - 1$ contengono $1 + 2 + \dots + d = d(d + 1)/2$ coppie. Sulla diagonale $d$, la coppia $(x, y)$ viene dopo le $y$ coppie $(d, 0), (d - 1, 1), \dots$ con seconda coordinata minore. Quindi la riga 3 dà la posizione di $(x, y)$ nell'enumerazione della @fig:crd-pairing, e l'applicazione è una biiezione da $\omega \times \omega$ a $\omega$. Il pacchetto `examples/F3/pairing` la calcola, e la sua inversa trova $d$ dalla radice quadrata di $8z + 1$:

```go file=examples/F3/pairing/pairing.go region=cantor
d := x + y           // the diagonal of the pair
return d*(d+1)/2 + y // the pairs of earlier diagonals, then y
```

::: figure fig:crd-pairing {fig=f3-crd-pairing width=0.5}
La funzione di accoppiamento di Cantor su $\omega \times \omega$. Le coppie sono enumerate diagonale per diagonale, dall'asse $x$ all'asse $y$. La diagonale $x + y = d$ contiene $d + 1$ coppie, e la posizione di $(x, y)$ è $d(d + 1)/2 + y$.
:::

I test del pacchetto verificano che l'applicazione e la sua inversa siano una l'inversa dell'altra per ogni $z < 10^6$ e su una griglia di $1000 \times 1000$ coppie. Quindi $\aleph_0 \cdot \aleph_0 = \aleph_0$. Dalle proprietà, $\aleph_0 \cdot n = \aleph_0$ e $\aleph_0 + n = \aleph_0$ per ogni numero naturale $n \ge 1$, per il punto 5 della @prop:crd-laws.

::: example ex:crd-rationals (I razionali)
Ogni numero razionale è $\pm p/q$ con numeri naturali $p$ e $q \ge 1$. Quindi $\mathbb{Q}$ è l'immagine di $2 \times \omega \times \omega$, e ammette un buon ordinamento, e ha al più $2 \cdot \aleph_0 \cdot \aleph_0 = \aleph_0$ elementi. Poiché $\omega \subseteq \mathbb{Q}$, si ha $|\mathbb{Q}| = \aleph_0$.
:::

::: check chk:crd-arithmetic
1. Calcola $3 + 4$, $3 \cdot \aleph_0$ e $\aleph_0 + \aleph_1$ come cardinali, con $\aleph_1 \le \aleph_0 + \aleph_1 \le \aleph_1 + \aleph_1$ per l'ultimo.
2. Trova la posizione di $(2, 3)$ nell'enumerazione di Cantor, e la coppia alla posizione $12$.
3. Dai un ordinale $\alpha$ tale che la somma ordinata $\alpha + 1$ e la somma cardinale $|\alpha| + 1$ siano diverse.
:::
