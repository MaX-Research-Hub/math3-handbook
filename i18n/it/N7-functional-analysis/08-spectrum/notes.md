---
title: Note
source: content/N7-functional-analysis/08-spectrum/notes.md
source_hash: "b41f55aa"
translator: agent
reviewed_by: ""
---

## Storia

Hilbert studiò le forme quadratiche in un numero infinito di variabili nel 1906, nella quarta comunicazione sulle equazioni integrali [@hilbert1906]. Suddivise il loro spettro in uno spettro puntuale e uno spettro continuo, la parte della Sezione 8.3 che si vede nella moltiplicazione $M$. Riesz studiò le equazioni $x - K x = y$ per $K$ compatto, con la norma di un operatore [@riesz1918].

Toeplitz definì l'insieme numerico di una matrice nel 1918 e dimostrò che il suo bordo è convesso [@toeplitz1918]. Hausdorff completò la dimostrazione che l'insieme numerico è convesso nel 1919 [@hausdorff1919]. Von Neumann diede gli assiomi di uno spazio di Hilbert astratto nel 1930 e costruì su di esso la teoria spettrale degli operatori autoaggiunti, inclusi quelli non limitati [@vonneumann1930].

Gelfand dimostrò nel 1941 che lo spettro di ogni elemento di un anello normato complesso non è vuoto e che il raggio spettrale è il limite di $\lVert a^n \rVert^{1/n}$ [@gelfand1941]. Rickart diede nel 1958 una dimostrazione elementare del fatto che lo spettro non è vuoto, senza teoria delle funzioni complesse [@rickart1958]. Beurling descrisse nel 1949 i sottospazi invarianti dello shift nello spazio di Hardy [@beurling1949].

## Dove porta

Il Capitolo 9 mostra che lo spettro di un operatore compatto è numerabile, senza punti di accumulazione diversi da $0$, e che ciascuno dei suoi punti diversi da $0$ è un autovalore. Il Capitolo 10 usa il @thm:sptr-self-adjoint e la @prop:sptr-numerical-norm per dimostrare che $\lVert T \rVert$ oppure $- \lVert T \rVert$ è un autovalore di un operatore compatto autoaggiunto $T$, primo passo del teorema spettrale. Il Capitolo 11 ripete le dimostrazioni delle Sezioni 8.4 e 8.5 in un'algebra di Banach, e la teoria di Gelfand, costruita su queste dimostrazioni, dimostra il lemma di Wiener sulle serie di Fourier.

## Altri libri

[@brezis2011, Capitolo 6] tratta lo spettro di un operatore limitato, lo spettro di un operatore autoaggiunto compreso tra l'estremo inferiore e l'estremo superiore della sua forma quadratica, e il teorema spettrale per gli operatori compatti autoaggiunti.

Mathlib contiene l'aggiunto di un operatore limitato tra spazi di Hilbert come `ContinuousLinearMap.adjoint` [@mathlib2026]. Lo spettro di un elemento di un'algebra è `spectrum`, con `resolventSet` e `resolvent`. È compatto per `spectrum.isCompact`, e contenuto nel disco chiuso di raggio $\lVert a \rVert$ per `spectrum.subset_closedBall_norm`. La derivata della risolvente è `spectrum.hasDerivAt_resolvent_const_left`. In un'algebra di Banach complessa lo spettro non è vuoto per `spectrum.nonempty`, dimostrato con il teorema di Liouville come nella Sezione 8.7. Il raggio spettrale è `spectralRadius`, e la formula di Gelfand è `spectrum.pow_nnNorm_pow_one_div_tendsto_nhds_spectralRadius`. Per un elemento autoaggiunto di un C\*-algebra, come un operatore autoaggiunto su uno spazio di Hilbert, `IsSelfAdjoint.mem_spectrum_eq_re` dice che i punti dello spettro sono reali.
