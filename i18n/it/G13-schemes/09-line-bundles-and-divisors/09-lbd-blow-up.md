---
title: Di nuovo lo scoppiamento
source: content/G13-schemes/09-line-bundles-and-divisors/09-lbd-blow-up.md
source_hash: "c915d1ae"
translator: agent
reviewed_by: ""
---

## Un ideale che diventa invertibile

Sia $Z$ un sottoschema chiuso di $X$ con fascio di ideali $\mathcal{I}$, e sia $f : T \to X$ un morfismo. Scrivi $\mathcal{I}\mathcal{O}_T$ per il fascio di ideali del sottoschema chiuso $f^{-1}(Z) = Z \times_X T$. Sugli insiemi affini è l'ideale $IC$ per $A \to C$ e $I \subseteq A$. È l'immagine di $f^\ast\mathcal{I} \to \mathcal{O}_T$. I due fasci possono essere diversi, come mostra l'esempio qui sotto.

::: theorem thm:lbd-blow-up (Proprietà universale dello scoppiamento) {lean="none: the statement uses blow-ups, which Mathlib does not have"}
Sia $X$ uno schema noetheriano, $Z$ un sottoschema chiuso con fascio di ideali $\mathcal{I}$, e $b : \operatorname{Bl}_Z X \to X$ lo scoppiamento.

1. Il divisore eccezionale $b^{-1}(Z)$ è un divisore di Cartier effettivo su $\operatorname{Bl}_Z X$.
2. Sia $T$ uno schema e $f : T \to X$ un morfismo tale che $f^{-1}(Z)$ sia un divisore di Cartier effettivo su $T$. Allora esiste esattamente un morfismo $g : T \to \operatorname{Bl}_Z X$ con $b \circ g = f$.
:::

Quindi l'ideale di $Z$ diventa invertibile su $\operatorname{Bl}_Z X$, e ogni morfismo che lo rende invertibile passa per $b$ in un solo modo. Questa è la **proprietà universale dello scoppiamento**. Essa determina $\operatorname{Bl}_Z X$ a meno di un unico isomorfismo su $X$.

::: proof
1. Su un aperto affine $\operatorname{Spec} A$ con $I = \Gamma(\operatorname{Spec} A, \mathcal{I})$ lo scoppiamento è ricoperto dagli insiemi $\operatorname{Spec} A[I/a]$, $a \in I$. Lì $I \cdot A[I/a]$ è generato da $a$, che non è un divisore dello zero (@prop:prj-blow-up-pieces).
2. *Unicità.* Siano $g$ e $g'$ due morfismi di questo tipo. Su ogni aperto affine di $X$ il morfismo $b$ è proprio, quindi $b$ è separato. Per la @prop:vlc-graph esiste un sottoschema chiuso $F$ di $T$ tale che un morfismo $h : T' \to T$ si fattorizza attraverso $F$ esattamente quando $gh = g'h$. Su $X \setminus Z$ il morfismo $b$ è un isomorfismo. Quindi $g = g'$ su $T \setminus f^{-1}(Z)$. Sia $\operatorname{Spec} C \subseteq T$ aperto con $\mathcal{I}\mathcal{O}_T$ generato da un elemento $c \in C$ che non è un divisore dello zero, e sia $J \subseteq C$ l'ideale di $F$. Allora $\operatorname{Spec} C_c$ si fattorizza attraverso $F$, quindi $J$ va in $0$ in $C_c$. L'applicazione $C \to C_c$ è iniettiva. Quindi $J = 0$. Quindi $F = T$ e $g = g'$.

   *Esistenza.* Lo schema $T$ è ricoperto da aperti $T'$ che $f$ manda in un aperto affine $\operatorname{Spec} A$ di $X$. L'ipotesi vale per ogni sottoinsieme aperto di $T'$. Quindi per l'unicità i morfismi sugli insiemi $T'$ coincidono sulle intersezioni, e si incollano. Quindi puoi supporre $X = \operatorname{Spec} A$. Sia $I = (a_0, \dots, a_r)$. Le immagini degli $a_i$ sono sezioni del fascio invertibile $\mathcal{I}\mathcal{O}_T$ che lo generano. Per il @thm:lbd-maps esse definiscono un morfismo $\varphi = (a_0 : \dots : a_r) : T \to \mathbb{P}^r_A$ su $A$. Lo scoppiamento è il sottoschema chiuso di $\mathbb{P}^r_A$ dato dal nucleo $K$ di $A[x_0, \dots, x_r] \to A[It]$, $x_i \mapsto a_it$. Sia $T_{a_i}$ l'aperto dove $a_i$ genera $\mathcal{I}\mathcal{O}_T$. Lì sia $e_j = a_j/a_i$, in modo che $e_ja_i = a_j$ in $\mathcal{O}_T$. Sia $P \in K$ omogeneo di grado $d$. Allora $P(a_0, \dots, a_r) = 0$ in $A$, quindi $a_i^dP(e_0, \dots, e_r) = 0$ su $T_{a_i}$. Lì $a_i$ è una base di $\mathcal{I}\mathcal{O}_T$, quindi non è un divisore dello zero. Quindi $P(e_0, \dots, e_r) = 0$. L'ideale dello scoppiamento su $U_i$ è generato dagli elementi $P/x_i^d$, e $\varphi$ li manda in $0$. Quindi $\varphi$ si fattorizza attraverso lo scoppiamento.
