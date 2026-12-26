---
title: Esercizi
source: content/A4-rings/05-polynomial-rings/exercises.md
source_hash: "5fbeff70"
translator: agent
reviewed_by: ""
---

::: exercise exr:pring-degree-z6 {level=1}
Lavora in $(\mathbb{Z}/6)[x]$.

1. Calcola $(2x + 1)(3x + 2)$ e $(3x^2 + 1)(2x + 3)$, e confronta il grado di ogni prodotto con la somma dei gradi dei fattori.
2. Trova due polinomi $f$ e $g$ di grado $1$ tali che $fg = 0$.
3. Quale parte della @prop:pring-degree non vale qui, e perché?
:::

::: exercise exr:pring-divide-monic {level=1}
1. Dividi $x^5 - 3x^3 + 2x + 7$ per $x^2 + 2x - 1$ in $\mathbb{Z}[x]$, e verifica il risultato moltiplicando.
2. Dividi $x^4 + 1$ per $x^2 + 2$ in $(\mathbb{Z}/5)[x]$. Che cosa ti dice il resto riguardo a $x^4 + 1$ su $\mathbb{F}_5$?
:::

::: exercise exr:pring-content-compute {level=1}
1. Trova il contenuto e la parte primitiva di $18x^4 - 12x^2 + 30$, di $-14x^3 + 21x - 35$ e di $20x^3 - 30x^2 + 45x$ in $\mathbb{Z}[x]$, con la convenzione sui segni della @sec:pring-content.
2. Scrivi $\tfrac34 x^2 - \tfrac12 x + \tfrac56$ come $c f_1$ con $c \in \mathbb{Q}$ e $f_1$ primitivo in $\mathbb{Z}[x]$.
:::

::: exercise exr:pring-rational-roots-find {level=1}
Usa l'@alg:pring-rational-roots per trovare tutte le radici razionali di $2x^4 - x^3 - 8x^2 + x + 6$ e di $3x^3 - x^2 + 3x - 1$. Poi scomponi entrambi i polinomi in elementi irriducibili di $\mathbb{Z}[x]$.
:::

::: exercise exr:pring-units-z4 {level=2}
Lavora in $(\mathbb{Z}/4)[x]$.

1. Dimostra che $1 + 2x$ è un elemento invertibile, e trova il suo inverso.
2. Dimostra che ogni polinomio $a_0 + a_1 x + a_2 x^2$ con $a_0 \in \{1, 3\}$ e $a_1, a_2 \in \{0, 2\}$ è un elemento invertibile. Quanti elementi invertibili di grado al più $2$ ottieni così?
3. Spiega perché ciò non contraddice la @prop:pring-units.
:::

::: exercise exr:pring-roots-z15 {level=2}
1. Trova tutte le radici di $x^2 - 1$ in $\mathbb{Z}/15$, e scrivi $x^2 - 1$ come prodotto di due fattori monici di grado $1$ in due modi diversi.
2. Spiega le quattro radici tramite le radici di $x^2 - 1$ modulo $3$ e modulo $5$.
3. Quale ipotesi del @thm:pring-roots non vale per $\mathbb{Z}/15$?
:::

::: exercise exr:pring-content-product {level=2}
1. Siano $f = 4x^2 + 6x + 2$ e $g = 9x + 6$. Calcola $fg$, e verifica che $\operatorname{cont}(fg) = \operatorname{cont}(f) \operatorname{cont}(g)$.
2. Sia $R$ un dominio a fattorizzazione unica. Dimostra che se $fg$ è primitivo, allora $f$ e $g$ sono primitivi.
3. Dimostra che se $f$ è primitivo e $g$ è monico, allora $fg$ è primitivo, senza usare il lemma di Gauss. Suggerimento: guarda il coefficiente direttore e il primo coefficiente di $f$ che un dato primo non divide.
:::

