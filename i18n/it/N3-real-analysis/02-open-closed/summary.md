---
title: Riepilogo
source: content/N3-real-analysis/02-open-closed/summary.md
source_hash: "cc3bb793"
translator: agent
reviewed_by: ""
---

- Un insieme $U$ di uno spazio metrico è aperto quando ogni suo punto è il centro di una palla contenuta in $U$ (@def:mtop-open-set). Ogni palla aperta è aperta, ogni unione di insiemi aperti è aperta e ogni intersezione finita di insiemi aperti è aperta (@thm:mtop-open-set-algebra). Nella metrica discreta ogni insieme è aperto.
- Una successione $x_n$ converge a $x$ per $d(x_n, x) \to 0$ (@def:mtop-limit). I limiti sono unici e le successioni convergenti sono limitate. In $\ell^\infty$ la convergenza di ogni coordinata non dà la convergenza, e in $B(X)$ la convergenza è convergenza uniforme.
- Un insieme è chiuso quando il suo complementare è aperto. È chiuso esattamente quando contiene i limiti delle sue successioni convergenti (@thm:mtop-closed-sequential), ed esattamente quando contiene i suoi punti di accumulazione. Che un insieme sia chiuso può dipendere dalla metrica.
- L'interno di $A$ è il più grande insieme aperto contenuto in $A$, la chiusura $\overline{A}$ è il più piccolo insieme chiuso contenente $A$, e la chiusura è l'insieme dei limiti delle successioni in $A$ (@thm:mtop-closure-limits). La chiusura di una palla aperta può essere più piccola della palla chiusa.
- Un insieme è denso quando la sua chiusura è tutto lo spazio, e uno spazio è separabile quando ha un insieme denso numerabile. Gli spazi $\mathbb{R}^n$, $\ell^1$ e $C[a, b]$ sono separabili, mentre $\ell^\infty$ non lo è (@thm:mtop-linf-not-separable).
- Due metriche sono equivalenti quando hanno gli stessi insiemi aperti, il che avviene esattamente quando hanno le stesse successioni convergenti (@prop:mtop-equivalent-same-open). Metriche confrontabili sono equivalenti, e le metriche $d$ e $d/(1 + d)$ sono equivalenti ma non necessariamente confrontabili.
- Un insieme è aperto in un sottospazio $Y$ esattamente quando è la traccia su $Y$ di un insieme aperto di $X$ (@prop:mtop-relatively-open). Così $[0, 1)$ è aperto in $[0, 1]$, e ogni sottoinsieme di $\mathbb{Z}$ è aperto in $\mathbb{Z}$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $x_n \to x$ | la successione $x_n$ converge a $x$ in uno spazio metrico, $d(x_n, x)$ tende a 0 | @sec:mtop-convergence |
| $\operatorname{int} A$ | l'interno di un insieme $A$ di uno spazio metrico, l'insieme dei centri delle palle contenute in $A$ | @sec:mtop-closure |
| $\overline{A}$ | la chiusura di un insieme $A$ di uno spazio metrico, l'insieme dei punti a distanza 0 da $A$ | @sec:mtop-closure |
| $\partial A$ | il bordo di un insieme $A$ di uno spazio metrico, la chiusura di $A$ privata del suo interno | @sec:mtop-closure |
| $B_Y(y, r)$ | la palla aperta di raggio $r$ e centro un punto $y$ di un sottospazio $Y$, la traccia su $Y$ della palla di $X$ | @sec:mtop-subspaces |
