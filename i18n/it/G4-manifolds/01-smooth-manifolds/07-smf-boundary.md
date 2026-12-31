---
title: Varietà con bordo
source: content/G4-manifolds/01-smooth-manifolds/07-smf-boundary.md
source_hash: "2256890a"
translator: agent
reviewed_by: ""
---

Il disco chiuso non è una varietà: un punto della sua circonferenza di bordo non ha un intorno omeomorfo a un insieme aperto di $\mathbb{R}^2$. Vicino a un punto del bordo il disco sembra un pezzo di semipiano. Il teorema di Stokes nel Capitolo 9 ha bisogno di questi spazi, poiché mette in relazione un integrale su una regione con un integrale sul suo bordo.

## Il semispazio

::: definition def:smf-half-space (Semispazio superiore chiuso)
Il **semispazio superiore chiuso** di dimensione $n \ge 1$ è
$$ \mathbb{H}^n = \{ (x^1, \dots, x^n) \in \mathbb{R}^n : x^n \ge 0 \} , $$
con la topologia indotta. Il suo interno in $\mathbb{R}^n$ è l'insieme $x^n > 0$, e il suo bordo è l'iperpiano $x^n = 0$, che scriviamo $\partial \mathbb{H}^n$ e identifichiamo con $\mathbb{R}^{n-1}$.
:::

::: lean def:smf-half-space
:::

Gli insiemi aperti di $\mathbb{H}^n$ sono gli insiemi $O \cap \mathbb{H}^n$ con $O$ aperto in $\mathbb{R}^n$. Un insieme di questo tipo può contenere punti di $\partial \mathbb{H}^n$, come il semidisco $\{ \lVert \mathbf{x} \rVert < 1, x^n \ge 0 \}$. Per un'applicazione su un insieme così dobbiamo dire che cosa significa liscia in quei punti, dove nessuna palla piccola sta nel dominio.

Un'applicazione $F$ da un insieme $A \subseteq \mathbb{R}^n$ a $\mathbb{R}^k$ è liscia quando ogni punto di $A$ ha un intorno aperto $O$ in $\mathbb{R}^n$ con un'applicazione liscia $\tilde F \colon O \to \mathbb{R}^k$ che coincide con $F$ su $O \cap A$. Per un insieme aperto $A$ di $\mathbb{R}^n$ questo è il significato abituale. Per un'applicazione su un insieme aperto di $\mathbb{H}^n$, le derivate parziali di $\tilde F$ in un punto di $\partial \mathbb{H}^n$ sono limiti di rapporti incrementali di $F$ dall'interno di $\mathbb{H}^n$. Quindi non dipendono dal prolungamento.

## Carte con bordo

::: definition def:smf-manifold-with-boundary (Varietà con bordo)
Una **varietà con bordo** topologica di dimensione $n$ è uno spazio $M$ di Hausdorff e a base numerabile che localmente assomiglia a $\mathbb{H}^n$. Cioè, ogni punto di $M$ ha un intorno aperto $U$ con un omeomorfismo $\varphi$ di $U$ su un insieme aperto di $\mathbb{H}^n$. Una coppia $(U, \varphi)$ di questo tipo è una carta di $M$. Un atlante liscio di $M$ è una famiglia di carte che coprono $M$, con applicazioni di transizione lisce nel senso detto sopra. Una varietà liscia con bordo è uno spazio di questo tipo con un atlante liscio massimale.
:::

::: lean def:smf-manifold-with-boundary
:::

Ogni punto di una $n$-varietà ha una carta su una palla aperta di $\mathbb{R}^n$, e una traslazione porta la palla nell'insieme aperto $x^n > 0$ di $\mathbb{H}^n$. Quindi ogni varietà è una varietà con bordo. I risultati della @sec:smf-atlases valgono con le stesse dimostrazioni: ogni atlante liscio è contenuto in un unico atlante massimale.

::: definition def:smf-boundary (Bordo e interno)
Sia $M$ una varietà con bordo. Un punto $p \in M$ è un punto interno se una carta in $p$ lo manda nell'interno $x^n > 0$ di $\mathbb{H}^n$, e un punto di bordo se una carta lo manda in $\partial \mathbb{H}^n$. Il **bordo di una varietà** $M$ è l'insieme $\partial M$ dei suoi punti di bordo. L'**interno di una varietà** $M$ è l'insieme $\operatorname{Int} M$ dei suoi punti interni.
:::

