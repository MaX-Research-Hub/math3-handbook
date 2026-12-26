---
title: Riepilogo
source: content/N6-measure/03-lebesgue-measure/summary.md
source_hash: "aa4ecbcd"
translator: agent
reviewed_by: ""
---

- La misura esterna di Lebesgue $m^*(E)$ è l'estremo inferiore delle lunghezze totali di ricoprimenti numerabili di $E$ con intervalli aperti (@def:omeas-lebesgue-outer). È numerabilmente subadditiva (@prop:omeas-outer-properties), vale $0$ sugli insiemi numerabili (@prop:omeas-countable-null) e assegna a un intervallo la sua lunghezza (@thm:omeas-interval), ma non è additiva.
- Una misura esterna (@def:omeas-outer-measure) tiene gli insiemi che dividono in modo additivo ogni insieme di prova, come nell'@eq:omeas-caratheodory. Formano una σ-algebra sulla quale è una misura, e gli insiemi di misura nulla superano il criterio (@thm:omeas-caratheodory, @prop:omeas-null-measurable).
- La misura di Lebesgue $m$ è $m^*$ sulla σ-algebra $\mathcal{L}$ dei suoi insiemi misurabili (@def:omeas-lebesgue-measure). $\mathcal{L}$ contiene gli insiemi di Borel (@prop:omeas-borel-measurable), è invariante per traslazioni e dilatazioni (@prop:omeas-translate-line) e contiene tutti i sottoinsiemi dell'insieme di Cantor, che ha misura $0$ (@prop:omeas-cantor).
- Ogni insieme misurabile è compreso tra un insieme chiuso e un insieme aperto di misura quasi uguale, ed è un insieme di Borel a meno di un insieme di misura nulla (@thm:omeas-regularity, @cor:omeas-borel-modulo-null).
- Una premisura si estende a una misura, in modo unico quando è σ-finita (@thm:omeas-extension). Quindi $m$ è l'unica misura sugli insiemi di Borel che assegna agli intervalli la loro lunghezza (@cor:omeas-length-unique).
- Per ogni $F$ crescente e continua a destra esiste esattamente una misura di Borel $\mu_F$ tale che $\mu_F((a, b]) = F(b) - F(a)$ (@thm:omeas-stieltjes). I salti di $F$ danno atomi, e la funzione di Cantor dà una misura senza atomi che vive su un insieme di misura nulla (@prop:omeas-cantor-measure).
- In $\mathbb{R}^n$, i ricoprimenti con scatole danno la misura di Lebesgue $m_n$ con $m_n(B) = \operatorname{vol}(B)$ per ogni scatola (@prop:omeas-box). Coincide con il contenuto di Jordan (@prop:omeas-jordan), viene moltiplicata per $|r|^n$ dalle dilatazioni (@prop:omeas-dilation) ed è l'unica misura di Borel invariante per traslazioni con $m_n([0, 1]^n) = 1$ (@thm:omeas-translation-unique).
- La probabilità uniforme su $[0, 1]$ esiste ed è unica, ogni funzione di ripartizione appartiene a una sola probabilità su $\mathbb{R}$ (@cor:omeas-cdf-exists), e la funzione quantile trasporta in questa probabilità la misura di Lebesgue su $(0, 1)$ (@prop:omeas-quantile).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $m^*(E)$ | la misura esterna di Lebesgue di un insieme $E$ di reali | @sec:omeas-outer |
| $\mu^*(E)$ | una misura esterna di un insieme $E$ | @sec:omeas-caratheodory |
| $\mathcal{M}_{\mu^*}$ | la σ-algebra degli insiemi misurabili secondo Carathéodory di $\mu^*$ | @sec:omeas-caratheodory |
| $\mathcal{L}$ | la σ-algebra degli insiemi misurabili secondo Lebesgue della retta | @sec:omeas-lebesgue |
| $\mu_F$ | la misura di Lebesgue-Stieltjes di una funzione $F$ crescente e continua a destra | @sec:omeas-stieltjes |
| $m_n(E)$ | la misura di Lebesgue di un insieme $E$ in $\mathbb{R}^n$ | @sec:omeas-rn |
