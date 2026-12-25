---
title: "Coerenza"
source: content/F7-type-theory/06-girard-normalization/05-girsn-consistency.md
source_hash: "cc820e3a"
translator: agent
reviewed_by: ""
---

Per la corrispondenza di Curry-Howard, un termine chiuso di tipo $\forall X.X$ è una dimostrazione del falso nella logica proposizionale del secondo ordine (@sec:sysf-logic). Questa sezione mostra che non ne esistono e poi si chiede che cosa richieda la dimostrazione.

## Nessun termine chiuso di tipo vuoto

::: proposition prop:girsn-no-closed-normal (Termini chiusi in forma normale)
Ogni termine puro chiuso in forma normale è un'astrazione.
:::

::: proof
Un termine in forma normale che non è un'astrazione è una variabile o un'applicazione. Quindi ha la forma $y\,P_1 \cdots P_k$ con $k \ge 0$, poiché un'applicazione $(\lambda z.Q)\,P_1$ in testa sarebbe un redex. La variabile di testa $y$ è libera, quindi il termine non è chiuso.
:::

::: lean prop:girsn-no-closed-normal
:::

::: theorem thm:girsn-consistency (Coerenza)
Nessun termine chiuso del Sistema F, nello stile di Church o di Curry, ha tipo $\forall X.X$. Quindi la logica proposizionale del secondo ordine non deriva $\bot$: è coerente.
:::

::: proof
Un termine chiuso nello stile di Church con tipo $\forall X.X$ diventa per cancellazione un termine chiuso nello stile di Curry con lo stesso tipo. Quindi basta trattare lo stile di Curry. Sia $\vdash M : \forall X.X$ con $M$ chiuso. Il @thm:girsn-adequacy senza ipotesi dà $M \in [\![\forall X.X]\!]\rho$ per ogni valutazione $\rho$, e questo insieme è $\mathrm{N}_0$ (@sec:girsn-interpretation). Quindi $M \in \mathrm{SN}$ e nessuna riduzione di $M$ termina con un'astrazione. La forma normale di $M$ è chiusa, poiché la riduzione non aggiunge variabili libere, e non è un'astrazione. Questo contraddice la @prop:girsn-no-closed-normal. Una derivazione di $\bot = \forall X.X$ nella logica proposizionale del secondo ordine, senza ipotesi, darebbe un termine chiuso di questo tipo per la @sec:sysf-logic.
:::

::: lean thm:girsn-consistency
:::

La dimostrazione usa l'adeguatezza per una valutazione e il candidato minimo, e nessuna strategia di riduzione. La @sec:sysf-logic ha dato una seconda via, con le forme normali: un termine chiuso in forma normale di tipo $\forall X.X$ sarebbe $\Lambda X.N$ con $N$ termine chiuso in forma normale di tipo $X$, che non può esistere. Con il @thm:girsn-girard anche questa via è completa.

## Che cosa richiede la dimostrazione

L'aritmetica del secondo ordine $\mathsf{PA}_2$ ha variabili per i numeri e per gli insiemi di numeri, gli assiomi dell'aritmetica di Peano con l'induzione per ogni insieme, e gli assiomi di comprensione. Per ogni formula $\varphi(n)$, che può quantificare sugli insiemi, esiste l'insieme $\{ n \mid \varphi(n) \}$. I termini sono codificati con i numeri, quindi un insieme di termini è un insieme di numeri. La definizione di candidato è una formula di $\mathsf{PA}_2$. Per un tipo $A$ fissato l'insieme $[\![A]\!]\rho$ esiste per comprensione, con una formula che quantifica su tutti i candidati, compreso l'insieme che si sta definendo. Per un termine tipato $M$ fissato, la dimostrazione di adeguatezza usa solo un numero finito di tipi, e $\mathsf{PA}_2$ dimostra che $M$ è fortemente normalizzante. Come ha osservato la @sec:girsn-interpretation, l'enunciato uniforme per tutti i termini richiede l'interpretazione di tutti i tipi insieme, e questa non è una formula di $\mathsf{PA}_2$.

Questo limite non si può togliere. L'articolo di Girard del 1971 e la sua tesi danno un'interpretazione di $\mathsf{PA}_2$ nel Sistema F, nello stile dell'interpretazione «Dialectica» di Gödel dell'aritmetica del primo ordine nel sistema T. Ogni teorema di $\mathsf{PA}_2$ diventa un enunciato sui termini del Sistema F, e una dimostrazione di $0 = 1$ darebbe un termine la cui forma normale è impossibile [@girard1971; @girard1972]. Questo argomento si può svolgere in $\mathsf{PA}_2$.

::: theorem thm:girsn-unprovable (Forza del teorema di Girard) {lean="none: the statement needs second-order arithmetic and its consistency, which are not defined in Lean"}
$\mathsf{PA}_2$ dimostra che se ogni termine del Sistema F è fortemente normalizzante, allora $\mathsf{PA}_2$ è coerente. Quindi, se $\mathsf{PA}_2$ è coerente, non dimostra il @thm:girsn-girard.
:::

La prima frase è il teorema di Girard, enunciato qui senza dimostrazione [@girard1972; @girard1989]. La seconda ne segue con il secondo teorema di incompletezza di Gödel. Il @thm:inc-second è enunciato per teorie nel linguaggio dell'aritmetica, ma la sua dimostrazione usa solo le condizioni di derivabilità. Queste valgono per $\mathsf{PA}_2$, con le sue formule codificate con i numeri, poiché $\mathsf{PA}_2$ contiene $\mathsf{PA}$ e ha un insieme di assiomi decidibile. Una dimostrazione della normalizzazione in $\mathsf{PA}_2$ darebbe una dimostrazione della sua stessa coerenza in $\mathsf{PA}_2$. La @fig:girsn-strength colloca il risultato accanto allo stesso risultato per il sistema T e per l'aritmetica di Peano.

::: figure fig:girsn-strength {fig=f7-girsn-strength width=1.0}
Due teoremi di normalizzazione e le teorie che non possono dimostrarli. A sinistra, il sistema T di Gödel dell'@exr:stlc-tait1967, che il metodo di Tait normalizza: l'aritmetica di Peano dimostra la normalizzazione di ogni termine, ma non di tutti i termini, poiché il sistema T interpreta l'aritmetica di Peano. A destra, il Sistema F: l'aritmetica del secondo ordine dimostra la normalizzazione di ogni termine, ma non di tutti i termini, poiché il Sistema F interpreta l'aritmetica del secondo ordine. In ogni colonna la teoria dimostra che la normalizzazione di tutti i termini implica la sua stessa coerenza, quindi per il secondo teorema di incompletezza di Gödel non dimostra la normalizzazione di tutti i termini.
:::
