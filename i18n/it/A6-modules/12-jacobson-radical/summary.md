---
title: Riepilogo
source: content/A6-modules/12-jacobson-radical/summary.md
source_hash: "eedecf1c"
translator: agent
reviewed_by: ""
---

- Il radicale di Jacobson $J(R)$ è l'intersezione degli ideali sinistri massimali (@def:jrad-jacobson-radical). È l'insieme degli $x$ che annullano ogni modulo semplice, e anche degli $x$ tali che $1 - rx$ è un elemento invertibile per ogni $r$, ed è un ideale bilatero, lo stesso a destra (@thm:jrad-characterizations). Per esempio $J(\mathbb{Z}/72) = (6)$ e $J(\mathbb{Z}) = 0$.
- Se $x$ è nilpotente, $1 - x$ è un elemento invertibile, e $u$ è invertibile esattamente quando la sua immagine in $R/J(R)$ è invertibile (@prop:jrad-unit-criterion). $J(R/J(R)) = 0$ (@prop:jrad-quotient).
- Un ideale nilpotente è contenuto in $J(R)$ (@def:jrad-nil-ideal, @prop:jrad-nil-in-radical). $J(T_n(k))$ è l'insieme delle matrici strettamente triangolari superiori (@prop:jrad-triangular), e $J(k[C_n]) = (t^m - 1)$ per $n = qm$ con $q$ potenza di $p = \operatorname{char} k$ e $p \nmid m$ (@prop:jrad-group-algebra).
- Lemma di Nakayama: un modulo $M$ finitamente generato con $J(R)M = M$ è $0$ (@thm:jrad-nakayama). Generatori di $M/J(R)M$ si sollevano a generatori di $M$ (@cor:jrad-lift-generators). Su un anello locale, gli insiemi minimali di generatori sono sollevamenti di basi di $M/\mathfrak{m}M$ (@prop:jrad-minimal-generators), e i moduli proiettivi finitamente generati sono liberi (@prop:jrad-local-free).
- Per un anello artiniano a sinistra, $J(R)$ è nilpotente (@thm:jrad-artinian-nilpotent) e $R/J(R)$ è semisemplice (@thm:jrad-semisimple-quotient). Per un'algebra di dimensione finita, $x \in J(A)$ esattamente quando ogni $ax$ è nilpotente, e in caratteristica $0$ il criterio della traccia determina $J(A)$ (@prop:jrad-finite-dimensional, @alg:jrad-radical).
- Una somma di moduli semplici è artiniana o noetheriana esattamente quando è finita (@lem:jrad-semisimple-chains). Quindi su un anello artiniano a sinistra un modulo è artiniano esattamente quando è noetheriano, e in tal caso ha lunghezza finita. In particolare l'anello è noetheriano a sinistra (@thm:jrad-hopkins-levitzki).
- Gli idempotenti si sollevano modulo un ideale nilpotente con il passo $a \mapsto 3a^2 - 2a^3$ (@thm:jrad-lifting-idempotents, @alg:jrad-lift), e allo stesso modo gli insiemi ortogonali completi (@prop:jrad-lift-orthogonal). Per un anello artiniano a sinistra, $P \mapsto P/J(R)P$ stabilisce una corrispondenza tra i moduli principali indecomponibili e i moduli semplici (@def:jrad-principal-indecomposable, @prop:jrad-pim-simple).
