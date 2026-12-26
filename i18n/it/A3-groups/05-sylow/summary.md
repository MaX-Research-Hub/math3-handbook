---
title: Riepilogo
source: content/A3-groups/05-sylow/summary.md
source_hash: "6b834332"
translator: agent
reviewed_by: ""
---

- Sia $|G| = p^k m$ con $p \nmid m$. Un $p$-sottogruppo di Sylow è un sottogruppo di ordine $p^k$, e $n_p$ è il numero di questi (@def:syl-sylow-subgroup, @def:syl-number).
- Il coefficiente binomiale $\binom{p^k m}{p^k}$ è congruo a $m$ modulo $p$ (@lem:syl-binomial-mod-p), da $(1 + x)^{p} \equiv 1 + x^{p}$.
- Primo teorema: esiste un $p$-sottogruppo di Sylow (@thm:syl-first). La dimostrazione di Wielandt fa agire $G$ sui suoi sottoinsiemi di cardinalità $p^k$ e prende lo stabilizzatore di un insieme in un'orbita la cui dimensione non è divisibile per $p$.
- Secondo teorema: ogni $p$-sottogruppo è contenuto in un coniugato di un dato $p$-sottogruppo di Sylow, quindi tutti i $p$-sottogruppi di Sylow sono coniugati (@thm:syl-second).
- Terzo teorema: $n_p = [G : N_G(P)]$, $n_p$ divide $m$, e $n_p \equiv 1 \pmod p$ (@thm:syl-third). Un sottogruppo di Sylow è normale esattamente quando $n_p = 1$.
- $|\mathrm{GL}_n(\mathbb{F}_p)| = \prod_{i=0}^{n-1} (p^n - p^i)$, e le matrici unitriangolari superiori formano un $p$-sottogruppo di Sylow $U_n(\mathbb{F}_p)$ di ordine $p^{n(n-1)/2}$.
- Se $p < q$ e $p \nmid q - 1$, ogni gruppo di ordine $pq$ è ciclico. Nessun gruppo il cui ordine sia minore di 60 e non sia primo è semplice; le dimostrazioni contano i sottogruppi di Sylow e i loro elementi, oppure usano l'azione sui sottogruppi di Sylow.
- Argomento di Frattini: se $H$ è normale in $G$ e $P$ è un sottogruppo di Sylow di $H$, allora $G = H \, N_G(P)$. Il normalizzatore di un sottogruppo di Sylow coincide con il proprio normalizzatore.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{Syl}_p(G)$ | l'insieme dei $p$-sottogruppi di Sylow di $G$ | @sec:syl-question |
| $n_p$ | il numero dei $p$-sottogruppi di Sylow | @sec:syl-question |
| $U_n(\mathbb{F})$ | le matrici unitriangolari superiori $n$ per $n$ su $\mathbb{F}$ | @sec:syl-matrix |
