---
title: "Completamento del quadrato"
source: content/S15-polynomials-and-quadratic-equations/07-completing-square/index.md
source_hash: "70c2761c"
translator: agent
reviewed_by: ""
---

Attorno all'anno 825, a Baghdad, Muhammad al-Khwārizmī scrisse un libro di calcolo che diede all'algebra il suo nome. Uno dei suoi problemi recita: «un quadrato e dieci radici equivalgono a trentanove unità» [@oconnor1999a]. Nelle nostre lettere, il quadrato è $x^2$, una radice è $x$, e il problema è l'equazione
$$ x^2 + 10x = 39. $$
Il membro di sinistra non si scompone facilmente, e l'equazione non è della forma $x^2 = c$. Come possiamo trovare $x$?

::: figure fig:cs-opening {fig=s15-cs-opening width=1}
(a) Un quadrato di lato $x$ e due strisce di $5$ per $x$ hanno area $x^2 + 10x = 39$. (b) Manca un angolo di $5$ per $5$; aggiungilo. L'area ora è $39 + 25 = 64$. (c) La figura completata è un quadrato di lato $x + 5$, quindi $x + 5 = 8$ e $x = 3$.
:::

Disegna il quadrato $x^2$ e dividi $10x$ in due strisce di $5$ per $x$. Metti una striscia lungo il lato destro del quadrato e una lungo il lato superiore (@fig:cs-opening). La figura ha area 39. Manca un pezzo per formare un quadrato grande: un angolo di $5$ per $5$. Aggiungilo. Ora la figura è un quadrato di lato $x + 5$, e la sua area è $39 + 25 = 64$. Quindi
$$ (x + 5)^2 = 64, $$
e un quadrato di area 64 ha lato 8. Quindi $x + 5 = 8$ e $x = 3$. Verifica: $3^2 + 10 \cdot 3 = 9 + 30 = 39$.

Il passaggio da $x^2 + 10x$ a $(x + 5)^2$ è l'argomento di questo capitolo. Aggiungiamo l'angolo mancante, e un'equazione con $x^2$ e $x$ diventa un'equazione con un solo quadrato. A quel punto i metodi del Capitolo 2 la risolvono. La figura nasconde anche una seconda risposta. In algebra $(x + 5)^2 = 64$ vale anche quando $x + 5 = -8$, quindi anche $x = -13$ è una soluzione: $169 - 130 = 39$. Una lunghezza non può essere negativa, quindi la figura non la mostra.

::: note {for=teachers}
Questo capitolo è il ponte tra la scomposizione e la formula generale. La Sezione 1 risolve equazioni della forma $(x + h)^2 = k$ con le radici quadrate del Capitolo 2. La Sezione 2 completa il quadrato in $x^2 + bx$, con la figura di al-Khwārizmī e una dimostrazione in due righe. La Sezione 3 tratta un coefficiente direttore $a \ne 1$ e dimostra che la forma $a(x - h)^2 + k$ è unica. La Sezione 4 risolve qualsiasi equazione di secondo grado con un elenco di passaggi, ciascuno dei quali produce un'equazione equivalente. La Sezione 5 legge il valore minimo di una funzione di secondo grado dal quadrato completo, come anteprima dei Capitoli 9 e 10. Le tessere e i quadrati di carta aiutano con la figura. L'errore più comune è aggiungere l'angolo a un membro dell'equazione e non all'altro.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. risolvere un'equazione della forma $(x + h)^2 = k$, e stabilire dal segno di $k$ se ha due, una o nessuna soluzione;
2. completare il quadrato in $x^2 + bx + c$, con una figura e con l'algebra, anche quando $b$ è dispari;
3. scrivere $ax^2 + bx + c$ nella forma $a(x - h)^2 + k$, e dimostrare che $h$ e $k$ sono unici;
4. risolvere qualsiasi equazione di secondo grado completando il quadrato, e spiegare perché ogni passaggio mantiene le stesse soluzioni;
5. trovare il valore minimo o massimo di un polinomio di secondo grado dal suo quadrato completo.

## Che cosa ti serve

Dal Capitolo 2 ti servono la radice quadrata e le soluzioni di $x^2 = c$ (@prop:surd-square-equation). Dal Capitolo 4 ti servono $(a + b)^2 = a^2 + 2ab + b^2$ e $(a - b)^2 = a^2 - 2ab + b^2$. Dal Capitolo 6 ti servono le equazioni di secondo grado, le loro radici e la legge di annullamento del prodotto. Dagli anni precedenti ti servono le frazioni e le regole per le equazioni equivalenti.
