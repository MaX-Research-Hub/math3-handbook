---
title: Note
source: content/N7-functional-analysis/06-lp-duals-reflexivity/notes.md
source_hash: "7294fc31"
translator: agent
reviewed_by: ""
---

## Storia

Frigyes Riesz introdusse gli spazi $L^p[a, b]$ nel 1910 e determinò i loro duali per $1 < p < \infty$ [@riesz1910]. Lavorò con l'integrale di Lebesgue su $[a, b]$, prima delle misure astratte e del teorema di Radon-Nikodym. Scrisse un funzionale tramite la funzione $F(x) = \varphi(\mathbf{1}_{[a, x]})$ e stimò le sue differenze, come nell'@exr:refl-riesz1910. La dimostrazione della Sezione 6.2 con il teorema di Radon-Nikodym arrivò dopo. Per $1 < p < \infty$ vale per ogni misura, σ-finita o no.

Eduard Helly risolse nel 1912 un problema dei momenti su $C[a, b]$: trovare un funzionale con valori dati su funzioni date e una stima della norma [@helly1912]. La sua condizione ha la forma della condizione 2 nel @lem:refl-helly, con i ruoli dello spazio e del suo duale scambiati. Hans Hahn affrontò la stessa questione negli spazi normati nel 1927 [@hahn1927]. Nello stesso articolo chiamò regolare uno spazio in cui l'immersione canonica è suriettiva: è lo spazio riflessivo di oggi. Il libro di Banach del 1932 dà i duali degli spazi classici [@banach1932].

James A. Clarkson introdusse gli spazi uniformemente convessi nel 1936 e dimostrò che $L^p$ è uniformemente convesso per $1 < p < \infty$ [@clarkson1936]. David Milman dimostrò nel 1938 che ogni spazio di Banach uniformemente convesso è regolare [@milman1938]. B. J. Pettis diede un'altra dimostrazione nel 1939, indipendentemente [@pettis1939]. La dimostrazione della Sezione 6.5 confronta un vettore del biduale con vettori di $X$ su un numero finito di funzionali, con il lemma di Helly.

Robert C. James costruì il suo spazio nel 1951 [@james1951]. Rispose così alla domanda se uno spazio isometrico al suo biduale deve essere riflessivo. Nel 1964 James dimostrò che uno spazio di Banach è riflessivo quando ogni funzionale limitato raggiunge la sua norma [@james1964]. Theophil H. Hildebrandt [@hildebrandt1934] e Grigorii Fichtenholz e Leonid Kantorovich [@fichtenholzkantorovich1934] descrissero nel 1934 il duale di uno spazio di funzioni limitate tramite funzioni d'insieme finitamente additive. Kôsaku Yosida ed Edwin Hewitt studiarono queste funzioni d'insieme per una misura generale nel 1952 [@yosidahewitt1952]. La formula per il modulo di convessità con vettori unitari si trova in [@goebelkirk1990].

## Dove porta

Il Capitolo 7 studia le topologie deboli. L'@eq:refl-helly-bidual dice che la palla unitaria di $X$ è densa nella palla unitaria di $X^{**}$ rispetto a una topologia più debole, ed è il teorema di Goldstine. Uno spazio di Banach è riflessivo esattamente quando la sua palla unitaria chiusa è compatta nella topologia debole. Quindi in uno spazio riflessivo ogni successione limitata ha una sottosuccessione che converge debolmente. Questo garantisce che i funzionali convessi hanno minimo e dà una seconda dimostrazione della @prop:refl-attain. Per esempio, un integrale come $\int_0^1 \big( |f'|^p + |f|^p \big)$ con una condizione al bordo ha minimo nello spazio $W^{1,p}$ dell'@ex:refl-sobolev quando $1 < p < \infty$. Per $p = 1$ lo stesso problema può non avere soluzione tra le funzioni assolutamente continue.

## Altri libri

[@folland1999, Sezione 6.2] determina i duali di $L^p$ tramite il teorema di Radon-Nikodym, come nella Sezione 6.2. [@brezis2011, Capitolo 3] studia gli spazi riflessivi e dimostra il teorema di Milman-Pettis con le topologie deboli. [@brezis2011, Capitolo 4] dimostra che $L^p$ è riflessivo per la convessità uniforme e poi ne determina il duale, nell'ordine opposto rispetto a questo capitolo. [@albiackalton2016] tratta in dettaglio lo spazio di James e il suo biduale.

In Mathlib [@mathlib2026], l'immersione canonica è `NormedSpace.inclusionInDoubleDual`, e `NormedSpace.inclusionInDoubleDualLi` è la stessa applicazione come isometria lineare, come nell'@exr:refl-lean. L'accoppiamento bilineare limitato di $L^p$ e $L^q$ è `ContinuousLinearMap.lpPairing`, e dà la maggiorazione $\lVert \varphi_g \rVert \le \lVert g \rVert_q$. Gli spazi uniformemente convessi sono la classe `UniformConvexSpace`, e ogni spazio con prodotto scalare lo è. In Mathlib non ci sono né la suriettività di questo accoppiamento sul duale, né gli spazi normati riflessivi, né il teorema di Milman-Pettis.
