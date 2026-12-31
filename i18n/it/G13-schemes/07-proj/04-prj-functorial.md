---
title: Morfismi e cambio di base
source: content/G13-schemes/07-proj/04-prj-functorial.md
source_hash: "2441eb0f"
translator: agent
reviewed_by: ""
---

## Omomorfismi di anelli graduati

Tre forme $F_0, F_1, F_2$ dello stesso grado in due variabili definiscono un'applicazione $(s : t) \mapsto (F_0 : F_1 : F_2)$ dalla retta al piano, dove non sono tutte nulle. In termini di anelli si tratta di un omomorfismo $x_i \mapsto F_i$ che moltiplica i gradi per una costante.

::: proposition prop:prj-maps (Morfismi da omomorfismi) {lean="none: Mathlib has the morphism only for elements of degree one, and not the uniqueness"}
Sia $\varphi : S_\bullet \to T_\bullet$ un omomorfismo di anelli graduati e $d \ge 1$ con $\varphi(S_n) \subseteq T_{dn}$ per ogni $n$. Sia $U$ l'insieme dei $\mathfrak{q} \in \operatorname{Proj} T_\bullet$ tali che $\varphi(S_+) \not\subseteq \mathfrak{q}$.

1. $U$ è aperto e esiste un unico morfismo $\psi : U \to \operatorname{Proj} S_\bullet$ con la seguente proprietà. Per ogni $f \in S_\bullet$ omogeneo di grado positivo, $\psi^{-1}(D_+(f)) = D_+(\varphi(f))$, e su questo insieme $\psi$ è dato da $S_{(f)} \to T_{(\varphi(f))}$, $a/f^m \mapsto \varphi(a)/\varphi(f)^m$.
2. Se $d = 1$ e $\varphi$ è suriettivo, allora $U = \operatorname{Proj} T_\bullet$ e $\psi$ è un'immersione chiusa con immagine $V_+(\ker\varphi)$.
:::

::: proof
1. L'insieme $U$ è l'unione dei $D_+(\varphi(f))$. Gli omomorfismi dati commutano con le applicazioni di localizzazione $S_{(f)} \to S_{(fg)}$. Quindi su $D_+(\varphi(f)) \cap D_+(\varphi(g))$ i morfismi associati a $f$ e $g$ coincidono, e si incollano (@prop:lrs-glue-morphisms). Sui punti $\psi$ è $\mathfrak{q} \mapsto \varphi^{-1}(\mathfrak{q})$, e questo dà la controimmagine di $D_+(f)$.
2. Qui $\varphi(S_+) = T_+$, e $T_\bullet = S_\bullet/\ker\varphi$ come anello graduato. Il resto segue dall'@eq:prj-ideal-pieces.
:::

