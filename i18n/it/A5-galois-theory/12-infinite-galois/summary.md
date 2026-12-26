---
title: Riepilogo
source: content/A5-galois-theory/12-infinite-galois/summary.md
source_hash: "36b00af2"
translator: agent
reviewed_by: ""
---

- L'unione di una catena di campi di ordine $p^{n!}$ è una chiusura algebrica $\overline{\mathbb{F}}_p$ di $\mathbb{F}_p$. Esiste un sottocampo $\mathbb{F}_{p^d}$ per ogni $d$, con $\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^d}$ esattamente quando $m \mid d$ (@prop:igal-closure-fp).
- Gli interi profiniti $\widehat{\mathbb{Z}}$ sono le famiglie compatibili $(a_n)$ con $a_n \in \mathbb{Z}/n$ (@def:igal-zhat). Gli automorfismi di $\overline{\mathbb{F}}_p$ formano un gruppo isomorfo a $\widehat{\mathbb{Z}}$, con il Frobenius come elemento 1 (@thm:igal-galois-fp).
- La famiglia con $e_n \equiv 0$ modulo la potenza di 2 contenuta in $n$ e $e_n \equiv 1$ modulo la parte dispari non è un intero. Quindi il suo automorfismo non è una potenza del Frobenius (@ex:igal-not-power). Una potenza del Frobenius coincide però con questo automorfismo su ogni insieme finito di livelli.
- Un limite inverso di gruppi è il gruppo delle famiglie compatibili in un prodotto (@def:igal-inverse-limit). Un gruppo profinito è un limite inverso di gruppi finiti (@def:igal-profinite-group). Gli interi $p$-adici sono $\mathbb{Z}_p = \varprojlim \mathbb{Z}/p^k$, e $\widehat{\mathbb{Z}} \cong \prod_\ell \mathbb{Z}_\ell$ (@prop:igal-zhat-product).
- Il gruppo di Galois di un'estensione di Galois infinita è il limite inverso dei gruppi delle sue sottoestensioni di Galois finite (@thm:igal-galois-limit). Gli automorfismi di pezzi finiti si estendono all'intero campo quando questo è numerabile (@prop:igal-extend).
- Nella topologia di Krull i sottogruppi aperti contengono qualche $\operatorname{Gal}(L/E)$ con $E$ finito su $K$ (@def:igal-krull). I sottogruppi aperti sono chiusi di indice finito, e i sottogruppi chiusi di indice finito sono aperti (@prop:igal-closed-open).
- Il teorema fondamentale mette in corrispondenza i campi intermedi con i sottogruppi chiusi. Il campo fisso di qualsiasi sottogruppo $H$ ha gruppo $\overline{H}$ (@thm:igal-fundamental). Il sottogruppo $\langle\operatorname{Fr}\rangle$ è denso in $\widehat{\mathbb{Z}}$ e fissa solo $\mathbb{F}_p$.
- Il gruppo di Galois di $\mathbb{Q}(\zeta_{p^\infty})$ è $\mathbb{Z}_p^\times$, e quello dell'estensione abeliana massimale $\mathbb{Q}^{\mathrm{ab}}$ è $\widehat{\mathbb{Z}}^\times$ (@thm:igal-cyclotomic).
- Le radici quadrate di tutti i primi danno il gruppo $(\mathbb{Z}/2)^{\mathbb{N}}$ delle successioni di segni, con una quantità numerabile di sottocampi quadratici (@prop:igal-square-roots). I sottogruppi di indice 2 sono una quantità non numerabile, e tutti tranne una quantità numerabile sono densi, con campo fisso $\mathbb{Q}$ (@prop:igal-index-two).
- Il gruppo di Galois assoluto $G_K$ è il gruppo della chiusura separabile (@sec:igal-absolute). È $\widehat{\mathbb{Z}}$ per un campo finito e $\mathbb{Z}/2$ per $\mathbb{R}$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\widehat{\mathbb{Z}}$ | gli interi profiniti, il limite inverso dei gruppi $\mathbb{Z}/n$ | @sec:igal-closure-fp |
| $\varprojlim G_n$ | il limite inverso di un sistema inverso di gruppi $G_n$ | @sec:igal-limits |
| $\mathbb{Z}_p$ | l'anello degli interi $p$-adici, il limite inverso degli anelli $\mathbb{Z}/p^k$ | @sec:igal-limits |
| $\mathbb{Q}^{\mathrm{ab}}$ | l'estensione abeliana massimale di $\mathbb{Q}$, generata da tutte le radici dell'unità | @sec:igal-cyclotomic |
| $G_K$ | il gruppo di Galois assoluto di un campo $K$ | @sec:igal-absolute |
