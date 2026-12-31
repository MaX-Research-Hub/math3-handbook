---
title: Spazi con funzioni
source: content/G7-algebraic-varieties/12-spaces-with-functions/02-vspc-spaces.md
source_hash: "996584f4"
translator: agent
reviewed_by: ""
---

## La definizione

Su una varietà quasi-proiettiva, la regolarità è una proprietà locale. Una restrizione di una funzione regolare è regolare, le funzioni regolari su aperti piccoli che coincidono nelle parti comuni si possono incollare, e $1/f$ è regolare dove $f$ non ha zeri. Ora prendiamo questi tre fatti come definizione.

::: definition def:vspc-space (Spazio con funzioni)
Uno **spazio con funzioni** è uno spazio topologico $X$ insieme a un insieme $\mathcal{O}_X(U)$ di funzioni $U \to k$ per ogni insieme aperto $U \subseteq X$. Ogni $\mathcal{O}_X(U)$ è una $k$-algebra con la somma e il prodotto delle funzioni, contiene le costanti, e valgono tre condizioni.

1. *Restrizione.* Se $f \in \mathcal{O}_X(U)$ e $V \subseteq U$ è aperto, allora $f|_V \in \mathcal{O}_X(V)$.
2. *Pezzi locali.* Se $U = \bigcup_i U_i$ con insiemi aperti $U_i$, e $f : U \to k$ è una funzione con $f|_{U_i} \in \mathcal{O}_X(U_i)$ per ogni $i$, allora $f \in \mathcal{O}_X(U)$.
3. *Inversi.* Se $f \in \mathcal{O}_X(U)$, allora $D(f) = \{ p \in U : f(p) \ne 0 \}$ è aperto, e $1/f \in \mathcal{O}_X(D(f))$.

Gli elementi di $\mathcal{O}_X(U)$ sono le *funzioni regolari* su $U$.
:::

::: lean def:vspc-space
:::

Un *morfismo di spazi con funzioni* $\varphi : X \to Y$ è un'applicazione continua tale che $f \circ \varphi \in \mathcal{O}_X(\varphi^{-1}(V))$ per ogni $V \subseteq Y$ aperto e ogni $f \in \mathcal{O}_Y(V)$. Come al solito scriviamo $\varphi^*f = f \circ \varphi$. Le applicazioni identità e le composizioni di morfismi sono morfismi. Un isomorfismo è un morfismo biiettivo la cui inversa è un morfismo. Per la condizione 2, un'applicazione è un morfismo se le sue restrizioni agli insiemi di un ricoprimento aperto di $X$ sono morfismi.

La @fig:vspc-restriction mostra le prime due condizioni.

::: figure fig:vspc-restriction {fig=g7-vspc-restriction width=0.8}
Funzioni regolari sulla retta senza $a$, sulla retta senza $b$ e sull'unione dei due aperti. La restrizione di $f$ a $U_i$ è $f_i$. Viceversa, $f_1$ e $f_2$ coincidono su $U_1 \cap U_2$, quindi sono i pezzi di una sola funzione $f$.
:::

Ci servono due tipi di esempi.

- *Varietà quasi-proiettive.* Sia $X$ quasi-proiettiva con le sue funzioni regolari (@def:mrat-regular). Le condizioni 1 e 2 valgono poiché la definizione riguarda gli intorni dei punti. Se $f = G/H$ su un insieme aperto, allora $1/f = H/G$ dove $G \ne 0$, e con il @lem:mrat-continuous questo dà la condizione 3.
- *Sottoinsiemi.* Sia $X$ uno spazio con funzioni e $Z \subseteq X$ un sottoinsieme qualsiasi, con la topologia indotta. Sia $\mathcal{O}_Z(W)$ l'insieme delle funzioni su $W$ che, vicino a ogni punto di $W$, sono restrizioni di funzioni regolari su aperti di $X$. Allora $Z$ è uno spazio con funzioni. Un'applicazione $T \to Z$ è un morfismo esattamente quando è un morfismo verso $X$, poiché le funzioni su $Z$ sono localmente restrizioni. Per $Z$ aperto si ha $\mathcal{O}_Z(W) = \mathcal{O}_X(W)$. Questa è la struttura che usiamo su ogni sottoinsieme aperto e su ogni sottoinsieme chiuso.

::: proposition prop:vspc-same-morphisms (I vecchi morfismi) {lean="none: the Lean files define spaces with functions, but Mathlib has no structure of one on a quasi-projective variety to compare the two kinds of morphisms"}
Siano $X$ e $Y$ varietà quasi-proiettive e $\varphi : X \to Y$ un'applicazione. Le seguenti condizioni sono equivalenti.

