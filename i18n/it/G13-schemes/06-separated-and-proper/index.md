---
title: Morfismi separati e propri, il criterio valutativo
source: content/G13-schemes/06-separated-and-proper/index.md
source_hash: "a59fddf6"
translator: agent
reviewed_by: ""
---

Un punto si muove su una retta. A ogni istante $t \ne 0$ si trova nel punto $t$. Dove si trova all'istante $t = 0$? Sulla retta affine si trova nell'origine. Ora fai piccole modifiche alla retta, solo nel punto in cui arriva il punto (@fig:vlc-opening). Se la retta ha due origini, ci sono due risposte. Se l'origine è stata rimossa, non c'è risposta. Sulla retta proiettiva c'è una sola risposta, e questa non cambia quando il moto è $1/t$ e il punto scorre all'infinito.

::: figure fig:vlc-opening {fig=g13-vlc-opening width=0.95}
Lo stesso punto mobile in tre schemi. A sinistra: sulla retta con due origini ha due limiti. Al centro: sulla retta senza origine non ha limite. A destra: sulla retta proiettiva, disegnata come una circonferenza, ha un solo limite.
:::

In topologia conosci le due proprietà che stanno dietro tutto questo. In uno [[hausdorff-space|spazio di Hausdorff]] una successione ha al più un limite, e in uno [[top-compact-space|spazio compatto]] metrico ogni successione ha una sottosuccessione convergente. Per gli schemi queste parole non servono. La topologia di Zariski di una retta non è di Hausdorff, e ogni schema affine è quasicompatto. Servono quindi altre definizioni. Un morfismo è *separato* se un certo diagonale è chiuso. È *proprio* se è separato e di tipo finito, e se manda chiusi in chiusi dopo ogni cambio di base.

Queste definizioni sono facili da usare nelle dimostrazioni e difficili da verificare. I risultati principali del capitolo danno un criterio di verifica con punti mobili. Un morfismo è separato quando ogni punto mobile ha al più un limite, e proprio quando ogni punto ne ha esattamente uno. Il ruolo dell'istante $t$ è giocato dagli anelli di valutazione di A7. Impari entrambi i criteri con le dimostrazioni complete e li usi per le curve, per lo spazio proiettivo e per i punti a coordinate razionali.

## Obiettivi

Dopo questo capitolo potrai:

- stabilire dalle pezzi affini di uno schema se è separato;
- usare la separabilità per intersezioni di aperti affini, per grafi e per l'uguaglianza di due morfismi;
- verificare se l'immagine di un morfismo quasicompatto è chiusa;
- trovare un anello di valutazione per una data specializzazione di punti;
- enunciare e dimostrare i due criteri valutativi, e dire dove viene usata ciascuna ipotesi;
- dimostrare che i morfismi finiti sono propri, e che uno schema proprio su un campo ha poche funzioni regolari;
- estendere un'applicazione razionale da una curva normale a uno schema proprio;
- calcolare il limite di un punto di $\mathbb{P}^n$ su $k((t))$, e la sua riduzione modulo un numero primo.

## Prerequisiti

Ti servono i Capitoli 3, 4 e 5 di questo libro: i punti dello spazio proiettivo su un anello locale (@thm:schm-local-points), prodotti fibrati, cambio di base e sottoschemi chiusi. Il Capitolo 5 tratta i morfismi di tipo finito e i morfismi finiti. Dall'A7 ti servono gli [[valuation-ring|anelli di valutazione]] e gli anelli di valutazione discreta (Capitolo 10), soprattutto il @thm:dede-existence. Le varietà di G7 (Capitoli 3 e 12) forniscono gli esempi classici.
