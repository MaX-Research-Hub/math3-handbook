---
title: "Da $2^3$ a $2^0$ e $2^{-3}$: le proprietà delle potenze"
source: content/S15-polynomials-and-quadratic-equations/01-exponents/index.md
source_hash: "7754b46f"
translator: agent
reviewed_by: ""
---

Prendi un foglio di carta spesso 0.1 mm e piegalo a metà. Ora ha 2 strati. Piegalo di nuovo e ha 4 strati. Dopo 3 pieghe ha $2 \times 2 \times 2 = 8$ strati, e dopo 5 pieghe ne ha 32 (@fig:exp-opening). Ogni piega raddoppia lo spessore e dimezza l'area della faccia superiore. Scriviamo $2^5$ al posto di $2 \times 2 \times 2 \times 2 \times 2$, così dopo $n$ pieghe il foglio ha $2^n$ strati.

::: figure fig:exp-opening {fig=s15-exp-opening width=1}
Un foglio piegato più volte. (a) Il numero di strati dopo 0-5 pieghe: ogni barra è alta il doppio della barra precedente. (b) La faccia superiore del foglio piegato: ogni piega la dimezza. Dopo 3 pieghe è $\frac{1}{8}$ del foglio.
:::

Ora torniamo indietro. Apri il foglio una volta e il numero di strati si dimezza: da 8 a 4, poi a 2, poi a 1. Prima della prima piega c'è 1 strato. Quindi, se la regola «$2^n$ strati dopo $n$ pieghe» deve valere anche per $n = 0$, allora $2^0$ deve essere 1, non 0. L'area della faccia superiore segue la stessa regola nella direzione opposta. Dopo 3 pieghe è $\frac{1}{8}$ del foglio, quindi è naturale scrivere $\frac{1}{8}$ come $2^{-3}$.

In questo capitolo rendiamo precise queste idee. Cominciamo dalle potenze con esponente intero positivo e dimostriamo le loro proprietà. Poi scegliamo il significato di $a^0$ e $a^{-n}$ in modo che le stesse proprietà restino valide. Alla fine, le potenze di dieci ci danno un modo breve di scrivere i numeri molto grandi e quelli molto piccoli, vicini a 0.

::: note {for=teachers}
Il capitolo definisce $a^n$ per un numero intero $n \ge 1$ come prodotto di $n$ fattori, dimostra le cinque proprietà contando i fattori e poi definisce $a^0 = 1$ e $a^{-n} = \frac{1}{a^n}$. La Sezione 3 mostra che queste definizioni non sono arbitrarie: sono le uniche che mantengono la proprietà del prodotto (@thm:exp-laws-integers). La dimostrazione delle proprietà per tutti gli esponenti interi procede per casi ed è la prima dimostrazione lunga del volume. Gli studenti possono leggere i casi in classe e svilupparne due o tre. Gli errori tipici sono $-3^2 = 9$ (@pit:exp-minus-square), $2^3 \cdot 2^4 = 4^7$ (@pit:exp-multiply-bases), $(a + b)^2 = a^2 + b^2$ (@pit:exp-sum-power) e $2^{-3} = -8$ (@pit:exp-negative-sign). Il primo e il terzo tornano spesso nel resto del libro.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. leggere e calcolare potenze $a^n$, e distinguere la base dall'esponente;
2. determinare il segno di una potenza di un numero negativo, e distinguere $(-3)^2$ da $-3^2$;
3. enunciare e dimostrare le cinque proprietà delle potenze per esponenti interi positivi;
4. spiegare perché $a^0 = 1$ e $a^{-n} = \frac{1}{a^n}$ per $a \ne 0$, e usare le proprietà per tutti gli esponenti interi;
5. scrivere in notazione scientifica numeri grandi e numeri piccoli vicini a 0, e moltiplicarli e dividerli.

## Che cosa ti serve

Ti servono le regole dei segni: $(-a)(-b) = ab$ e $(-a)b = -ab$ (S10, Capitolo 5). Ti servono le frazioni e i loro prodotti e quozienti (S10, Capitolo 9), e l'ordine delle operazioni, con le potenze prima dei prodotti (S10, Capitolo 10). Le potenze con esponenti piccoli, come $2^3 = 8$ e $10^2 = 100$, le conosci già da S10, Capitolo 10. Usiamo anche le proprietà delle operazioni: le proprietà commutativa e associativa della moltiplicazione e la proprietà distributiva.
