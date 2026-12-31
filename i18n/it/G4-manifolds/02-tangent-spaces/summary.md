---
title: Riepilogo
source: content/G4-manifolds/02-tangent-spaces/summary.md
source_hash: "29697c55"
translator: agent
reviewed_by: ""
---

- Un'applicazione $F \colon M \to N$ tra varietà lisce è liscia quando i suoi rappresentanti locali $\psi \circ F \circ \varphi^{-1}$ sono lisci (@def:tgt-smooth-map). Le composizioni di applicazioni lisce sono lisce (@prop:tgt-composition). La funzione altezza di $S^2$, l'applicazione quoziente $S^2 \to \mathbb{R}P^2$ e l'applicazione $A \mapsto A\mathbf{e}_3$ di $SO(3)$ sono lisce.
- Un diffeomorfismo tra varietà è una biiezione liscia con inversa liscia (@def:tgt-diffeomorphism). La retta con la carta $t \mapsto t^3$ è diffeomorfa a $\mathbb{R}$ mediante l'applicazione $t \mapsto t^3$, non mediante l'identità (@prop:tgt-cube-root).
- Per una superficie in $\mathbb{R}^3$, un vettore tangente agisce sulle funzioni come una derivata direzionale, che soddisfa la regola del prodotto. Una derivazione in $p$ è un'applicazione lineare $C^\infty(M) \to \mathbb{R}$ con questa regola di Leibniz, e lo spazio tangente $T_pM$ è lo spazio delle derivazioni in $p$ (@def:tgt-tangent-space).
- Le derivazioni sono locali, e lo si dimostra con le funzioni a gobba (@prop:tgt-local). Il lemma di Hadamard scrive $f(\mathbf{x}) = f(\mathbf{a}) + \sum_i (x^i - a^i) g_i(\mathbf{x})$ (@prop:tgt-hadamard), e mostra che le derivate parziali in $\mathbf{a}$ sono una base di $T_{\mathbf{a}}\mathbb{R}^n$ (@thm:tgt-basis). Quindi $\dim T_pM = \dim M$.
- Il differenziale $dF_p(v)(f) = v(f \circ F)$ è un'applicazione lineare $T_pM \to T_{F(p)}N$ (@def:tgt-differential). Soddisfa la regola della catena (@thm:tgt-chain-rule), e la sua matrice nei vettori tangenti coordinati è la matrice jacobiana del rappresentante locale (@prop:tgt-jacobian).
- Con un cambio di carte, i vettori tangenti coordinati e le componenti di un vettore cambiano tutti e due con la matrice jacobiana dell'applicazione di transizione (@prop:tgt-change-of-coordinates). La velocità di una curva è il differenziale della curva applicato a $d/dt$ (@def:tgt-velocity), e ogni vettore tangente è una velocità. Per una varietà in $\mathbb{R}^N$, $T_pM$ è lo spazio tangente di N2 (@prop:tgt-level-set).
- Il fibrato tangente $TM$ è l'unione degli spazi tangenti. Le sue carte naturali lo rendono una varietà liscia di dimensione $2n$, con le applicazioni di transizione $(\mathbf{x}, \mathbf{v}) \mapsto (\tau(\mathbf{x}), D\tau(\mathbf{x})\mathbf{v})$ (@thm:tgt-tangent-bundle). $TS^1$ è il cilindro $S^1 \times \mathbb{R}$.
- Un'applicazione liscia con differenziale invertibile in $p$ è un diffeomorfismo locale vicino a $p$ (@thm:tgt-inverse-function). L'applicazione quoziente $S^2 \to \mathbb{R}P^2$ è un diffeomorfismo locale, due a uno (@prop:tgt-double-cover). La dimensione e i punti di bordo sono invarianti per diffeomorfismi (@thm:tgt-invariance).
- Lo spazio cotangente $T^*_pM$ è il duale di $T_pM$. Il differenziale $df_p$ di una funzione è un covettore, e i $dx^i|_p$ sono la base duale dei $\partial/\partial x^i|_p$ (@prop:tgt-dual-basis). Le componenti di un covettore cambiano con la trasposta della matrice jacobiana. Il fibrato cotangente $T^*M$ è una varietà di dimensione $2n$ (@def:tgt-cotangent-bundle).
- Il piano tangente e il differenziale di G3 sono lo spazio tangente e il differenziale di una superficie regolare come varietà $2$-dimensionale (@sec:tgt-link-g3).
- Al computer, una derivazione può essere approssimata con le differenze centrali, con un errore dell'ordine di $h^2$, e il differenziale di un'applicazione in carte con la sua matrice jacobiana (@alg:tgt-derivation, @alg:tgt-pushforward).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $C^\infty(M)$ | l'algebra delle funzioni lisce su una varietà $M$ | @sec:tgt-smooth-maps |
| $T_pM$ | lo spazio tangente di una varietà $M$ in un punto $p$, le derivazioni in $p$ | @sec:tgt-derivations |
| $\frac{\partial}{\partial x^i}\Big\vert_p$ | il vettore tangente coordinato di una carta $(x^i)$ in $p$ | @sec:tgt-differential |
| $dF_p$ | il differenziale di un'applicazione liscia $F$ in un punto $p$, un'applicazione lineare tra spazi tangenti | @sec:tgt-differential |
| $TM$ | il fibrato tangente di una varietà $M$, l'unione dei suoi spazi tangenti | @sec:tgt-tangent-bundle |
| $T_p^*M$ | lo spazio cotangente di $M$ in $p$, il duale dello spazio tangente | @sec:tgt-cotangent |
| $df_p$ | il differenziale di una funzione liscia $f$ in $p$, un covettore | @sec:tgt-cotangent |
| $T^*M$ | il fibrato cotangente di una varietà $M$, l'unione dei suoi spazi cotangenti | @sec:tgt-cotangent |
