---
title: Note
source: content/S20-sequences-and-series/10-infinite-sums/notes.md
source_hash: "a27f68a8"
translator: agent
reviewed_by: ""
---

## Storia

Zenone di Elea nacque intorno al 490 a.C. Il suo libro è andato perduto e i suoi paradossi del moto ci sono giunti soprattutto attraverso Aristotele e gli autori che lo commentarono. La Dicotomia e l'Achille della @sec:inf-zeno sono due di questi. Una risposta moderna, nel sistema di Augustin-Louis Cauchy, è che $\frac12 + \frac14 + \dots = 1$ nel senso della @def:inf-sum, mentre una serie come $1 - 1 + 1 - \dots$ non ha somma. I filosofi discutono ancora se questo risponda a ogni parte della domanda di Zenone [@huggett2024].

Nicole Oresme (1323-1382) studiò a Parigi e nel 1377 divenne vescovo di Lisieux [@oconnor2003o]. Nelle sue *Questioni sulla Geometria di Euclide*, scritte intorno al 1350, studiò le serie infinite. Diede la somma di una serie geometrica con ragione minore di 1 senza una dimostrazione, e dimostrò che la serie armonica non ha somma. Partì da una lunghezza di un piede e aggiunse mezzo piede, poi un terzo di piede, poi un quarto, e così via senza fine. Raggruppò le parti come nel @thm:inf-oresme. Ogni gruppo è maggiore di mezzo piede, quindi il totale è infinito [@mazet2003, pagine 35-36 e 70-71].

Eulero (1707-1783) trattò la serie armonica in un articolo scritto nel 1734 e pubblicato nel 1740. Dimostrò che $H_n - \ln n$ tende a una costante, oggi indicata con $\gamma \approx 0.5772$, e la calcolò con cinque cifre decimali [@euler1740]. Nel 1735 scoprì che $1 + \frac14 + \frac19 + \dots = \frac{\pi^2}{6}$. Il problema aveva resistito a Jakob, Johann e Daniel Bernoulli, e anche Leibniz, Stirling e de Moivre ci avevano lavorato senza successo [@oconnor1998e]. La @fig:inf-timeline colloca queste tre persone nel tempo.

::: figure fig:inf-timeline {fig=s20-inf-timeline width=0.9}
Una linea del tempo delle persone di questo capitolo. Zenone di Elea nacque intorno al 490 a.C., Nicole Oresme scrisse le sue *Questioni* su Euclide intorno al 1350, ed Eulero trovò la costante 0.5772 nel 1734 e risolse il problema di Basilea nel 1735.
:::

## Letture consigliate

Abbott inizia il suo libro di analisi con le questioni di questo capitolo e definisce la somma di una serie con le somme parziali, come qui [@abbott2015]. Il classico libro di Knopp offre una teoria completa delle serie infinite, con molti criteri ed esempi [@knopp1990]. Havil racconta la storia della serie armonica e della costante $0.5772$ [@havil2003].

## Dove porta questo capitolo

Il Capitolo 11 trova la somma di ogni serie geometrica $a + ar + ar^2 + \dots$ che ne ha una, e la usa per i numeri periodici e per i pagamenti che continuano all'infinito. N1, *Analisi*, definisce il limite di una successione con la tolleranza della @def:inf-sum, dimostra la completezza dei numeri reali che usa il @thm:inf-bounded, e dà altri criteri per le serie. N3, *Analisi reale*, mostra che i termini di alcune serie possono essere riordinati per dare qualsiasi somma, un fatto strano a cui accenna il @pit:inf-brackets.
