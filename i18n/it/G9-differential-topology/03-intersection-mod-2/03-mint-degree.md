---
title: Il grado
source: content/G9-differential-topology/03-intersection-mod-2/03-mint-degree.md
source_hash: "cf54463d"
translator: agent
reviewed_by: ""
---

Se $Z$ è formato da un punto, il numero di intersezione è il grado modulo 2 di G4. Il teorema sul bordo mostra allora che le varietà compatte non sono contraibili e che un prodotto non può essere una sfera.

## Il grado come caso particolare

Sia $X$ compatta e $N$ connessa, tutte e due senza bordo, con $\dim X = \dim N$. Per un'applicazione continua $f \colon X \to N$ e un punto $y \in N$, l'insieme $\{y\}$ è una sottovarietà chiusa e un'applicazione liscia è trasversale ad essa esattamente quando $y$ è un valore regolare.

::: proposition prop:mint-degree (Grado e numero di intersezione) {lean="none: Mathlib has no degree of a smooth map"}
Sotto queste ipotesi $I_2(f, \{y\})$ è lo stesso per ogni $y \in N$. Se $f$ è liscia, è il grado modulo 2 della @def:pou-mod2-degree. Scrivi quindi $\deg_2 f = I_2(f, \{y\})$ anche per $f$ continua. Se $N$ non è compatta, allora $\deg_2 f = 0$.
:::

::: proof
Per $y, z \in N$ scegli un'applicazione liscia $g$ omotopa a $f$ e trasversale a $\{y, z\}$. Tutti e due i punti sono valori regolari di $g$. Per il @thm:pou-mod2-degree i numeri $\# g^{-1}(y)$ e $\# g^{-1}(z)$ hanno la stessa parità, che è il grado di $g$. Questo dimostra la prima affermazione. Se $f$ è liscia, allora $f$ e $g$ sono omotope in modo liscio per il @cor:trnv-smooth-homotopy, e hanno lo stesso grado per lo stesso teorema. Se $N$ non è compatta, l'insieme compatto $f(X)$ non è tutto $N$. Per $y \notin f(X)$ l'applicazione $f$ è trasversale a $\{y\}$ e nessun punto sta sopra $y$.
:::

Ad esempio, $z \mapsto z^n$ su $S^1$ ha $|n|$ punti sopra $1$ se $n \neq 0$, e tutti sono regolari. Quindi $\deg_2 (z^n) \equiv n \pmod 2$. Questo vale anche per $n = 0$ per il @lem:mint-constant.

::: proposition prop:mint-contractible (Le varietà compatte non sono contraibili) {lean="none: Mathlib has no degree of a smooth map"}
Sia $M$ una varietà compatta connessa senza bordo, con $\dim M \geq 1$. Allora $M$ non è contraibile. Se $M = \partial W$ per una varietà compatta $W$, nessuna applicazione continua $W \to M$ è l'identità su $M$.
:::

::: proof
L'identità di $M$ ha un punto sopra ogni punto, e ogni punto è un valore regolare. Quindi $\deg_2 \operatorname{id} = 1$. Se $M$ fosse contraibile, l'identità sarebbe omotopa a un'applicazione costante, che ha grado $0$ per il @lem:mint-constant. Se l'identità si prolungasse a $W$, il suo grado sarebbe $0$ per il @thm:mint-boundary.
:::

La condizione $\dim M \geq 1$ è necessaria, poiché un punto è contraibile. Per $n \geq 2$ la seconda affermazione dice che non esiste una retrazione di $D^{n}$ su $S^{n-1}$. Per $n = 1$ questo segue dal teorema dei valori intermedi. Il teorema del punto fisso di Brouwer [@brouwer1911] ne è una conseguenza. G4 dimostra tutti e due anche contando, con retrazioni lisce (@prop:pou-no-retraction, @thm:pou-brouwer), e G5 li dimostra con l'omologia.

## Numeri di intersezione in una sfera

::: proposition prop:mint-sphere (Intersezioni in una sfera) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Siano $f \colon X \to S^n$ e $Z \subset S^n$ come nella @def:mint-intersection-number, con $\dim X \geq 1$ e $\dim Z \geq 1$. Allora $I_2(f, Z) = 0$.
:::

::: proof
Poiché $f$ è omotopa a un'applicazione liscia, possiamo supporre che $f$ sia liscia. Allora $\dim X = n - \dim Z < n$, quindi $f(X)$ ha misura nulla per la @prop:pou-mini-sard e non contiene un punto $p$. Lo spazio $S^n \setminus \{p\}$ è diffeomorfo a $\mathbb{R}^n$, e in esso ogni applicazione è omotopa a una costante. Quindi $I_2(f, Z) = 0$ per il @lem:mint-constant.
:::

Tutte e due le condizioni sulle dimensioni sono necessarie. Per $\dim Z = 0$ il numero può essere il grado di $f$, e l'identità ha grado $1$. Per $\dim X = 0$ prendi un punto e $Z = S^n$.

::: example ex:mint-product (Un prodotto non è una sfera)
Siano $M$ e $N$ varietà compatte e connesse senza bordo, di dimensioni rispettivamente $m \geq 1$ e $n \geq 1$. In $M \times N$ le sottovarietà $M \times \{q\}$ e $\{p\} \times N$ si incontrano solo nel punto $(p, q)$, e lì sono trasversali. Quindi
$$ (M \times \{q\}) \cdot (\{p\} \times N) = 1 . $$ {#eq:mint-product}
Per la @prop:mint-sphere $M \times N$ non è omeomorfa a $S^{m + n}$. Un omeomorfismo $h$ non deve essere liscio. Usiamolo come segue. L'inclusione di $M \times \{q\}$ sarebbe omotopa a un'applicazione costante, perché questo è vero dopo $h$ e possiamo tornare indietro con $h^{-1}$. Ma allora il numero sarebbe $0$ per il @lem:mint-constant.

Per $m = n = 1$ questo mostra di nuovo che il toro non è una sfera. Lo stesso ragionamento funziona per $S^2 \times S^2$ e $S^4$. Tutte e due sono semplicemente connesse, quindi il gruppo fondamentale non le distingue.
:::

::: check chk:mint-degree
1. Sia $f \colon S^2 \to S^2$ l'applicazione che ruota la sfera due volte più veloce, $(\theta, \varphi) \mapsto (2\theta, \varphi)$, con la longitudine $\theta$. Trova $\deg_2 f$.
2. Sia $M$ compatta senza bordo e non connessa, $\dim M \geq 1$. $M$ è contraibile?
3. Sia $N$ un punto nell'@ex:mint-product. Allora $M \times N$ può essere una sfera. Quale passaggio non funziona?
:::
