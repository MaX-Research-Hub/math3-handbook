---
title: Varietà proiettive
source: content/G7-algebraic-varieties/02-projective-varieties/03-pvar-varieties.md
source_hash: "aab06d06"
translator: agent
reviewed_by: ""
---

## Forme e ideali omogenei

Sia $S = k[x_0, \dots, x_n]$. Una *forma di grado $d$* è un polinomio in cui tutti i monomi hanno grado $d$, e contiamo $0$ come forma di ogni grado. Le forme di grado $d$ costituiscono uno spazio vettoriale $S_d$. Una base di $S_d$ è l'insieme dei monomi di grado $d$, quindi
$$ \dim S_d = \binom{n + d}{n} . $$ {#eq:pvar-dim-forms}
Ogni polinomio $f$ è una somma $f_0 + f_1 + \dots + f_d$ con $f_i \in S_i$ in modo unico, e gli $f_i$ sono le sue *parti omogenee*. Una forma di grado $d$ soddisfa
$$ F(\lambda a) = \lambda^d F(a) . $$ {#eq:pvar-scaling}
Quindi una forma non ha un valore in un punto $[a]$ di $\mathbb{P}^n$, ma ha senso dire che lì è $0$.

Un ideale $J$ di $S$ si dice *omogeneo* se contiene le parti omogenee di ogni suo elemento. L'ideale $(x - 1)$ non lo è, perché non contiene $1$. L'@exr:pvar-homogeneous-ideal dimostra che un ideale è omogeneo esattamente quando è generato da forme. Con questo criterio si vede che somma e prodotto di ideali omogenei sono omogenei, poiché i generatori del nuovo ideale sono di nuovo forme. Un'intersezione di ideali omogenei è omogenea per definizione. Per il radicale serve un ragionamento.

::: lemma lem:pvar-radical (Il radicale è omogeneo)
Se $J$ è un ideale omogeneo di $S$, allora $\operatorname{rad}(J)$ è omogeneo.
:::

::: proof
Sia $f \in \operatorname{rad}(J)$ non nullo, con $f^m \in J$, e sia $f_d$ la sua parte omogenea di grado più alto. La parte di grado $dm$ di $f^m$ è $f_d^m$, quindi $f_d^m \in J$ e $f_d \in \operatorname{rad}(J)$. Allora $f - f_d$ sta in $\operatorname{rad}(J)$ e ha meno parti non nulle. Si ripete finché non resta nulla.
:::

::: lean lem:pvar-radical
:::

## Insiemi di zeri

::: definition def:pvar-variety (Varietà proiettiva)
Per un insieme $T$ di forme in $S$, sia
$$ V(T) = \{ p \in \mathbb{P}^n : F(p) = 0 \text{ per ogni } F \in T \} . $$
Per un ideale omogeneo $J$, sia $V(J)$ l'insieme degli zeri di tutte le forme in $J$. Una **varietà proiettiva** in $\mathbb{P}^n$ è un insieme della forma $V(T)$. Un'**ipersuperficie proiettiva** è un insieme $V(F)$ con una sola forma non nulla $F$ di grado almeno $1$. Per un insieme $X \subseteq \mathbb{P}^n$ sia
$$ I(X) = \{ f \in S : f(a) = 0 \text{ per ogni } a \ne 0 \text{ in } k^{n + 1} \text{ con } [a] \in X \} . $$
:::

::: lean def:pvar-variety
:::

Se $J$ è l'ideale generato da $T$, allora $V(T) = V(J)$, come in A4. Per il teorema della base (A4, @cor:noeth-polynomials) bastano un numero finito di forme. Per $n = 2$ e una forma di grado $1$, $2$ o $3$, l'ipersuperficie $V(F)$ è una retta, una *conica* o una *curva cubica*. Un'ipersuperficie $V(Q)$ di grado $2$ è una *quadrica*. Una varietà può essere riducibile, come nella @def:avar-irreducible, e scriviamo «irriducibile» quando serve.

L'insieme $I(X)$ è un ideale, ed è omogeneo. Questo usa che $k$ è infinito: L'@exr:pvar-ideal-homogeneous dà la dimostrazione e un esempio su $\mathbb{F}_2$ dove non vale. Quindi $I(X)$ è generato dalle forme che si annullano su $X$.

::: example ex:pvar-point-ideal (L'ideale di un punto)
Sia $p = [2 : 4 : 1]$ in $\mathbb{P}^2$. Le forme lineari $x - 2z$ e $y - 4z$ si annullano in $p$, e non hanno altro zero comune, perché $x = 2z$ e $y = 4z$ danno $[2z : 4z : z]$. Una forma $F$ di grado $d$ è $cz^d$ modulo queste due, e $F(p) = c$. Quindi $I(p) = (x - 2z, \, y - 4z)$.
:::

## Il cono affine

Un ideale omogeneo ha due insiemi di zeri, uno in $\mathbb{P}^n$ e uno in $\mathbb{A}^{n + 1}$. Per il secondo scriviamo $V_{\mathrm{aff}}(J)$. È un'unione di rette per $0$, come nella @fig:pvar-cone.

::: definition def:pvar-cone (Cono affine)
Sia $X$ una varietà proiettiva in $\mathbb{P}^n$. Il **cono affine su una varietà proiettiva** $X$ è l'insieme
$$ C(X) = \{ 0 \} \cup \{ a \in \mathbb{A}^{n + 1} : a \ne 0 \text{ e } [a] \in X \} . $$
:::

::: lean def:pvar-cone
:::

::: figure fig:pvar-cone {fig=g7-pvar-cone width=0.72}
La curva $y^2 = x^3 - x$ nel piano $z = 1$ e le rette che uniscono i suoi punti a $0$. Insieme alla retta $x = z = 0$, il punto all'infinito della curva, formano il cono affine $y^2z = x^3 - xz^2$. Il disegno si ferma all'altezza $z = 1$ e mostra metà delle rette.
:::

I coni trasformano una domanda su $\mathbb{P}^n$ in una domanda su $\mathbb{A}^{n + 1}$, a cui il @thm:avar-dictionary può rispondere.

::: proposition prop:pvar-cone (Ideali e coni) {lean="none: the cone of V(J) and the ideal of a cone need the homogeneous parts of the elements of a homogeneous ideal, which Mathlib does not connect with zero sets in k^(n + 1)"}
1. Se $J \ne S$ è un ideale omogeneo, allora $V_{\mathrm{aff}}(J) = C(V(J))$.
2. Se $X$ è una varietà proiettiva non vuota, allora $I(X)$ è l'ideale della varietà affine $C(X)$.
:::

::: proof
1. Una costante non nulla in $J$ dà $J = S$. Quindi tutti gli elementi di $J$ hanno termine costante $0$, poiché $J$ è omogeneo, e $0 \in V_{\mathrm{aff}}(J)$. Per $a \ne 0$, tutti gli elementi di $J$ si annullano in $a$ esattamente quando lo fanno tutte le forme in $J$, cioè quando $[a] \in V(J)$.
2. Sia $J$ l'ideale di un insieme di forme che definisce $X$. Poiché $X \ne \emptyset$, si ha $J \ne S$, e per la parte 1 $C(X)$ è una varietà affine. I polinomi in $I(X)$ sono quelli che si annullano su $C(X)$ senza $0$. Dobbiamo vedere che si annullano anche in $0$. Sia $f \in I(X)$. Poiché $I(X)$ è omogeneo, contiene il termine costante di $f$. Una costante che si annulla in un punto di $X$ è $0$, e $X$ ha un punto. Quindi $f(0) = 0$.
:::

## La topologia

::: definition def:pvar-topology (Topologia di Zariski sullo spazio proiettivo)
Gli insiemi chiusi di $\mathbb{P}^n$ sono le varietà proiettive. Una varietà proiettiva ha la topologia di sottospazio di $\mathbb{P}^n$.
:::

::: lean def:pvar-topology
:::

Questi insiemi soddisfano le regole per gli insiemi chiusi. Vale $V(1) = \emptyset$ e $V(0) = \mathbb{P}^n$. Uno zero comune delle forme in $J_1$ e in $J_2$ è uno zero di $J_1 + J_2$, e questo vale per qualsiasi famiglia di ideali. Inoltre $V(J_1) \cup V(J_2) = V(J_1J_2)$, con la dimostrazione di A4, @prop:noeth-variety-operations. Una catena decrescente di insiemi chiusi dà una catena crescente di ideali $I(X)$, e $X = V(I(X))$, perché $X = V(T)$ con $T \subseteq I(X)$. Quindi la catena si arresta. Così $\mathbb{P}^n$ è uno spazio noetheriano, e ogni varietà proiettiva è un'unione di un numero finito di componenti irriducibili (A7, @thm:prsp-components). Per l'@exr:pvar-irreducible-cone, un $X$ non vuoto è irriducibile esattamente quando lo è $C(X)$, e esattamente quando $I(X)$ è un ideale primo.

Ogni pezzo $U_i$ ha ora due topologie: quella di sottospazio di $\mathbb{P}^n$ e quella di $\mathbb{A}^n$ con $\varphi_i$. Sono la stessa.

::: proposition prop:pvar-pieces (I pezzi sono spazi affini) {lean="none: Mathlib has no proof that the standard affine pieces of P^n are open in the Zariski topology and homeomorphic to k^n"}
Il pezzo affine standard $U_i$ è aperto in $\mathbb{P}^n$, e $\varphi_i : U_i \to \mathbb{A}^n$ è un omeomorfismo per le topologie di Zariski.
:::

::: proof
Il complementare di $U_i$ è $V(x_i)$, quindi $U_i$ è aperto. Per abbreviare la notazione sia $i = 0$, e sia $u = (u_1, \dots, u_n)$ il sistema di coordinate di $\mathbb{A}^n$. Per una forma $F$ di grado $d$ poni $f(u) = F(1, u_1, \dots, u_n)$. Per l'@eq:pvar-scaling, $F(a) = a_0^d f(a_1/a_0, \dots, a_n/a_0)$ quando $a_0 \ne 0$. Quindi per $p \in U_0$ si ha $F(p) = 0$ esattamente quando $f(\varphi_0(p)) = 0$. Un insieme chiuso di $U_0$ è $V(T) \cap U_0$ per un insieme $T$ di forme, e $\varphi_0$ lo manda sugli zeri comuni dei polinomi $F(1, u)$ con $F \in T$. Questo è chiuso in $\mathbb{A}^n$.

Viceversa sia $Y \subseteq \mathbb{A}^n$ l'insieme degli zeri di polinomi $f$ in $u_1, \dots, u_n$. Se $f \ne 0$ ha grado $d$, allora $F = x_0^d f(x_1/x_0, \dots, x_n/x_0)$ è una forma di grado $d$ con $F(1, u) = f(u)$. Per la prima parte $\varphi_0^{-1}(Y)$ è l'insieme degli zeri comuni di queste forme $F$ in $U_0$, quindi è chiuso in $U_0$.
:::

Quindi un sottoinsieme $X$ di $\mathbb{P}^n$ è chiuso esattamente quando ogni $X \cap U_i$ è chiuso in $U_i \cong \mathbb{A}^n$, perché gli $U_i$ formano un ricoprimento aperto. Per studiare $X$ intorno a un punto si sceglie un pezzo che contiene il punto e si lavora con una varietà affine.

::: check chk:pvar-varieties
1. Quali tra gli ideali $(x + y^2, \, y^2)$ e $(x + y^2)$ di $k[x, y]$ sono omogenei?
2. Descrivi il cono affine su un insieme di tre punti in $\mathbb{P}^1$.
3. Qual è la dimensione dello spazio delle forme di grado $3$ in tre variabili?
:::
