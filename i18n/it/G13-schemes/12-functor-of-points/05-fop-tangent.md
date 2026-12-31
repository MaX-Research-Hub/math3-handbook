---
title: Spazi tangenti
source: content/G13-schemes/12-functor-of-points/05-fop-tangent.md
source_hash: "8167b8a2"
translator: agent
reviewed_by: ""
---

## Punti sui numeri duali

Sia $k$ un campo e $F$ un funtore covariante dalle $k$-algebre agli insiemi, per esempio uno schema su $k$ $X$. Un punto con valori in $k[\varepsilon]$ è un punto con una direzione, come nell'@ex:lrs-tangent. Questo ha senso per ogni funtore.

::: definition def:fop-tangent (Spazio tangente di un funtore)
Sia $x \in F(k)$. Lo **spazio tangente di un funtore** $F$ in $x$ è l'insieme
$$ T_xF = \{ v \in F(k[\varepsilon]) : v \mapsto x \text{ under } \varepsilon \mapsto 0 \} . $$ {#eq:fop-tangent}
:::

::: lean def:fop-tangent
:::

Da dove proviene la struttura di spazio vettoriale? Per $c \in k$ l'omomorfismo $\varepsilon \mapsto c\varepsilon$ determina un'applicazione $T_xF \to T_xF$, la moltiplicazione per $c$. Per le somme serve l'anello $D = k[\varepsilon_1, \varepsilon_2]$ con $\varepsilon_1^2 = \varepsilon_1\varepsilon_2 = \varepsilon_2^2 = 0$. Supponi che due vettori $v, w \in T_xF$ provengano sempre da un unico elemento di $F(D)$, con $v$ per $\varepsilon_2 \mapsto 0$ e $w$ per $\varepsilon_1 \mapsto 0$. Allora $v + w$ è l'immagine di questo elemento con $\varepsilon_1, \varepsilon_2 \mapsto \varepsilon$. Per gli schemi questa condizione vale.

::: proposition prop:fop-tangent (Lo spazio tangente di uno schema) {lean="none: the proof is long and is left to a later pass"}
Sia $X$ un $k$-schema, $x \in X(k)$ e $\mathfrak{m}$ l'ideale massimale di $\mathcal{O}_{X,x}$. Allora $T_xX$ è uno spazio vettoriale con le operazioni sopra definite, ed è naturalmente isomorfo a $\operatorname{Hom}_k(\mathfrak{m}/\mathfrak{m}^2, k)$.
:::

::: proof
Sia $U = \operatorname{Spec} B$ un aperto affine che contiene l'immagine di $x$. Gli spettri di $k[\varepsilon]$ e di $D$ hanno un solo punto, quindi tutti i punti in questione hanno valori in $U$. Il punto $x$ è un omomorfismo $\chi : B \to k$ di $k$-algebre. Un'applicazione $v : B \to k[\varepsilon]$ sopra $\chi$ ha la forma $v(b) = \chi(b) + \lambda(b)\varepsilon$. È un omomorfismo di $k$-algebre esattamente quando $\lambda$ è $k$-lineare e
$$ \lambda(bc) = \chi(b)\lambda(c) + \chi(c)\lambda(b) . $$ {#eq:fop-derivation}
Sia $\mathfrak{n} = \ker\chi$. Una tale $\lambda$ è $0$ su $k$ e su $\mathfrak{n}^2$, e $B = k \oplus \mathfrak{n}$. Quindi è data da una forma lineare su $\mathfrak{n}/\mathfrak{n}^2$. Viceversa, ogni forma lineare su $\mathfrak{n}/\mathfrak{n}^2$ dà l'applicazione $\lambda(b) = \lambda(b - \chi(b))$, e soddisfa l'@eq:fop-derivation, perché $(b - \chi(b))(c - \chi(c)) \in \mathfrak{n}^2$. L'ideale $\mathfrak{n}$ è massimale, quindi $\mathfrak{n}/\mathfrak{n}^2 = \mathfrak{m}/\mathfrak{m}^2$.

L'applicazione $\varepsilon \mapsto c\varepsilon$ sostituisce $\lambda$ con $c\lambda$. Un omomorfismo $B \to D$ su $\chi$ ha la forma $\chi + \lambda_1\varepsilon_1 + \lambda_2\varepsilon_2$, e la condizione è @eq:fop-derivation per $\lambda_1$ e per $\lambda_2$. Quindi è la stessa cosa di una coppia di vettori tangenti, e $\varepsilon_1, \varepsilon_2 \mapsto \varepsilon$ dà $\lambda_1 + \lambda_2$.
:::

Questo è lo [[zariski-tangent-space|spazio tangente]] di G7 (@thm:tspc-cotangent). Per le equazioni si tratta di un calcolo. Se $X \subseteq \mathbb{A}^n$ è dato da $f_1, \dots, f_m$, allora $a + \varepsilon v$ è un punto di $X$ esattamente quando $\sum_j (\partial f_i/\partial x_j)(a)\,v_j = 0$ per ogni $i$, come nell'@eq:smo-tangent.

::: example ex:fop-tangent-groups (Gruppi di matrici e la circonferenza)
1. Per ogni matrice quadrata $M$ la matrice $1 + \varepsilon M$ è invertibile, con inversa $1 - \varepsilon M$. Quindi lo spazio tangente di $\operatorname{GL}_n$ in $1$ è lo spazio di tutte le matrici $n \times n$. Nel gruppo si ha $(1 + \varepsilon M)(1 + \varepsilon N) = 1 + \varepsilon(M + N)$.
2. Tutti i prodotti di due elementi di matrice con $\varepsilon$ sono $0$, quindi $\det(1 + \varepsilon M) = 1 + \varepsilon\operatorname{tr} M$. Lo spazio tangente di $\operatorname{SL}_n$ in $1$ è lo spazio delle matrici di traccia $0$.
3. Il punto $(1 + \varepsilon a, \varepsilon b)$ appartiene alla circonferenza esattamente quando $2a = 0$. Se $\operatorname{char} k \ne 2$ lo spazio tangente in $(1, 0)$ è la retta $a = 0$. Se $\operatorname{char} k = 2$ è tutto il piano, perché allora la circonferenza è la retta doppia $(x + y + 1)^2 = 0$.
:::

::: pitfall pit:fop-residue (Punti con un campo residuo più grande)
Sia $x \in X$ un punto con $\kappa(x) \ne k$. Il duale di $\mathfrak{m}_x/\mathfrak{m}_x^2$ non è necessariamente l'insieme delle direzioni in $x$. Un esempio è il punto generico di $\mathbb{A}^1_k$, con $\mathfrak{m}_x = 0$ e $K = \kappa(x) = k(t)$. Gli omomorfismi $k[t] \to K[\varepsilon]$, $t \mapsto t + c\varepsilon$ con $c \in K$, formano uno spazio di dimensione $1$. In generale questi omomorfismi sono le $k$-derivazioni $\mathcal{O}_{X,x} \to \kappa(x)$. Costituiscono lo spazio tangente dello schema $\kappa(x)$ $X_{\kappa(x)}$ nel punto che $x$ definisce.
:::

## Piccoli movimenti di un sottospazio

Che cos'è un vettore tangente alla Grassmanniana? È un sottospazio $W$ che si muove un po'. Ogni vettore $w \in W$ si trasforma in $w + \varepsilon v$, e un moto interno a $W$ non cambia $W$. Quindi conta solo $v$ modulo $W$ (@fig:fop-tangent).

::: figure fig:fop-tangent {fig=g13-fop-tangent width=0.9}
Un piano $W$ nello spazio e un piano vicino. Il movimento manda ogni $w \in W$ in $w + \varepsilon v$, e l'applicazione $w \mapsto v$ modulo $W$ è un'applicazione lineare $\varphi : W \to V/W$.
:::

::: proposition prop:fop-tangent-grassmannian (Vettori tangenti alla Grassmanniana) {lean="none: the proof is long and is left to a later pass"}
Sia $V = k^n$ e $W \in \operatorname{Gr}(r, n)(k)$. Esiste un isomorfismo naturale di spazi vettoriali
$$ T_W\operatorname{Gr}(r, n) \cong \operatorname{Hom}_k(W, V/W) . $$ {#eq:fop-tangent-grassmannian}
L'applicazione $\varphi : W \to V/W$ appartiene al sottomodulo $\widetilde{W}_\varphi = \{ w + \varepsilon v : w \in W,\ v + W = \varphi(w) \}$ di $V \otimes_k k[\varepsilon]$.
:::

::: proof
Scrivi $V[\varepsilon] = V \oplus \varepsilon V$. Sia $\widetilde{W}$ una somma diretta di addendi di $V[\varepsilon]$ di rango $r$ con immagine $W$ in $V$. Se $\varepsilon y \in \widetilde{W}$, scrivi $y = y_1 + y_2$ con $y_1 \in \widetilde{W}$ e $y_2$ in un complementare. Allora $\varepsilon y_2 = 0$, quindi $\varepsilon y = \varepsilon y_1 \in \varepsilon\widetilde{W} = \varepsilon W$. Quindi $\widetilde{W} \cap \varepsilon V = \varepsilon W$. Per $w \in W$ scegli $w + \varepsilon v \in \widetilde{W}$. Due scelte differiscono per un elemento di $\varepsilon W$, quindi $\varphi(w) = v + W$ è ben definito ed è lineare. Per costruzione $\widetilde{W} = \widetilde{W}_\varphi$.

Viceversa, sia $\varphi$ lineare. L'insieme $\widetilde{W}_\varphi$ è chiuso rispetto alla somma, e $\varepsilon(w + \varepsilon v) = \varepsilon w$ vi appartiene, poiché $w + W = 0 = \varphi(0)$. Scegli una base $w_1, \dots, w_n$ di $V$ che inizi con una base di $W$, e $v_i$ con $v_i + W = \varphi(w_i)$ per $i \le r$. Allora $w_1 + \varepsilon v_1, \dots, w_r + \varepsilon v_r, w_{r + 1}, \dots, w_n$ è una base di $V[\varepsilon]$, perché modulo $\varepsilon$ il suo determinante non è $0$. I primi $r$ vettori formano una base di $\widetilde{W}_\varphi$. Quindi $\widetilde{W}_\varphi$ è una somma diretta di rango $r$.

L'applicazione $\varepsilon \mapsto c\varepsilon$ manda $\widetilde{W}_\varphi$ in $\widetilde{W}_{c\varphi}$. Per $\varphi$ e $\psi$ prendi $u_i$ con $u_i + W = \psi(w_i)$. Lo spazio generato dai vettori $w_i + \varepsilon_1v_i + \varepsilon_2u_i$ su $D$ dà $\widetilde{W}_\varphi$ e $\widetilde{W}_\psi$, e per $\varepsilon_1, \varepsilon_2 \mapsto \varepsilon$ dà $\widetilde{W}_{\varphi + \psi}$. Quindi la biiezione è lineare.
:::

La dimensione è $r(n - r)$, la dimensione relativa del @thm:fop-grassmannian. Nella carta $U_I$ il punto $W$ è il grafico di una matrice $X$, e un vettore tangente è $X + \varepsilon X'$ con una qualsiasi matrice $X'$. Per $r = 1$ si ottiene lo spazio tangente dello spazio proiettivo in una retta $\ell$, ovvero $\operatorname{Hom}_k(\ell, V/\ell)$.

::: check chk:fop-tangent
1. Trova gli spazi tangenti della curva $y^2 = x^3$ in $(0, 0)$ e in $(1, 1)$, su un campo qualsiasi.
2. Sia $W \subseteq k^3$ generato da $e_1$. Quale retta su $k[\varepsilon]$ appartiene a $\varphi(e_1) = 2e_2 - e_3 + W$?
3. Sia $F(A) = \{ a \in A : a^2 = 0 \}$. Trova $T_0F$ e confrontalo con il numero di punti di $F(k)$.
:::
