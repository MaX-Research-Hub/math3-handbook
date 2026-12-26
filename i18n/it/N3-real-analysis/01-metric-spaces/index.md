---
title: 'Distanze: gli spazi metrici a partire dagli esempi'
source: content/N3-real-analysis/01-metric-spaces/index.md
source_hash: "3f9b5475"
translator: agent
reviewed_by: ""
---

Un robot che fa consegne in una città a isolati quadrati si muove lungo le strade. Per il robot, la distanza da un angolo all'altro è il numero di isolati che deve percorrere, non la lunghezza del segmento rettilineo che li unisce. Un correttore ortografico confronta la parola «metric» con «matrix» e chiede quante lettere bisogna cambiare. Un teorico dei numeri dice che due interi sono vicini quando la loro differenza è divisibile per una potenza elevata di 2. Ognuno di questi è un modo di misurare quanto due oggetti sono lontani. Questi modi hanno in comune poche regole, e quelle regole bastano per definire limiti, continuità e gran parte dell'analisi di N1.

::: figure fig:ms-opening {fig=n3-ms-opening width=0.75}
I punti del piano a distanza al più 1 dall'origine, per tre modi di misurare la distanza da $(x, y)$ a $(0, 0)$. I modi sono la somma $|x| + |y|$ (il quadrato poggiato su un vertice, $d_1$), la lunghezza $\sqrt{x^2 + y^2}$ (il disco, $d_2$) e il massimo $\max(|x|, |y|)$ (il quadrato, $d_\infty$). Il punto $q = (0.6, 0.6)$ è a distanza 1 dall'origine nel secondo e nel terzo modo, ma non nel primo.
:::

Quindi la domanda «quali punti sono vicini a questo?» non ha una risposta unica. Dipende dalla distanza che scegliamo, e la @fig:ms-opening mostra tre risposte per il piano. Questo capitolo raccoglie molte distanze, tra punti del piano, punti di una sfera, successioni, funzioni, parole e numeri razionali. Poi estrae le tre regole che tutte rispettano. Un insieme dotato di una funzione che rispetta queste regole è uno spazio metrico, e il resto del volume fa analisi negli spazi metrici.

## Obiettivi

Dopo questo capitolo saprai:

- verificare le tre regole di una metrica per una data funzione, e dimostrare la disuguaglianza triangolare con la disuguaglianza di Cauchy-Schwarz o con con una breve distinzione di casi;
- calcolare distanze nel piano con le distanze del taxi, euclidea e del massimo, negli spazi di successioni $\ell^1$, $\ell^2$ e $\ell^\infty$, e tra funzioni con la distanza uniforme e la distanza $L^1$;
- calcolare distanze di Hamming, distanze di modifica tramite una tabella, e valori assoluti $p$-adici di numeri razionali;
- usare la disuguaglianza ultrametrica, e dimostrare che due palle di uno spazio ultrametrico sono incapsulate o disgiunte;
- disegnare palle in diverse metriche, e calcolare diametri e la distanza da un punto a un insieme;
- riconoscere isometrie, e confrontare le metriche prodotto su $X \times Y$.

## Prerequisiti

Da N1 servono il valore assoluto e la disuguaglianza triangolare (@def:reals-absolute-value, @thm:reals-triangle, @prop:reals-abs-rules), l'estremo superiore e l'estremo inferiore (@def:reals-supremum, @def:reals-infimum), gli insiemi limitati di numeri (@def:reals-bounded), e i limiti di successioni (@def:sequence-limit). Servono anche le serie a termini non negativi e il criterio del confronto (@def:series-converges, @thm:comparison-test), la norma uniforme di una funzione limitata (@def:uniform-norm, @prop:fs-norm-rules), e l'integrale di una funzione continua con le sue proprietà (@thm:continuous-integrable, @thm:integral-properties, @prop:ri-positive-integral). Da F1 servono le funzioni e le funzioni iniettive (@def:function, @def:injective), il prodotto cartesiano (@def:cartesian-product), e i numeri primi con il teorema fondamentale dell'aritmetica (@def:prime, @thm:fundamental-theorem-arithmetic).
