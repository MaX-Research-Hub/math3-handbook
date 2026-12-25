---
title: Successioni e limiti
source: content/N1-calculus/02-sequences/index.md
source_hash: "e0e0c422"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 il metodo di bisezione ha prodotto gli intervalli $[1, 2]$, $[1, \tfrac32]$, $[\tfrac54, \tfrac32]$ e così via, e i loro estremi sinistri $1, 1, \tfrac54, \tfrac{11}{8}, \dots$ si avvicinano a $\sqrt{2}$. A scuola hai detto che questi numeri «tendono» a $\sqrt{2}$, oppure che «gli si avvicinano quanto si vuole». Questo capitolo trasforma quelle parole in una definizione che si può verificare. La @fig:seq-sequence-plot mostra le due rappresentazioni di una successione che useremo in tutto il capitolo.

::: figure fig:seq-sequence-plot {fig=n1-sequence-plot width=1}
La successione $a_n = 1 + (-1)^{n+1}/n$, cioè $2, \tfrac12, \tfrac43, \tfrac34, \tfrac65, \dots$, disegnata in due modi. (a) Sulla retta dei numeri i termini si affollano attorno a 1 da entrambe le parti, ma il loro ordine si perde. (b) Con i punti $(n, a_n)$ sopra l'asse degli indici l'ordine resta visibile, e i termini si avvicinano alla linea tratteggiata di quota 1.
:::

La definizione dice: per ogni tolleranza $\varepsilon > 0$, da un certo indice in poi, ogni termine si trova entro $\varepsilon$ dal limite. Contiene tre quantificatori, e gran parte del capitolo serve a imparare a leggerli e a usarli. Dimostriamo che un limite è unico, che una successione convergente è limitata, e che i limiti rispettano somme, prodotti, quozienti e disuguaglianze. Poi calcoliamo i limiti che nei capitoli successivi tornano più volte: $1/n$, $r^n$, $\sqrt[n]{c}$, $\sqrt[n]{n}$ e $n^k/r^n$. Il capitolo si conclude con successioni che crescono senza limite.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare a partire dalla definizione che una data successione tende a un dato limite, e trovare un indice $N$ per un dato $\varepsilon$;
- dimostrare che una successione non converge, negando la definizione;
- trovare limiti di somme, prodotti e quozienti con l'algebra dei limiti, e dire quando le regole non si applicano;
- usare il teorema del confronto e le proprietà d'ordine dei limiti;
- enunciare e dimostrare i limiti notevoli di $r^n$, $\sqrt[n]{c}$, $\sqrt[n]{n}$ e $n^k/r^n$;
- distinguere una successione che tende all'infinito da una che è soltanto non limitata.

## Prerequisiti

Ti serve il Capitolo 1: il valore assoluto e la disuguaglianza triangolare (@thm:reals-triangle), la proprietà archimedea e il suo corollario $1/n < \varepsilon$ per $n$ grande (@cor:reals-one-over-n), le radici $n$-esime (@thm:reals-nth-root). Da F1 ti servono i quantificatori e la loro negazione (F1, Capitolo 2), le successioni come funzioni sui numeri naturali (F1, Capitolo 5), e l'induzione con la disuguaglianza di Bernoulli e il teorema binomiale (F1, Capitolo 7).
