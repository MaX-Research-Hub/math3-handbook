---
title: Oltre i radicali
source: content/A5-galois-theory/09-quintic/06-quin-beyond.md
source_hash: "69c6a665"
translator: agent
reviewed_by: ""
---

Il teorema di Abel-Ruffini limita un insieme di strumenti: le operazioni del campo e le radici $n$-esime. Con più strumenti l'equazione di quinto grado si può risolvere. Questa sezione descrive i metodi classici, senza dimostrazioni. Questi metodi riducono un'equazione di quinto grado a una forma con un parametro, e poi risolvono quella forma con una nuova funzione di una variabile.

## Forma di Bring

Una sostituzione $y = g(x)$ con $g$ polinomio trasforma un polinomio in un altro con radici $g(\alpha_i)$. Tschirnhaus usò queste sostituzioni nel 1683 per eliminare termini da un'equazione. L'idea richiede un fatto: il nuovo polinomio ha lo stesso campo di spezzamento.

::: proposition prop:quin-bring (Le trasformazioni di Tschirnhaus conservano il campo di spezzamento)
Sia $K$ un campo di caratteristica 0, sia $f \in K[x]$ irriducibile di grado $n$ con radice $\alpha$, e sia $g \in K[x]$. Se $\beta = g(\alpha)$ ha grado $n$ su $K$, allora $K(\beta) = K(\alpha)$, e il polinomio minimo di $\beta$ ha lo stesso campo di spezzamento su $K$ di $f$.
:::

::: proof
Poiché $\beta = g(\alpha)$, si ha $K(\beta) \subseteq K(\alpha)$. Entrambi hanno grado $n$ su $K$, quindi sono uguali per la legge della torre. Sia $L$ un campo di spezzamento di $f$, e $G = \operatorname{Gal}(L/K)$. Il polinomio $\prod_{\sigma \in G} (x - \sigma(\beta))$ ha coefficienti in $L^G = K$ (@thm:ftgt-fundamental) e ha $\beta$ come radice, quindi il polinomio minimo $h$ di $\beta$ lo divide. Dunque ogni radice di $h$ è $\sigma(\beta) = g(\sigma(\alpha))$ per un certo $\sigma \in G$, e appartiene a $L$. Così il campo di spezzamento $M$ di $h$ dentro $L$ soddisfa $M \subseteq L$. Applicando $\sigma$ a $K(\beta) = K(\alpha)$ si ottiene $K(\sigma\beta) = K(\sigma\alpha)$, quindi $M$ contiene ogni radice $\sigma(\alpha)$ di $f$. Perciò $M = L$.
:::

::: lean prop:quin-bring
:::

::: definition def:quin-bring-form (Forma di Bring)
Un'equazione di quinto grado è in **forma di Bring** quando ha la forma $x^5 + x + a$ con $a$ costante.
:::

::: lean def:quin-bring-form
:::

Bring nel 1786 e Jerrard nel 1834 trovarono una sostituzione $y = g(x)$ con $g$ di grado 4 che trasforma ogni equazione di quinto grado in $y^5 + by + c$. I suoi coefficienti derivano da un'equazione di secondo grado e una di terzo, quindi richiedono solo radici quadrate e cubiche. Una dilatazione $y = \lambda z$ con $\lambda^4 = b$ dà allora $z^5 + z + c/\lambda^5$, che è in forma di Bring. Questi passaggi usano radicali, quindi per la @prop:quin-bring e il @thm:quin-abel-ruffini l'equazione di quinto grado $x^5 + x + a$ con $a$ variabile non è risolubile per radicali. Ciò che resta è una funzione di una variabile: la radice $B(a)$ di $x^5 + x + a$ vicina a $-a$ per $a$ piccolo, detta radicale di Bring. Con essa e i radicali, ogni equazione di quinto grado è risolubile.

## Funzioni modulari e icosaedro

Hermite nel 1858 risolse la forma di Bring con le funzioni modulari ellittiche [@hermite1858]. Il polinomio di terzo grado $x^3 - 3x - 2\cos 3\theta$ ha per radici $2\cos\theta$, $2\cos(\theta + 2\pi/3)$ e $2\cos(\theta + 4\pi/3)$. Quindi una funzione trigonometrica risolve il polinomio di terzo grado nel caso di tre radici reali. Hermite fece lo stesso per il quinto grado, un livello più in alto. Una funzione modulare e la sua trasformazione di ordine 5 soddisfano un'equazione di grado 6, l'equazione modulare. Hermite collegò una risolvente di questa equazione alla forma di Bring. Kronecker trovò un'altra via nello stesso anno, e Brioschi una terza.

Klein spiegò queste soluzioni per via geometrica nelle sue lezioni sull'icosaedro [@klein1884]. Le rotazioni dell'icosaedro regolare formano un gruppo isomorfo ad $A_5$ (@exr:alt-icosahedron-a5). Ha 60 elementi: l'identità, 24 rotazioni attorno ai 6 assi per vertici opposti, 20 attorno ai 10 assi per facce opposte, e 15 attorno ai 15 assi per spigoli opposti (@fig:quin-icosahedron). Questi conteggi sono le dimensioni delle classi $1, 12, 12, 20, 15$ di $A_5$. Klein proiettò l'icosaedro sulla sfera di Riemann. La funzione che assume lo stesso valore su ogni orbita delle 60 rotazioni è una funzione razionale di grado 60. Risolvere l'equazione dell'icosaedro, cioè invertire quella funzione, permette di risolvere ogni equazione di quinto grado, purché si aggiungano alcune radici quadrate, tra cui la radice quadrata del discriminante.

::: figure fig:quin-icosahedron {fig=a5-quin-icosahedron width=0.6}
L'icosaedro regolare con un asse di ciascun tipo. Per due vertici opposti: ordine 5. Per i centri di due facce opposte: ordine 3. Per i punti medi di due spigoli opposti: ordine 2. Le 60 rotazioni formano un gruppo isomorfo ad $A_5$.
:::

Quindi l'equazione di quinto grado è risolubile con una funzione che inverte una funzione razionale di grado 60, anche se non con i radicali. Il tredicesimo problema di Hilbert, posto nel 1900, chiedeva quante variabili devono avere queste funzioni per il grado 7. Kolmogorov e Arnold mostrarono nel 1957 che bastano funzioni continue di due variabili, quindi la domanda riguarda funzioni algebriche o analitiche. In quella forma è ancora aperta.

## Soluzione numerica

Un computer trova le radici di un'equazione di quinto grado con qualsiasi precisione senza formule. Il conteggio di Sturm dell'@alg:quin-sturm isola ogni radice reale in un intervallo di numeri razionali, e la bisezione o il metodo di Newton la restringe. Per le radici complesse si usa il metodo di Durand-Kerner, oppure gli autovalori della matrice compagna. Il gruppo di Galois non ostacola nessuno di questi metodi. Il teorema di Abel-Ruffini è un teorema su un tipo di formula, non sulle radici.

::: check chk:quin-beyond
1. Sia $\alpha$ una radice di $x^5 - 4x + 2$, e $\beta = \alpha + 1$. Qual è il polinomio minimo di $\beta$, e perché il suo gruppo è $S_5$?
2. Trova $\lambda$ che trasforma $y^5 + 16y + 32$ nella forma di Bring con $y = \lambda z$, e scrivi l'equazione di quinto grado risultante.
3. Verifica che $1 + 24 + 20 + 15 = 60$ e associa i quattro numeri agli assi della @fig:quin-icosahedron.
:::