::: exercise exr:pring-x4-plus-1 {level=2}
Dimostra che $x^4 + 1$ è irriducibile in $\mathbb{Z}[x]$ e in $\mathbb{Q}[x]$.

1. Dimostra che non ha radici razionali.
2. Usa la @prop:pring-irreducible-over-fraction-field per ridurre una scomposizione in due fattori di secondo grado su $\mathbb{Q}$ a una della forma $(x^2 + ax + b)(x^2 + cx + d)$ con $a, b, c, d$ interi.
3. Confronta i coefficienti, e dimostra che nessun intero soddisfa le equazioni.
:::

::: exercise exr:pring-two-x {level=2}
1. Dimostra che l'ideale $(2, x)$ di $\mathbb{Z}[x]$ è l'insieme dei polinomi con termine noto pari.
2. Dimostra che $(2, x)$ non è principale. Suggerimento: un generatore dividerebbe $2$, quindi sarebbe una costante.
3. Dimostra che $\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$, quindi $(2, x)$ è massimale.
:::

::: exercise exr:pring-evaluation-kernel {level=2}
Trova il nucleo di ciascun omomorfismo, e dimostra la tua risposta con la divisione per un polinomio monico.

1. $\mathbb{Z}[x] \to \mathbb{Z}$, $f \mapsto f(3)$.
2. $\mathbb{Z}[x] \to \mathbb{Z}[i]$, $f \mapsto f(i)$.
3. $\mathbb{Q}[x] \to \mathbb{R}$, $f \mapsto f(\sqrt 2)$.

Quale delle tre immagini è un campo?
:::

::: exercise exr:pring-gauss-proof {level=3}
Dimostra il @thm:pring-gauss-lemma per $R = \mathbb{Z}$ senza usare l'anello quoziente. Siano $f = \sum a_i x^i$ e $g = \sum b_j x^j$ primitivi, e sia $p$ un primo. Sia $i$ l'indice più piccolo tale che $p \nmid a_i$, e sia $j$ l'indice più piccolo tale che $p \nmid b_j$. Dimostra che $p$ non divide il coefficiente di $x^{i + j}$ in $fg$. Quale proprietà di $p$ usa la dimostrazione, e dove la dimostrazione della @sec:pring-gauss-lemma usa la stessa proprietà?
:::

::: exercise exr:pring-ufd-proof {level=3}
1. Scrivi la dimostrazione del @thm:pring-ufd per $R = \mathbb{Z}$, e indica ogni punto in cui usa il lemma di Gauss.
2. In $F[x, y] = F[x][y]$, dimostra che $y^2 - x^3$ è irriducibile. Suggerimento: una radice $r$ in $F(x)$ appartenerebbe a $F[x]$, e allora $2 \deg r = 3$.
3. Scomponi $x^3 y - x y^3$ in elementi irriducibili di $\mathbb{Q}[x, y]$.
:::

::: exercise exr:pring-pid-field {level=3}
Sia $R$ un dominio d'integrità.

1. Dimostra che $R[x]/(x) \cong R$.
2. Dimostra che se $R[x]$ è un dominio a ideali principali, allora $(x)$ è un ideale massimale, quindi $R$ è un campo. Usa la @prop:ufd-pid-irreducible-maximal.
3. Concludi che $R[x]$ è un dominio a ideali principali esattamente quando $R$ è un campo.
4. Sia $a \in R$ non nullo e non invertibile. Trova un ideale di $R[x]$ che non sia principale.
:::

::: exercise exr:pring-nilpotent-units {level=3}
Sia $R$ un anello commutativo, e sia $f = a_0 + a_1 x + \dots + a_n x^n$ in $R[x]$.