::: lean def:smf-boundary
:::

Queste parole hanno un significato diverso dal bordo e dall'interno di un sottoinsieme in topologia, che dipendono dallo spazio attorno all'insieme. Il disco aperto, come sottoinsieme di $\mathbb{R}^2$, ha la circonferenza come suo bordo topologico. Come varietà ha bordo vuoto, poiché l'identità è una carta in $\mathbb{R}^2$. Per il disco chiuso $\bar D$ i due significati danno la stessa circonferenza, ma per una ragione che richiede una dimostrazione: l'@ex:smf-closed-ball.

Potrebbe un punto essere sia un punto interno sia un punto di bordo? Allora una carta lo manderebbe in $x^n > 0$ e una seconda carta in $\partial \mathbb{H}^n$. L'applicazione di transizione sarebbe un omeomorfismo da un insieme aperto di $\mathbb{R}^n$ su un intorno di un punto di $\partial \mathbb{H}^n$ in $\mathbb{H}^n$. Questo è impossibile. Per le varietà lisce il Capitolo 2 lo dimostra con il teorema della funzione inversa, e per le varietà topologiche G5 lo dimostra con gli strumenti dell'invarianza della dimensione. Noi lo usiamo ora.

::: theorem thm:smf-boundary-manifold (Il bordo è una varietà) {lean="none: Mathlib has the interior and the boundary of a manifold, but not the smooth structure of the boundary"}
Sia $M$ una $n$-varietà liscia con bordo, $n \ge 2$. Allora $M = \operatorname{Int} M \cup \partial M$, unione disgiunta. L'interno $\operatorname{Int} M$ è aperto in $M$, ed è una $n$-varietà liscia. Il bordo $\partial M$ è chiuso in $M$, ed è una varietà liscia di dimensione $n - 1$ senza bordo, con le carte
$$ \big( U \cap \partial M, \ \varphi|_{U \cap \partial M} \big) $$
per le carte $(U, \varphi)$ di $M$, dove $\varphi(U \cap \partial M) \subseteq \partial \mathbb{H}^n = \mathbb{R}^{n-1}$.
:::

::: proof
Ogni punto appartiene a una carta, che lo manda in $x^n > 0$ oppure in $x^n = 0$. Quindi ogni punto è interno o di bordo, non tutti e due, per l'osservazione prima del teorema. Per la stessa ragione, una carta $(U, \varphi)$ manda i punti di bordo di $U$ in $\partial \mathbb{H}^n$ e i punti interni in $x^n > 0$: quindi $U \cap \partial M = \varphi^{-1}(\partial \mathbb{H}^n)$. L'insieme $\operatorname{Int} M \cap U = \varphi^{-1}(\{ x^n > 0 \})$ è aperto in $U$. Quindi $\operatorname{Int} M$ è aperto in $M$, e $\partial M$ è chiuso. Le carte ristrette a $\operatorname{Int} M$ vanno su insiemi aperti di $\mathbb{R}^n$, quindi $\operatorname{Int} M$ è una varietà liscia.

La restrizione di $\varphi$ a $U \cap \partial M$ è un omeomorfismo su $\varphi(U) \cap \partial \mathbb{H}^n$, che è aperto in $\mathbb{R}^{n-1}$. Queste carte coprono $\partial M$, e $\partial M$ è di Hausdorff e a base numerabile come sottospazio di $M$. Un'applicazione di transizione di due carte ristrette è la restrizione a un insieme aperto di $\mathbb{R}^{n-1}$ di un'applicazione di transizione di $M$. Questa applicazione è liscia, quindi ha prolungamenti locali lisci, e le loro restrizioni a $\mathbb{R}^{n-1}$ sono lisce.
:::

Per $n = 1$ la stessa dimostrazione mostra che $\partial M$ è un insieme discreto di punti, una varietà di dimensione $0$. L'intervallo chiuso $[0, 1]$ ha bordo $\{ 0, 1 \}$.

## Esempi

