---
title: Categorie e funtori
source: content/A6-modules/06-hom-adjunction/08-hadj-link-f6.md
source_hash: "4b833da5"
translator: agent
reviewed_by: ""
---

## Funtori aggiunti {#sec:hadj-f6-link link=F6}

Questa sezione facoltativa è un rimando a F6. Nel linguaggio di F6, $\operatorname{Hom}_R(M, -)$ e $\operatorname{Hom}_R(-, N)$ sono i [[hom-functor|funtori hom]] della categoria dei moduli sinistri su $R$ (@def:fnt-hom-functors). Le regole per $u^*$ e $v_*$ nella @sec:hadj-hom dicono che sono funtori, e il @thm:hadj-left-exact dice che sono esatti a sinistra. La regola del punto 1 della @prop:hadj-double-dual dice che $\mathrm{ev}$ è una trasformazione naturale (@def:fnt-natural), come afferma il @thm:fnt-double-dual per gli spazi vettoriali.

Un'aggiunzione tra due funtori $F$ e $G$ è una famiglia di biiezioni $\operatorname{Hom}(FX, Y) \cong \operatorname{Hom}(X, GY)$, naturale in $X$ e in $Y$. Allora $F$ è l'aggiunto sinistro e $G$ l'aggiunto destro. Il @thm:hadj-adjunction dice che $M \otimes_R -$ è un aggiunto sinistro di $\operatorname{Hom}_S(M, -)$, e il suo punto 3 è la naturalità. Il @thm:hadj-scalars dice che l'estensione degli scalari è un aggiunto sinistro della restrizione, e la @prop:hadj-frobenius-reciprocity dice lo stesso per l'induzione.

La dimostrazione della @prop:hadj-left-adjoint usa solo le biiezioni e la loro naturalità. Dimostra quindi che ogni aggiunto sinistro conserva conuclei e somme dirette. F6 afferma che gli aggiunti sinistri conservano i colimiti e gli aggiunti destri conservano i limiti, e che nuclei e prodotti sono limiti. Il punto 2 della @prop:hadj-left-adjoint è la forma del @cor:yon-iso con le frecce invertite. Lo stesso ragionamento mostra che un aggiunto sinistro di un funtore è unico a meno di isomorfismo (@exr:hadj-kan1958).
