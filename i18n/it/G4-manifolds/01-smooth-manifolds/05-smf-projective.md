---
title: Spazi proiettivi e grassmanniane
source: content/G4-manifolds/01-smooth-manifolds/05-smf-projective.md
source_hash: "1c177779"
translator: agent
reviewed_by: ""
---

Un punto del piano proiettivo della @sec:smf-four-examples è una retta. Questa sezione dà lo spazio proiettivo reale, gli spazi dei sottospazi di dimensione $k$ e le loro strutture lisce.

## Lo spazio proiettivo reale

::: definition def:smf-real-projective-space (Spazio proiettivo reale)
Lo **spazio proiettivo reale** $\mathbb{R}P^n$ è l'insieme delle rette per l'origine $0$ in $\mathbb{R}^{n+1}$. Scrivi $[\mathbf{x}] = [x^1 : \dots : x^{n+1}]$ per la retta per $\mathbf{x} \ne \mathbf{0}$, così che $[\mathbf{x}] = [\lambda\mathbf{x}]$ per ogni $\lambda \ne 0$. La sua topologia è quella dello spazio delle orbite $S^n/\{ \pm 1 \}$ di G1, con la biiezione $\{ \pm \mathbf{x} \} \mapsto [\mathbf{x}]$ per $\mathbf{x} \in S^n$.
:::

::: lean def:smf-real-projective-space
:::

