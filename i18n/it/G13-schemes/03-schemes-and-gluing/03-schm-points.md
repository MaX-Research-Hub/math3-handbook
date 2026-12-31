---
title: Punti
source: content/G13-schemes/03-schemes-and-gluing/03-schm-points.md
source_hash: "24e6605c"
translator: agent
reviewed_by: ""
---

## Un punto come applicazione

In G7 un punto è un luogo in cui una funzione ha un valore in $k$. In uno schema il valore $f(x)$ sta nel campo residuo $\kappa(x)$, che dipende da $x$. Trasformiamo questo in un morfismo dallo schema con un punto $\operatorname{Spec}\kappa(x)$. L'anello locale $\mathcal{O}_{X,x}$ dà uno schema di prova più grande.

::: proposition prop:schm-points (Le due applicazioni canoniche di un punto) {lean="none: the proof is long and is left to a later pass"}
Sia $X$ uno schema e $x \in X$. Sia $U = \operatorname{Spec} A$ un aperto affine che contiene $x$, e sia $\mathfrak{p} \subseteq A$ l'ideale primo di $x$.

1. L'omomorfismo $A \to A_{\mathfrak{p}} = \mathcal{O}_{X,x}$ dà un morfismo $j_x : \operatorname{Spec}\mathcal{O}_{X,x} \to X$. Non dipende da $U$. È un omeomorfismo sull'insieme dei punti $y \in X$ con $x \in \overline{\{y\}}$, con la topologia di sottospazio, ed è un isomorfismo sulle spighe.
2. La composizione di $j_x$ con $\operatorname{Spec}\kappa(x) \to \operatorname{Spec}\mathcal{O}_{X,x}$ è un morfismo $i_x : \operatorname{Spec}\kappa(x) \to X$ con immagine $x$. Il pullback di una funzione $f$ con $i_x$ è il suo valore $f(x)$.
3. Sia $K$ un campo. I morfismi $\operatorname{Spec} K \to X$ sono le coppie $(x, \sigma)$ formate da un punto $x \in X$ e un omomorfismo di campi $\sigma : \kappa(x) \to K$. Il morfismo di $(x, \sigma)$ è la composizione di $\operatorname{Spec} K \to \operatorname{Spec}\kappa(x)$ con $i_x$.
:::

::: proof
1. *Indipendenza.* Sia $V$ un secondo aperto affine che contiene $x$. Per la @prop:schm-basis esiste un aperto principale $W = U_f = V_g$ con $x \in W$. Gli omomorfismi da $\mathcal{O}_X(U)$ e da $\mathcal{O}_X(V)$ nella spiga passano attraverso $\mathcal{O}_X(W)$. Quindi entrambi i morfismi verso $X$ sono uguali al morfismo che $W$ determina.

   *L'immagine.* Gli ideali primi di $A_{\mathfrak{p}}$ sono gli ideali primi $\mathfrak{q} \subseteq \mathfrak{p}$ di $A$ (@thm:lclz-prime-correspondence), e questi sono i punti $y \in U$ con $x \in \overline{\{y\}}$. Un punto $y \in X$ con $x \in \overline{\{y\}}$ sta in ogni aperto che contiene $x$, quindi sta in $U$. Per $a \in A$ e $s \notin \mathfrak{p}$ l'insieme $D(a/s)$ è la controimmagine di $D(a)$. Quindi $\operatorname{Spec} A_{\mathfrak{p}}$ ha la topologia di sottospazio di $U$. Sulle spighe in $\mathfrak{q}$ l'omomorfismo è $A_{\mathfrak{q}} \to (A_{\mathfrak{p}})_{\mathfrak{q}A_{\mathfrak{p}}}$. Entrambi gli anelli sono le frazioni di $A$ con denominatori esterni a $\mathfrak{q}$, quindi è un isomorfismo.
