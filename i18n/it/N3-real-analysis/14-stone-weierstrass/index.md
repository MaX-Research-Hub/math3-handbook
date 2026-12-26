---
title: Il teorema di Stone-Weierstrass
source: content/N3-real-analysis/14-stone-weierstrass/index.md
source_hash: "03bf97c3"
translator: agent
reviewed_by: ""
---

Quali funzioni continue possono essere approssimate da polinomi, e su quali spazi? Weierstrass dimostrò nel 1885 che i polinomi approssimano uniformemente ogni funzione continua su $[a, b]$. N1 ha dato una dimostrazione con i polinomi di Bernstein. Henri Lebesgue notò nel 1898 che una sola funzione racchiude tutta la difficoltà: il valore assoluto $|x|$ su $[-1, 1]$. Una funzione continua su $[a, b]$ è vicina a una spezzata, e una spezzata è una somma di una funzione lineare e di multipli di $|x - c|$. La @fig:sw-opening mostra polinomi in $x^2$ che si avvicinano a $|x|$. Provengono dall'iterazione per $\sqrt t$ in N1.

::: figure fig:sw-opening {fig=n3-sw-opening width=0.85}
La funzione $|x|$ su $[-1, 1]$ (in grigio) e i polinomi $p_n(x^2)$ per $n = 1$, $2$ e $3$, di gradi $2$, $4$ e $8$. Qui $p_n$ sono i polinomi di N1 che tendono a $\sqrt t$ su $[0, 1]$. Gli errori massimi sono $0.5$, $0.2590$ e $0.1761$, in $x = \pm 1$, $x = \pm 0.539$ e $x = \pm 0.376$.
:::

Nel 1937 Marshall Stone trasformò questa idea in un teorema valido per ogni spazio metrico compatto $K$. Un insieme di funzioni continue su $K$ chiuso rispetto a somme, prodotti e multipli scalari è denso in $C(K)$ purché separi i punti e non si annulli in alcun punto. La dimostrazione usa $|x|$ per costruire massimi e minimi di funzioni, e la compattezza perché ne basti un numero finito.

L'ultima parte del capitolo pone una domanda più precisa. Per un grado $n$ fissato, quale polinomio è più vicino a $f$? Chebyshev rispose nel 1854: l'errore del polinomio migliore assume il suo valore massimo in valore assoluto $n + 2$ volte, con segni alterni. Questo porta ai polinomi di Chebyshev e all'algoritmo di scambio di Remez, che calcola l'approssimazione migliore. Il capitolo si chiude con uno sguardo indietro al libro.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare il teorema di Weierstrass con i nuclei di Landau, e confrontare questa dimostrazione con quella di Bernstein in N1;
- stabilire se un'algebra di funzioni separa i punti e non si annulla in alcun punto;
- dimostrare che la chiusura di un'algebra di funzioni è un reticolo, con i polinomi che tendono a $\sqrt t$;
- dimostrare il teorema di Stone-Weierstrass, nella sua forma reale e nella sua forma complessa, e applicarlo ai polinomi in più variabili e ai polinomi trigonometrici;
- dimostrare che $C(K)$ è separabile per uno spazio metrico compatto $K$;
- caratterizzare la migliore approssimazione uniforme di un dato grado tramite l'equioscillazione, e calcolarla con l'algoritmo di Remez.

## Prerequisiti

Da N1 servono i polinomi di Bernstein e il teorema di Weierstrass (@def:bernstein-polynomial, @thm:weierstrass-approximation), l'iterazione per $\sqrt t$ con la sua stima dell'errore (@eq:fs-sqrt-iteration, @exr:fs-sqrt-bound), la disuguaglianza di Bernoulli (@ex:mvt-bernoulli) e il teorema dei valori intermedi (@thm:intermediate-value). Da questo libro servono gli spazi metrici compatti e le loro conseguenze (@thm:mcont-extreme-value, @thm:mcont-heine-cantor, @prop:cpt-separable, @prop:cpt-product-two). Servono inoltre lo spazio di Banach $C(K)$ (@thm:nsp-ck-banach), il teorema di Dini (@prop:fs-dini, @prop:nsp-dini) e la compattezza degli insiemi chiusi e limitati in dimensione finita (@cor:nsp-finite-dim). La @sec:sw-complex usa i numeri complessi e la formula $e^{i\theta} = \cos\theta + i \sin\theta$.
