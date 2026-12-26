---
title: La topologia di Zariski
source: content/A7-commutative-algebra/01-prime-spectrum/03-prsp-zariski.md
source_hash: "262450f0"
translator: agent
reviewed_by: ""
---

Sulla retta $\mathbb{C}$, gli insiemi degli zeri dei polinomi sono gli insiemi finiti e la retta intera. Su $\operatorname{Spec} A$ gli insiemi degli zeri degli elementi svolgono lo stesso ruolo. Formano gli insiemi chiusi di una topologia, e di topologia bastano poche parole.

Una topologia su un insieme $X$ è una scelta di sottoinsiemi di $X$, detti chiusi, con tre regole. Gli insiemi $\emptyset$ e $X$ sono chiusi. Ogni intersezione di insiemi chiusi, in qualsiasi numero, è chiusa. L'unione di due insiemi chiusi è chiusa. I complementari degli insiemi chiusi sono gli insiemi aperti. La chiusura di un sottoinsieme $Y$ è l'intersezione di tutti gli insiemi chiusi che contengono $Y$, il più piccolo insieme chiuso che contiene $Y$. Un sottoinsieme $Y$ è denso quando la sua chiusura è $X$. Un'applicazione $g : X \to X'$ tra due spazi di questo tipo è continua quando la controimmagine di ogni insieme chiuso è chiusa. Un sottoinsieme $Y$ di $X$ ha la sua topologia, i cui insiemi chiusi sono gli insiemi $Y \cap F$ con $F$ chiuso in $X$. La Sezione 1.8 collega queste parole a G1.

Per un sottoinsieme $S$ di un anello $A$ poni
$$ V(S) = \{ \mathfrak{p} \in \operatorname{Spec} A : S \subseteq \mathfrak{p} \} , $$ {#eq:prsp-zero-set}
l'insieme dei punti in cui ogni elemento di $S$ si annulla. Se $I$ è l'ideale generato da $S$, allora $V(S) = V(I)$, poiché un ideale primo contiene $S$ esattamente quando contiene $I$. E $V(I) = V(\operatorname{rad}(I))$, poiché un ideale primo che contiene $I$ contiene ogni $f$ con $f^n \in I$.

::: proposition prop:prsp-closed-sets (Le regole per gli insiemi V(I))
Sia $A$ un anello.

1. $V(0) = \operatorname{Spec} A$ e $V(1) = \emptyset$.
2. Per ogni famiglia $(I_j)_{j \in J}$ di ideali, $V\bigl(\sum_j I_j\bigr) = \bigcap_j V(I_j)$.
3. Per due ideali $I$ e $I'$, $V(II') = V(I \cap I') = V(I) \cup V(I')$.
4. Se $I \subseteq I'$, allora $V(I') \subseteq V(I)$.
:::

::: lean prop:prsp-closed-sets
:::

La dimostrazione è nell'@exr:prsp-closed-sets. La regola 3 è quella che richiede la primalità: se $\mathfrak{p}$ contiene $II'$ ma non $I$, prendi $a \in I$ con $a \notin \mathfrak{p}$. Allora $ab \in \mathfrak{p}$ per ogni $b \in I'$, quindi $I' \subseteq \mathfrak{p}$.

::: definition def:prsp-zariski (Topologia di Zariski)
La **topologia di Zariski** su $\operatorname{Spec} A$ è la topologia i cui insiemi chiusi sono gli insiemi $V(I)$ per gli ideali $I$ di $A$.
:::

::: lean def:prsp-zariski
:::

Le regole da 1 a 3 della @prop:prsp-closed-sets dicono che questi insiemi soddisfano le tre regole di una topologia. D'ora in poi, $\operatorname{Spec} A$ indica l'insieme degli ideali primi con questa topologia.

::: example ex:prsp-spec-z-closed (Gli insiemi chiusi di $\operatorname{Spec}\mathbb{Z}$)
Ogni ideale di $\mathbb{Z}$ è $(n)$ per un certo $n \ge 0$. Per $n \ge 1$, $V(n)$ è l'insieme finito degli ideali primi $(p)$ con $p$ divisore di $n$, e $V(1) = \emptyset$. Inoltre $V(0)$ è tutto lo spazio. Quindi gli insiemi chiusi di $\operatorname{Spec}\mathbb{Z}$ sono lo spazio intero e gli insiemi finiti di ideali primi non nulli. Il punto $(0)$ non appartiene a nessun insieme chiuso tranne tutto lo spazio, quindi ogni insieme aperto non vuoto lo contiene. Per questo nella @fig:prsp-spec-z il punto $(0)$ è disegnato lungo tutta la retta. Lo stesso vale per $\operatorname{Spec}\mathbb{C}[x]$ con gli insiemi finiti di punti $(x - a)$.
:::