2. Il nucleo di $A \to \kappa(x)$ è $\mathfrak{p}$, quindi l'immagine è il punto $x$. Il resto è la definizione di valore.
3. Sia $h : \operatorname{Spec} K \to X$ un morfismo, sia $x$ la sua immagine, e prendi $U = \operatorname{Spec} A$ come sopra. Allora $h$ è un morfismo verso $U$, quindi è dato da un omomorfismo $A \to K$. Il suo nucleo è $\mathfrak{p}$. Si estende alle frazioni con denominatori esterni a $\mathfrak{p}$, e si fattorizza in un unico modo attraverso $A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}} = \kappa(x)$. Viceversa, ogni $\sigma$ dà un omomorfismo di questo tipo.
:::

Un punto $y$ con $x \in \overline{\{y\}}$ si dice una *generalizzazione* di $x$, e $x$ si dice una *specializzazione* di $y$. Per un punto chiuso di una curva irriducibile, $\operatorname{Spec}\mathcal{O}_{X,x}$ ha due punti: $x$ e il punto generico della curva. Se questo anello locale è un anello di valutazione discreta, allora il suo spettro si chiama un *trait*. È il più piccolo pezzo di curva su cui un punto può muoversi (@fig:schm-point-maps).

::: figure fig:schm-point-maps {fig=g13-schm-point-maps width=0.95}
Tre schemi di prova con applicazioni verso una superficie $X$. Il punto $\operatorname{Spec}\kappa(x)$ va in $x$. Lo schema locale $\operatorname{Spec}\mathcal{O}_{X,x}$ è formato da $x$, dai punti generici di tutte le curve per $x$ e dal punto generico di $X$. Un trait $\operatorname{Spec} R$ ha un punto chiuso $s$ e un punto generico $\eta$.
:::

## Applicazioni da uno schema locale

