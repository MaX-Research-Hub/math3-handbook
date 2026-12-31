---
title: Morfismi finiti
source: content/G7-algebraic-varieties/04-dimension-of-varieties/03-vdim-finite.md
source_hash: "7ef6c0c3"
translator: agent
reviewed_by: ""
---

## Due proiezioni di un'iperbole

L'iperbole $X = V(xy - 1)$ ha la funzione $x$ e la funzione $x + y$. Tutte e due sono applicazioni $X \to \mathbb{A}^1$ con fibre finite, ma si comportano diversamente (@fig:vdim-finite).

- Su $x = 0$ non c'è alcun punto. Quando $x$ tende a $0$, il punto di $X$ va all'infinito.
- Poni $t = x + y$. I punti sopra $t$ sono le radici $x$ di $x^2 - tx + 1 = 0$, con $y = t - x$. Per ogni $t$ ci sono due punti, oppure un punto doppio.

::: figure fig:vdim-finite {fig=g7-vdim-finite width=0.95}
Due applicazioni dall'iperbole $xy = 1$ a una retta. A sinistra: lungo le rette $x + y = t$. Ogni fibra è l'insieme degli zeri di $x^2 - tx + 1$. In un disegno reale le fibre con $\lvert t \rvert < 2$ sono vuote, poiché le due radici non sono reali. A destra: lungo le rette $x = c$. La fibra sopra $0$ è vuota per ogni campo.
:::

La differenza sta nell'algebra. La funzione $x$ soddisfa l'equazione $x^2 - tx + 1 = 0$ con coefficiente direttore $1$ su $k[t]$. Quindi $k[X] = k[x, 1/x]$ è generato da $1$ e $x$ come modulo su $k[t]$. Come modulo su $k[x]$ ha bisogno di tutte le potenze $1/x, 1/x^2, \dots$, e non è finitamente generato.

::: definition def:vdim-finite (Morfismo finito) {lean="none: Mathlib has no affine open neighbourhoods of points of quasi-projective varieties, so finite morphisms of varieties have no statement there"}
Un morfismo $\varphi : X \to Y$ di varietà quasi-proiettive è un **morfismo finito** se ogni punto di $Y$ ha un intorno aperto affine $V$ con due proprietà. L'insieme $\varphi^{-1}(V)$ è affine e il suo anello $k[\varphi^{-1}(V)]$ è un'[[finite-algebra|algebra finita]] su $k[V]$ con l'omomorfismo $\varphi^*$.
:::

Ricorda che un'algebra finita è un'algebra finitamente generata *come modulo* (A7, @def:intx-finite-algebra). Se $V$ è come nella definizione e $g \in k[V]$, allora $D(g) \subseteq V$ è un altro intorno di questo tipo. Lì $\varphi^{-1}(D(g)) = D(\varphi^*g)$, e i generatori del modulo su $k[V]$ generano anche l'anello di questa controimmagine quando si ammette il denominatore $g$. Gli isomorfismi e le inclusioni di sottoinsiemi chiusi sono finiti, poiché un quoziente di $k[V]$ è generato da $1$. Le algebre finite si possono comporre. Se un numero finito di elementi $b_i$ genera $B$ come modulo su $A$, e un numero finito di $c_j$ genera $C$ come modulo su $B$, allora i prodotti $b_ic_j$ generano $C$ su $A$.

::: proposition prop:vdim-finite (Proprietà dei morfismi finiti) {lean="none: Mathlib has finite algebras and going up, but no finite morphisms of quasi-projective varieties, so their fibres and images have no statement there"}
Sia $\varphi : X \to Y$ un morfismo finito e $Z \subseteq X$ un sottoinsieme chiuso.

1. Tutte le fibre di $\varphi$ sono finite.
2. L'immagine $\varphi(Z)$ è chiusa in $Y$, e $\varphi : Z \to \varphi(Z)$ è finito.
3. $\dim \varphi(Z) = \dim Z$.
:::

::: proof
Le parti 1 e 2 si possono verificare sugli insiemi $V$ della @def:vdim-finite, poiché questi ricoprono $Y$. Quindi siano $X$ e $Y$ affini e $B = k[X]$ un'algebra finita su $A = k[Y]$.

