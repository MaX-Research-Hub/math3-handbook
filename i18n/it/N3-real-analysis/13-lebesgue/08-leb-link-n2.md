---
title: "Collegamento: contenuto nullo e misura nulla"
source: content/N3-real-analysis/13-lebesgue/08-leb-link-n2.md
source_hash: "6f60d1f9"
translator: agent
reviewed_by: ""
---

Questa sezione confronta gli insiemi di misura nulla con gli insiemi di contenuto nullo di N2. I capitoli successivi non ne dipendono.

## Contenuto nullo e misura nulla {#sec:leb-content-zero link=N2}

N2 integra su regioni di $\mathbb{R}^n$ usando gli insiemi di [[content-zero|contenuto nullo]] (@def:content-zero): insiemi che si possono coprire con un numero finito di scatole di volume totale piccolo. Sulla retta le scatole sono intervalli chiusi. Un insieme di contenuto nullo ha misura nulla: basta allargare ciascuno di questi intervalli chiusi, in numero finito, a un intervallo aperto lungo il doppio. La differenza tra le due nozioni è la differenza tra ricoprimenti finiti e numerabili. N2 ha dato l'esempio dei razionali di $[0, 1]$, che hanno misura nulla ma non contenuto nullo (@rem:mult-measure-zero). Per gli insiemi compatti le due nozioni coincidono: un ricoprimento di un insieme compatto con intervalli aperti ammette un sottoricoprimento finito (@thm:cpt-heine-borel), con lunghezza totale ancora minore.

Il teorema di N2 sulle funzioni con salti (@thm:mult-integrable-content-zero) richiede che le discontinuità formino un insieme di contenuto nullo. Il @thm:leb-criterion richiede solo misura nulla e dà anche il viceversa. La funzione di Thomae mostra la differenza. Le sue discontinuità sono i razionali di $[0, 1]$, che non hanno contenuto nullo, quindi il teorema di N2 non si applica. Il criterio mostra che la funzione è integrabile. La dimostrazione del @thm:leb-criterion vale senza modifiche in una scatola di $\mathbb{R}^n$, con scatole al posto degli intervalli.

N2 chiama un insieme limitato $A$ [[jordan-measurable|Jordan misurabile]] quando il suo bordo ha contenuto nullo (@def:jordan-measurable). La funzione indicatrice $\mathbf 1_A$ è discontinua esattamente nei punti di $\partial A$: intorno a un punto di questo tipo ci sono punti di $A$ e punti esterni ad $A$. Il bordo è chiuso e limitato, quindi è compatto, e ha contenuto nullo esattamente quando ha misura nulla. Grazie al @thm:leb-criterion si ottiene così una dimostrazione breve del fatto che $A$ è Jordan misurabile se e solo se $\mathbf 1_A$ è integrabile secondo Riemann su una scatola che contiene $A$.

L'insieme di Cantor grasso $S$ è chiuso e non ha punti interni, quindi $\partial S = S$. Non ha misura nulla (@prop:leb-fat-cantor), perciò non è Jordan misurabile, sebbene sia un sottoinsieme chiuso di $[0, 1]$. Il suo complementare $G$ in $[0, 1]$ è aperto ed è unione di infiniti intervalli aperti a due a due disgiunti di lunghezza totale $\frac12$. Anche il suo bordo contiene $S$, quindi nemmeno $G$ è Jordan misurabile. Come l'insieme dei punti a coordinate razionali del @pit:mult-not-jordan, questi insiemi non hanno lunghezza nel senso di N2. Hanno però misura di Lebesgue $\lambda(S) = \lambda(G) = \frac12$.
