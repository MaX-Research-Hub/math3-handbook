---
title: "Prodotti notevoli: $(a + b)^2$ e $(a + b)(a - b)$"
source: content/S15-polynomials-and-quadratic-equations/04-special-products/index.md
source_hash: "881cc889"
translator: agent
reviewed_by: ""
---

Riesci a calcolare $51^2$ e $49 \cdot 51$ a mente, in pochi secondi? Ecco un modo. Pensa a 51 come a $50 + 1$. Un quadrato di lato $50 + 1$ è formato da un quadrato di lato 50, un quadrato di lato 1 e due strisce di 50 per 1 (@fig:sp-opening). Quindi
$$ 51^2 = 2500 + 50 + 50 + 1 = 2601. $$
Per $49 \cdot 51$, pensa a $(50 - 1)(50 + 1)$. In questo capitolo dimostriamo che questo prodotto è $50^2 - 1^2 = 2499$.

::: figure fig:sp-opening {fig=s15-sp-opening width=0.55}
Un quadrato di lato $51 = 50 + 1$. Si suddivide in un quadrato di $50 \cdot 50 = 2500$, due strisce di $50 \cdot 1 = 50$ e un quadratino di $1 \cdot 1 = 1$. Quindi $51^2 = 2601$.
:::

Non sono trucchi: sono regole per il prodotto di due polinomi di una forma particolare. Le regole sono brevi, valgono per tutti i numeri e tornano in quasi tutte le pagine del resto di questo libro. Nel Capitolo 5 le leggiamo da destra a sinistra per scomporre i polinomi. Nel Capitolo 7 il quadrato di un binomio è la base del completamento del quadrato. Nel Capitolo 10 il fatto che un quadrato non è mai negativo ci permette di trovare valori massimi e minimi.

::: note {for=teachers}
Le cinque identità del capitolo sono i quadrati $(a \pm b)^2$, la differenza di due quadrati, i cubi $(a \pm b)^3$ e la somma e la differenza di due cubi. Ciascuna ha una dimostrazione per sviluppo e una figura con aree o volumi; le figure richiedono lunghezze positive, mentre l'algebra no, per questo diamo entrambe. L'errore tipico di tutto il libro è $(a + b)^2 = a^2 + b^2$ (@pit:sp-square-sum). Chiedi agli studenti di verificarlo con $a = b = 1$ e di disegnare il quadrato. La Sezione 4 dà la prima disuguaglianza del libro, $a^2 + b^2 \ge 2ab$, con il suo caso di uguaglianza; il Capitolo 10 la usa per problemi di massimo. Gli studenti che conoscono le identità a memoria ma non riescono a usarle con $a = 3x$ o $b = -\frac{1}{2}$ hanno bisogno degli esempi con una sostituzione.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. sviluppare subito $(a + b)^2$, $(a - b)^2$ e $(a + b)(a - b)$, e dimostrare queste regole con l'algebra e con una figura;
2. usare le regole con espressioni qualsiasi al posto di $a$ e $b$, come $3x$, $-y^2$ o $\sqrt{2}$;
3. sviluppare $(a + b)^3$ e $(a - b)^3$, e scrivere $a^3 + b^3$ e $a^3 - b^3$ come prodotti;
4. calcolare a mente prodotti e quadrati di numeri con le regole;
5. dimostrare un'identità, e dimostrare che $a^2 + b^2 \ge 2ab$, con uguaglianza esattamente quando $a = b$.

## Che cosa ti serve

Ti serve il prodotto tra polinomi del Capitolo 3: moltiplica ogni termine di un polinomio per ogni termine dell'altro e riduci i termini simili. Ti servono anche le [[laws-of-exponents|proprietà delle potenze]] del Capitolo 1, le regole sui radicali del Capitolo 2, l'area di un rettangolo e il volume di una scatola.
