---
title: Lo spazio $\mathbb{R}^n$
source: content/N2-multivariable-calculus/01-rn/index.md
source_hash: "e3708e15"
translator: agent
reviewed_by: ""
---

Un drone vola sopra un campo. La sua posizione è descritta da tre numeri $(x, y, z)$, e la temperatura in quella posizione è un numero $T(x, y, z)$. La velocità di una reazione chimica dipende dalla temperatura, dalla pressione e dalle quantità di quattro sostanze: sei numeri in ingresso, un numero in uscita. L'analisi in più variabili studia funzioni di questo tipo, il cui ingresso è un punto di $\mathbb{R}^n$ e la cui uscita è un numero o un punto di $\mathbb{R}^m$. Per parlare di limiti, derivate e integrali di tali funzioni, dobbiamo prima dire quando due punti di $\mathbb{R}^n$ sono vicini. N1 ha fatto questo sulla retta con $|x - y|$. In $\mathbb{R}^n$ ci sono diversi modi naturali di farlo, e la @fig:rn-unit-balls ne mostra tre.

::: figure fig:rn-unit-balls {fig=n2-unit-balls width=0.95}
I punti a distanza al più 1 dall'origine del piano, per tre modi di misurare: (a) la somma $|x| + |y|$, (b) la lunghezza euclidea $\sqrt{x^2 + y^2}$, (c) il massimo $\max(|x|, |y|)$. I tre insiemi sono diversi, ma ciascuno è contenuto in una copia riscalata dell'altro. Quindi i tre modi concordano su quali punti sono vicini e danno gli stessi limiti.
:::

Questo capitolo costruisce $\mathbb{R}^n$ come spazio per il resto del volume. Richiama punti e vettori da A1, poi il prodotto scalare, la norma euclidea e la distanza, con le disuguaglianze di Cauchy-Schwarz e triangolare. Confronta poi la norma euclidea con la norma del massimo e la norma 1, e dimostra che tutte le norme su $\mathbb{R}^n$ danno la stessa nozione di vicinanza. Le applicazioni lineari ricevono una loro misura, la norma operatore, che limita di quanto un'applicazione può allungare un vettore; il Capitolo 4 la usa per la derivata, che è un'applicazione lineare. Il capitolo finisce con rette, piani e iperpiani, gli oggetti piatti che i capitoli successivi usano come rette e piani tangenti.

## Obiettivi

Dopo questo capitolo sai:

- calcolare la norma euclidea, la norma del massimo, la norma 1 e la distanza tra punti di $\mathbb{R}^n$, e dimostrare le disuguaglianze di Cauchy-Schwarz e triangolare;
- dimostrare le disuguaglianze tra queste norme, e spiegare perché tutte le norme su $\mathbb{R}^n$ danno gli stessi limiti;
- calcolare o limitare la norma operatore di un'applicazione lineare dalla sua matrice, e usarla per dimostrare che le applicazioni lineari sono continue;
- scrivere rette, piani e iperpiani con equazioni parametriche e normali, e calcolare la distanza da un punto a un iperpiano.

## Prerequisiti

Da A1 servono i vettori in $\mathbb{R}^n$ e le loro somme e multipli (@def:vector, @def:sum-and-multiple), e il prodotto scalare e la lunghezza (@def:dot-product, @def:length). Servono anche rette e piani (@def:line, @def:plane), applicazioni lineari e le loro matrici (@def:linear-map, @thm:matrix-of-map), e la norma spettrale (@def:spectral-norm). Da N1 servono il valore assoluto e la disuguaglianza triangolare sulla retta (@def:reals-absolute-value, @thm:reals-triangle), l'estremo superiore (@def:reals-supremum), i limiti di successioni (@def:sequence-limit) e il teorema di Bolzano-Weierstrass (@thm:bolzano-weierstrass).
