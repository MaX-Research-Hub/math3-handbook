---
title: Polinomi e valore posizionale
source: content/S15-polynomials-and-quadratic-equations/03-polynomial-arithmetic/05-poly-place-value.md
source_hash: "984d6cd2"
translator: agent
reviewed_by: ""
---

Scrivi il numero 3572 con il suo valore posizionale:
$$ 3572 = 3 \cdot 10^3 + 5 \cdot 10^2 + 7 \cdot 10 + 2. $$
Questo è il valore in $x = 10$ del polinomio $p(x) = 3x^3 + 5x^2 + 7x + 2$. Le cifre del numero sono i coefficienti del polinomio. Quindi ogni numero intero scritto in base dieci è un polinomio con il numero 10 al posto di $x$. In questa sezione usiamo questo legame in entrambe le direzioni: i numeri ci aiutano a capire i polinomi, e i polinomi spiegano le regole dell'aritmetica.

## Moltiplicare numeri significa moltiplicare polinomi

Moltiplichiamo $12 \cdot 13$ come polinomi. I numeri sono i valori in $x = 10$ di $x + 2$ e $x + 3$, e
$$ (x + 2)(x + 3) = x^2 + 5x + 6. $$
In $x = 10$ si ottiene $100 + 50 + 6 = 156$, e infatti $12 \cdot 13 = 156$. La @fig:poly-blocks mostra lo stesso prodotto come area. Con $x = 10$ il modello dell'area della Sezione 4 è un rettangolo di 12 per 13 quadratini, formato da un quadrato di 100, cinque strisce di 10 e sei quadratini.

::: figure fig:poly-blocks {fig=s15-poly-blocks width=0.7}
Il modello dell'area per $(x + 2)(x + 3)$ disegnato con $x = 10$: un rettangolo di 12 per 13 quadratini. Si suddivide in un quadrato di $10 \cdot 10 = 100$ (ombreggiato), $3 + 2 = 5$ strisce di 10 e $2 \cdot 3 = 6$ quadratini. Quindi $12 \cdot 13 = 100 + 50 + 6 = 156$, il valore di $x^2 + 5x + 6$ in 10.
:::

Perché funziona? Il valore di un prodotto è il prodotto dei valori. Su questo si basano tutte le verifiche di questa sezione, quindi lo enunciamo e lo dimostriamo.

::: proposition prop:poly-value-product (Il valore di un prodotto)
Siano $p$ e $q$ due polinomi e sia $r$ un numero. Allora il valore di $p + q$ in $r$ è $p(r) + q(r)$, e il valore di $pq$ in $r$ è $p(r)\,q(r)$.
:::

::: proof
Un polinomio e la sua forma normale hanno lo stesso valore in $r$, poiché si passa dall'uno all'altro con le regole dei numeri. Quindi possiamo calcolare $p + q$ e $pq$ in qualsiasi forma.

Per la somma: sostituisci $r$ a $x$ nella somma di tutti i termini di $p$ e $q$. I termini di $p$ danno $p(r)$ e i termini di $q$ danno $q(r)$. Quindi il valore di $p + q$ in $r$ è $p(r) + q(r)$.

Per il prodotto: per la proprietà distributiva, $p(r)\,q(r)$ è la somma dei prodotti di ogni termine di $p$ in $r$ per ogni termine di $q$ in $r$. Questi sono i valori in $r$ delle caselle della griglia per $pq$. La somma delle caselle è $pq$. Quindi il valore di $pq$ in $r$ è $p(r)\,q(r)$.
:::

## Il riporto

Il prodotto $23 \cdot 47$ presenta un passaggio nuovo. I polinomi sono $2x + 3$ e $4x + 7$, e
$$ (2x + 3)(4x + 7) = 8x^2 + 14x + 12x + 21 = 8x^2 + 26x + 21. $$
In $x = 10$ il valore è $800 + 260 + 21 = 1081$. Ma i coefficienti 26 e 21 non sono cifre. Per ottenere le cifre, si *riporta*: $21 = 2 \cdot 10 + 1$, quindi 2 decine passano alla posizione successiva. La @fig:poly-check mostra i passaggi.

::: figure fig:poly-check {fig=s15-poly-check width=0.9}
Dal prodotto dei polinomi alle cifre di $23 \cdot 47$. Ogni riga elenca i coefficienti di $x^3$, $x^2$, $x$ e 1. La prima riga è $8x^2 + 26x + 21$. Ogni freccia trasporta le decine da una posizione a quella successiva a sinistra. L'ultima riga contiene solo cifre: $1081$.
:::

In simboli, con $x = 10$:
$$ 8x^2 + 26x + 21 = 8x^2 + 28x + 1 = 10x^2 + 8x + 1 = x^3 + 0x^2 + 8x + 1. $$
Quindi $23 \cdot 47 = 1081$. Ogni passaggio usa $x = 10$, quindi queste uguaglianze valgono solo in $x = 10$, non per ogni $x$.

Quindi la moltiplicazione in colonna della scuola è una moltiplicazione tra polinomi, seguita dai riporti. I polinomi non hanno bisogno di riporti, perché un coefficiente può essere qualsiasi numero.

