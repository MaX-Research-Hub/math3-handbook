---
title: Riepilogo
source: content/A7-commutative-algebra/01-prime-spectrum/summary.md
source_hash: "02d8504b"
translator: agent
reviewed_by: ""
---

- Lo spettro primo $\operatorname{Spec} A$ è l'insieme degli ideali primi di $A$ (@def:prsp-spectrum). Un elemento $f$ ha un valore in ogni punto $\mathfrak{p}$, la sua classe in $A/\mathfrak{p}$.
- Il nilradicale è l'intersezione di tutti i primi (@thm:prsp-nilradical), quindi $f$ si annulla in ogni punto esattamente quando è nilpotente. Il radicale di $I$ è l'intersezione dei primi che contengono $I$ (@cor:prsp-radical-primes).
- Gli insiemi $V(I)$ sono gli insiemi chiusi della topologia di Zariski (@def:prsp-zariski). Gli insiemi aperti principali $D(f)$ formano una base. Lo spettro è quasicompatto (@prop:prsp-quasi-compact) e un omomorfismo di anelli induce un'applicazione continua nel verso opposto (@prop:prsp-functorial).
- Le applicazioni $V$ e $I$ sono biiezioni inverse tra gli ideali radicali e gli insiemi chiusi (@thm:prsp-correspondence). La chiusura di un punto $\mathfrak{p}$ è $V(\mathfrak{p})$, quindi i punti chiusi sono gli ideali massimali.
- Gli idempotenti di $A$ corrispondono agli insiemi aperti e chiusi di $\operatorname{Spec} A$ (@prop:prsp-idempotents).
- Gli insiemi chiusi irriducibili sono gli insiemi $V(\mathfrak{p})$, ciascuno con l'unico punto generico $\mathfrak{p}$ (@thm:prsp-irreducible). Le componenti irriducibili sono gli insiemi $V(\mathfrak{p})$ per i primi minimali $\mathfrak{p}$ (@cor:prsp-minimal-components).
- Lo spettro di un anello noetheriano è uno spazio noetheriano (@prop:prsp-noetherian-space). Uno spazio noetheriano ha un numero finito di componenti irriducibili (@thm:prsp-components), quindi un anello noetheriano ha un numero finito di primi minimali.
- La dimensione di Krull è l'estremo superiore delle lunghezze delle catene di primi (@def:prsp-krull-dimension). Un campo ha dimensione $0$, $\mathbb{Z}$ e $k[x]$ hanno dimensione $1$, e $\mathbb{Z}[x]$ ha dimensione $2$ (@prop:prsp-dim-zx). Inoltre $\operatorname{ht}(\mathfrak{p}) + \dim A/\mathfrak{p} \le \dim A$ (@prop:prsp-height-dim).
- Uno spettro è quasicompatto e $T_0$, ed è $T_1$ esattamente quando ogni primo è massimale. Il teorema di Hochster descrive gli spazi che sono spettri.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{Spec} A$ | lo spettro primo di un anello $A$ | @sec:prsp-opening |
| $\operatorname{nil}(A)$ | il nilradicale di $A$ | @sec:prsp-radical |
| $\operatorname{rad}(I)$ | il radicale di un ideale $I$ | @sec:prsp-radical |
| $V(I)$ | i primi che contengono $I$, un insieme chiuso | @sec:prsp-zariski |
| $D(f)$ | i primi che non contengono $f$, un insieme aperto principale | @sec:prsp-zariski |
| $I(Y)$ | l'intersezione dei primi in un insieme $Y$ | @sec:prsp-correspondence |
| $\overline{Y}$ | la chiusura di un insieme $Y$ di punti | @sec:prsp-correspondence |
| $\dim A$ | la dimensione di Krull di $A$ | @sec:prsp-dimension |
| $\operatorname{ht}(\mathfrak{p})$ | l'altezza di un ideale primo | @sec:prsp-dimension |
