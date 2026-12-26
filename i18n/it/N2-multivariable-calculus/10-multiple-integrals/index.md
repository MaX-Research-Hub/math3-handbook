---
title: Integrali multipli
source: content/N2-multivariable-calculus/10-multiple-integrals/index.md
source_hash: "813f6dc7"
translator: agent
reviewed_by: ""
---

Una tenda copre un terreno quadrato, e il suo tetto è il grafico di una funzione $f(x, y)$ sopra il quadrato. Quanta aria c'è dentro? In N1 l'area sotto un grafico nasceva da rettangoli sottili. Qui il volume sotto un grafico nasce da colonne sottili. Dividi il quadrato in quadratini piccoli, su ognuno poggia una colonna la cui altezza è un valore di $f$ lì, e somma i volumi delle colonne. La @fig:mult-riemann-boxes mostra sedici colonne sotto un tetto curvo. Man mano che i quadratini diventano più piccoli, la somma dei volumi delle colonne si avvicina a un numero, l'integrale di $f$ sul quadrato.

::: figure fig:mult-riemann-boxes {fig=n2-riemann-boxes width=0.6}
La somma inferiore di $f(x, y) = 2.2 - (x^2 + y^2)/4$ su $[0, 2] \times [0, 2]$ per la partizione in 16 quadratini uguali. Su ogni quadratino la colonna ha come altezza il valore minimo di $f$ sul quadratino stesso, cioè il valore nel vertice più lontano dall'origine. Le colonne stanno sotto il grafico. Il loro volume totale è $L(f, P) = 5.05$, e l'integrale è $8.8 - 8/3 \approx 6.133$.
:::

La definizione è una copia della definizione di N1, Capitolo 10, con le scatole al posto degli intervalli. Il lavoro nuovo sta in due punti. Primo, una regione del piano come un disco non è una scatola, e il suo bordo è curvo. Per integrarci sopra estendiamo la funzione con il valore 0 dentro una scatola, e dobbiamo dimostrare che i salti sul bordo non fanno danni. Non ne fanno quando il bordo è piccolo in senso preciso: ha contenuto nullo. Secondo, una definizione tramite somme non è un modo per calcolare. Il teorema di Fubini calcola un integrale doppio come due integrali in una variabile, uno dopo l'altro, e poi il teorema fondamentale del calcolo si applica a ciascuno.

Questo capitolo definisce l'integrale su una scatola e dimostra che le funzioni continue sono integrabili. Definisce gli insiemi di contenuto nullo e l'integrale su una regione il cui bordo ha contenuto nullo. Dimostra il teorema di Fubini su una scatola con tutti i dettagli, ed estende il teorema alle regioni comprese tra due grafici, dove l'ordine di integrazione diventa una scelta. Poi calcola aree, volumi, masse e centri di massa. Due sezioni brevi mostrano come un computer calcola un integrale multiplo, con le regole prodotto e con punti casuali, e che cosa succede quando la regione o la funzione non è limitata. Il capitolo finisce con ciò che cambia l'integrale di Lebesgue.

## Obiettivi

Dopo questo capitolo sai:

- definire l'integrale di una funzione limitata su una scatola tramite somme inferiore e superiore, e dimostrare che le funzioni continue sono integrabili;
- dimostrare che un insieme ha contenuto nullo, e integrare su una regione il cui bordo ha contenuto nullo;
- dimostrare il teorema di Fubini su una scatola, e calcolare integrali doppi e tripli come integrali iterati;
- descrivere una regione tramite disuguaglianze in due ordini, e cambiare l'ordine di integrazione;
- calcolare aree, volumi, masse, centri di massa e momenti d'inerzia;
- stimare un integrale multiplo con una regola prodotto e con punti casuali, e confrontarne gli errori;
- spiegare perché i due integrali iterati di una funzione non limitata possono differire.

## Prerequisiti

Da N1 ti servono l'integrale di Riemann tramite somme inferiore e superiore (@def:lower-sum, @def:upper-sum, @def:riemann-integral, @thm:riemann-criterion), il teorema fondamentale del calcolo (@thm:ftc-second), gli integrali impropri (@def:improper-integral) e l'integrale gaussiano (@thm:gaussian-integral). Da questo volume ti servono gli insiemi compatti (@thm:heine-borel), il teorema di Weierstrass (@thm:extreme-value-rn), la continuità uniforme (@thm:uniform-continuity-rn) e il bordo di un insieme (@def:boundary). Per la @sec:mult-cubature ti serve la varianza di una variabile casuale da P1 (@def:variance).
