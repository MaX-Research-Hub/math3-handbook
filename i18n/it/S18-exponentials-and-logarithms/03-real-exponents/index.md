---
title: "Quanto vale 2 elevato a $\\sqrt{2}$? Esponenti reali"
source: content/S18-exponentials-and-logarithms/03-real-exponents/index.md
source_hash: "9293cd32"
translator: agent
reviewed_by: ""
---

Quanto vale $2^{\sqrt{2}}$? La potenza $2^3$ è $2 \cdot 2 \cdot 2$. La potenza $2^{1/2}$ è il numero il cui quadrato è 2, e $2^{3/2}$ è il suo cubo. Ma $\sqrt{2}$ non è un numero intero né una frazione, quindi nessuno di questi significati funziona. Non possiamo moltiplicare 2 per sé stesso «$\sqrt{2}$ volte».

Eppure la domanda ha una buona risposta. La @fig:rexp-opening mostra i punti $(r, 2^r)$ per molte frazioni $r$. Sembrano stare su una curva liscia, con un buco sopra ogni numero irrazionale come $\sqrt{2}$. In questo capitolo riempiamo i buchi. Stringiamo $2^{\sqrt{2}}$ tra potenze con esponente frazionario, sempre più da vicino, e dimostriamo che esiste esattamente un numero così catturato. Da quel momento $b^x$ ha un significato per ogni base $b > 0$ e ogni numero reale $x$, e le proprietà delle potenze continuano a valere.

::: figure fig:rexp-opening {fig=s18-rexp-opening width=0.9}
I punti $(r, 2^r)$ per le frazioni $r = \frac{p}{q}$ comprese tra 0 e 2 con $q \le 6$. Sopra $\sqrt{2}$ non c'è ancora nessun punto. I valori da entrambe le parti stringono l'altezza del punto mancante.
:::

::: note {for=teachers}
La Sezione 1 dimostra la regola d'ordine per gli esponenti razionali, $r < s \Rightarrow b^r < b^s$ per $b > 1$, a partire dalle proprietà del Capitolo 2. Tutto il resto si fonda su questa regola. La Sezione 2 definisce $b^x$ per $x$ reale mediante un confronto per limiti stretti, e dimostra che leampiezze del confronto tendono a 0. La completezza dei numeri reali è enunciata e data per buona; la parola «limite» non compare. La Sezione 3 dimostra le proprietà delle potenze con esponenti reali con la stessa morsa. Gli studenti più deboli possono leggere l'enunciato e gli esempi e saltare le dimostrazioni in una prima lettura. La Sezione 4 spiega perché le basi negative sono escluse, e la Sezione 5 confronta potenze senza calcolatrice.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. confrontare due potenze con la stessa base tramite gli esponenti, e due potenze con lo stesso esponente tramite le basi;
2. stringere una potenza come $2^{\sqrt{2}}$ o $3^{\pi}$ tra potenze con esponente razionale, con un numero qualsiasi di decimali;
3. spiegare che cosa significa $b^x$ per un esponente reale $x$, e che cosa aggiunge la completezza dei numeri reali;
4. usare le proprietà delle potenze con esponenti reali, come in $\left(2^{\sqrt{2}}\right)^{\sqrt{2}} = 4$;
5. dire perché la base di una potenza con esponente reale deve essere positiva.

## Che cosa ti serve

Da S15, Capitolo 1, servono le [[laws-of-exponents|proprietà delle potenze]] per esponenti interi e negativi (@thm:exp-laws-integers). Da S15, Capitolo 2, servono le radici quadrate e il fatto che $\sqrt{2}$ non è una frazione (@thm:surd-root2). Dal Capitolo 2 di questo libro servono le [[nth-root|radici n-esime]] e le potenze $b^{m/n}$ con un [[rational-exponent|esponente razionale]] per $b > 0$, con le loro proprietà. Da S17, Capitolo 6, servono le funzioni [[increasing-function|crescenti]] e [[decreasing-function|decrescenti]].
