---
title: Spazi a meno di deformazione
source: content/G5-algebraic-topology/01-homotopy/01-htpy-examples.md
source_hash: "974b24d4"
translator: agent
reviewed_by: ""
---

Disegna le lettere maiuscole di un font sans serif come unioni di segmenti e archi nel piano. G1 ha distinto alcune di esse a meno di omeomorfismo con i loro punti di taglio (@ex:mcon-letters). Ora lascia che i tratti si pieghino, si allunghino e si accorcino, ma vieta tagli e incollaggi. Allora T e X si possono ridurre a un punto, mentre O e B sembrano non farlo. Quali lettere sono simili in questo senso? La Sezione 1.3 dà la risposta, tre classi, e il Capitolo 2 dimostra che le tre classi sono diverse.

Per dare un senso preciso a «simili» servono applicazioni che deformano. È la nozione di omotopia di G1, Sezione 12.4, che questa sezione richiama. Prima richiamiamo gli spazi su cui il volume fa i conti.

## Sei spazi

Ogni nuovo invariante di G5 è calcolato prima su sei spazi. Ognuno è un poligono o un disco con lati incollati, quindi ha poche parti.

1. La circonferenza $S^1$, l'intervallo $[0, 1]$ con $0$ incollato a $1$ (@prop:spq-circle).
2. La figura a otto $S^1 \vee S^1$, due circonferenze incollate in un punto (@def:spq-wedge).
3. Le sfere $S^n = \{ x \in \mathbb{R}^{n+1} : |x| = 1 \}$. Per $n \ge 1$, $S^n$ è la compattificazione per un punto di $\mathbb{R}^n$ (@prop:tcpt-sphere). Ogni $S^n$ è il bordo del disco chiuso $D^{n+1} = \{ x \in \mathbb{R}^{n+1} : |x| \le 1 \}$.
4. Il toro $T^2$, il quadrato con la parola $a b a^{-1} b^{-1}$.
5. Il piano proiettivo $\mathbb{R}P^2$, il quadrato con la parola $abab$. È anche il disco $D^2$ con la parola $aa$ sul bordo: ogni punto del bordo $z$ è incollato a $-z$.
6. La bottiglia di Klein $K$, il quadrato con la parola $a b a b^{-1}$.

Le parole si leggono come nella @fig:spq-gluing-words. Quella figura dà la bottiglia di Klein come $a b a^{-1} b$, letta da un altro vertice: parti dal secondo lato di $a b a b^{-1}$ e scambia i nomi $a$ e $b$, e ottieni $a b a^{-1} b$. Quindi le due parole danno lo stesso quadrato. Il quadrato di $\mathbb{R}P^2$ ha due classi di vertici, mentre i quadrati di $T^2$ e $K$ ne hanno una. Questa differenza conta nel Capitolo 3, e lì il disco con la parola $aa$ è il modello migliore.

## Omotopie

In questo volume un'applicazione è continua, e $I = [0, 1]$. Un'omotopia da $f \colon X \to Y$ a $g \colon X \to Y$ è un'applicazione $H \colon X \times I \to Y$ con $H(x, 0) = f(x)$ e $H(x, 1) = g(x)$ (@def:fsp-homotopy). Scrivi $H_t = H(\cdot, t)$, e $f \simeq g$ quando $f$ e $g$ sono omotope. Pensa a $t$ come al tempo: le applicazioni $H_t$ formano un film che comincia in $f$ e finisce in $g$. Per uno spazio di Hausdorff localmente compatto $X$, un'omotopia è la stessa cosa di un cammino da $f$ a $g$ nello spazio $C(X, Y)$ con la topologia compatto-aperta (@prop:fsp-homotopy-paths). Per esempio, due applicazioni qualsiasi $f, g \colon X \to \mathbb{R}^n$ sono omotope con
$$ H(x, t) = (1 - t) f(x) + t g(x) . $$
La stessa formula funziona per applicazioni in un insieme convesso, e la @sec:htpy-classes la usa spesso.

