---
title: "Risolvere equazioni esponenziali"
source: content/S18-exponentials-and-logarithms/09-exponential-equations/index.md
source_hash: "e83a6427"
translator: agent
reviewed_by: ""
---

Una coltura di batteri ha 3 mila cellule a mezzogiorno e il numero raddoppia ogni ora. Dopo $x$ ore ha $3 \cdot 2^x$ mila cellule. Quando raggiunge 50 mila? Dobbiamo risolvere l'equazione $3 \cdot 2^x = 50$. Dopo 4 ore ci sono 48 mila cellule, e dopo 5 ore 96 mila, quindi la risposta sta tra 4 e 5. Ma dove esattamente? E come la troviamo con una matita, una calcolatrice e la giustificazione di ogni passo?

::: figure fig:xeq-opening {fig=s18-xeq-opening width=0.8}
Il grafico di $y = 3 \cdot 2^x$ e la retta $y = 50$. Si incontrano in un punto, a $x = \log_2 \frac{50}{3} \approx 4.059$. I punti a $x = 4$ e $x = 5$ stanno rispettivamente sotto e sopra la retta.
:::

Un'equazione con l'incognita in un esponente è un'equazione esponenziale. In questo capitolo risolviamo tali equazioni in tre modi. Quando entrambi i membri sono potenze della stessa base, confrontiamo gli esponenti. Quando non lo sono, prendiamo i logaritmi. Quando l'equazione nasconde un'equazione di secondo grado, poniamo $u = b^x$. Poi passiamo alle equazioni con logaritmi, dove può comparire una radice spuria, e alle disequazioni, dove il verso può invertirsi.

::: note {for=teachers}
La @sec:xeq-same-base risolve equazioni con una sola base confrontando gli esponenti; serve solo che $b^x$ sia iniettiva. La @sec:xeq-take-logs dimostra che $a \cdot b^x = c$ ha esattamente una soluzione quando $\frac{c}{a} > 0$ e la dà come logaritmo; questo è il traguardo del volume, quindi dedicaci il tempo necessario. La @sec:xeq-quadratic sostituisce $u = b^x$ e scarta le radici $u \le 0$. La @sec:xeq-log-equations risolve equazioni con logaritmi e mostra perché le proprietà dei logaritmi possono introdurre radici spurie: chiedi agli studenti di scrivere prima il dominio e di verificare ogni risposta alla fine. La @sec:xeq-inequalities risolve disequazioni; l'errore più comune è dividere per un logaritmo negativo come $\log 0.8$ e mantenere il verso.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. risolvere un'equazione come $4^{x + 1} = 8^x$ scrivendo entrambi i membri come potenze della stessa base;
2. risolvere ogni equazione $a \cdot b^x = c$, dare la risposta esatta con un logaritmo e una risposta decimale, e dire quando non esiste soluzione;
3. risolvere equazioni come $4^x - 6 \cdot 2^x + 8 = 0$ con la sostituzione $u = 2^x$;
4. risolvere equazioni con logaritmi, determinarne il dominio e scartare le radici spurie;
5. risolvere disequazioni come $0.8^n < 0.01$, e invertire il verso quando la base è minore di 1.

## Che cosa ti serve

Dal Capitolo 4 servono la [[exp-function|funzione esponenziale]] e la sua forma: è iniettiva e assume ogni valore positivo esattamente una volta (@thm:expf-shape e @thm:expf-range). Dal Capitolo 7 serve il [[logarithm|logaritmo]] (@def:logd-log), e dal Capitolo 8 servono le [[laws-of-logarithms|proprietà dei logaritmi]] e il [[change-of-base|cambiamento di base]]. Da S15 serve la [[zero-product-property|legge di annullamento del prodotto]] e la [[quadratic-formula|formula risolutiva]]. Da S11 servono le [[equivalent-equations|equazioni equivalenti]] e le regole per le [[linear-inequality|disequazioni di primo grado]].