1. Siano $x_1, \dots, x_n$ generatori della $k$-algebra $B$. Ogni $x_i$ soddisfa un'equazione $x_i^d + a_1x_i^{d - 1} + \dots + a_d = 0$ con $a_j \in A$ (A7, @prop:intx-tower, per l'immagine di $A$ in $B$). Sulla fibra sopra $q$ gli $a_j$ hanno valori fissi $a_j(q)$. Quindi lì ogni coordinata $x_i$ assume al più $d$ valori.
2. Sia $I = I_X(Z)$ e sia $\mathfrak{a}$ la sua controimmagine in $A$. Allora $V(\mathfrak{a})$ è la chiusura di $\varphi(Z)$, e $k[Z] = B/I$ è un'algebra finita su $A/\mathfrak{a} = k[V(\mathfrak{a})]$, che ne è un sottoanello. Prendi $q \in V(\mathfrak{a})$ e il suo ideale massimale $\mathfrak{m}$ in $A/\mathfrak{a}$. Per il teorema del lying over (A7, @thm:intx-lying-over) esiste un ideale primo $\mathfrak{n}$ di $B/I$ con $\mathfrak{n} \cap A/\mathfrak{a} = \mathfrak{m}$, ed è massimale per A7, @prop:intx-field. Quindi $\mathfrak{n} = \mathfrak{m}_p$ per un punto $p \in Z$, e $\varphi(p) = q$. Quindi $\varphi(Z) = V(\mathfrak{a})$.
3. Un ricoprimento aperto calcola la dimensione: per l'@eq:vdim-open-chains $\dim Z$ è il massimo dei numeri $\dim(Z \cap \varphi^{-1}(V))$, e lo stesso vale per $\varphi(Z)$ e per gli insiemi $V$. Se $X$ e $Y$ sono affini e $Z$ è non vuoto, $A/\mathfrak{a} \subseteq B/I$ è un'estensione [[integral-element|intera]], e anelli di questo tipo hanno la stessa dimensione di Krull (A7, @cor:intx-dimension).
:::

::: pitfall pit:vdim-finite-fibres (Le fibre finite non bastano)
La proiezione dell'iperbole sull'asse $x$ ha fibre finite, ma la sua immagine $x \ne 0$ non è chiusa. Non aiuta chiedere che l'applicazione sia suriettiva. Aggiungi il punto $(0, 0)$ all'iperbole. La varietà $V(xy - 1) \cup \{ (0, 0) \}$ va sull'asse $x$ con una biiezione. Questa applicazione non è finita, poiché l'immagine del sottoinsieme chiuso $V(xy - 1)$ non è chiusa.
:::

## Proiezioni

::: definition def:vdim-projection (Proiezione da un punto) {lean="none: Mathlib has no morphisms from open subsets of P^n to P^(n - 1), so the projection from a point has no statement there"}
Sia $p \in \mathbb{P}^n$ e scegli forme lineari $L_0, \dots, L_{n - 1}$ che formino una base dello spazio delle forme lineari che si annullano in $p$. La **proiezione da un punto** $p$ è il morfismo $\pi_p : \mathbb{P}^n \setminus \{ p \} \to \mathbb{P}^{n - 1}$, $x \mapsto [L_0(x) : \dots : L_{n - 1}(x)]$.
:::

Per $p = [0 : \dots : 0 : 1]$ questa applicazione dimentica l'ultima coordinata. I punti con la stessa immagine di $x$ sono i punti della retta per $p$ e $x$, escluso $p$. Un'altra base cambia $\pi_p$ per un'applicazione proiettiva di $\mathbb{P}^{n - 1}$.

::: theorem thm:vdim-projection (Le proiezioni sono finite) {lean="none: Mathlib has no projection from a point and no finite morphisms of varieties, so the projective Noether normalization has no statement there"}
Sia $X \subseteq \mathbb{P}^n$ una varietà proiettiva.

1. Se $p \notin X$, allora $\pi_p : X \to \mathbb{P}^{n - 1}$ è un morfismo finito e la sua immagine è una varietà proiettiva della stessa dimensione di $X$.
2. Sia $X \ne \emptyset$ e $r = \dim X$. Esistono $r + 1$ forme lineari $L_0, \dots, L_r$ senza uno zero comune in $X$. Per ogni scelta di forme così, l'applicazione $[L_0 : \dots : L_r] : X \to \mathbb{P}^r$ è finita e suriettiva.
:::

