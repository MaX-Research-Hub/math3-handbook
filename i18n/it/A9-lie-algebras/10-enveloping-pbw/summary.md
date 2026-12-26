---
title: Riepilogo
source: content/A9-lie-algebras/10-enveloping-pbw/summary.md
source_hash: "744f7cf4"
translator: agent
reviewed_by: ""
---

- $U(L) = T(L)/J$ è l'algebra generata da $L$ con la regola $xy - yx = [x, y]$ (@def:pbw-enveloping). Gli omomorfismi $L \to A$ si estendono a $U(L)$ in un solo modo (@thm:pbw-universal), e gli $L$-moduli sono $U(L)$-moduli sinistri (@prop:pbw-modules).
- $U(L)$ è filtrata per la lunghezza delle parole, e $S(L)$ si applica su tutta $\operatorname{gr} U(L)$ (@prop:pbw-surjection). Per il teorema PBW questa applicazione è un isomorfismo, e i monomi ordinati formano una base di $U(L)$ (@thm:pbw-theorem).
- Quindi $L$ è contenuta in $U(L)$ (@cor:pbw-injective), $U(L)$ non ha divisori dello zero (@cor:pbw-domain), e $\dim U_p(L) = \binom{n+p}{p}$ quando $\dim L = n$.
- $U(\mathfrak{sl}_2)$ ha base $f^ah^be^c$. Su $\mathbb{C}$ il suo centro è $\mathbb{C}[c]$ con $c = ef + fe + \tfrac12h^2$ (@prop:pbw-center-sl2). In caratteristica $p$ anche $e^p$, $f^p$ e $h^p - h$ sono centrali (@prop:pbw-char-p).
- L'algebra inviluppante di $\mathcal{L}(X)$ è l'algebra libera $k\langle X \rangle$ (@thm:pbw-free-envelope). Per $n$ lettere $\ell_m = \frac1m\sum_{d \mid m} \mu(d)n^{m/d}$ (@prop:pbw-witt).
- Un'algebra di Lie $\langle X \mid R \rangle$ è un quoziente di $\mathcal{L}(X)$, e la tabella della parentesi presenta $\mathfrak{sl}_2$ (@prop:pbw-sl2-presentation).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $U(L)$ | l'algebra inviluppante universale di un'algebra di Lie $L$ | @sec:pbw-universal |
| $\iota$ | l'applicazione da un'algebra di Lie alla sua algebra inviluppante universale | @sec:pbw-universal |
| $U_p(L)$ | il sottospazio generato in $U(L)$ dai prodotti di al più $p$ elementi di $L$ | @sec:pbw-filtrations |
| $\operatorname{gr} A$ | l'algebra graduata associata a un'algebra filtrata $A$ | @sec:pbw-filtrations |
| $\mathcal{L}(X)$ | l'algebra di Lie libera su un insieme $X$; con un indice $m$, la sua componente di grado $m$ | @sec:pbw-free |
| $\ell_m$ | la dimensione della componente di grado $m$ dell'algebra di Lie libera su $n$ lettere | @sec:pbw-free |