::: example ex:poly-carry
Calcola $34 \cdot 56$ come polinomi. Abbiamo $(3x + 4)(5x + 6) = 15x^2 + 18x + 20x + 24 = 15x^2 + 38x + 24$. Riporta dalle unità: $24 = 2 \cdot 10 + 4$, quindi si ottiene $15x^2 + 40x + 4$. Riporta dalle decine: $40 = 4 \cdot 10$, quindi si ottiene $19x^2 + 0x + 4$. Riporta dalle centinaia: $19 = 1 \cdot 10 + 9$. Il risultato è $x^3 + 9x^2 + 0x + 4$, e $34 \cdot 56 = 1904$.
:::

## Verificare uno sviluppo con i valori

La @prop:poly-value-product dà un modo rapido per controllare uno sviluppo. Se due polinomi sono uguali, allora hanno lo stesso valore per ogni numero. Quindi possiamo scegliere un numero, calcolare entrambi i membri e confrontarli. Il numero 1 è la scelta più facile, perché il valore in 1 è la somma dei coefficienti:
$$ p(1) = a_n + a_{n-1} + \cdots + a_1 + a_0. $$
Il numero $-1$ è una buona seconda scelta: $p(-1) = a_0 - a_1 + a_2 - a_3 + \cdots$, la somma dei coefficienti con segni alterni.

::: example ex:poly-check-values
È vero che $(2x - 1)(x^2 + 3x - 2) = 2x^3 + 5x^2 - 7x + 2$?

In $x = 1$: il membro di sinistra è $1 \cdot 2 = 2$, e il membro di destra è $2 + 5 - 7 + 2 = 2$. I due membri coincidono.

In $x = -1$: il membro di sinistra è $(-3)(-4) = 12$, e il membro di destra è $-2 + 5 + 7 + 2 = 12$. I due membri coincidono.

In $x = 2$: il membro di sinistra è $3 \cdot 8 = 24$, e il membro di destra è $16 + 20 - 14 + 2 = 24$. I due membri coincidono ancora. Lo sviluppo è corretto, come mostra una griglia.
:::

::: pitfall pit:poly-one-value
Una verifica con i valori può mostrare che uno sviluppo è sbagliato. Non può dimostrare che uno sviluppo è giusto. L'affermazione sbagliata $(x + 1)^2 = x^2 + 1$ supera il test in $x = 0$: entrambi i membri valgono 1. L'affermazione sbagliata $x^2 = x$ supera i test in $x = 0$ e in $x = 1$. Quindi una verifica riuscita rende meno probabile un errore, ma per una dimostrazione serve lo sviluppo completo. Nel Capitolo 6 vedremo che due polinomi di secondo grado diversi coincidono al massimo in due numeri. Quindi se due polinomi di grado al massimo 2 coincidono in tre numeri, sono uguali.
:::

## Perché il criterio di divisibilità per 9 funziona

Un criterio di divisibilità ben noto dice: un numero intero è divisibile per 9 esattamente quando la somma delle sue cifre è divisibile per 9. Per esempio 3572 ha somma delle cifre $3 + 5 + 7 + 2 = 17$, che non è divisibile per 9, quindi 3572 non è divisibile per 9. I polinomi danno una dimostrazione breve.

::: proposition prop:poly-nine (Un numero e la somma delle sue cifre)
Sia $N$ un numero intero con somma delle cifre $s$. Allora $N - s$ è divisibile per 9. Quindi $N$ e $s$ lasciano lo stesso resto quando si dividono per 9.
:::

::: proof
Siano $a_n, \ldots, a_1, a_0$ le cifre di $N$, e sia $p(x) = a_nx^n + \cdots + a_1x + a_0$. Allora $N = p(10)$ e $s = p(1)$. Sottraiamo termine a termine:
$$ N - s = a_n\left(10^n - 1\right) + \cdots + a_2\left(10^2 - 1\right) + a_1\left(10 - 1\right). $$
Ogni numero $10^k - 1$ si scrive con $k$ nove, $99\ldots9$, quindi è 9 volte il numero $11\ldots1$ con $k$ uno. Quindi ogni termine è divisibile per 9, e la loro somma $N - s$ è divisibile per 9.
:::

Per 3572 si ottiene $3572 - 17 = 3555 = 9 \cdot 395$. Poiché 17 lascia resto 8, anche 3572 lascia resto 8 quando lo si divide per 9.

La proposizione dà un antico controllo di una moltiplicazione, chiamato *prova del nove*. Sostituisci ogni numero con il resto della divisione per 9 della somma delle sue cifre, e moltiplica i resti. Per $23 \cdot 47 = 1081$: i resti sono 5 per 23 e 2 per 47, e $5 \cdot 2 = 10$ lascia resto 1. Il prodotto 1081 ha somma delle cifre 10, che lascia resto 1. La verifica riesce. Come ogni verifica con i valori, può trovare un errore, ma non può dimostrare un risultato: il prodotto sbagliato 1018 ha la stessa somma delle cifre e supera la prova.

::: check chk:poly-place-value
1. Quale polinomio, che ha come coefficienti delle cifre, ha valore 4027 in $x = 10$?
2. Calcola $(x + 4)(x + 5)$ e usalo per trovare $14 \cdot 15$.
3. Verifica $(x - 2)(x^2 + 2x + 4) = x^3 - 8$ in $x = 1$ e in $x = -1$.
4. Quale resto lascia 123456 quando si divide per 9?
:::
