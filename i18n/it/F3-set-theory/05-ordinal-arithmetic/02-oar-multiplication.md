---
title: Moltiplicazione
source: content/F3-set-theory/05-ordinal-arithmetic/02-oar-multiplication.md
source_hash: "0104f6c3"
translator: agent
reviewed_by: ""
---

Per i numeri naturali, $m \cdot n$ è $m$ sommato a sé stesso $n$ volte. Per gli ordinali, $\alpha \cdot \beta$ è $\alpha$ sommato a sé stesso $\beta$ volte, con un estremo superiore in ogni limite. Il tipo d'ordine di $\alpha \cdot \beta$ è una fila di $\beta$ copie di $\alpha$.

## La definizione

::: definition def:oar-multiplication (Moltiplicazione tra ordinali)
Per gli ordinali $\alpha$ e $\beta$, il prodotto $\alpha \cdot \beta$ è definito per ricorsione su $\beta$:

1. $\alpha \cdot 0 = 0$;
2. $\alpha \cdot (\beta + 1) = \alpha \cdot \beta + \alpha$;
3. $\alpha \cdot \lambda = \sup \{\alpha \cdot \beta : \beta < \lambda\}$ per un ordinale limite $\lambda$.

Questa operazione è la **moltiplicazione tra ordinali**.
:::

::: lean def:oar-multiplication
:::

Come per l'addizione, il @thm:tfr-recursion dà la funzione $\beta \mapsto \alpha \cdot \beta$, e per i numeri naturali la definizione è il prodotto abituale. Il caso 2 dà $\alpha \cdot 1 = \alpha$ e $\alpha \cdot 2 = \alpha + \alpha$, quindi il nome $\omega \cdot 2$ del Capitolo 3 è ora la somma $\omega + \omega$. Il caso 3 dà

$$
2 \cdot \omega = \sup \{2 \cdot n : n < \omega\} = \sup \{0, 2, 4, \dots\} = \omega .
$$

Quindi $2 \cdot \omega = \omega$, mentre $\omega \cdot 2 = \omega + \omega > \omega$, e la moltiplicazione non è commutativa.

## I prodotti come tipi d'ordine

::: definition def:oar-ordered-product (Prodotto ordinato)
Siano $A$ e $B$ ordini lineari. Il loro *prodotto ordinato* $A \otimes B$ è l'insieme $A \times B$ con l'ordine

$$
(a, b) < (a', b') \iff b < b', \text{ oppure } b = b' \text{ e } a < a' .
$$
:::

::: lean def:oar-ordered-product
:::

L'ordine confronta prima le seconde coordinate. Quindi $A \otimes B$ è una fila di copie di $A$, una copia $A \times \{b\}$ per ogni $b \in B$, nell'ordine di $B$. Questo è l'ordine lessicografico del Capitolo 3 con le due coordinate lette in ordine inverso. Se $A$ e $B$ sono buoni ordinamenti, allora lo è anche $A \otimes B$, per la @prop:wo-lex-product applicata a $B \times A$.

