---
title: Riepilogo
source: content/A6-modules/06-hom-adjunction/summary.md
source_hash: "70d6a213"
translator: agent
reviewed_by: ""
---

- $\operatorname{Hom}_R(M, N)$ è un gruppo abeliano, e un modulo quando $R$ è commutativo. $\operatorname{Hom}_R(R/I, N) \cong N[I]$, e su un dominio a ideali principali, per $a$ e $b$ non nulli, $\operatorname{Hom}(R/(a), R/(b)) \cong R/(\gcd(a, b))$ (@prop:hadj-cyclic-hom). Le applicazioni da una somma diretta e verso un prodotto sono famiglie di applicazioni, e le applicazioni tra somme finite sono matrici (@prop:hadj-sums-products). Perciò l'ordine di $\operatorname{Hom}(A, B)$ per gruppi abeliani finiti è un prodotto di MCD (@alg:hadj-hom-groups).
- $\operatorname{Hom}_R(M, -)$ e $\operatorname{Hom}_R(-, N)$ sono esatti a sinistra ma non esatti (@thm:hadj-left-exact). $P$ è proiettivo esattamente quando $\operatorname{Hom}_R(P, -)$ è esatto (@thm:hadj-projective).
- Il modulo duale $M^* = \operatorname{Hom}_R(M, R)$ perde la torsione: $(\mathbb{Z}/n)^* = 0$ e $\mathbb{Q}^* = 0$. L'applicazione $M \to M^{**}$ è naturale, ed è un isomorfismo per $M$ proiettivo finitamente generato (@prop:hadj-double-dual). Per tali $M$, $M^* \otimes N \cong \operatorname{Hom}(M, N)$ (@thm:hadj-dual-tensor).
- L'aggiunzione tensore-Hom: $\operatorname{Hom}_S(M \otimes_R N, P) \cong \operatorname{Hom}_R(N, \operatorname{Hom}_S(M, P))$ per un $(S, R)$-bimodulo $M$, con $f \mapsto (n \mapsto f(- \otimes n))$, ed è compatibile con le applicazioni (@thm:hadj-adjunction).
- Per $R \to S$, ogni applicazione $R$-lineare $M \to N$ in un $S$-modulo si estende a una sola applicazione $S$-lineare $S \otimes_R M \to N$ (@thm:hadj-scalars). Per i gruppi questo è la reciprocità di Frobenius per il modulo indotto $k[G] \otimes_{k[H]} V$, di dimensione $[G : H] \dim V$ (@def:hadj-induced-module, @prop:hadj-frobenius-reciprocity).
- Le matrici $X$ tali che $XA = BX$ formano uno spazio di dimensione $\sum_{i, j} \deg \gcd(d_i, e_j)$ sui fattori invarianti (@thm:hadj-commuting-dimension). Il commutante di $A$ ha dimensione almeno $n$, con uguaglianza esattamente quando $A$ ha un solo fattore invariante (@exr:hadj-frobenius1910), e $XA - BX = C$ ha sempre esattamente una soluzione quando i polinomi minimi sono coprimi.
- L'aggiunzione, da sola, dimostra che il prodotto tensoriale è esatto a destra e conserva le somme dirette (@prop:hadj-left-adjoint).
