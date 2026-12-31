---
title: Ideali e algebre
source: content/G13-schemes/08-quasi-coherent-sheaves/06-qcoh-ideals.md
source_hash: "4cc78811"
translator: agent
reviewed_by: ""
---

## I sottoschemi chiusi sono fasci di ideali

::: definition def:qcoh-ideal (Fascio di ideali) {lean="none: the definition is left to a later pass, with the results that use it"}
Un **fascio di ideali** su uno schema $X$ è un $\mathcal{O}_X$-sottomodulo $\mathcal{I}$ di $\mathcal{O}_X$. Quindi $\mathcal{I}(U)$ è un ideale di $\mathcal{O}_X(U)$ per ogni aperto $U$.
:::

Sia $i : Z \to X$ un'immersione chiusa. Per definizione $i^\flat : \mathcal{O}_X \to i_\ast\mathcal{O}_Z$ è suriettiva (@def:fpr-immersions). Il suo nucleo $\mathcal{I}_Z$ è un fascio di ideali, quello delle funzioni che si annullano su $Z$. Ottieni la successione esatta
$$ 0 \to \mathcal{I}_Z \to \mathcal{O}_X \to i_\ast\mathcal{O}_Z \to 0 . $$ {#eq:qcoh-ideal-sequence}
La trovi nella @fig:qcoh-ideal. Il nucleo dipende solo dal sottoschema chiuso, cioè dalla classe dell'immersione chiusa.

::: figure fig:qcoh-ideal {fig=g13-qcoh-ideal width=0.95}
La successione esatta di un sottoschema chiuso $Z$, qui una curva in un piano $X$. L'insieme ombreggiato, o la curva spessa, è l'insieme dei punti in cui la spiga non è $0$. Per $\mathcal{I}_Z$ e $\mathcal{O}_X$ è il piano. Per $i_\ast\mathcal{O}_Z$ è la curva. Lungo la curva la spiga di $\mathcal{I}_Z$ è un ideale proprio di $\mathcal{O}_{X,x}$, e altrove è tutto $\mathcal{O}_{X,x}$.
:::

::: theorem thm:qcoh-closed (Sottoschemi chiusi e ideali) {lean="none: this library has only one direction of the bijection"}
Sia $X$ uno schema. L'applicazione $Z \mapsto \mathcal{I}_Z$ è una biiezione tra i sottoschemi chiusi di $X$ e i fasci di ideali quasicoerenti su $X$. L'insieme $Z$ è formato dai punti $x$ con $\mathcal{I}_{Z, x} \ne \mathcal{O}_{X, x}$. Inoltre $Z \subseteq Z'$ come schemi esattamente quando $\mathcal{I}_{Z'} \subseteq \mathcal{I}_Z$.
:::

::: proof
*$\mathcal{I}_Z$ è quasicoerente.* Sia $U$ un aperto affine. Per il @cor:fpr-closed-pieces $i^{-1}(U)$ è il sottoschema chiuso di $U$ con un ideale $I_U$ di $\mathcal{O}_X(U)$, e $\Gamma(U, i_\ast\mathcal{O}_Z) = \mathcal{O}_X(U)/I_U$. Quindi $\mathcal{I}_Z(U) = I_U$. Per $f \in \mathcal{O}_X(U)$ l'ideale di $i^{-1}(U_f)$ è $I_U \cdot \mathcal{O}_X(U)_f = (I_U)_f$. Questa è la condizione della parte 3 del @thm:qcoh-affine.

*L'applicazione è biiettiva.* Sia $\mathcal{I}$ un fascio di ideali quasicoerente, e $I_U = \mathcal{I}(U)$ per $U$ aperto affine. Per la parte 3 del @thm:qcoh-affine $I_{U_f} = (I_U)_f$, e questo è l'ideale di $\mathcal{O}_X(U)_f$ generato da $I_U$. Quindi per il @lem:fpr-ideals esiste esattamente un sottoschema chiuso $Z$ con $Z \cap U = V(I_U)$ per ogni $U$. Allora $\mathcal{I}_Z(U) = I_U = \mathcal{I}(U)$ per ogni $U$ affine. Questi insiemi formano una base, quindi $\mathcal{I}_Z = \mathcal{I}$.

*Punti e inclusioni.* Il punto $x$ appartiene a $Z$ esattamente quando la spiga di $i_\ast\mathcal{O}_Z = \mathcal{O}_X/\mathcal{I}_Z$ in $x$ non è $0$. Su un aperto affine l'ultima affermazione è parte del @thm:fpr-closed-affine, e tutte e due le inclusioni si possono verificare su aperti affini.
:::

