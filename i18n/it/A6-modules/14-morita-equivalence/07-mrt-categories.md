---
title: Equivalenze di categorie
source: content/A6-modules/14-morita-equivalence/07-mrt-categories.md
source_hash: "21f1b80b"
translator: agent
reviewed_by: ""
---

## Equivalenze di categorie {#sec:mrt-link-f6 link=F6}

Questa sezione facoltativa collega la teoria di Morita all'[[equivalence-of-categories|equivalenza di categorie]] di F6 (@def:eqv-equivalence).

**Il criterio.** Per il @thm:eqv-criterion, un funtore fa parte di un'equivalenza esattamente quando è [[fully-faithful-functor|pieno e fedele]] (@def:fnt-full-faithful) e [[essentially-surjective-functor|essenzialmente suriettivo]] (@def:eqv-essentially-surjective). Un'equivalenza tra categorie di moduli è additiva anche senza richiederlo. Le equazioni di una somma diretta di due moduli dicono che un modulo con quattro applicazioni è un prodotto e un coprodotto. Per il @thm:adj-adjoint-equivalence, un'equivalenza $F$ è un aggiunto sia sinistro sia destro, quindi conserva prodotti e coprodotti per il @thm:adj-preserves-limits. Ora $f + g$ è la composizione della diagonale $M \to M \oplus M$, di $f \oplus g$ e dell'applicazione somma $M' \oplus M' \to M'$. Quindi $F(f + g) = F(f) + F(g)$.

**Aggiunzioni.** Per un progeneratore $P$ con $S = \operatorname{End}_R(P)^{\mathrm{op}}$, il @thm:hadj-adjunction dà l'isomorfismo
$$ \operatorname{Hom}_R(P \otimes_S N, M) \cong \operatorname{Hom}_S(N, \operatorname{Hom}_R(P, M)) , $$
naturale in $N$ e $M$. Quindi $T = P \otimes_S -$ è aggiunto sinistro di $H = \operatorname{Hom}_R(P, -)$, con unità $\nu \colon 1 \Rightarrow HT$ e counità $\mu \colon TH \Rightarrow 1$ come nell'@eq:mrt-unit-counit. Il @thm:mrt-morita dice che $\nu$ e $\mu$ sono isomorfismi, quindi la coppia è un'[[adjoint-equivalence|equivalenza aggiunta]] (@def:adj-adjoint-equivalence).

**Categorie abeliane.** La dimostrazione del @thm:mrt-keeps usa applicazioni, nuclei, conuclei e somme dirette, non elementi. Una categoria con nuclei, conuclei e somme dirette che si comportano come in $R\text{-Mod}$ si dice abeliana. Un teorema di Gabriel e Mitchell [@gabriel1962; @mitchell1964] estende il @thm:mrt-morita e il suo viceversa alle categorie abeliane con tutte le somme dirette. Una categoria di questo tipo è equivalente a $S\text{-Mod}$ esattamente quando ha un generatore proiettivo $P$ per cui $\operatorname{Hom}(P, -)$ commuta con le somme dirette.
