---
title: Risolvere equazioni goniometriche
source: content/S19-trigonometry/12-trig-equations/index.md
source_hash: "786edf6b"
translator: agent
reviewed_by: ""
---

Nel Capitolo 7 abbiamo trovato un modello per la profondità dell'acqua in un porto, in metri, $t$ ore dopo la mezzanotte:
$$ d(t) = 2.7 + 1.9\cos\frac{2\pi(t - 3)}{12.4} . $$
Una barca ha bisogno di una profondità di 2 m. A quali orari può entrare nel porto? La @fig:teq-tide mostra la risposta sul grafico: la barca può entrare mentre l'onda si trova sopra la retta $d = 2$. Per trovare gli orari esatti dobbiamo risolvere l'equazione $d(t) = 2$, che è
$$ \cos\frac{2\pi(t - 3)}{12.4} = -\frac{0.7}{1.9} . $$

::: figure fig:teq-tide {fig=s19-teq-tide width=0.9}
La profondità $d(t)$ dell'acqua nell'arco di una giornata e la retta $d = 2$, che si incontrano quattro volte. Tra i primi due istanti e tra gli ultimi due, la profondità è inferiore a 2 m.
:::

L'arcocoseno del Capitolo 11 dà una soluzione di questa equazione. Ma il grafico incontra la retta quattro volte in una giornata, e infinite volte se continuiamo il grafico. In questo capitolo impariamo a trovare tutte le soluzioni a partire da una sola.

::: note {for=teachers}
La Sezione 1 trova tutte le soluzioni di $\sin x = a$, $\cos x = a$ e $\tan x = a$ a partire dai valori principali del Capitolo 11. La Sezione 2 seleziona le soluzioni in un intervallo e risolve il problema della marea. La Sezione 3 trasforma equazioni più difficili in equazioni elementari con l'algebra e le identità, e mette in guardia dalla divisione per un'espressione che può essere 0. La Sezione 4 risolve $a\sin x + b\cos x = c$ in due modi. Chiedi agli studenti di tracciare il grafico e la retta prima di calcolare, come suggeriscono le pagine iniziali. Lo schizzo dice loro quante soluzioni aspettarsi in ogni periodo.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. trovare tutte le soluzioni di $\sin x = a$, $\cos x = a$ e $\tan x = a$, e scriverle con un numero intero $k$;
2. trovare le soluzioni di un'equazione in un intervallo dato, e verificarne il numero con uno schizzo del grafico;
3. risolvere equazioni che diventano elementari dopo una sostituzione, una scomposizione o un'identità, senza perdere soluzioni;
4. risolvere $a\sin x + b\cos x = c$, e usare le equazioni goniometriche nei modelli di onde.

## Che cosa ti serve

Dal Capitolo 7 ti servono il periodo $2\pi$ del seno e del coseno (@thm:wav-period), il periodo $\pi$ della tangente (@prop:wav-tan-period) e gli zeri delle tre funzioni (@prop:wav-zeros). Dal Capitolo 8 ti serve la regola $\sin^2 x + \cos^2 x = 1$ (@thm:idn-pythagorean). Dai Capitoli 9 e 10 ti servono le formule di addizione e sottrazione e le formule di duplicazione, la forma $R\sin(x + \varphi)$ (@thm:afm-harmonic) e la sostituzione $t = \tan\frac{x}{2}$ (@thm:dha-t). Dal Capitolo 11 ti servono $\arcsin$, $\arccos$ e $\arctan$. Da S15 ti serve la soluzione di un'equazione di secondo grado.