Quasi tutti gli spazi di questo capitolo sono quozienti, come i sei spazi sopra, e un'omotopia su uno spazio quoziente $Y$ è un'applicazione su $Y \times I$. Per verificare che sia continua vogliamo che $Y \times I$ sia un quoziente di $X \times I$. G1 non lo dimostra, quindi lo dimostriamo qui, con la legge esponenziale (@thm:fsp-exponential-law).

::: lemma lem:htpy-quotient-product (Un'applicazione quoziente per il prodotto con l'intervallo)
Sia $q \colon X \to Y$ un'applicazione quoziente. Allora $q \times \mathrm{id} \colon X \times I \to Y \times I$, $(x, t) \mapsto (q(x), t)$, è un'applicazione quoziente.
:::

::: proof
L'applicazione $p = q \times \mathrm{id}$ è continua e suriettiva. Sia $W$ l'insieme $Y \times I$ con la topologia quoziente di $p$. Ogni insieme aperto di $Y \times I$ è aperto in $W$, poiché $p$ è continua. Mostriamo il viceversa: l'applicazione identità $j \colon Y \times I \to W$ è continua.

L'applicazione $p \colon X \times I \to W$ è continua. Per la parte 1 del @thm:fsp-exponential-law, con $I$ come secondo fattore, l'applicazione $\hat{p} \colon X \to C(I, W)$, $\hat{p}(x)(t) = (q(x), t)$, è continua. Assume lo stesso valore in $x$ e $x'$ quando $q(x) = q(x')$. Quindi per il @thm:spq-quotient-universal esiste un'applicazione continua $h \colon Y \to C(I, W)$ con $h(y)(t) = (y, t)$. L'intervallo $I$ è uno spazio di Hausdorff localmente compatto, quindi la parte 2 del @thm:fsp-exponential-law rende continua l'applicazione $(y, t) \mapsto h(y)(t) = (y, t)$ da $Y \times I$ a $W$. Questa applicazione è $j$.
:::

::: corollary cor:htpy-quotient-homotopy (Omotopie su un quoziente)
Sia $q \colon X \to Y$ un'applicazione quoziente e sia $J \colon X \times I \to Z$ un'applicazione con $J(x, t) = J(x', t)$ ogni volta che $q(x) = q(x')$. Allora $H(q(x), t) = J(x, t)$ definisce un'applicazione $H \colon Y \times I \to Z$.
:::

::: proof
$J$ è costante su ogni insieme $(q \times \mathrm{id})^{-1}(y, t)$, quindi il @thm:spq-quotient-universal e il @lem:htpy-quotient-product danno l'applicazione continua $H$.
:::

Quindi per deformare il toro deformiamo il quadrato, con una formula che coincide nei punti che la parola incolla. Così si costruiscono tutte le omotopie dei sei spazi.

## Il piano del volume

Un'equivalenza omotopica (@sec:htpy-equivalence) mostra che due spazi sono simili. Per mostrare che due spazi non sono simili servono invarianti, oggetti che non cambiano per equivalenza omotopica. La Parte I del volume costruisce il primo, il gruppo fondamentale, nei Capitoli da 2 a 4. La Parte II costruisce l'omologia a partire da celle e da simplessi singolari, nei Capitoli da 5 a 8, e la Parte III costruisce la coomologia, i suoi prodotti e la dualità di Poincaré, nei Capitoli da 9 a 12. Ogni invariante distingue alcuni dei sei spazi. In questo capitolo solo gli spazi finiti hanno già una dimostrazione di questo tipo: il test di Stong decide il tipo omotopico (@sec:htpy-finite).

::: check chk:htpy-examples
1. Scrivi un'omotopia dall'applicazione $x \mapsto x^2$ di $\mathbb{R}$ all'applicazione costante $0$.
2. Quale punto del quadrato è incollato al vertice $(0, 0)$ nel toro? Nel piano proiettivo, con la parola $abab$ letta da $(0, 0)$ in senso antiorario?
3. Sia $q \colon [0, 1] \to S^1$ l'applicazione che incolla $0$ a $1$. $J(s, t) = (1 - t) s$ definisce un'omotopia su $S^1$ per il @cor:htpy-quotient-homotopy?
:::
