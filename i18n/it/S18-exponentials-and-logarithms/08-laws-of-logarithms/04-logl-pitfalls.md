---
title: Gli errori da evitare e come evitarli
source: content/S18-exponentials-and-logarithms/08-laws-of-logarithms/04-logl-pitfalls.md
source_hash: "2dcdb519"
translator: agent
reviewed_by: ""
---

Le proprietà dei logaritmi sono brevi e somigliano alle proprietà delle altre operazioni. Per questo è facile inventare regole false. Ogni regola falsa qui sotto ha un controesempio, e la maggior parte dei controesempi usa il logaritmo decimale, perché i suoi valori per 1, 10 e 100 sono 0, 1 e 2.

## Il logaritmo di una somma

::: pitfall pit:logl-sum
«$\log(a + b) = \log a + \log b$.» Falso. Per $a = b = 10$, il membro di sinistra è $\log 20 \approx 1.301$, mentre il membro di destra è $1 + 1 = 2$. La proprietà del prodotto riguarda $\log(ab)$, non $\log(a + b)$.
:::

Il logaritmo trasforma i prodotti in somme. Non ha alcuna proprietà per le somme. Il numero $\log(a + b)$ non è un'espressione semplice in $\log a$ e $\log b$. Ma una somma a volte può diventare un prodotto: $\log(a + b) = \log a + \log\left(1 + \frac{b}{a}\right)$, perché $a + b = a\left(1 + \frac{b}{a}\right)$.

La proprietà falsa e quella vera danno lo stesso numero solo quando $a + b = ab$. La @fig:logl-sum confronta $\log(x + 2)$ con $\log x + \log 2 = \log(2x)$. I due grafici si incontrano in un punto, $x = 2$, dove $2 + 2 = 2 \cdot 2$.

::: figure fig:logl-sum {fig=s18-logl-sum width=0.75}
I grafici di $y = \log(x + 2)$ e $y = \log x + \log 2$. Si incontrano solo in $x = 2$. A sinistra di questo punto la regola falsa dà un valore troppo piccolo, a destra un valore troppo grande.
:::

Un errore correlato scrive $\log(ab) = \log a \cdot \log b$. Per $a = b = 10$ il membro di sinistra è 2 e quello di destra è 1. Il logaritmo di un prodotto è una somma, mai un prodotto.

## Il quadrato di un logaritmo

Le espressioni $(\log x)^2$ e $\log(x^2)$ sono diverse. La prima eleva al quadrato il logaritmo. La seconda prende il logaritmo di un quadrato, e la proprietà della potenza dà $\log(x^2) = 2 \log x$ per $x > 0$. Molti libri scrivono $\log^2 x$ per $(\log x)^2$. Noi non usiamo questa notazione, perché si presta a essere fraintesa.

::: pitfall pit:logl-square
«$(\log x)^2 = 2 \log x$.» In generale è falso. Per $x = 1000$, $(\log x)^2 = 9$ e $2 \log x = 6$.
:::

Le due espressioni coincidono quando $t = \log x$ soddisfa $t^2 = 2t$, cioè quando $t = 0$ o $t = 2$. Cioè $x = 1$ o $x = 100$. Tra questi due numeri, $(\log x)^2 < 2\log x$. Fuori da questo intervallo, $(\log x)^2 > 2\log x$. La @fig:logl-square mostra i due grafici.

::: figure fig:logl-square {fig=s18-logl-square width=0.85}
I grafici di $y = (\log x)^2$ e $y = \log(x^2) = 2 \log x$, vicino a $x = 1$ (a sinistra) e fino a $x = 400$ (a destra). Si incontrano in $x = 1$ e in $x = 100$. Il quadrato di un logaritmo non è mai negativo, mentre $2\log x < 0$ per $x < 1$.
:::

## Il quoziente di due logaritmi

::: pitfall pit:logl-quotient
«$\frac{\log a}{\log b} = \log \frac{a}{b}$» e «$\frac{\log a}{\log b} = \log a - \log b$.» Entrambe sono false. Per $a = 100$ e $b = 10$, $\frac{\log a}{\log b} = \frac21 = 2$, ma $\log \frac{a}{b} = \log 10 = 1$.
:::

Il quoziente $\frac{\log a}{\log b}$ ha un significato, ma diverso: per il cambiamento di base, è $\log_b a$. Quindi $\frac{\log 100}{\log 10} = \log_{10} 100 = 2$, e $\frac{\log 8}{\log 2} = \log_2 8 = 3$. Allo stesso modo, non si può semplificare un quoziente di logaritmi: $\frac{\log 8}{\log 2}$ è 3, non 4.

| Espressione | Uguale a | Motivo |
|:--|:--|:--|
| $\log(ab)$ | $\log a + \log b$ | proprietà del prodotto |
| $\log \frac{a}{b}$ | $\log a - \log b$ | proprietà del quoziente |
| $\log a^r$ | $r \log a$ | proprietà della potenza |
| $\frac{\log a}{\log b}$ | $\log_b a$ | cambiamento di base |
| $\log(a + b)$, $(\log a)^2$ | nessuna forma semplice | nessuna proprietà |

## Segni e domini

Le proprietà valgono per numeri positivi. Se dimentichiamo questa condizione, possiamo arrivare a conclusioni sbagliate. L'espressione $\log(x^2)$ è definita per ogni $x \ne 0$, ma $2 \log x$ è definita solo per $x > 0$.

::: proposition prop:logl-abs (Il logaritmo di un quadrato)
Per ogni numero reale $x \ne 0$ e ogni base $b$, $\log_b(x^2) = 2 \log_b |x|$.
:::

::: proof
Poiché $x^2 = |x|^2$ e $|x| > 0$, la proprietà della potenza dà $\log_b(x^2) = \log_b |x|^2 = 2 \log_b |x|$.
:::

La @fig:logl-abs mostra la differenza. Il grafico di $y = \log(x^2)$ ha due rami, uno per parte rispetto all'asse $y$, ed è simmetrico rispetto all'asse $y$. Il grafico di $y = 2 \log x$ è solo il ramo destro.

::: figure fig:logl-abs {fig=s18-logl-abs width=0.75}
Il grafico di $y = \log(x^2)$ ha due rami, per $x < 0$ e per $x > 0$. Il grafico di $y = 2\log x$ (linea spessa) è solo il ramo destro. Le due funzioni coincidono per $x > 0$ e in nessun altro punto.
:::

La stessa attenzione vale quando combiniamo logaritmi. Per $x > 3$, $\log x + \log(x - 3) = \log\left(x(x - 3)\right)$. Il membro di destra è definito anche per $x < 0$, dove quello di sinistra non lo è. Quindi l'equazione $\log x + \log(x - 3) = 1$ e l'equazione $\log\left(x(x-3)\right) = 1$ non hanno le stesse soluzioni. La seconda equazione dà $x^2 - 3x - 10 = 0$, quindi $x = 5$ o $x = -2$. Solo $x = 5$ risolve la prima equazione. Il Capitolo 9 risolve equazioni come queste, e controlla sempre il dominio alla fine.

::: check chk:logl-pitfalls
1. È vero che $\log 2 + \log 3 = \log 5$? Scrivi il membro di destra corretto.
2. Calcola $(\log 0.01)^2$ e $\log(0.01^2)$.
3. Calcola $\frac{\log 81}{\log 3}$ e $\log \frac{81}{3}$ con tre decimali. Quale dei due è un numero intero, e perché?
4. Per quali valori di $x$ è vera l'uguaglianza $\log(x^2) = 2 \log x$?
:::
