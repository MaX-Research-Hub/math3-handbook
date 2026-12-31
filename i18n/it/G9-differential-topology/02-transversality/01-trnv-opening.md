---
title: Una piccola spinta
source: content/G9-differential-topology/02-transversality/01-trnv-opening.md
source_hash: "ddffbf20"
translator: agent
reviewed_by: ""
---

Quali figure sopravvivono a una piccola modifica, e ogni figura si può modificare in una che sopravvive? Questa sezione esamina tre piccoli casi e fissa le parole del capitolo.

## Una retta tangente

La retta tangente alla parabola $y = x^2$ in $p = (1/2, 1/4)$ ha pendenza $1$, quindi il suo angolo con l'asse $x$ è $45°$. Ruotiamola attorno a $p$ di un angolo $\theta$ con $0 < |\theta| < 90°$. La nuova retta ha pendenza $t = \tan(45° + \theta)$, a meno che $\theta = 45°$. Su questa retta $y - 1/4 = t (x - 1/2)$, e sulla parabola $y - 1/4 = (x - 1/2)(x + 1/2)$. Quindi i punti comuni hanno $x = 1/2$ oppure $x = t - 1/2$. Per $\theta \neq 0$ si ha $t \neq 1$, quindi i due punti sono distinti. Per $\theta = 5°$ la pendenza è circa $1.1918$ e il secondo punto ha $x \approx 0.6918$. Per $\theta = 0.1°$ ha $x \approx 0.5035$. In $p$ le due curve ora si incontrano con angolo $|\theta|$. Quindi la retta è trasversale alla parabola in $p$ per ogni angolo $\theta \neq 0$, per quanto piccolo.

Per $\theta = 45°$ la retta è verticale e trasversale alla parabola, e c'è un solo punto comune. Quando $\theta$ si avvicina a $45°$, il secondo punto scappa all'infinito lungo la parabola. Quindi un conteggio può cambiare tra posizioni trasversali, se un punto può sfuggire. Per un'applicazione di una varietà compatta e una sottovarietà $Z$ che è un insieme chiuso, il conteggio non cambia, purché tutte le applicazioni lungo il cammino siano trasversali a $Z$ (@cor:trnv-constant-count).

## Un insieme di livello e il suo punto critico

Sia $f(x, y) = xy$ su $\mathbb{R}^2$. Il livello $f^{-1}(0)$ è l'unione dei due assi coordinati, che non è una sottovarietà. Ci sono due modi di chiedere una funzione migliore vicina a $f$, e danno risposte diverse.

*Possiamo rendere $0$ un valore regolare?* Sì. L'unico punto critico di $f + \varepsilon$ è $(0, 0)$, con valore $\varepsilon$. Per $\varepsilon \neq 0$ il numero $0$ è un valore regolare di $f + \varepsilon$, e il livello $xy = -\varepsilon$ è un'iperbole.

*Possiamo eliminare il punto critico?* Nessuna piccola modifica con derivate prime piccole ci riesce. Sia $g$ una funzione liscia con $|\nabla g - \nabla f| \leq 1$ sul disco unitario chiuso $D^2$. Poni
$$ G(x, y) = \Bigl( x - \frac{\partial g}{\partial y}(x, y), \ y - \frac{\partial g}{\partial x}(x, y) \Bigr) . $$
Poiché $\nabla f = (y, x)$, il vettore $G(x, y)$ ha lunghezza $|\nabla g - \nabla f| \leq 1$. Quindi $G$ manda $D^2$ in se stesso, e ha un punto fisso per il teorema di Brouwer (@thm:fgrp-brouwer). Nel punto fisso $\nabla g = 0$. Quindi $g$ ha un punto critico nel disco.

Le due domande sono due condizioni di trasversalità. La prima riguarda $f \colon \mathbb{R}^2 \to \mathbb{R}$ e la sottovarietà $\{0\}$. La seconda riguarda la coppia $(f, df)$ e l'insieme dove $df = 0$. La @sec:trnv-generic mostra che $f$ soddisfa già la seconda condizione.

## Le parole del capitolo

Tutte le varietà sono lisce, Hausdorff e a base numerabile. Le lettere $M$, $N$ e $P$ stanno per varietà senza bordo, e $X$ sta per una varietà che può avere un bordo $\partial X$. Per $x \in \partial X$ lo spazio tangente $T_xX$ è ancora uno spazio vettoriale di dimensione $\dim X$, e contiene $T_x(\partial X)$ come sottospazio di dimensione $\dim X - 1$. Per un'applicazione $f$ su $X$ scriviamo $\partial f$ per la sua restrizione a $\partial X$.

Sia $Z \subseteq N$ una sottovarietà regolare senza bordo. Un'applicazione liscia $f \colon X \to N$ è trasversale a $Z$ in un punto $x$ se $f(x) \notin Z$, oppure se
$$ df_x(T_xX) + T_{f(x)}Z = T_{f(x)}N . $$ {#eq:trnv-transverse-at}
È trasversale a $Z$, si scrive $f \pitchfork Z$, se questa condizione vale per ogni $x \in X$. Per un'applicazione senza bordo questa è la @def:pou-transverse. Una submersione è trasversale a ogni $Z$. Se $\dim X < \operatorname{codim} Z$, allora $f \pitchfork Z$ significa che $f(X)$ non incontra $Z$.

::: example ex:trnv-planes (Due piani in dimensione 4)
Sia $P$ il piano dei punti $(x_1, x_2, 0, 0)$ in $\mathbb{R}^4$, e sia $Q$ generato da $(\mathbf{a}, \mathbf{b})$ e $(\mathbf{c}, \mathbf{d})$ con $\mathbf{a}, \mathbf{b}, \mathbf{c}, \mathbf{d} \in \mathbb{R}^2$. I piani generano $\mathbb{R}^4$ esattamente quando la matrice $D$, $2 \times 2$, con colonne $\mathbf{b}$ e $\mathbf{d}$ è invertibile. In questo caso sono trasversali, e si incontrano solo in $\mathbf{0}$. Se $D$ è singolare, si incontrano lungo una retta o coincidono, e non sono trasversali. Sostituisci $D$ con $D + sI$. Il suo determinante è un polinomio in $s$ di grado $2$, quindi non è $0$ per ogni $s \neq 0$ abbastanza piccolo.

In $\mathbb{R}^3$ due piani distinti per $\mathbf{0}$ si incontrano sempre lungo una retta. La figura di dimensione 3 nasconde che due superfici in dimensione 4 in generale si incontrano in punti isolati.
:::

::: pitfall pit:trnv-crossing (Incontrarsi con un angolo non basta)
Due rette in $\mathbb{R}^3$ che si incontrano ad angolo retto sembrano trasversali. Ma le loro direzioni generano solo un piano, quindi non sono trasversali. In $\mathbb{R}^3$ due curve sono trasversali esattamente quando non si incontrano. La condizione richiede che i due spazi tangenti riempiano lo spazio attorno a loro, non che siano distinti.
:::

::: check chk:trnv-opening
1. Per quali pendenze $t$ la retta per $(0, 0)$ con pendenza $t$ è trasversale alla curva $y = x^3$?
2. Sia $f(x) = x^2$ su $\mathbb{R}$. Trova una funzione vicina a $f$ senza zeri, e spiega perché nessuna funzione $g$ con $|g' - f'| < 1$ su $[-1, 1]$ è senza punti critici.
3. Sia $Z$ un piano in $\mathbb{R}^5$ e sia $f \colon S^2 \to \mathbb{R}^5$ liscia. Che cosa dice $f \pitchfork Z$?
:::