::: example ex:smf-closed-ball (La palla chiusa)
Sia $\bar B^n$ la palla unitaria chiusa di $\mathbb{R}^n$. Sulla palla aperta usiamo la carta identità. Vicino alla sfera usiamo il raggio come ultima coordinata. Sia $(W, \psi)$ una carta della sfera $S^{n-1}$, come una carta stereografica. Sull'insieme dei punti $\mathbf{x} \ne \mathbf{0}$ di $\bar B^n$ con $\mathbf{x}/\lVert \mathbf{x} \rVert \in W$, sia
$$ \varphi(\mathbf{x}) = \big( \psi(\mathbf{x}/\lVert \mathbf{x} \rVert), \ 1 - \lVert \mathbf{x} \rVert \big) \in \mathbb{R}^{n-1} \times [0, 1) \subseteq \mathbb{H}^n . $$
La sua inversa è $(\mathbf{u}, t) \mapsto (1 - t)\psi^{-1}(\mathbf{u})$. Tutte e due le applicazioni sono lisce, come composizioni di applicazioni lisce su insiemi aperti di $\mathbb{R}^n \setminus \{ \mathbf{0} \}$ e di $\mathbb{R}^n$. Quindi queste carte e la carta identità formano un atlante liscio, e $\partial \bar B^n = S^{n-1}$, poiché le carte mandano la sfera unitaria su $t = 0$.
:::

La @fig:smf-boundary mostra una carta del disco chiuso $\bar B^2$ in un punto del bordo, e una carta del toro pieno.

::: figure fig:smf-boundary {fig=g4-smf-boundary width=1.0}
Carte di varietà con bordo. Un pezzo ombreggiato del disco chiuso vicino al bordo va su un semidisco del semipiano $\mathbb{H}^2$, con il bordo sulla retta $x^2 = 0$. Un pezzo del toro pieno vicino alla sua superficie va su una scatola che poggia sul pavimento $\partial \mathbb{H}^3$ del semispazio.
:::

Ecco altri esempi, con i dettagli lasciati agli esercizi.

1. L'emisfero superiore chiuso $\{ \mathbf{x} \in S^2 : z \ge 0 \}$. Vicino a un punto dell'equatore con $x > 0$, l'applicazione $(x, y, z) \mapsto (y, z)$ è una carta in $\mathbb{H}^2$. Il suo bordo è l'equatore.
2. Il prodotto $M \times [0, 1]$ di una varietà $M$ senza bordo e di un intervallo. Le sue carte sono i prodotti delle carte di $M$ con carte di $[0, 1]$. Il suo bordo è $M \times \{ 0 \} \cup M \times \{ 1 \}$.
3. Il toro pieno $S^1 \times \bar B^2$. Il suo bordo è il toro $S^1 \times S^1$.

::: pitfall
Il quadrato chiuso $[0, 1]^2$ è una varietà topologica con bordo, poiché è omeomorfo al disco chiuso. Ma in $\mathbb{R}^2$ non è una varietà liscia con bordo nel modo naturale. In un angolo sembra il quadrante $\{ x \ge 0, y \ge 0 \}$, e nessun diffeomorfismo di un intorno di $0$ in $\mathbb{R}^2$ manda un quadrante su un semipiano. Il suo differenziale in $0$ manderebbe il quadrante su un semipiano. Ma un'applicazione lineare invertibile manda il quadrante su un settore di angolo minore di $\pi$. Il prodotto di due varietà con bordo, come $[0, 1] \times [0, 1]$, ha angoli nello stesso modo. Alcuni libri, e Mathlib, usano le varietà con angoli, le cui carte mandano negli insiemi $\{ x^1 \ge 0, \dots, x^k \ge 0 \}$. Questo libro non le sviluppa. Il Capitolo 9 enuncia la forma del teorema di Stokes che ammette gli angoli, così che si applichi a un cubo.
:::

::: check chk:smf-boundary
1. L'intervallo semiaperto $[0, 1)$ è una varietà con bordo? Qual è il suo bordo?
2. Qual è il bordo della corona circolare chiusa $\{ 1 \le \lVert \mathbf{x} \rVert \le 2 \}$ in $\mathbb{R}^2$?
3. Quali punti della palla chiusa $\bar B^3$ sono punti interni della varietà, e quali sono punti di bordo?
:::
