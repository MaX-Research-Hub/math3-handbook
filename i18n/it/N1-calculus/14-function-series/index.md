---
title: Successioni e serie di funzioni
source: content/N1-calculus/14-function-series/index.md
source_hash: "754cea1c"
translator: agent
reviewed_by: ""
---

Nel Capitolo 4 abbiamo sommato infiniti numeri. In questo capitolo sommiamo infinite funzioni. Il primo esempio è la serie geometrica: per ogni $x$ con $|x| < 1$,
$$ 1 + x + x^2 + x^3 + \cdots = \frac{1}{1 - x} , $$
quindi una somma di polinomi dà una nuova funzione. Il Capitolo 15 costruisce le serie di potenze a partire da questa idea, e il Capitolo 16 definisce $\exp$, $\sin$ e $\cos$ come tali somme. Prima dobbiamo sapere quali proprietà dei termini si trasferiscono alla somma. La risposta non è «tutte». La @fig:fs-xn-pointwise mostra le potenze $x^n$ su $[0, 1]$. Ciascuna di esse è continua, e in ogni punto hanno un limite, ma la funzione limite presenta un salto in $x = 1$.

::: figure fig:fs-xn-pointwise {fig=n1-xn-pointwise width=0.8}
I grafici di $x^n$ su $[0, 1]$ per $n = 1, 2, 4, 8, 32$. Per ogni $x < 1$ i valori tendono a 0; in $x = 1$ valgono tutti 1. La funzione limite è 0 su $[0, 1)$ e 1 in 1 (la linea grigia spessa e il punto pieno). Più $n$ è grande, più il grafico resta vicino a 0 prima di salire a 1.
:::

Il capitolo precisa dapprima in due modi che «una successione di funzioni converge». La convergenza puntuale considera un punto alla volta, e perde continuità, integrali e derivate. La convergenza uniforme richiede un unico $N$ che vada bene in tutti i punti insieme, e conserva continuità e integrali. Le derivate richiedono la convergenza uniforme delle derivate. Il criterio M di Weierstrass dà la convergenza uniforme di una serie di funzioni a partire da una serie di numeri. Con esso costruiamo una funzione continua che non ha derivata in nessun punto. L'ultima sezione dimostra che ogni funzione continua su $[a, b]$ è limite uniforme di polinomi, con i polinomi di Bernstein e un algoritmo che li calcola.

## Obiettivi

Dopo questo capitolo saprai:

- trovare il limite puntuale di una successione di funzioni e stabilire con la norma uniforme $\lVert f_n - f \rVert_D$ se la convergenza è uniforme: con una stima, oppure con punti che restano lontani dal limite;
- dimostrare che un limite uniforme di funzioni continue è continuo, e usare il teorema di Dini per ottenere la convergenza uniforme dalla convergenza monotona;
- scambiare un limite con un integrale, e un limite con una derivata, nelle condizioni dei teoremi, e dare controesempi quando le condizioni non valgono;
- dimostrare la convergenza uniforme di una serie di funzioni con il criterio M di Weierstrass, con una stima dell'errore di una somma parziale;
- spiegare perché la funzione di Takagi è continua e non ha derivata in nessun punto;
- calcolare i polinomi di Bernstein con l'algoritmo di de Casteljau e dimostrare con essi il teorema di approssimazione di Weierstrass.

## Prerequisiti

Servono i limiti di successione (@def:sequence-limit), il fatto che i limiti conservano le disuguaglianze non strette (@prop:limit-preserves-le), le successioni di Cauchy e il criterio di Cauchy (@thm:cauchy-criterion), e il teorema di Bolzano-Weierstrass (@thm:bolzano-weierstrass), tutti del Capitolo 2 e del Capitolo 3. Dal Capitolo 4 servono le serie di numeri (@def:series-converges), la serie geometrica (@prop:ser-geometric), il criterio del confronto (@thm:comparison-test) e il criterio di Cauchy per le serie (@prop:ser-cauchy). Dai Capitoli 5 e 6 servono la continuità (@def:continuous-at, @cor:cont-sequential), il teorema di Weierstrass (@thm:extreme-value) e la continuità uniforme (@def:uniformly-continuous, @thm:heine-cantor). La @sec:fs-integrals-derivatives usa la derivata (@def:derivative) del Capitolo 7, l'integrale di Riemann (@def:riemann-integral) del Capitolo 10 e il teorema fondamentale del calcolo (@thm:ftc-first, @thm:ftc-second) del Capitolo 11. Le funzioni $\sin$ e $\cos$ compaiono solo negli esempi; il Capitolo 16 le definisce.
