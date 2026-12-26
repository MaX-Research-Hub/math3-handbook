---
title: Insiemi aperti, insiemi chiusi e convergenza
source: content/N3-real-analysis/02-open-closed/index.md
source_hash: "968740a9"
translator: agent
reviewed_by: ""
---

In N1 l'intervallo aperto $(0, 1)$ e l'intervallo chiuso $[0, 1]$ si comportano in modo diverso. Una funzione continua su $[0, 1]$ ammette un valore massimo, mentre $f(x) = 1/x$ su $(0, 1)$ non lo ammette. Una successione in $[0, 1]$ che converge ha il limite in $[0, 1]$, mentre la successione $1/n$ in $(0, 1)$ converge a $0$, fuori dall'intervallo. La differenza sta negli estremi. Ciascun punto di $(0, 1)$ ha spazio su entrambi i lati all'interno dell'intervallo, e $[0, 1]$ trattiene i limiti delle sue successioni.

::: figure fig:mtop-opening {fig=n3-mtop-opening width=0.7}
Un insieme aperto $U$ del piano. Attorno a ciascun suo punto $x$ esiste una palla $B(x, r)$ che sta dentro $U$. Vicino al bordo di $U$ il raggio deve essere piccolo, e un punto del bordo stesso non appartiene a $U$.
:::

In questo capitolo rendiamo precise le due idee in ogni spazio metrico. Un insieme è aperto quando ciascun suo punto è il centro di una palla contenuta nell'insieme, come nella @fig:mtop-opening. Un insieme è chiuso quando contiene i limiti delle sue successioni. Con queste due parole arrivano i punti di accumulazione, l'interno, la chiusura e il bordo di un insieme, gli insiemi densi e gli spazi separabili. La maggior parte delle dimostrazioni usa solo palle e la disuguaglianza triangolare, quindi vale in ogni spazio metrico. Gli esempi del Capitolo 1 mostrano dove il piano è una guida scarsa. Nella metrica discreta ogni insieme è aperto e chiuso, e in $\ell^\infty$ c'è una quantità non numerabile di punti a distanza 1 l'uno dall'altro.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un insieme di uno spazio metrico è aperto, chiuso, entrambe le cose o nessuna delle due, con le palle o con le successioni;
- dimostrare limiti in uno spazio metrico, e confrontare la convergenza in $\ell^\infty$ con la convergenza di ciascuna coordinata;
- trovare i punti di accumulazione, i punti isolati, l'interno, la chiusura e il bordo di un insieme;
- dimostrare che un insieme è denso, e stabilire se uno spazio è separabile;
- stabilire se due metriche sono equivalenti, e verificare con un computer le proprietà di una metrica;
- trovare gli insiemi aperti e quelli chiusi di un sottospazio.

## Prerequisiti

Dal Capitolo 1 servono gli spazi metrici, le palle, i sottospazi, la distanza da un insieme e gli spazi $\ell^1$, $\ell^\infty$, $B(X)$ e $C[a, b]$ (@def:ms-metric-space, @def:ms-ball, @def:ms-subspace-metric, @def:ms-distance-to-set, @def:ms-sequence-spaces). Da N1 servono i limiti di successioni e sottosuccessioni (@def:sequence-limit, @def:subsequence), la densità di $\mathbb{Q}$ (@thm:reals-rationals-dense) e il teorema di approssimazione di Weierstrass (@thm:weierstrass-approximation). Da F1 servono i complementi e le leggi di De Morgan per famiglie di insiemi (@def:complement, @prop:sets-de-morgan-families), gli insiemi numerabili (@def:countable, @prop:card-countable-union) e il ragionamento diagonale (@thm:cantor-diagonal).
