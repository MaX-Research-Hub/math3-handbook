---
title: "Una funzione è una macchina: dominio e immagine"
source: content/S17-functions-and-graphs/01-function-machine/index.md
source_hash: "4d8ea625"
translator: agent
reviewed_by: ""
---

Pensa a una macchina con un'apertura su ogni lato. Un numero entra da sinistra. La macchina lo raddoppia e aggiunge 3, e il risultato esce da destra. Inserisci 5 ed esce 13. Inserisci $-2$ ed esce $-1$. Inserisci due volte lo stesso numero ed esce due volte lo stesso risultato. La @fig:dom-opening mostra la macchina e, accanto, le coppie (ingresso, uscita) come punti nel piano.

::: figure fig:dom-opening {fig=s17-dom-opening width=1}
(a) Una macchina che raddoppia l'ingresso e aggiunge 3. Gli ingressi 5 e $-2$ danno le uscite 13 e $-1$. (b) Le coppie (ingresso, uscita) come punti. Stanno tutti sulla retta $y = 2x + 3$, il grafico della macchina.
:::

Per ogni macchina di questo tipo nascono tre domande. Quali ingressi accetta? Quali uscite possono uscire? Possiamo vedere tutto il suo funzionamento in un solo disegno? Per la macchina della figura le risposte sono brevi. Accetta ogni numero. Ogni numero può uscire: per ottenere 7, inserisci 2. Il suo disegno è una retta. Per la macchina «dividi 1 per l'ingresso» le risposte sono diverse. Rifiuta l'ingresso 0, e l'uscita 0 non esce mai.

Una macchina di questo tipo è una funzione. Le funzioni sono il linguaggio della scienza. La distanza di un sasso che cade dipende dal tempo. Il costo di una telefonata dipende dalla sua durata, e l'area di un quadrato dipende dal suo lato. In questo capitolo definiamo esattamente una funzione, con il suo insieme di ingressi, il dominio, e il suo insieme di uscite, l'immagine. Leggiamo e scriviamo la notazione $f(x)$ e disegniamo il grafico di una funzione. Tutti i capitoli successivi del libro usano queste idee.

::: note {for=teachers}
La Sezione 1 definisce una funzione, il suo dominio, codominio e immagine, con diagrammi di frecce e tabelle, e stabilisce quando due funzioni sono uguali. La Sezione 2 esercita la notazione $f(x)$, con espressioni come ingressi; il suo riquadro «Attenzione», su $f(a + b)$ letto come $f(a) + f(b)$, riguarda l'errore più comune dell'intero volume. La Sezione 3 definisce il grafico e dimostra il criterio della retta verticale. La Sezione 4 introduce la notazione degli intervalli e il dominio naturale. La Sezione 5 determina le immagini in due parti, «ogni valore appartiene a $R$» e «ogni elemento di $R$ è un valore». Insisti su entrambe le parti; gli studenti spesso danno solo la prima. L'immagine trovata con il discriminante, nella Sezione 5, è facoltativa per una classe meno sicura.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. stabilire se una regola, una tabella o un diagramma di frecce è una funzione, e indicare il suo dominio, codominio e immagine;
2. calcolare valori come $f(3)$, $f(a + 1)$ e $f(x + h)$, ed evitare l'errore $f(a + b) = f(a) + f(b)$;
3. stabilire con il criterio della retta verticale se una curva è il grafico di una funzione, e leggere valori, domini e immagini da un grafico;
4. scrivere insiemi di numeri come intervalli, e determinare il dominio naturale di una formula;
5. determinare l'immagine di una funzione e dimostrare che la risposta è completa.

## Che cosa ti serve

Da S14, Capitolo 1, serve l'idea di una regola con una tabella e un grafico, e da S14, Capitolo 2, serve la pendenza di una retta. Da S15 servono la radice quadrata (Capitolo 2), la scomposizione in fattori (Capitolo 5), la legge di annullamento del prodotto (il @thm:zp-zero-product), la formula risolutiva e il discriminante (il @thm:qf-formula e il @thm:qf-discriminant), e la forma canonica di una parabola (la @def:par-vertex-form). Da S11, Capitolo 10, serve risolvere disequazioni lineari.
