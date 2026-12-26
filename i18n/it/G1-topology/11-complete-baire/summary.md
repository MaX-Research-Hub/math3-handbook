---
title: Riepilogo
source: content/G1-topology/11-complete-baire/summary.md
source_hash: "8ae29d03"
translator: agent
reviewed_by: ""
---

- La completezza dipende dalla metrica: $(0, 1)$ e $\mathbb{R}$ sono omeomorfi, ma solo $\mathbb{R}$ è completo (@prop:cplt-not-topological). Uno spazio è completamente metrizzabile quando una metrica compatibile è completa (@def:cplt-completely-metrizable), e allora è uno spazio di Baire (@cor:cplt-baire).
- Un sottoinsieme aperto di uno spazio metrico completo è completamente metrizzabile con la metrica $d(x, y) + |1/d(x, F) - 1/d(y, F)|$ (@thm:cplt-open-subset). I sottospazi completamente metrizzabili di uno spazio completamente metrizzabile sono i suoi insiemi $G_\delta$ (@thm:cplt-alexandrov, @thm:cplt-gdelta-converse). Quindi gli irrazionali sono completamente metrizzabili e $\mathbb{Q}$ non lo è (@thm:cplt-irrationals, @prop:cplt-rationals).
- Uno spazio polacco è uno spazio separabile completamente metrizzabile (@def:cplt-polish). Lo spazio $\mathcal{N} = \mathbb{N}^{\mathbb{N}}$ ha come base di aperti e chiusi i cilindri $N_s$ (@def:cplt-baire-sequence-space). Le frazioni continue danno un omeomorfismo con gli irrazionali (@thm:cplt-nn-irrationals), e ogni spazio polacco non vuoto è una sua immagine continua (@thm:cplt-polish-image).
- Uno spazio di Hausdorff localmente compatto è uno spazio di Baire (@thm:cplt-baire-lch), con chiusure compatte una dentro l'altra (@lem:cplt-lch-closures). Quindi uno spazio di Hausdorff localmente compatto numerabile e non vuoto ha un punto isolato (@prop:cplt-countable-lch).
- Una struttura uniforme è un filtro di insiemi che contengono la diagonale, gli intorni uniformi, chiuso rispetto all'inverso, in cui ogni elemento ha una «metà» rispetto alla composizione (@def:cplt-uniform-space, @def:cplt-entourage). Le metriche e i gruppi topologici danno strutture uniformi (@prop:cplt-metric-uniform, @prop:cplt-group-uniform). Un filtro di Cauchy ha insiemi piccoli rispetto a ogni intorno uniforme, e in uno spazio metrico la completezza con i filtri di Cauchy coincide con quella con le successioni di Cauchy (@def:cplt-cauchy-filter, @prop:cplt-metric-complete).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{N}$ | lo spazio di Baire delle successioni, prodotto di una quantità numerabile di copie dello spazio discreto $\mathbb{N}$ | @sec:cplt-polish |
| $U[x]$ | l'insieme dei punti $y$ tali che $(x, y)$ appartiene all'intorno uniforme $U$ | @sec:cplt-uniform |