Nell'@ex:qcoh-dvr il sottomodulo $(0, K)$ di $\mathcal{O}_X$ è un fascio di ideali che non è quasicoerente. Il quoziente $\mathcal{O}_X/(0, K)$ ha spiga $A$ nel punto chiuso $s$ e $0$ in $\eta$. Ma un sottoschema chiuso con un solo punto $s$ ha anello $A/(\pi^n)$ con $n \ge 1$. Quindi $(0, K)$ non determina alcun sottoschema chiuso, come nell'@exr:fpr-dvr-ideal.

::: example ex:qcoh-ideal-operations (Operazioni con sottoschemi chiusi)
Siano $Z$ e $Z'$ sottoschemi chiusi di $X$.

- L'intersezione $Z \cap Z'$ ha il fascio di ideali $\mathcal{I}_Z + \mathcal{I}_{Z'}$ (@def:fpr-intersection).
- Il fascio $\mathcal{I}_Z \cap \mathcal{I}_{Z'}$ è quasicoerente per la @prop:qcoh-operations. Il suo sottoschema chiuso ha come punti $Z \cup Z'$.
- Per $U$ affine sia $N_U$ l'ideale degli elementi nilpotenti di $\mathcal{O}_X(U)$. Se $a/f^n$ è nilpotente in $\mathcal{O}_X(U)_f$, allora $f^m a$ è nilpotente in $\mathcal{O}_X(U)$ per un opportuno $m$. Quindi gli ideali $N_U$ soddisfano la condizione del @lem:fpr-ideals, e provengono da un sottoschema chiuso. È $X_{\mathrm{red}}$ (@prop:fpr-reduced), e il @thm:qcoh-closed ne fornisce il fascio di ideali.
:::

Su uno schema localmente noetheriano ogni fascio di ideali quasicoerente è coerente. Quindi i sottoschemi chiusi corrispondono ai quozienti coerenti $\mathcal{O}_X/\mathcal{I}$ dell'algebra $\mathcal{O}_X$.

## I morfismi affini sono fasci di algebre

Uno schema affine su $\operatorname{Spec} A$ è una $A$-algebra. Che cos'è un morfismo affine verso uno schema $X$? È un fascio di algebre. Una **$\mathcal{O}_X$-algebra quasicoerente** è un fascio di anelli commutativi $\mathcal{A}$ con un omomorfismo $\mathcal{O}_X \to \mathcal{A}$ che rende $\mathcal{A}$ un $\mathcal{O}_X$-modulo quasicoerente.

::: theorem thm:qcoh-relative-spec (Lo spettro relativo) {lean="none: the proof needs the relative spectrum of a quasi-coherent sheaf of algebras, which this library has not stated yet"}
Sia $X$ uno schema e $\mathcal{A}$ una $\mathcal{O}_X$-algebra quasicoerente.

1. Esiste un morfismo affine $\pi : \operatorname{Spec}_X \mathcal{A} \to X$ con un isomorfismo $\pi_\ast\mathcal{O} \cong \mathcal{A}$ di $\mathcal{O}_X$-algebre. Per $U \subseteq X$ aperto affine lo schema $\pi^{-1}(U)$ è $\operatorname{Spec}\mathcal{A}(U)$.
2. Per ogni morfismo $t : T \to X$ esiste una biiezione, naturale in $T$, tra gli $X$-morfismi $T \to \operatorname{Spec}_X\mathcal{A}$ e gli omomorfismi $\mathcal{A} \to t_\ast\mathcal{O}_T$ di $\mathcal{O}_X$-algebre.
3. Ogni morfismo affine $f : Y \to X$ è isomorfo a $\operatorname{Spec}_X f_\ast\mathcal{O}_Y \to X$.
:::

::: proof
1. Per un aperto affine $U$ sia $Y_U = \operatorname{Spec}\mathcal{A}(U)$, con il morfismo $\pi_U : Y_U \to U$. Sia $V \subseteq U$ un aperto affine. La restrizione a $V$ è il pullback rispetto a $V \to U$, quindi $\mathcal{A}(V) = \mathcal{O}_X(V) \otimes_{\mathcal{O}_X(U)} \mathcal{A}(U)$ per la parte 3 della @prop:qcoh-tilde-rules. Questo significa che $Y_V = V \times_U Y_U$ (@lem:fpr-affine). Quindi $Y_V \to Y_U$ è un'immersione aperta con immagine $\pi_U^{-1}(V)$ (@lem:fpr-open).

   Siano $U$ e $U'$ aperti affini. Per ogni $V \subseteq U \cap U'$ affine, i sottoschemi aperti $\pi_U^{-1}(V)$ e $\pi_{U'}^{-1}(V)$ sono tutti e due identificati con $Y_V$. Per $V' \subseteq V$ le identificazioni coincidono, poiché le applicazioni di restrizione di $\mathcal{A}$ si compongono. Quindi si incollano in un isomorfismo da $\pi_U^{-1}(U \cap U')$ a $\pi_{U'}^{-1}(U \cap U')$ (@prop:lrs-glue-morphisms). La condizione di cociclo vale, perché sopra ogni $V \subseteq U \cap U' \cap U''$ affine tutti e tre i pezzi sono identificati con $Y_V$. Per il @thm:schm-glue gli $Y_U$ si incollano in uno schema $Y$, e i $\pi_U$ si incollano in $\pi : Y \to X$ con $\pi^{-1}(U) = Y_U$. Gli aperti affini $U$ ricoprono $X$, quindi $\pi$ è affine (@thm:mph-affine-local). Le sezioni di $\pi_\ast\mathcal{O}_Y$ su $U$ sono $\mathcal{A}(U)$, compatibili con le restrizioni. Quindi $\pi_\ast\mathcal{O}_Y \cong \mathcal{A}$ (@exr:lrs-basis-morphisms), e l'isomorfismo rispetta i prodotti perché lo fa su una base.
2. Un $X$-morfismo $h : T \to Y$ è una famiglia di $U$-morfismi $h_U : t^{-1}(U) \to Y_U$ per ogni aperto affine $U$ che coincidono su $V \subseteq U$. Per il @thm:aff-adjunction $h_U$ è un omomorfismo di $\mathcal{O}_X(U)$-algebre $\mathcal{A}(U) \to \Gamma(t^{-1}(U), \mathcal{O}_T) = (t_\ast\mathcal{O}_T)(U)$. La condizione su $V \subseteq U$ dice che queste applicazioni commutano con le restrizioni. Per l'@exr:lrs-basis-morphisms una famiglia di questo tipo è un morfismo di fasci, e rispetta i prodotti perché lo fa su una base.
3. Un morfismo affine è quasicompatto e quasiseparato, quindi $\mathcal{A} = f_\ast\mathcal{O}_Y$ è quasicoerente (@thm:qcoh-direct-image). Per la parte 2 l'identità di $\mathcal{A}$ fornisce un $X$-morfismo $Y \to \operatorname{Spec}_X\mathcal{A}$. Sopra un aperto affine $U$ è il morfismo canonico $f^{-1}(U) \to \operatorname{Spec}\Gamma(f^{-1}(U), \mathcal{O}_Y)$. Questo è un isomorfismo, perché $f^{-1}(U)$ è affine.
:::

Lo schema $\operatorname{Spec}_X \mathcal{A}$ è lo **spettro relativo** di $\mathcal{A}$. Per $X = \operatorname{Spec} A$ è $\operatorname{Spec}\Gamma(X, \mathcal{A})$.

::: example ex:qcoh-relative-spec (Quattro fasci di algebre)
- I polinomi $\mathcal{A} = \mathcal{O}_X[x_1, \dots, x_n]$ danno lo spazio affine $\mathbb{A}^n_X$. Per la parte 2 un morfismo $T \to \mathbb{A}^n_X$ su $X$ è una scelta di $n$ funzioni su $T$.
- Per un fascio di ideali quasicoerente $\mathcal{I}$ l'algebra $\mathcal{O}_X/\mathcal{I}$ dà il sottoschema chiuso del @thm:qcoh-closed.
- Sia $X$ uno schema integro e $\nu : X' \to X$ la sua normalizzazione (@thm:mph-normalization). Il morfismo $\nu$ è intero, quindi è affine, e $\mathcal{A} = \nu_\ast\mathcal{O}_{X'}$ è quasicoerente per il @thm:qcoh-direct-image. Per $U$ affine non vuoto l'anello $\mathcal{A}(U)$ è la chiusura integrale di $\mathcal{O}_X(U)$ nel campo delle funzioni.
- Sia $\mathcal{F}$ un fascio quasicoerente. Il modulo $\mathcal{O}_X \oplus \mathcal{F}$ diventa un'algebra con $(a, s)(b, t) = (ab, at + bs)$. Il suo spettro ha gli stessi punti di $X$, e $\mathcal{F}$ è un fascio di ideali con quadrato $0$.
:::

::: check chk:qcoh-ideals
1. Sia $x$ un punto chiuso di $X = \mathbb{P}^1_k$ con coordinate $(0 : 1)$. Descrivi $\mathcal{I}_x$ sui due pezzi affini standard. Quali delle restrizioni sono libere?
2. Per quali sottoschemi chiusi $Z$ di uno schema integro $X$ è $\mathcal{I}_Z$ il fascio $0$? Per quali è $\mathcal{O}_X$?
3. Sia $\mathcal{A} = \mathcal{O}_X \times \mathcal{O}_X$. Che cos'è $\operatorname{Spec}_X\mathcal{A}$? Che cos'è per $\mathcal{A} = 0$?
4. Sia $j : U \to X$ l'inclusione nel piano del piano privato dell'origine. Calcola $\operatorname{Spec}_X j_\ast\mathcal{O}_U$. Perché non è $U$?
:::
