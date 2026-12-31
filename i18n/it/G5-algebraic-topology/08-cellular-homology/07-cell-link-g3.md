---
title: "Collegamento: Gauss-Bonnet e Poincaré-Hopf"
source: content/G5-algebraic-topology/08-cellular-homology/07-cell-link-g3.md
source_hash: "5e03dffb"
translator: agent
reviewed_by: ""
---

G3 incontra la caratteristica di Eulero attraverso la curvatura e i campi vettoriali, su superfici differenziabili in $\mathbb{R}^3$. Questa sezione mette in relazione questi tre usi con il grado e la caratteristica di Eulero cellulare di questo capitolo. Il resto del volume non la usa.

## Curvatura e celle {#sec:cell-link-gauss-bonnet link=G3}

G3 definisce $\chi(\mathcal{T}) = V - E + F$ per una triangolazione differenziabile $\mathcal{T}$ di una superficie compatta $S$ (@def:ggb-euler-characteristic). Il @thm:ggb-gauss-bonnet dà $\iint_S K \, dA = 2 \pi \chi(\mathcal{T})$, e il @thm:ggb-chi-invariant conclude che $\chi(\mathcal{T})$ non dipende dalla triangolazione. I vertici, i lati aperti e i triangoli aperti di $\mathcal{T}$ sono le celle di una struttura CW su $S$, come mostra la sezione di collegamento del Capitolo 5. Quindi $\chi(\mathcal{T})$ è $\chi(S)$ nel senso della @def:cell-euler.

Il @thm:cell-euler-invariance completa quello che G3 lasciava aperto. Il numero $\chi(S)$ è la somma alternata dei numeri di Betti di $S$, quindi è lo stesso per superfici omeomorfe e perfino per superfici dello stesso tipo omotopico. Una superficie con $\chi(S) = 2 - 2 g$ soddisfa $\iint_S K \, dA = 2 \pi (2 - 2 g)$, qualunque sia la sua forma. Il Capitolo 5 ha raggiunto la stessa conclusione attraverso il gruppo fondamentale abelianizzato. Il ragionamento di qui funziona in ogni dimensione, dove non c'è un integrale di curvatura così semplice.

## Somme di indici e la palla pelosa {#sec:cell-link-poincare-hopf link=G3}

G3 definisce l'indice di uno zero isolato $\mathbf{p}$ di un campo vettoriale $\mathbf{w}$ come un numero di avvolgimento (@def:ggb-index). In una carta positiva, il campo dà un'applicazione $\mathbf{w}/|\mathbf{w}|$ da una piccola circonferenza attorno a $\mathbf{p}$ alla circonferenza unitaria. Il suo numero di avvolgimento è il grado di questa applicazione nel senso della @def:cell-degree, per l'osservazione su $n = 1$ nella @sec:cell-degree. Il teorema di Poincaré-Hopf (@thm:ggb-poincare-hopf) dice che la somma degli indici è $\chi(S)$.

Il campo della @fig:cell-hairy-ball ha uno zero, al polo nord, e la sua direzione compie due giri attorno a quel punto. Quindi il suo indice è $2 = \chi(S^2)$, come richiede il @thm:ggb-poincare-hopf. G3 deduce il teorema della palla pelosa (@thm:ggb-hairy-ball) per campi differenziabili su superfici con $\chi(S) \neq 0$. La @prop:cell-hairy-ball non richiede né differenziabilità né zeri isolati, ma copre solo le sfere. Per $S^2$ i due si incontrano: un campo con zeri isolati su $S^2$ ha somma degli indici pari a $2$, quindi ha uno zero.

Hopf dimostrò il teorema in ogni dimensione [@hopf1927]. Sia $M$ una varietà differenziabile compatta di dimensione $n$. L'indice di uno zero è il grado di $\mathbf{w}/|\mathbf{w}|$ su una piccola sfera $S^{n-1}$ attorno allo zero, e la somma degli indici di un campo è $\chi(M)$. L'@exr:cell-hopf1927 verifica il caso del campo di dipolo su $S^n$, con uno zero di indice $1 + (-1)^n = \chi(S^n)$.

## Indice di rotazione e applicazione di Gauss {#sec:cell-link-rotation link=G3}

L'indice di rotazione di una curva piana chiusa e regolare $\boldsymbol{\gamma}$ su $[a, b]$ (@def:gpc-rotation-index) è la variazione di una funzione angolo di $\boldsymbol{\gamma}'$, divisa per $2 \pi$. Per la @prop:gpc-winding-tangent è il numero di avvolgimento di $\boldsymbol{\gamma}'$ attorno a $\mathbf{0}$. Identifica $[a, b]$ con gli estremi incollati alla circonferenza. Allora l'indice di rotazione è il grado dell'applicazione $\boldsymbol{\gamma}' / |\boldsymbol{\gamma}'| \colon S^1 \to S^1$, per la @def:cell-degree e l'osservazione su $n = 1$. Il teorema delle tangenti girevoli (@thm:gpc-hopf) dice che questo grado è $\pm 1$ per una curva semplice. Una figura a otto ha grado $0$, ed è una curva chiusa la cui applicazione tangente è omotopa a una costante.

Con una dimensione in più, l'applicazione tangente diventa l'applicazione di Gauss $\mathbf{N} \colon S \to S^2$ di una superficie compatta orientata $S$ in $\mathbb{R}^3$. Hopf mostrò che il suo grado è $\chi(S)/2$ [@hopf1926]. Qui il grado è preso con i generatori di $H_2$ dati dagli orientamenti, come nella parte 2 della @def:cell-degree. In un punto dove $K \neq 0$ l'applicazione $\mathbf{N}$ è un diffeomorfismo locale, e il suo grado locale è il segno di $K$. Fuori da un insieme di misura nulla, i punti di $S^2$ hanno controimmagini finite, e il @lem:cell-local-sum li conta con questi segni. Integrando il conteggio su $S^2$ ottieni
$$ \iint_S K \, dA = 4 \pi \deg \mathbf{N} , $$
e il @thm:ggb-gauss-bonnet lo trasforma in $\deg \mathbf{N} = \chi(S)/2 = 1 - g$. La sfera rotonda ha $\deg \mathbf{N} = 1$, e un toro di rotazione ha $\deg \mathbf{N} = 0$: la sua metà esterna copre $S^2$ una volta con $K > 0$ e la sua metà interna una volta con $K < 0$. Il passaggio sulla misura niente è il teorema di Sard, che questo volume non dimostra [@milnor1965].
