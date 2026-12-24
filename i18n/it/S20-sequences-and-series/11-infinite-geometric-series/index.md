---
title: "Serie geometriche infinite"
source: content/S20-sequences-and-series/11-infinite-geometric-series/index.md
source_hash: "449cb752"
translator: agent
reviewed_by: ""
---

Nel Capitolo 10 Lan ha imparato che $0.999\ldots = 1$ (@pit:inf-reach). Ora disegna $0.9$, $0.99$ e $0.999$ su una retta dei numeri, poi osserva dieci volte più da vicino intorno a 1. La nuova figura è una copia della precedente. Perché succede, e quali altre somme infinite hanno figure che si ripetono in questo modo?

::: figure fig:igs-opening {fig=s20-igs-opening width=0.9}
(a) I numeri $0.9$, $0.99$ e $0.999$ su una retta dei numeri da $0.8$ a 1. (b) La parte da $0.98$ a 1, ingrandita dieci volte, con $0.99$, $0.999$ e $0.9999$. La striscia chiara su ogni linea è il suo ultimo decimo, e la striscia in (a) è la parte che (b) mostra. Ogni volta che si ingrandisce dieci volte, la figura è la stessa: lo scarto da 1 è un decimo dello scarto precedente.
:::

Nella @fig:igs-opening gli scarti da 1, cioè $0.1$, $0.01$, $0.001$, ..., formano una progressione geometrica con ragione $\frac{1}{10}$. Quindi la [[infinite-series|serie]] $\frac{9}{10} + \frac{9}{100} + \frac{9}{1000} + \dots$ ha termini che formano una progressione geometrica. In questo capitolo troviamo la somma di ogni serie di questo tipo quando la ragione è compresa tra $-1$ e 1. Poi usiamo queste somme per i numeri decimali, per le aree, per una palla che rimbalza all'infinito, per la medicina e per il denaro.

::: note {for=teachers}
Il Capitolo 10 ha dato il significato di una somma con un numero infinito di termini (@def:inf-sum) e ha trovato $\frac12 + \frac14 + \dots = 1$. Questo capitolo fa lo stesso per ogni serie geometrica. La @sec:igs-formula dimostra che $a + ar + ar^2 + \dots = \frac{a}{1 - r}$ per $|r| < 1$ con lo scarto $\frac{ar^n}{1 - r}$, e mostra che non esiste somma per $|r| \ge 1$. La @sec:igs-decimals trasforma ogni numero periodico in una frazione. La @sec:igs-pictures trova il tempo di ogni gara di Achille e calcola aree con Archimede. La @sec:igs-bounce somma i rimbalzi di una palla e le dosi di un medicinale. La @sec:igs-money trova il valore di pagamenti che non finiscono mai e chiude il libro. Due errori sono comuni: l'uso di $\frac{a}{1 - r}$ per $|r| \ge 1$, e la convinzione che una somma «non arrivi mai». Chiedi agli studenti di scrivere le somme parziali e lo scarto dalla somma presunta prima di credere a una somma.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. trovare la somma di una serie geometrica infinita con $|r| < 1$, e spiegare perché non esiste somma quando $|r| \ge 1$;
2. scrivere ogni numero periodico come frazione, e spiegare perché $0.\overline{9} = 1$;
3. usare le serie geometriche infinite per distanze, tempi e aree;
4. trovare il livello a cui tendono dosi ripetute di un medicinale;
5. trovare il valore attuale di un pagamento che continua all'infinito, e l'effetto totale di una catena di spese.

## Che cosa ti serve

Dal Capitolo 4 servono le [[geometric-sequence|progressioni geometriche]], con la [[common-ratio|ragione]] $r$, e il fatto che i termini diventano piccoli quando $|r| < 1$ (@thm:gsq-size). Dal Capitolo 5 serve la [[geometric-sum|somma]] $a + ar + \dots + ar^{n-1}$ (@thm:gsm-sum) e il [[present-value|valore attuale]]. Dal Capitolo 7 servono le [[recursive-rule|regole ricorsive]]. Dal Capitolo 10 servono le [[series-partial-sum|somme parziali]] di una serie, la [[sum-of-infinite-series|somma di una serie infinita]] (@def:inf-sum) e le [[divergent-infinite-series|serie divergenti]]. Da S6 servono i [[repeating-decimal|numeri periodici]], e da S18 la disuguaglianza di Bernoulli (@prop:dbl-bernoulli).