::: example ex:prj-projection (Proiezione lineare)
Per $0 \le r < n$ l'inclusione $A[x_0, \dots, x_r] \to A[x_0, \dots, x_n]$ dà il morfismo
$$ \mathbb{P}^n_A \setminus V_+(x_0, \dots, x_r) \to \mathbb{P}^r_A , \qquad (a_0 : \dots : a_n) \mapsto (a_0 : \dots : a_r) . $$ {#eq:prj-projection}
Lo sottoschema chiuso $V_+(x_0, \dots, x_r)$ è il *centro* della proiezione. È uno spazio proiettivo di dimensione $n - r - 1$ su $A$. Per $r = 0$ il bersaglio è $\operatorname{Spec} A$, e il morfismo si estende. Per $r \ge 1$ e $A \ne 0$ non esiste un'estensione a tutto $\mathbb{P}^n_A$. Infatti lavoriamo su un campo residuo $\kappa$ di $A$ e fissa un punto del centro con coordinate in $\kappa$. La proiezione è costante su ogni retta per esso che non sta nel centro, e queste rette non hanno tutte lo stesso valore. Se il centro è un solo punto, rette diverse hanno valori diversi.
:::

L'insieme $U$ può essere più piccolo dell'insieme su cui esiste un morfismo. Per $x \mapsto x^2$ e $y \mapsto xy$ su $k[x, y]$ si ha $U = D_+(x)$, ma il morfismo $(x^2 : xy) = (x : y)$ è l'identità lì, e si estende a $\mathbb{P}^1_k$.

## Cambio di base

Un omomorfismo di anelli $A \to S_0$ rende $S_\bullet$ un $A$-algebra graduato. Ciascun $S_n$ è allora un $A$-modulo. L'anello $S_0$ può essere diverso da $A$.

::: proposition prop:prj-base-change (Proj commuta con il cambio di base) {lean="none: the proof is long and is left to a later pass"}
Sia $S_\bullet$ un $A$-algebra graduato e sia $A \to B$ un omomorfismo di anelli. Si dia a $S_\bullet \otimes_A B$ la componente $S_n \otimes_A B$ in grado $n$. Allora
$$ \operatorname{Proj}(S_\bullet \otimes_A B) \cong \operatorname{Proj} S_\bullet \times_{\operatorname{Spec} A} \operatorname{Spec} B , $$ {#eq:prj-base-change}
e $D_+(f \otimes 1)$ è la controimmagine di $D_+(f)$ per ogni $f$ omogeneo di grado positivo.
:::

::: proof
Sia $T_\bullet = S_\bullet \otimes_A B$. Abbiamo $T_{f \otimes 1} = S_f \otimes_A B$. Il prodotto tensoriale commuta con le somme dirette, quindi la parte di grado $0$ è
$$ T_{(f \otimes 1)} = S_{(f)} \otimes_A B . $$ {#eq:prj-base-change-pieces}
Le immagini degli elementi omogenei di $S_+$ generano l'ideale $T_+$. Quindi gli insiemi $D_+(f \otimes 1)$ ricoprono $\operatorname{Proj} T_\bullet$. Il prodotto fibrato è ricoperto dagli aperti $D_+(f) \times_{\operatorname{Spec} A} \operatorname{Spec} B$ (@lem:fpr-open), che sono gli spettri degli anelli $S_{(f)} \otimes_A B$ (@lem:fpr-affine). Gli isomorfismi @eq:prj-base-change-pieces rispettano le frazioni, quindi si incollano.
:::

In particolare la fibra di $\operatorname{Proj} S_\bullet$ sopra un punto $\mathfrak{p}$ di $\operatorname{Spec} A$ è $\operatorname{Proj}(S_\bullet \otimes_A \kappa(\mathfrak{p}))$. Per equazioni a coefficienti interi si riducono i coefficienti modulo $p$.

::: example ex:prj-conic (Una conica sugli interi)
Sia $C = \operatorname{Proj} \mathbb{Z}[x, y, z]/(x^2 + y^2 - z^2)$. La sua fibra sopra un primo dispari $p$ è la conica $x^2 + y^2 = z^2$ su $\mathbb{F}_p$. La sostituzione $u = z - x$, $v = y$, $w = z + x$ ha determinante $\pm 2$, un'unità modulo $p$, e dà $uw = v^2$. Quindi questa fibra è isomorfa a $\mathbb{P}^1_{\mathbb{F}_p}$ per l'@eq:prj-weighted senza $w$, e ha $p + 1$ punti su $\mathbb{F}_p$. Sopra $2$ si ha
$$ x^2 + y^2 - z^2 = (x + y + z)^2 \quad \text{in } \mathbb{F}_2[x, y, z] . $$ {#eq:prj-double-line}
Questa fibra è una retta doppia. Come insieme è una retta con $3$ punti su $\mathbb{F}_2$, e ogni pezzo ha funzioni nilpotenti non nulle (@fig:prj-conic-over-z).
:::

::: figure fig:prj-conic-over-z {fig=g13-prj-conic-over-z width=0.95}
La conica $x^2 + y^2 = z^2$ su $\operatorname{Spec}\mathbb{Z}$. Sopra $3$, $5$ e $7$ la fibra è una conica liscia. Sopra $2$ è una retta doppia, disegnata con due tratti. I numeri contano i punti su $\mathbb{F}_p$.
:::

Per uno schema $S$ non affine non definiamo qui un Proj su $S$. Una famiglia di algebre graduate sugli aperti affini di $S$ sarebbe il dato in ingresso, e il linguaggio adatto arriva nel Capitolo 8. Nello spazio proiettivo su $S$ si è già fatto con l'@eq:fpr-spaces.

::: check chk:prj-functorial
1. Quale morfismo corrisponde a $k[x_0, x_1, x_2] \to k[s, t]$ con $x_0 \mapsto s^2$, $x_1 \mapsto st$, $x_2 \mapsto t^2$? Quali sono $U$ e l'immagine?
2. Descrivi le fibre di $\operatorname{Proj}\mathbb{Z}[x, y]/(x^2 - 5y^2)$ sopra $2$, $3$, $5$ e $11$.
3. Sia $S_\bullet = \mathbb{Z}[x, y]/(2x, 2y)$. Trova tutte le fibre di $\operatorname{Proj} S_\bullet \to \operatorname{Spec}\mathbb{Z}$. Qual è $S_0$?
4. Perché la proiezione di $\mathbb{P}^2_k$ dal punto $(0 : 0 : 1)$ non si estende in quel punto?
:::