1. Dimostra che se $a$ è nilpotente, allora $1 + a$ è un elemento invertibile di $R$. Suggerimento: $(1 + a)(1 - a + a^2 - \cdots)$.
2. Dimostra che se $a_0$ è un elemento invertibile e $a_1, \dots, a_n$ sono nilpotenti, allora $f$ è un elemento invertibile di $R[x]$.
3. Viceversa, sia $f$ un elemento invertibile, con $fg = 1$. Dimostra che $a_0$ è un elemento invertibile. Poi dimostra per induzione su $r$ che $a_n^{r + 1}$ moltiplicato per il coefficiente di $x^{m - r}$ in $g$ è $0$, dove $m = \deg g$. Deduci che $a_n$ è nilpotente e concludi per induzione su $n$.
4. Verifica il risultato rispetto all'@exr:pring-units-z4.
:::

::: exercise exr:pring-gauss-art42 {level=4 source=gauss1801}
Nell'articolo 42 delle *Disquisitiones Arithmeticae*, Gauss dimostra il seguente enunciato. Se due polinomi monici a coefficienti razionali hanno un prodotto a coefficienti interi, allora entrambi hanno coefficienti interi. Leggi l'articolo in una traduzione.

1. Deduci l'enunciato di Gauss dal @thm:pring-gauss-lemma.
2. Deduci il @thm:pring-gauss-lemma per $R = \mathbb{Z}$ dall'enunciato di Gauss.
3. La dimostrazione di Gauss funziona con le potenze di un primo nei denominatori. Confrontala con la dimostrazione dell'@exr:pring-gauss-proof.
:::

::: exercise exr:pring-lagrange {level=4 source=gauss1801}
Nell'articolo 43 delle *Disquisitiones Arithmeticae*, Gauss dimostra che una congruenza di grado $m$ modulo un primo $p$ ha al più $m$ radici, e attribuisce il teorema a Lagrange.

1. Confronta la sua dimostrazione con la dimostrazione del @thm:pring-roots per $R = \mathbb{F}_p$.
2. Usa l'@eq:pring-fermat-product per dimostrare il teorema di Wilson: $(p - 1)! \equiv -1 \pmod p$.
3. Dimostra che il limite non vale modulo $8$ e modulo $15$, e indica quale passo della dimostrazione non funziona.
:::

::: exercise exr:pring-content-compute-go {level=2 compute=true}
Usa il pacchetto `zpoly` dell'@alg:pring-content e dell'@alg:pring-rational-roots.

1. Prendi 1000 coppie casuali di polinomi di grado al più $6$ con coefficienti compresi tra $-20$ e $20$. Per ogni coppia, verifica che $\operatorname{cont}(fg) = \operatorname{cont}(f) \operatorname{cont}(g)$.
2. Conta quante volte un polinomio casuale di grado $4$ con coefficienti compresi tra $-N$ e $N$ è primitivo, per $N = 10$, $100$ e $1000$. Confronta i conteggi con $0{,}964$, che è vicino alla probabilità che cinque interi casuali non abbiano un fattore primo comune.
3. Trova tutte le radici razionali di $\prod_{k=1}^{8} (kx - (k + 1))$ e misura il tempo della ricerca.
:::

## Parliamone

- Su un campo, le costanti in una scomposizione sono elementi invertibili, e nessuno le conta. Su $\mathbb{Z}$ sono parte della scomposizione. Discuti con un amico perché il contenuto è necessario in $\mathbb{Z}[x]$ ma non in $\mathbb{Q}[x]$.
- La dimostrazione del lemma di Gauss legge un prodotto modulo un primo. Spiega a un amico perché basta che $(R/(p))[x]$ sia un dominio d'integrità, e perché la dimostrazione non funziona modulo un numero che non è primo.
- Gli anelli $\mathbb{Z}[x]$ e $F[x, y]$ hanno fattorizzazione unica, ma l'identità di Bézout non vale in essi. Discuti quali dimostrazioni di F1 funzionano ancora in questi anelli, e quali richiedono Bézout.
- Un piccolo progetto: elenca i polinomi monici di grado $2$ e $3$ su $\mathbb{Z}$ con coefficienti compresi tra $-3$ e $3$, e ordinali per numero di radici razionali.