## Insiemi aperti principali

Il complementare di $V(f)$ è l'insieme dei punti in cui $f$ non si annulla,
$$ D(f) = \{ \mathfrak{p} \in \operatorname{Spec} A : f \notin \mathfrak{p} \} . $$ {#eq:prsp-basic-open}
Questi insiemi sono aperti, e ogni insieme aperto è un'unione di essi: il complementare di $V(I)$ è l'unione dei $D(f)$ per $f \in I$, per la regola 2. Poiché un ideale primo contiene $fg$ esattamente quando contiene $f$ o $g$,
$$ D(f) \cap D(g) = D(fg) . $$ {#eq:prsp-basic-meet}
Quindi gli insiemi $D(f)$ formano una base della topologia, chiusa per intersezioni finite. Li chiamiamo insiemi aperti principali. Due di essi sono facili da riconoscere. Per il @thm:prsp-nilradical, $D(f) = \emptyset$ esattamente quando $f$ è nilpotente. E $D(f) = \operatorname{Spec} A$ esattamente quando $f$ non appartiene a nessun ideale massimale, cioè quando $f$ è invertibile (@cor:rquo-nonunit-maximal).

Il piano reale mostra una parte di $\operatorname{Spec}\mathbb{R}[x, y]$, gli ideali massimali $(x - a, y - b)$ per $(a, b) \in \mathbb{R}^2$. La @fig:prsp-closed-sets e la @fig:prsp-basic-open disegnano insiemi chiusi e aperti principali su questa parte. La Sezione 1.5 avverte di non fidarsi troppo a queste immagini.

::: figure fig:prsp-closed-sets {fig=a7-prsp-closed-sets width=0.95}
Tre insiemi chiusi di $\operatorname{Spec}\mathbb{R}[x, y]$, disegnati tramite i loro punti reali, con $f = x^2 + y^2 - 1$ e $g = x - y$. A sinistra: $V(fg) = V(f) \cup V(g)$, la circonferenza e la retta. Al centro: $V(f, g) = V(f) \cap V(g)$, i due punti $\pm(1/\sqrt{2}, 1/\sqrt{2})$. A destra: $V(f^2) = V(f)$, di nuovo la circonferenza.
:::

::: figure fig:prsp-basic-open {fig=a7-prsp-basic-open width=0.9}
Insiemi aperti principali di $\operatorname{Spec}\mathbb{R}[x, y]$, disegnati tramite i loro punti reali, con $f = x^2 + y^2 - 1$. A sinistra: $D(f)$, il piano senza la circonferenza. A destra: $D(xf) = D(x) \cap D(f)$, che esclude anche la retta $x = 0$.
:::

Lo spazio intero ha una proprietà di finitezza che gli insiemi compatti di $\mathbb{R}^n$ condividono.

::: proposition prop:prsp-quasi-compact (Lo spettro è quasicompatto)
Ogni ricoprimento di $\operatorname{Spec} A$ con insiemi aperti ha un sottoricoprimento finito.
:::

::: proof
Supponiamo prima che il ricoprimento sia formato da insiemi aperti principali, $\operatorname{Spec} A = \bigcup_{j \in J} D(f_j)$. Allora $\bigcap_j V(f_j) = \emptyset$, e per la regola 2 questo è $V(I)$ per l'ideale $I$ generato dai $f_j$. Un ideale proprio è contenuto in un ideale massimale (@prop:rquo-maximal-exists), che è un punto di $V(I)$. Quindi $I = A$, e
$$ 1 = a_1 f_{j_1} + \dots + a_n f_{j_n} $$
per certi $a_i \in A$ e $j_1, \dots, j_n \in J$. Allora i $f_{j_i}$ generano $A$, quindi $V(f_{j_1}) \cap \dots \cap V(f_{j_n}) = \emptyset$, e gli insiemi $D(f_{j_1}), \dots, D(f_{j_n})$ ricoprono $\operatorname{Spec} A$.

Ora sia $(U_j)$ un ricoprimento aperto qualsiasi. Ogni $U_j$ è un'unione di insiemi aperti principali, e tutti questi aperti principali insieme ricoprono $\operatorname{Spec} A$. Per la prima parte, un numero finito di essi lo ricopre. Ciascuno di essi è contenuto in un $U_j$, e questi $U_j$, in numero finito, ricoprono $\operatorname{Spec} A$.
:::

::: lean prop:prsp-quasi-compact
:::

Diciamo che $\operatorname{Spec} A$ è quasicompatto, poiché molti libri riservano il termine compatto agli spazi di Hausdorff (Sezione 1.8). Ogni insieme aperto principale $D(f)$ è anch'esso quasicompatto (@exr:prsp-basic-open).

## Applicazioni tra spettri

Un omomorfismo di anelli induce un'applicazione tra gli spettri nel verso opposto.

::: proposition prop:prsp-functorial (Un omomorfismo di anelli induce un'applicazione continua)
Sia $\varphi : A \to B$ un omomorfismo di anelli, e per $\mathfrak{q} \in \operatorname{Spec} B$ poni $\varphi^*(\mathfrak{q}) = \varphi^{-1}(\mathfrak{q})$.

1. L'applicazione $\varphi^* : \operatorname{Spec} B \to \operatorname{Spec} A$ è continua. Per ogni ideale $I$ e ogni $f \in A$,
$$ (\varphi^*)^{-1}(V(I)) = V(\varphi(I)B) , \qquad (\varphi^*)^{-1}(D(f)) = D(\varphi(f)) . $$
2. Per un ideale $I$ di $A$ e l'applicazione quoziente $\pi : A \to A/I$, l'applicazione $\pi^*$ è un omeomorfismo da $\operatorname{Spec}(A/I)$ all'insieme chiuso $V(I)$ di $\operatorname{Spec} A$, con la topologia indotta.
:::

::: proof
La controimmagine di un ideale primo è un ideale primo (@exr:rquo-preimage-prime), quindi $\varphi^*$ è davvero un'applicazione tra gli spettri. Per un ideale primo $\mathfrak{q}$ di $B$, $I \subseteq \varphi^{-1}(\mathfrak{q})$ esattamente quando $\varphi(I) \subseteq \mathfrak{q}$. Poiché $\mathfrak{q}$ è un ideale, ciò vale esattamente quando l'ideale $\varphi(I)B$ è contenuto in $\mathfrak{q}$. Questa è la prima uguaglianza. La seconda segue, poiché $f \notin \varphi^{-1}(\mathfrak{q})$ esattamente quando $\varphi(f) \notin \mathfrak{q}$. La controimmagine di ogni insieme chiuso è chiusa, quindi $\varphi^*$ è continua.

Per il punto 2, la dimostrazione del @cor:prsp-radical-primes mostra che $\mathfrak{q} \mapsto \pi^{-1}(\mathfrak{q})$ è una biiezione da $\operatorname{Spec}(A/I)$ su $V(I)$. È continua per il punto 1. Un insieme chiuso di $\operatorname{Spec}(A/I)$ è $V(J/I)$ per un ideale $J \supseteq I$, per il teorema di corrispondenza. La sua immagine è l'insieme degli ideali primi che contengono $J$, che è $V(J) = V(I) \cap V(J)$. Quindi la biiezione manda insiemi chiusi in insiemi chiusi di $V(I)$, ed è un omeomorfismo.
:::

::: lean prop:prsp-functorial
:::

Oltre a $\mathbb{Z} \to \mathbb{Q}$ della Sezione 1.1, ecco due applicazioni tra spettri.

- L'applicazione quoziente $\mathbb{Z} \to \mathbb{Z}/12$ identifica $\operatorname{Spec}\mathbb{Z}/12$ con l'insieme chiuso $V(12) = \{(2), (3)\}$ di $\operatorname{Spec}\mathbb{Z}$.
- L'inclusione $\mathbb{Z} \to \mathbb{Z}[x]$ induce l'applicazione che manda un ideale primo $P$ in $P \cap \mathbb{Z}$. Poiché $(p)$ è massimale, $P \cap \mathbb{Z} = (p)$ esattamente quando $P \in V(p)$. Quindi la fibra sopra $(p)$ è $V(p)$, che il punto 2 identifica con $\operatorname{Spec}\mathbb{F}_p[x]$. Questa è la retta verticale della @fig:prsp-opening.

::: check chk:prsp-zariski
1. Trova $V(x^2 - 1)$ in $\operatorname{Spec}\mathbb{C}[x]$, e scrivi $D(x^2 - 1)$ come complementare di un insieme finito.
2. In $\operatorname{Spec}\mathbb{Z}$, è $\{(0)\}$ aperto? È aperto l'insieme degli ideali primi non nulli?
3. Dimostra che $D(f) = D(f^2)$ per ogni $f \in A$.
4. Trova l'immagine di $\operatorname{Spec}\mathbb{Z}[x] \to \operatorname{Spec}\mathbb{Z}$ nel punto $(5, x - 2)$, e in $(x^2 + 1)$.
:::