Sia $R$ un anello locale, $s \in \operatorname{Spec} R$ il suo punto chiuso, e $h : \operatorname{Spec} R \to X$ un morfismo. L'unico aperto di $\operatorname{Spec} R$ che contiene $s$ è l'intero spazio, perché ogni chiuso non vuoto contiene $s$. Quindi se $U \subseteq X$ è un aperto con $h(s) \in U$, allora $h^{-1}(U)$ è tutto, e
$$ h(\operatorname{Spec} R) \subseteq U . $$ {#eq:schm-local-in-affine}
Quindi un'applicazione da uno schema locale sta in un solo pezzo affine, ed è descritta da un singolo omomorfismo di anelli. Nell'@exr:schm-local-maps trovi tutte queste applicazioni: sono le coppie di un punto $x$ e un omomorfismo locale $\mathcal{O}_{X,x} \to R$.

## Punti generici

::: proposition prop:schm-generic (Ogni chiuso irriducibile ha un punto generico)
Sia $X$ uno schema e $Z \subseteq X$ un sottoinsieme chiuso irriducibile. Esiste esattamente un punto $\eta \in Z$ con $\overline{\{\eta\}} = Z$. Se $U$ è un aperto affine che interseca $Z$, allora $\eta \in U$, e $\eta$ è il punto generico di $Z \cap U$.
:::

::: proof
Sia $U$ un aperto affine che interseca $Z$. L'insieme $Z \cap U$ è un sottoinsieme aperto non vuoto di $Z$, quindi è denso in $Z$, ed è irriducibile. Per il @thm:prsp-irreducible esso ha esattamente un punto generico $\eta$ in $U$. La chiusura di $\{\eta\}$ in $X$ contiene $Z \cap U$, quindi è $Z$. Ora sia $\eta'$ un punto qualsiasi con $\overline{\{\eta'\}} = Z$. Se $\eta' \notin U$, allora $\{\eta'\}$ sta nel chiuso $Z \setminus U$, che è più piccolo di $Z$. Questo è impossibile. Quindi $\eta' \in U$, è un punto generico di $Z \cap U$, e $\eta' = \eta$.
:::

::: lean prop:schm-generic
:::

Quindi $x \mapsto \overline{\{x\}}$ è una biiezione dai punti di uno schema ai suoi sottoinsiemi chiusi irriducibili. In particolare, due punti diversi hanno chiusure diverse. Sulla superficie $\operatorname{Spec}\mathbb{Z}[t]$ i sottoinsiemi chiusi irriducibili sono l'intera superficie, le curve irriducibili e i punti chiusi.

## Punti con valori in un anello

Un'equazione come $x^2 + y^2 = 1$ ha soluzioni in ogni anello. La definizione seguente le raccoglie tutte.

::: definition def:schm-valued-point (Punti con valori in un anello)
Sia $X$ uno schema e $A$ un anello. Un **punto con valori in $A$** di $X$ è un morfismo $\operatorname{Spec} A \to X$. Scrivi $X(A)$ per l'insieme di tutti questi punti. Più in generale, $X(T)$ è l'insieme dei morfismi $T \to X$ per uno schema $T$.
:::

::: lean def:schm-valued-point
:::

Sia $k$ un campo. Uno *schema su $k$* è uno schema $Y$ con un morfismo $Y \to \operatorname{Spec} k$, e un *morfismo su $k$* è un morfismo che rispetta questi morfismi verso $\operatorname{Spec} k$. Per uno schema $Y$ su $k$, $Y(k)$ indica solo i morfismi $\operatorname{Spec} k \to Y$ su $k$.

Un omomorfismo $A \to B$ dà un'applicazione $X(A) \to X(B)$ per composizione con $\operatorname{Spec} B \to \operatorname{Spec} A$. Un morfismo $X \to Y$ dà un'applicazione $X(A) \to Y(A)$.

::: example ex:schm-solutions (Soluzioni di equazioni)
1. Sia $X = \operatorname{Spec}\mathbb{Z}[x_1, \dots, x_n]/(F_1, \dots, F_m)$. Un omomorfismo da questo anello ad $A$ è dato dalle immagini $a_i$ degli $x_i$, quindi
$$ X(A) = \{ a \in A^n : F_1(a) = \dots = F_m(a) = 0 \} . $$
In particolare lo *spazio affine* $\mathbb{A}^n_{\mathbb{Z}} = \operatorname{Spec}\mathbb{Z}[x_1, \dots, x_n]$ ha $\mathbb{A}^n_{\mathbb{Z}}(A) = A^n$. Per ogni anello $B$ scriviamo $\mathbb{A}^n_B = \operatorname{Spec} B[x_1, \dots, x_n]$.
2. La retta affine $\mathbb{A}^1_{\mathbb{Z}}$ ha come punti con valori in $\mathbb{C}$ i numeri $c \in \mathbb{C}$. Per la @prop:schm-points ogni $c$ è un punto $x$ con un omomorfismo $\kappa(x) \to \mathbb{C}$. I numeri $\sqrt{2}$ e $-\sqrt{2}$ danno lo stesso punto $(t^2 - 2)$ con due omomorfismi. Ogni numero trascendente dà il punto generico $(0)$ con campo residuo $\mathbb{Q}(t)$.
3. L'equazione $x^2 + y^2 = -1$ non ha soluzioni in $\mathbb{R}$, ma il suo schema su $\mathbb{R}$ ha comunque infiniti punti. In uno schema, i punti e le soluzioni in un anello sono cose diverse.
:::

::: check chk:schm-points
1. Trova il campo residuo e la chiusura del punto $(3)$ di $\mathbb{A}^1_{\mathbb{Z}}$. Quali punti $y$ soddisfano $(3, t) \in \overline{\{y\}}$?
2. Quanti punti con valori in $\mathbb{F}_4$ ha $\operatorname{Spec}\mathbb{F}_2[t]/(t^2 + t + 1)$, e quanti punti ha?
3. Sia $R$ un anello di valutazione discreta. Descrivi l'immagine di un morfismo $\operatorname{Spec} R \to X$ in termini di due punti di $X$.
4. Perché uno schema con almeno due punti non è lo spazio con la topologia grossolana, in cui solo $\varnothing$ e l'intero spazio sono aperti?
:::
