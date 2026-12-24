---
title: "Valore assoluto e funzioni definite a tratti"
source: content/S17-functions-and-graphs/04-absolute-value-functions/index.md
source_hash: "6d966454"
translator: agent
reviewed_by: ""
---

I grafici dei Capitoli 1-3 sono curve lisce, senza spigoli e senza interruzioni. Molte regole della vita quotidiana danno grafici di un altro tipo. La distanza da un punto $x$ al punto 3 sulla retta dei numeri è $|x - 3|$. Il suo grafico ha uno spigolo vivo in $x = 3$. La tariffa del taxi dell'@ex:dom-fare cresce a gradini: ogni chilometro iniziato aggiunge 2. La @fig:abs-opening mostra entrambi i grafici.

::: figure fig:abs-opening {fig=s17-abs-opening width=1}
(a) La distanza $y = |x - 3|$ da $x$ a 3, con uno spigolo in $(3, 0)$. (b) La tariffa del taxi per una corsa di $d$ km, con un gradino a ogni chilometro intero.
:::

Entrambe le funzioni sono definite a tratti: una formula su una parte del dominio e un'altra formula su un'altra parte. In questo capitolo impariamo a leggere, scrivere e disegnare queste funzioni. Il valore assoluto è il primo esempio, perché $|x|$ vale $x$ da una parte di 0 e $-x$ dall'altra.

Cominciamo dal valore assoluto come distanza e ne dimostriamo le regole, tra cui la disuguaglianza triangolare. Poi disegniamo i grafici di $|x|$ e delle sue copie traslate, e risolviamo equazioni e disequazioni con valori assoluti. Alla fine studiamo le funzioni definite a tratti in generale, e la funzione parte intera, che esprime la tariffa del taxi con una sola formula.

::: note {for=teachers}
La Sezione 1 richiama il valore assoluto di S10 come distanza, dimostra $|ab| = |a||b|$ con la radice di un quadrato da S15, e dimostra la disuguaglianza triangolare con i quadrati. La Sezione 2 disegna $a|x - h| + k$ con le traslazioni del Capitolo 2 e le pieghe $|f(x)|$ e $f(|x|)$. La Sezione 3 suddivide equazioni e disequazioni in casi e insiste sulla verifica di ogni caso. La Sezione 4 definisce le funzioni definite a tratti, scrive somme di valori assoluti a tratti e dà le formule per il massimo e per il minimo. La Sezione 5 definisce la funzione parte intera e dimostra le sue due regole di calcolo. Le dimostrazioni sono brevi; il rischio sta nei casi, quindi chiedi sempre il dominio di ogni caso.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. leggere $|a - b|$ come la distanza tra $a$ e $b$, e usare le regole $|ab| = |a||b|$ e $|a + b| \le |a| + |b|$;
2. disegnare il grafico di $y = a|x - h| + k$, di $y = |f(x)|$ e di $y = f(|x|)$;
3. risolvere equazioni e disequazioni con valori assoluti per casi e per distanze, e verificare ogni caso;
4. leggere, valutare e disegnare una funzione definita a tratti, e scrivere una somma di valori assoluti a tratti;
5. calcolare con la funzione parte intera e disegnare funzioni a gradini.

## Che cosa ti serve

Da S10 ti serve il valore assoluto come distanza (@def:opp-absolute-value) e le sue regole (@prop:opp-abs-rules). Da S15 ti serve $\sqrt{a^2} = |a|$ (@prop:surd-sqrt-square). Da S11 ti servono le trasformazioni di una disequazione (@prop:ine-moves). Dal Capitolo 2 ti serve il teorema sulle trasformazioni combinate (@thm:tr-combined), e dal Capitolo 3 le funzioni pari (@def:eo-even).
