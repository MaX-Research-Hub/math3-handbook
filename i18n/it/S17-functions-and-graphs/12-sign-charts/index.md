---
title: "Schema dei segni: risolvere disequazioni"
source: content/S17-functions-and-graphs/12-sign-charts/index.md
source_hash: "c630e0e9"
translator: agent
reviewed_by: ""
---

Per quali numeri $x$ vale
$$ x^3 - 2x^2 - 5x + 6 > 0? $$
Possiamo provare alcuni numeri. Per $x = 0$ il valore è 6, per $x = 2$ è $-4$, e per $x = 4$ è 18. Ma qualche prova non ci dice che cosa succede tra i punti provati. La via d'uscita è scomporre. Per il teorema di Ruffini del Capitolo 8,
$$ x^3 - 2x^2 - 5x + 6 = (x + 2)(x - 1)(x - 3). $$
Ogni fattore cambia segno in un solo punto. Quindi i tre punti $-2$, 1 e 3 dividono la retta dei numeri in quattro intervalli, e su ogni intervallo il segno del prodotto non può cambiare. La risposta è $-2 < x < 1$ oppure $x > 3$, come nella @fig:sgn-opening.

::: figure fig:sgn-opening {fig=s17-sgn-opening width=0.8}
Il grafico di $y = x^3 - 2x^2 - 5x + 6 = (x + 2)(x - 1)(x - 3)$. Le parti del grafico sopra l'asse $x$ sono nel primo colore, quelle sotto sono grigie. I segmenti spessi sull'asse $x$ mostrano la soluzione $-2 < x < 1$ oppure $x > 3$ della disequazione.
:::

Questo capitolo trasforma l'idea in un metodo, lo schema dei segni. Il metodo vale per le disequazioni con polinomi e con frazioni. Con un po' di attenzione vale anche per le disequazioni con valori assoluti e con radici quadrate. Alla fine del capitolo lo usiamo per trovare i domini naturali e per confrontare due grafici. Troviamo anche la scatola più grande che si può ottenere piegando un foglio di cartone, senza grafico e senza analisi.

::: note {for=teachers}
Il capitolo ha un risultato centrale, il @thm:sgn-constant: un prodotto di fattori di primo grado mantiene il suo segno tra due radici consecutive. La Sezione 1 lo dimostra dalla regola del segno per i prodotti (@prop:sgn-product) e costruisce lo schema dei segni. La Sezione 2 aggiunge potenze di fattori (@thm:sgn-multiplicity) e fattori di secondo grado senza radici (@prop:sgn-no-root). La Sezione 3 riduce un quoziente a un prodotto (@prop:sgn-quotient). La Sezione 4 studia quando elevare al quadrato conserva le soluzioni (@prop:sgn-square, @prop:sgn-sqrt). La Sezione 5 contiene applicazioni, con una dimostrazione del volume massimo di una scatola. Gli errori tipici sono un fattore della forma $r - x$ (@pit:sgn-reversed-factor), una soluzione isolata persa (@pit:sgn-lost-point), una moltiplicazione per un'espressione di segno sconosciuto (@pit:sgn-multiply), e l'elevamento al quadrato di un membro che può essere negativo (@pit:sgn-squaring). I Capitoli 10 e 11 non servono: questo capitolo dimostra tutti i fatti sui segni che usa.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. trovare il segno di un prodotto o di un quoziente dai segni dei suoi fattori, e dimostrare che un prodotto di fattori di primo grado mantiene il suo segno tra due radici;
2. costruire uno schema dei segni e ricavarne le soluzioni di una disequazione;
3. risolvere disequazioni polinomiali, con radici ripetute e con fattori di secondo grado senza radici;
4. risolvere disequazioni razionali senza moltiplicare per un'espressione di segno sconosciuto;
5. risolvere disequazioni con valori assoluti e radici quadrate, per casi o elevando al quadrato quando entrambi i membri non sono negativi;
6. usare gli schemi dei segni per trovare domini naturali, confrontare grafici e rispondere a domande su scatole e recinzioni.

## Che cosa ti serve

Ti servono le [[inequality|disequazioni]] di S11 e le mosse che conservano o invertono il verso (@prop:ine-moves). Ti servono gli [[interval-of-numbers|intervalli]] e la loro notazione (@def:dom-interval), e il [[natural-domain|dominio naturale]] di una formula (@def:dom-natural), del Capitolo 1. Il Capitolo 1 ha trovato anche il segno di $(x - a)(x - b)$ (@prop:dom-two-factors); questo capitolo fa lo stesso con un numero qualsiasi di fattori. Ti servono il teorema di Ruffini (@thm:rft-factor) e il teorema delle radici razionali (@thm:rrt-rational-root) per scomporre un polinomio. Da S15 ti servono il [[discriminant|discriminante]] e il fatto che un polinomio di secondo grado con discriminante negativo ha il segno del suo coefficiente direttore (@prop:par-sign). Dal Capitolo 4 ti serve il [[absolute-value-function|valore assoluto]] (@prop:abs-cases, @prop:abs-basic).

Il Capitolo 10 mostra come il grafico di un polinomio attraversa o tocca l'asse $x$ in una radice (@thm:pgr-cross-touch), e costruisce i primi schemi dei segni dei polinomi (@thm:pgr-sign-between). Il Capitolo 11 disegna i grafici dei quozienti di polinomi. I due capitoli danno immagini per molti risultati di questo capitolo, ma qui le dimostrazioni non le usano.