1. $\varphi$ è un morfismo di varietà nel senso della @def:mrat-morphism.
2. $\varphi$ è un morfismo degli spazi con funzioni $X$ e $Y$.
3. Ogni $p \in X$ ha un intorno aperto $U$ che $\varphi$ manda in un sottoinsieme aperto affine $V \subseteq Y$, e le coordinate di $\varphi : U \to V \subseteq \mathbb{A}^m$ sono funzioni regolari su $U$.
:::

La dimostrazione è nell'@exr:vspc-same-morphisms. In particolare una varietà quasi-proiettiva è determinata dalle sue funzioni regolari a meno di isomorfismo.

## Morfismi verso una varietà affine

Una varietà algebrica affine $Y$ in questa sezione è un sottoinsieme chiuso di un $\mathbb{A}^n$ con le sue funzioni regolari. La proposizione che segue estende la @prop:mrat-to-affine a tutti gli spazi con funzioni. La condizione 3 serve a questo.

::: proposition prop:vspc-to-affine (Applicazioni verso una varietà affine) {lean="none: the Lean files define spaces with functions, but Mathlib has no morphisms of them to affine varieties as sets of points, so this bijection has no statement there"}
Sia $X$ uno spazio con funzioni e $Y \subseteq \mathbb{A}^n$ una varietà affine.

1. Un'applicazione $\varphi = (\varphi_1, \dots, \varphi_n) : X \to Y$ è un morfismo se e solo se $\varphi_1, \dots, \varphi_n \in \mathcal{O}_X(X)$.
2. L'applicazione $\varphi \mapsto \varphi^*$ è una biiezione dai morfismi $X \to Y$ agli omomorfismi di $k$-algebre $k[Y] \to \mathcal{O}_X(X)$.
:::

::: proof
1. Le $\varphi_i$ sono i pullback delle coordinate $y_i$. Quindi sono regolari se $\varphi$ è un morfismo. Viceversa, supponi che tutte le $\varphi_i$ siano regolari. Per $g \in k[Y]$ la funzione $g \circ \varphi$ è un polinomio nelle $\varphi_i$, quindi appartiene a $\mathcal{O}_X(X)$. L'insieme $\varphi^{-1}(D(g)) = D(g \circ \varphi)$ è aperto per la condizione 3. Gli insiemi $D(g)$ formano una base della topologia di $Y$, quindi $\varphi$ è continua. Ora sia $f \in \mathcal{O}_Y(V)$. Per il @thm:mrat-affine-regular, $V$ è ricoperto da insiemi $D(h)$ con $h \in k[Y]$ sui quali $f = g/h^m$ per qualche $g \in k[Y]$. Su $\varphi^{-1}(D(h)) = D(h \circ \varphi)$ la funzione $f \circ \varphi$ è il prodotto di $g \circ \varphi$ e di una potenza di $1/(h \circ \varphi)$. Per la condizione 3 è regolare lì, e per la condizione 2 è regolare su $\varphi^{-1}(V)$.
2. Le coordinate di $\varphi$ sono $\varphi^*(y_i)$, quindi $\varphi$ è determinata da $\varphi^*$. Sia $\alpha : k[Y] \to \mathcal{O}_X(X)$ un omomorfismo, e poni $\varphi = (\alpha(y_1), \dots, \alpha(y_n))$. Per un polinomio $g$ in $n$ variabili si ha $g \circ \varphi = \alpha(g|_Y)$. Se $g$ si annulla su $Y$, allora $g \circ \varphi = 0$. Quindi $\varphi$ manda $X$ in $Y$. Per la parte 1 è un morfismo, e $\varphi^* = \alpha$.
:::

::: pitfall pit:vspc-inverses (La terza condizione è necessaria)
Sia $X$ la retta con la topologia di Zariski, e chiamiamo regolari solo i polinomi, su ogni insieme aperto non vuoto. Le condizioni 1 e 2 valgono, poiché due polinomi che coincidono su un aperto non vuoto sono uguali. L'identità di $k[t]$ è un omomorfismo $k[\mathbb{A}^1] \to \mathcal{O}_X(X)$. Ma l'applicazione identità $X \to \mathbb{A}^1$ non è un morfismo, poiché la funzione $1/t$ su $D(t)$ non è regolare su $X$. La condizione 3 esclude questo $X$.
:::

::: check chk:vspc-spaces
1. Sia $X$ un insieme con la topologia discreta, e supponi che ogni funzione sia regolare. Valgono le tre condizioni? Quali applicazioni tra due spazi di questo tipo sono morfismi?
2. Sia $X$ uno spazio con funzioni. Dimostra che una funzione regolare su $X$ è la stessa cosa di un morfismo $X \to \mathbb{A}^1$.
3. Sulla circonferenza $S = V(x^2 + y^2 - 1) \subseteq \mathbb{A}^2$ sia $Z$ un insieme di tre punti. Quali sono le funzioni regolari su $Z$?
:::