:::

Se $\mathcal{I}$ è invertibile su $X$, allora l'identità di $X$ ha la proprietà della parte 2, quindi $b$ è un isomorfismo. Questo è di nuovo l'@exr:prj-principal. Se $\mathcal{I}$ è nilpotente, per esempio se $Z = X$, allora un generatore locale $c$ di $\mathcal{I}\mathcal{O}_T$ è nilpotente. Può non essere un divisore dello zero solo se l'anello è $0$. Quindi lo schema vuoto è l'unico $T$, ed è lo scoppiamento.

## Il piano nell'origine

::: example ex:lbd-blow-up-plane (Il piano con la proprietà universale)
Sia $X = \mathbb{A}^2_k = \operatorname{Spec} k[x, y]$, sia $Z$ l'origine, e $\widetilde{X} = \operatorname{Bl}_Z X$.

*Morfismi verso $\widetilde{X}$.* Un morfismo $f : T \to X$ è una coppia di funzioni $(x, y)$ su $T$. Passa attraverso $\widetilde{X}$ se localmente su $T$ una delle funzioni divide l'altra e non è un divisore dello zero. Per la curva $t \mapsto (t^2, t^3)$ l'ideale è $(t^2, t^3) = (t^2)$. Quindi la curva passa attraverso lo scoppiamento, sul pezzo $\operatorname{Spec} k[x, s]$ con $y = sx$, come $t \mapsto (x, s) = (t^2, t)$. La cuspide è diventata una curva liscia, che tocca il divisore eccezionale $x = 0$ (@fig:lbd-blow-up). L'identità di $X$ non passa attraverso $\widetilde{X}$, perché $(x, y)$ non è invertibile.

*La proiezione si estende.* Le sezioni $x$ e $y$ generano il fascio invertibile $\mathcal{I}\mathcal{O}_{\widetilde{X}} = \mathcal{O}_{\widetilde{X}}(-E)$. Quindi definiscono un morfismo $\widetilde{X} \to \mathbb{P}^1_k$, che è $(x : y)$ fuori da $E$. Su $E$ è un isomorfismo $E \to \mathbb{P}^1_k$, e $\mathcal{O}_{\widetilde{X}}(-E)|_E = \mathcal{O}(1)$. Allo stesso modo la proiezione dell'@ex:lbd-projection diventa un morfismo sullo scoppiamento di $\mathbb{P}^2_k$ nel suo punto base.

*Il pullback non è l'ideale.* Su $\operatorname{Spec} B$, $B = k[x, s]$, il modulo di $b^\ast\mathcal{I}$ è $(x, y) \otimes_{k[x, y]} B$. Ha i generatori $e_1, e_2$ che corrispondono a $x$ e $y$, con l'unica relazione $ye_1 = xe_2$. Poiché $y = sx$, questa è $x(se_1 - e_2) = 0$. L'elemento $se_1 - e_2$ non è $0$ e $x$ lo annulla. In $\mathcal{I}\mathcal{O}_{\widetilde{X}}$, l'ideale $xB$, diventa $sx - y = 0$. Quindi $b^\ast\mathcal{I}$ non è invertibile.
:::

::: figure fig:lbd-blow-up {fig=g13-lbd-blow-up width=0.95}
L'applicazione $f(t) = (t^2, t^3)$ dalla retta al piano passa attraverso lo scoppiamento. Al centro c'è il pezzo dello scoppiamento con le coordinate $x$ e $s = y/x$, con il sollevamento $g(t) = (t^2, t)$ e il divisore eccezionale $E$. Le rette orizzontali $s = c$ vanno nelle rette $y = cx$ per l'origine a destra. Il punto $t = 0$ va nel punto $s = 0$ di $E$, la direzione della tangente alla cuspide.
:::

Per un sistema lineare $V \subseteq \Gamma(X, \mathcal{L})$ su uno schema $X$ di tipo finito su $k$, le sezioni in $V$ generano $\mathcal{B}\mathcal{L} \subseteq \mathcal{L}$ per un unico fascio di ideali $\mathcal{B}$. Il suo insieme degli zeri è l'insieme dei punti base. Fai lo scoppiamento di $\mathcal{B}$, con $b : \widetilde{X} \to X$. Allora i pullback delle sezioni generano il fascio invertibile $\mathcal{B}\mathcal{O}_{\widetilde{X}} \otimes b^\ast\mathcal{L}$. Quindi il morfismo verso $\mathbb{P}^n_k$ che $V$ dà fuori dai punti base si estende a tutto $\widetilde{X}$.

::: check chk:lbd-blow-up
1. Quali dei morfismi $\mathbb{A}^2_k \to \mathbb{A}^2_k$ dati da $(p, q) \mapsto (p, pq)$, $(p, q) \mapsto (p, q^2)$ e $(p, q) \mapsto (pq, pq)$ passano attraverso lo scoppiamento dell'origine?
2. Sia $Z$ l'origine di $\operatorname{Spec} k[x]/(x^2)$. Trova lo scoppiamento con la proprietà universale.
3. Perché l'unicità nel teorema fallisce se $f^{-1}(Z)$ è tutto $T$? Fai un esempio con due morfismi $g$.
4. Trova il sollevamento della curva $t \mapsto (t, t^2 + t)$ allo scoppiamento dell'origine del piano, e il suo punto su $E$.
:::