::: proof
*Parte 1.* Scegli le coordinate in modo che $p = [0 : \dots : 0 : 1]$. L'immagine $X' = \pi_p(X)$ è chiusa in $\mathbb{P}^{n - 1}$ (@cor:mrat-image). Poiché $p \notin X$, qualche forma in $I(X)$ non si annulla in $p$. Dividendo per una costante si ottiene
$$ F = x_n^d + a_1x_n^{d - 1} + \dots + a_d , \qquad a_i \in k[x_0, \dots, x_{n - 1}] \text{ una forma di grado } i , $$ {#eq:vdim-monic-form}
con $d \ge 1$, oppure $X$ è vuota e non c'è niente da dimostrare. Sia $j < n$ e $V = X' \setminus V(x_j)$. L'insieme $V$ è affine con $k[V] = k[x_0/x_j, \dots, x_{n - 1}/x_j]$, come funzioni su $V$. La sua controimmagine $X \setminus V(x_j)$ è affine anche lei, e il suo anello è generato su $k[V]$ da un'altra funzione $u = x_n/x_j$. Dividi $F = 0$ per $x_j^d$. Si ottiene
$$ u^d + \frac{a_1}{x_j}u^{d - 1} + \dots + \frac{a_d}{x_j^d} = 0 $$
con coefficienti in $k[V]$. Quindi l'anello è generato da $1, u, \dots, u^{d - 1}$ come modulo su $k[V]$. Gli insiemi $V$ per $j = 0, \dots, n - 1$ ricoprono $X'$. Quindi $X \to X'$ è finita. L'inclusione dell'insieme chiuso $X'$ in $\mathbb{P}^{n - 1}$ è finita anche lei, e quindi anche $X \to \mathbb{P}^{n - 1}$: usa gli insiemi $\mathbb{P}^{n - 1} \setminus V(x_j)$ al posto di $V$. Le dimensioni coincidono per la @prop:vdim-finite.

*Parte 2, un passo generale.* Siano $M_0, \dots, M_s$ forme lineari linearmente indipendenti senza uno zero comune in $X$. Mostriamo che $[M_0 : \dots : M_s] : X \to \mathbb{P}^s$ è finita e che $r \le s$. Prendi le $M_j$ come prime coordinate $x_0, \dots, x_s$. Se $s < n$, allora $[0 : \dots : 0 : 1] \notin X$ e proiettiamo da questo punto. Anche l'immagine $X' \subseteq \mathbb{P}^{n - 1}$ non contiene nessun punto con $x_0 = \dots = x_s = 0$, poiché la proiezione conserva queste coordinate. Quindi possiamo ripetere, finché arriviamo in $\mathbb{P}^s$. Per la parte 1 l'anello di $X \setminus V(x_j)$ con $j \le s$ è un'algebra finita sull'anello di $X' \setminus V(x_j)$, e così via. Le algebre finite si possono comporre, come abbiamo visto dopo la @def:vdim-finite, quindi l'anello di $X \setminus V(x_j)$ è un'algebra finita sull'anello di $\mathbb{P}^s \setminus V(x_j)$. Perciò l'applicazione è finita. Per la @prop:vdim-finite la sua immagine è chiusa e ha dimensione $r$, quindi $r \le s$.

*Parte 2, le forme.* Scegli forme lineari $M_0, \dots, M_s$ senza uno zero comune in $X$ e con $s$ il più piccolo possibile. Sono linearmente indipendenti. Supponi che l'immagine di $X$ in $\mathbb{P}^s$ non contenga un qualche punto $q$. Allora $s$ combinazioni lineari indipendenti delle $M_j$, quelle che si annullano in $q$, non hanno uno zero comune in $X$. Questo contraddice la scelta di $s$. Quindi l'applicazione è suriettiva e $s = r$.

*Parte 2, tutte le forme così.* Siano $L_0, \dots, L_r$ senza uno zero comune in $X$. Se fossero linearmente dipendenti, potremmo toglierne una, e il passo generale darebbe $r \le r - 1$. Quindi sono indipendenti e l'applicazione è finita. La sua immagine è chiusa in $\mathbb{P}^r$ e ha dimensione $r$, quindi è $\mathbb{P}^r$ (@exr:vdim-proper-subset).
:::

La forma affine del teorema è la [[noether-normalization|normalizzazione di Noether]]: per una varietà affine $X \ne \emptyset$ di dimensione $r$ esistono forme lineari nelle coordinate che danno un morfismo finito e suriettivo $X \to \mathbb{A}^r$ (A7, @thm:nlst-noether-normalization). L'iperbole con $x + y$ è un esempio.

## Quando le fibre finite bastano

A una varietà proiettiva non mancano punti all'infinito. Qui le fibre finite bastano, per ogni morfismo.

::: proposition prop:vdim-finite-fibres (Fibre finite su una varietà proiettiva) {lean="none: Mathlib has no finite morphisms of quasi-projective varieties, so a criterion by finite fibres has no statement there"}
Sia $X$ una varietà proiettiva e $\varphi : X \to Y$ un morfismo verso una varietà quasi-proiettiva tale che tutte le fibre siano finite. Allora $\varphi$ è un morfismo finito.
:::

::: proof
*Il grafico.* Sia $X \subseteq \mathbb{P}^n$. Il grafico $\Gamma = \{ (p, \varphi(p)) \}$ è chiuso in $\mathbb{P}^n \times Y$ e isomorfo a $X$, e $\varphi$ diventa la proiezione su $Y$ (@prop:mrat-graph). Fissa $q \in Y$. Qualche iperpiano non incontra la fibra finita sopra $q$. Scegli le coordinate in modo che sia $x_0 = 0$. L'insieme $\Gamma \cap V(x_0)$ è chiuso in $\mathbb{P}^n \times Y$, quindi la sua immagine in $Y$ è chiusa (@thm:mrat-complete) e non contiene $q$. Sostituisci $Y$ con un intorno aperto affine di $q$ fuori da questa immagine, e $X$ con la controimmagine. Ora $x_0$ non ha zeri su $\Gamma$. Quindi $\Gamma$ è chiuso in $U_0 \times Y$, dove $U_0 \cong \mathbb{A}^n$ è l'insieme $x_0 \ne 0$. Perciò $\Gamma$ è affine.

*Un anello graduato.* Sia $A = k[Y]$, sia $J \subseteq A[x_0, \dots, x_n]$ l'ideale generato dai polinomi omogenei in $x$ che si annullano su $\Gamma$, e sia $R = A[x_0, \dots, x_n]/J$. Questo è un anello graduato e ogni componente $R_d$ è un $A$-modulo finitamente generato. Lo scopo è rendere $Y$ più piccola e trovare un $d \ge 1$ con questa proprietà: il numero finito di funzioni $m/x_0^{d - 1}$, con $m$ monomio di grado $d - 1$, genera $k[\Gamma]$ come $A$-modulo. Sia $M = R/x_0R$. L'insieme $\Gamma$ è l'insieme degli zeri di $J$ in $\mathbb{P}^n \times Y$ (@prop:mrat-product). Valuta i coefficienti dei suoi polinomi in $q$. Le forme che si ottengono non hanno uno zero comune con $x_0$ in $\mathbb{P}^n$. Per il Nullstellensatz proiettivo (@thm:pvar-nullstellensatz) generano, insieme a $x_0$, tutte le forme di un qualche grado $d \ge 1$. Quindi modulo $J$ e $x_0$ ogni forma di grado $d$ è uguale a una con coefficienti in $\mathfrak{m}_q$, cioè
$$ M_d = \mathfrak{m}_q M_d . $$

*Rimpicciolire ancora $Y$.* Per il lemma di Nakayama (A6, @thm:jrad-nakayama), applicato alla localizzazione di $M_d$ in $\mathfrak{m}_q$, questa localizzazione è $0$. Poiché $M_d$ è finitamente generato, esiste $f \in A$ con $f(q) \ne 0$ e $fM_d = 0$. Sostituisci $Y$ con $D(f)$, cioè ammetti il denominatore $f$ ovunque. Allora $M_d = 0$, quindi $R_d = x_0R_{d - 1}$. Per $e \ge d$ il modulo $R_e$ è generato dai prodotti di $R_d$ per monomi di grado $e - d$, quindi anche $R_e = x_0R_{e - 1}$, e per induzione
$$ R_e = x_0^{e - d + 1}R_{d - 1} \qquad (e \ge d - 1) . $$ {#eq:vdim-graded-step}

*L'anello di $\Gamma$.* L'algebra $k[\Gamma]$ è generata su $A$ dalle funzioni $x_i/x_0$. Quindi ogni suo elemento è $G/x_0^e$ con $G \in R_e$, e si può supporre $e \ge d - 1$. Per l'@eq:vdim-graded-step è uguale a $H/x_0^{d - 1}$ con $H \in R_{d - 1}$. Quindi il numero finito di funzioni $x^\alpha/x_0^{d - 1}$ con $\lvert \alpha \rvert = d - 1$ genera $k[\Gamma]$ come $A$-modulo. Questa è la condizione della @def:vdim-finite vicino a $q$.
:::

::: check chk:vdim-finite
1. L'applicazione $\mathbb{A}^1 \to \mathbb{A}^1$, $t \mapsto t^3 - t$, è finita? Quale equazione monica soddisfa $t$?
2. Proietta la conica $V(xz - y^2) \subseteq \mathbb{P}^2$ dal punto $[0 : 1 : 0]$. Quale applicazione $\mathbb{P}^1 \to \mathbb{P}^1$ ottieni con la parametrizzazione $[s^2 : st : t^2]$, e quanti punti hanno le fibre?
3. Perché la proiezione da un punto $p$ di $X$ in generale non è un morfismo su tutto $X$, e dove la dimostrazione del @thm:vdim-projection usa $p \notin X$?
:::