I numeri $x^1, \dots, x^{n+1}$ sono le coordinate omogenee del punto $[\mathbf{x}]$. Non sono coordinate nel senso di una carta, poiché tutti i loro multipli non nulli indicano lo stesso punto. Le carte si ottengono dividendo per una di esse. Per $i = 1, \dots, n + 1$ sia
$$ U_i = \{ [\mathbf{x}] : x^i \ne 0 \} , \qquad \varphi_i[\mathbf{x}] = \Big( \frac{x^1}{x^i}, \dots, \frac{x^{i-1}}{x^i}, \frac{x^{i+1}}{x^i}, \dots, \frac{x^{n+1}}{x^i} \Big) . $$ {#eq:smf-affine-chart}
Il valore non dipende dalla scelta di $\mathbf{x}$ sulla retta, poiché il fattore $\lambda$ si semplifica. Il punto $\varphi_i[\mathbf{x}]$ registra dove la retta incontra il piano affine $x^i = 1$, come mostra la @fig:smf-projective per $n = 2$. Queste sono le carte affini di $\mathbb{R}P^n$.

::: figure fig:smf-projective {fig=g4-smf-projective width=0.6}
Le carte affini di $\mathbb{R}P^2$. Una retta $\ell$ passante per $0$ incontra i piani $x = 1$, $y = 1$ e $z = 1$ ognuno in un punto, e questi tre punti danno le sue coordinate nelle tre carte. La retta tratteggiata $\ell'$ sta nel piano $x = 0$. Non incontra il piano $x = 1$, quindi non appartiene al dominio $U_1$.
:::

::: theorem thm:smf-projective (Lo spazio proiettivo è una varietà) {lean="none: Mathlib has the projective space of a vector space, but not its structure as a manifold"}
$\mathbb{R}P^n$ è una $n$-varietà topologica compatta, e le $n + 1$ carte affini ne formano un atlante liscio. Le loro applicazioni di transizione sono
$$ \varphi_j \circ \varphi_i^{-1}(\mathbf{u}) = \varphi_j[\mathbf{v}] , \qquad \mathbf{v} = (u^1, \dots, u^{i-1}, 1, u^i, \dots, u^n) , $$
sull'insieme aperto dei $\mathbf{u}$ con $v^j \ne 0$.
:::

::: proof
Sia $\pi \colon S^n \to \mathbb{R}P^n$, $\pi(\mathbf{x}) = [\mathbf{x}]$, l'applicazione quoziente. È aperta per la @prop:spq-orbit-open, poiché $\mathbb{R}P^n$ è lo spazio delle orbite del gruppo $\{ \pm 1 \}$.

*Compatta, a base numerabile, di Hausdorff.* $\mathbb{R}P^n = \pi(S^n)$ è compatta, come immagine continua di uno spazio compatto. Le immagini degli insiemi di una base numerabile di $S^n$ formano una base numerabile di $\mathbb{R}P^n$, poiché $\pi$ è aperta e continua. Sia $[\mathbf{x}] \ne [\mathbf{y}]$ con $\mathbf{x}, \mathbf{y} \in S^n$, così che $\mathbf{y} \ne \pm\mathbf{x}$. Sia $2\varepsilon$ il minimo fra $\lVert \mathbf{x} - \mathbf{y} \rVert$ e $\lVert \mathbf{x} + \mathbf{y} \rVert$, e siano $B_{\mathbf{x}}$ e $B_{\mathbf{y}}$ gli insiemi dei punti di $S^n$ a distanza minore di $\varepsilon$ da $\mathbf{x}$ e da $\mathbf{y}$. Allora $\pi(B_{\mathbf{x}})$ e $\pi(B_{\mathbf{y}})$ sono aperti. Sono disgiunti: un punto comune darebbe $\mathbf{z} \in B_{\mathbf{x}}$ con $\mathbf{z}$ o $-\mathbf{z}$ in $B_{\mathbf{y}}$, e allora $\lVert \mathbf{x} \mp \mathbf{y} \rVert < 2\varepsilon$.

*Carte.* L'insieme $U_i$ è aperto, come immagine dell'insieme aperto $\{ x^i \ne 0 \}$ di $S^n$. L'applicazione $\varphi_i \circ \pi$ è continua su questo insieme. Poiché $\pi$ è aperta, continua e suriettiva, è un'applicazione quoziente, quindi $\varphi_i$ è continua. L'applicazione $\mathbf{u} \mapsto \pi(\mathbf{v}/\lVert \mathbf{v} \rVert)$, con $\mathbf{v}$ come nell'enunciato, è continua da $\mathbb{R}^n$ a $U_i$. È l'inversa di $\varphi_i$: la retta per $\mathbf{v}$ ha la coordinata $1$ nella posizione $i$, e le altre coordinate di $\mathbf{v}$ sono $\mathbf{u}$. Quindi $\varphi_i$ è un omeomorfismo di $U_i$ su $\mathbb{R}^n$. Ogni retta ha qualche coordinata $x^i \ne 0$, quindi gli $U_i$ coprono $\mathbb{R}P^n$.

*Applicazioni di transizione.* La formula segue da $\varphi_i^{-1}(\mathbf{u}) = [\mathbf{v}]$. Il punto $[\mathbf{v}]$ appartiene a $U_j$ esattamente quando $v^j \ne 0$, condizione aperta. Su questo insieme $\varphi_j[\mathbf{v}]$ ha coordinate $v^k/v^j$, quozienti di funzioni affini di $\mathbf{u}$ con denominatore diverso da $0$. Quindi l'applicazione di transizione è liscia.
:::

::: example ex:smf-rp2-transition (Un'applicazione di transizione di $\mathbb{R}P^2$)
Scrivi $[x : y : z]$ per i punti di $\mathbb{R}P^2$. La carta $\varphi_3[x : y : z] = (x/z, y/z) = (s, t)$ e la carta $\varphi_1[x : y : z] = (y/x, z/x)$ hanno l'applicazione di transizione
$$ \varphi_1 \circ \varphi_3^{-1}(s, t) = \varphi_1[s : t : 1] = \Big( \frac{t}{s}, \frac{1}{s} \Big) , \qquad s \ne 0 , $$
come nella @sec:smf-four-examples. Il suo determinante jacobiano è $1/s^3$. A differenza della transizione stereografica di $S^2$, questo determinante è positivo per $s > 0$ e negativo per $s < 0$. Il Capitolo 9 mostra che questo cambio di segno non si può evitare, poiché $\mathbb{R}P^2$ non è orientabile.
:::

Per $n = 1$, lo spazio $\mathbb{R}P^1$ ha le due carte affini $[x : y] \mapsto y/x$ e $[x : y] \mapsto x/y$, con l'applicazione di transizione $s \mapsto 1/s$ per $s \ne 0$. Queste sono le carte di una circonferenza: le carte stereografiche di $S^1$ hanno anch'esse applicazione di transizione $u \mapsto 1/u$. G1 trovò l'omeomorfismo $\mathbb{R}P^1 \cong S^1$, e l'@exr:smf-rp1 lo rende un diffeomorfismo nel senso del Capitolo 2.

## Grassmanniane

Una retta per $0$ è un sottospazio di dimensione $1$. Le stesse idee valgono per i sottospazi di ogni dimensione.

::: definition def:smf-grassmannian (Grassmanniana)
Sia $0 < k < n$. La **grassmanniana** $\mathrm{Gr}(k, \mathbb{R}^n)$ è l'insieme dei sottospazi lineari di dimensione $k$ di $\mathbb{R}^n$.
:::

::: lean def:smf-grassmannian
:::

Così $\mathrm{Gr}(1, \mathbb{R}^{n+1})$ è l'insieme $\mathbb{R}P^n$. Per trovare carte, fissa una decomposizione diretta $\mathbb{R}^n = P \oplus Q$ con $\dim P = k$ e $\dim Q = n - k$. Sia $U_Q$ l'insieme dei sottospazi $k$-dimensionali $S$ tali che $S \cap Q = \{ \mathbf{0} \}$. Ogni $S$ di questo tipo è il grafico di un'unica applicazione lineare $A \colon P \to Q$:
$$ S = \{ \mathbf{p} + A\mathbf{p} : \mathbf{p} \in P \} . $$ {#eq:smf-grassmann-graph}
Infatti la proiezione di $S$ su $P$ lungo $Q$ è iniettiva, poiché il suo nucleo è $S \cap Q = \{ \mathbf{0} \}$, ed è quindi suriettiva su $P$ per la dimensione. L'applicazione $A$ manda $\mathbf{p}$ nella componente in $Q$ del punto di $S$ che sta sopra $\mathbf{p}$. Viceversa, il grafico di ogni applicazione lineare $A \colon P \to Q$ sta in $U_Q$. Poni $\varphi_{P,Q}(S) = A$, e identifica lo spazio delle applicazioni lineari da $P$ a $Q$ con $\mathbb{R}^{k(n-k)}$ mediante basi di $P$ e $Q$.

In coordinate, scegli $k$ tra gli $n$ indici, un insieme $I$, e sia $P$ generato dai vettori coordinati $\mathbf{e}_i$ con $i \in I$ e $Q$ dagli altri. Un sottospazio $S$ è lo spazio delle colonne di una matrice $n \times k$ $X$ di rango $k$. Allora $S \in U_Q$ esattamente quando la matrice $k \times k$ $X_I$ formata dalle righe con indici in $I$ è invertibile. La matrice $X X_I^{-1}$ genera anch'essa $S$, e le sue righe con indici in $I$ formano la matrice identità. Le altre $n - k$ righe formano la matrice $(n - k) \times k$ $A$.

::: proposition prop:smf-grassmannian-dimension (La grassmanniana è una varietà di dimensione $k(n - k)$) {lean="none: Mathlib has no smooth structure on the Grassmannian"}
Le carte $(U_Q, \varphi_{P,Q})$, per tutte le decomposizioni dirette $\mathbb{R}^n = P \oplus Q$ con $\dim P = k$, soddisfano le condizioni del @thm:smf-chart-lemma. Quindi $\mathrm{Gr}(k, \mathbb{R}^n)$ è una varietà liscia di dimensione $k(n - k)$. Per $k = 1$ è $\mathbb{R}P^{n-1}$, con la stessa topologia e la stessa struttura liscia.
:::

::: proof
La condizione 1 vale: $\varphi_{P,Q}$ è una biiezione di $U_Q$ su tutto lo spazio delle applicazioni lineari $P \to Q$.

Condizioni 2 e 3. Sia $S \in U_Q$ il grafico di $A$, e sia $\mathbb{R}^n = P' \oplus Q'$ una seconda decomposizione diretta, con le proiezioni $\pi_{P'}$ e $\pi_{Q'}$. L'applicazione $L_A = \pi_{P'} \circ (\mathrm{id} + A) \colon P \to P'$ manda $\mathbf{p}$ nella componente $P'$ del punto $\mathbf{p} + A\mathbf{p}$ di $S$. Il suo nucleo è l'insieme dei $\mathbf{p}$ tali che $\mathbf{p} + A\mathbf{p} \in Q'$, quindi $S \in U_{Q'}$ esattamente quando $L_A$ è invertibile, cioè quando $\det L_A \ne 0$ in basi. Questa è una condizione aperta su $A$, poiché $\det L_A$ è un polinomio negli elementi di $A$. Su questo insieme,
$$ \varphi_{P',Q'} \circ \varphi_{P,Q}^{-1}(A) = \pi_{Q'} \circ (\mathrm{id} + A) \circ L_A^{-1} , $$
poiché un punto di $S$ con componente $P'$ pari a $\mathbf{p}'$ è $(\mathrm{id} + A) L_A^{-1} \mathbf{p}'$. Per la regola di Cramer, gli elementi di $L_A^{-1}$ sono polinomi negli elementi di $A$ divisi per $\det L_A$. Quindi l'applicazione di transizione è liscia.

La condizione 4 vale: le $\binom{n}{k}$ carte coordinate coprono già lo spazio, poiché ogni matrice $n \times k$ di rango $k$ ha una sottomatrice $k \times k$ di righe invertibile.

Condizione 5. Siano $S, S'$ sottospazi di dimensione $k$. Scegli una base $\mathbf{q}_1, \dots, \mathbf{q}_{n-k}$ di un sottospazio $Q$ passo per passo. Prima del passo $m$, le somme $S + \mathrm{span}(\mathbf{q}_1, \dots, \mathbf{q}_{m-1})$ e $S' + \mathrm{span}(\mathbf{q}_1, \dots, \mathbf{q}_{m-1})$ hanno dimensione $k + m - 1 < n$. Uno spazio vettoriale reale non è l'unione di due sottospazi propri (@exr:smf-two-subspaces), quindi qualche $\mathbf{q}_m$ non appartiene a nessuno dei due. Alla fine, $Q$ incontra $S$ e $S'$ solo in $\mathbf{0}$. Con un $P$ complementare a $Q$, il dominio $U_Q$ di una carta contiene $S$ e $S'$.

Per $k = 1$ e $n + 1$ al posto di $n$, le carte coordinate con $I = \{ i \}$ sono le carte affini (@eq:smf-affine-chart): la retta per $\mathbf{x}$ con $x^i \ne 0$ è generata da $\mathbf{x}/x^i$. Sono omeomorfismi nella topologia del @thm:smf-projective. La dimostrazione del @thm:smf-chart-lemma mostra che una topologia in cui i domini di una famiglia di carte che copre lo spazio sono aperti e le carte sono omeomorfismi è la topologia del lemma. Quindi le due topologie coincidono, e così pure le strutture lisce.
:::

L'esempio nuovo più piccolo è $\mathrm{Gr}(2, \mathbb{R}^4)$, i piani per $0$ in $\mathbb{R}^4$, una varietà di dimensione $2 \cdot 2 = 4$. I piani per $0$ in $\mathbb{R}^3$ non danno niente di nuovo: un piano è determinato dalla sua retta normale, e $\mathrm{Gr}(2, \mathbb{R}^3)$ è di nuovo $\mathbb{R}P^2$ (@exr:smf-gr-dual). Ogni grassmanniana è compatta (@exr:smf-gr-compact).

::: check chk:smf-projective
1. Trova le coordinate della retta per $(2, -4, 2)$ in ognuna delle tre carte affini di $\mathbb{R}P^2$.
2. Quali punti di $\mathbb{R}P^2$ non appartengono a nessuna delle due carte $U_1$ e $U_2$?
3. Trova la matrice della carta $I = \{ 1, 2 \}$ di $\mathrm{Gr}(2, \mathbb{R}^4)$ nel piano generato da $(1, 1, 0, 1)$ e $(0, 1, 1, 0)$.
:::