::: proposition prop:oar-mul-type (Prodotto come tipo d'ordine)
Per buoni ordinamenti $A$ e $B$,

$$
\operatorname{type}(A \otimes B) = \operatorname{type}(A) \cdot \operatorname{type}(B).
$$ {#eq:oar-mul-type}
:::

::: proof
Come nella @prop:oar-add-type, basta trattare gli ordinali $\alpha$ e $\beta$, per induzione su $\beta$.

1. L'insieme $\alpha \otimes 0$ è vuoto, di tipo $0$.
2. L'ordine $\alpha \otimes (\beta + 1)$ è $\alpha \otimes \beta$ seguito da un'altra copia $\alpha \times \{\beta\}$ di $\alpha$. Quindi è isomorfo a $(\alpha \otimes \beta) \oplus \alpha$, di tipo $\alpha \cdot \beta + \alpha$ per la @prop:oar-add-type e l'ipotesi induttiva.
3. Per un limite $\lambda$, gli insiemi $\alpha \otimes \beta$ con $\beta < \lambda$ sono segmenti iniziali di $\alpha \otimes \lambda$, e la loro unione è $\alpha \otimes \lambda$. Applichiamo il @lem:oar-union.
:::

::: lean prop:oar-mul-type
:::

I due prodotti della pagina iniziale hanno questo aspetto. L'ordine $2 \otimes \omega$ è $\omega$ copie di una coppia di punti: una fila con un primo punto e nessun ultimo, in cui ogni punto ha un successivo, una copia di $\omega$. L'ordine $\omega \otimes 2$ è due copie di $\omega$, una dopo l'altra. La @fig:oar-omega-times-two mostra le due file.

::: figure fig:oar-omega-times-two {fig=f3-oar-omega-times-two width=0.9}
I prodotti $2 \cdot \omega$ e $\omega \cdot 2$. La prima fila è $\omega$ copie di una coppia (le coppie sono racchiuse tra parentesi), ed è di nuovo una copia di $\omega$. La seconda fila è due copie di $\omega$; il primo punto della seconda copia ha infiniti punti sotto di sé.
:::

## Le leggi della moltiplicazione

::: proposition prop:oar-mul-laws (Leggi della moltiplicazione)
Per tutti gli ordinali $\alpha$, $\beta$ e $\gamma$:

1. $0 \cdot \alpha = 0$ e $1 \cdot \alpha = \alpha = \alpha \cdot 1$;
2. $(\alpha \cdot \beta) \cdot \gamma = \alpha \cdot (\beta \cdot \gamma)$;
3. $\alpha \cdot (\beta + \gamma) = \alpha \cdot \beta + \alpha \cdot \gamma$ (distributività a sinistra);
4. se $\alpha > 0$ e $\beta < \gamma$, allora $\alpha \cdot \beta < \alpha \cdot \gamma$;
5. se $\alpha > 0$ e $\alpha \cdot \beta = \alpha \cdot \gamma$, allora $\beta = \gamma$;
6. se $\beta \le \gamma$, allora $\beta \cdot \alpha \le \gamma \cdot \alpha$;
7. se $\alpha \cdot \beta = 0$, allora $\alpha = 0$ oppure $\beta = 0$;
8. per un insieme non vuoto $S$ di ordinali, $\alpha \cdot \sup S = \sup \{\alpha \cdot \beta : \beta \in S\}$.
:::

::: proof
Usiamo la @prop:oar-mul-type e il metodo della @prop:oar-add-laws.

1. L'insieme $0 \times \alpha$ è vuoto, mentre $1 \otimes \alpha$ e $\alpha \otimes 1$ sono copie di $\alpha$.
2. L'applicazione $((a, b), c) \mapsto (a, (b, c))$ è un isomorfismo di $(\alpha \otimes \beta) \otimes \gamma$ su $\alpha \otimes (\beta \otimes \gamma)$. In entrambi gli ordini si confronta prima $c$, poi $b$, poi $a$.
3. L'ordine $\alpha \otimes (\beta \oplus \gamma)$ è una fila di copie di $\alpha$: prima una per ogni elemento di $\beta$, poi una per ogni elemento di $\gamma$. Cioè $(\alpha \otimes \beta) \oplus (\alpha \otimes \gamma)$, a meno di isomorfismo.
4. Sia $a_0 = 0$ l'elemento minimo di $\alpha$. Se $\beta < \gamma$, allora $\alpha \otimes \beta$ è il segmento proprio di $\alpha \otimes \gamma$ sotto $(0, \beta)$. Concludi come al punto 3 della @prop:oar-add-laws.
5. Segue dal punto 4, come per la cancellazione a sinistra nell'addizione.
6. L'applicazione identità di $\beta \times \alpha$ è un'applicazione crescente di $\beta \otimes \alpha$ in $\gamma \otimes \alpha$. Applichiamo il @lem:oar-embed.
7. Un prodotto cartesiano $\alpha \times \beta$ è vuoto solo quando uno dei fattori è vuoto.
8. Per $\alpha = 0$ entrambi i membri sono $0$. Per $\alpha > 0$, ripeti il punto 7 della @prop:oar-add-laws, con il punto 4 al posto del punto 3 di quella dimostrazione.
:::

::: lean prop:oar-mul-laws
:::

Quindi $\beta \mapsto \alpha \cdot \beta$ è una funzione normale per $\alpha > 0$. Tre leggi dei numeri naturali non valgono. La commutatività non vale, poiché $2 \cdot \omega \ne \omega \cdot 2$. La cancellazione a destra non vale, poiché $1 \cdot \omega = 2 \cdot \omega$. E la distributività a destra non vale:

$$
(\omega + 1) \cdot 2 = (\omega + 1) + (\omega + 1) = \omega + (1 + \omega) + 1 = \omega + \omega + 1 = \omega \cdot 2 + 1 ,
$$

mentre $\omega \cdot 2 + 1 \cdot 2 = \omega \cdot 2 + 2$. Il passo intermedio usa l'associatività e $1 + \omega = \omega$. Nell'ordine $(\omega + 1) \otimes 2$, il punto aggiuntivo della prima copia di $\omega + 1$ cade davanti alla seconda copia di $\omega$, e vi viene assorbito. La @fig:oar-not-right-distributive lo mostra.

::: figure fig:oar-not-right-distributive {fig=f3-oar-not-right-distributive width=0.9}
La distributività a destra non vale. La prima fila è $(\omega + 1) \cdot 2$, due copie di $\omega + 1$. Il punto aggiuntivo della prima copia (pieno) si trova all'inizio della seconda copia di $\omega$, e solo l'ultimo punto aggiuntivo sopravvive alla fine. La seconda fila è $\omega \cdot 2 + 2$, con due punti dopo entrambe le copie di $\omega$.
:::

::: check chk:oar-multiplication
1. Calcola $3 \cdot \omega$, $\omega \cdot 3$ e $(\omega \cdot 3) \cdot \omega$.
2. Usa la distributività a sinistra per scrivere $\omega \cdot (\omega + 2)$ come una somma.
3. Calcola $(\omega + 2) \cdot 3$, usando l'assorbimento nella formula qui sopra.
:::
