---
title: Problemi che conducono a equazioni di secondo grado
source: content/S15-polynomials-and-quadratic-equations/06-zero-product/04-zp-problems.md
source_hash: "52dd072a"
translator: agent
reviewed_by: ""
---

Molti problemi su numeri, aree e movimento danno luogo a equazioni di secondo grado. Il metodo è sempre lo stesso: diamo un nome alla quantità incognita, traduciamo i dati del problema in un'equazione e la risolviamo scomponendo. Alla fine torniamo al problema: un'equazione di secondo grado può avere due radici, e il problema può accettarne una, entrambe o nessuna.

## Numeri

::: example ex:zp-consecutive
Il prodotto di due interi consecutivi è 156. Trovali.

Chiamiamo i numeri $n$ e $n + 1$. Allora $n(n + 1) = 156$, cioè $n^2 + n - 156 = 0$. Cerchiamo due numeri con prodotto $-156$ e somma 1. Poiché $156 = 12 \cdot 13$, sono 13 e $-12$:
$$ (n + 13)(n - 12) = 0. $$
Quindi $n = 12$ oppure $n = -13$. Se i numeri devono essere positivi, sono 12 e 13. Se sono ammessi numeri negativi, $-13$ e $-12$ costituiscono una seconda soluzione, perché $(-13) \cdot (-12) = 156$.
:::

Le due radici appartengono al problema, non solo all'equazione. Rileggi la domanda per decidere quali radici sono una risposta.

## Aree

::: example ex:zp-frame
Un quadro è largo 30 cm e alto 20 cm. Una cornice di uguale spessore su tutti e quattro i lati lo circonda. Il quadro con la cornice copre in tutto 1200 centimetri quadrati. Quanto è spessa la cornice?

Chiamiamo $x$ cm lo spessore della cornice. Il quadro con la cornice è largo $30 + 2x$ cm e alto $20 + 2x$ cm (@fig:zp-frame), quindi
$$ (30 + 2x)(20 + 2x) = 1200. $$
Sviluppiamo il membro di sinistra: $600 + 100x + 4x^2 = 1200$. Quindi $4x^2 + 100x - 600 = 0$. Dividiamo entrambi i membri per 4, il che è lecito perché 4 è un numero non nullo:
$$ x^2 + 25x - 150 = 0, \qquad (x + 30)(x - 5) = 0. $$
Quindi $x = 5$ oppure $x = -30$. Uno spessore è positivo, dunque la cornice è spessa 5 cm. Verifica: $40 \cdot 30 = 1200$.
:::

::: figure fig:zp-frame {fig=s15-zp-frame width=0.6}
Un quadro di 30 cm per 20 cm in una cornice di spessore $x$ cm. Il rettangolo esterno è di $30 + 2x$ cm per $20 + 2x$ cm.
:::

::: example ex:zp-paths
Un campo è lungo 20 m e largo 15 m. Due sentieri rettilinei della stessa larghezza lo attraversano, uno parallelo a ciascun lato. La parte restante del campo, 234 metri quadrati, è erba. Quanto è largo ogni sentiero?

Chiamiamo $x$ m la larghezza dei sentieri. I sentieri dividono l'erba in quattro pezzi. Nel pannello (b) della @fig:zp-paths spingiamo i quattro pezzi gli uni contro gli altri: formano un unico rettangolo lungo $20 - x$ m e largo $15 - x$ m. Quindi
$$ (20 - x)(15 - x) = 234. $$
Sviluppiamo: $300 - 35x + x^2 = 234$, cioè $x^2 - 35x + 66 = 0$. Cerchiamo due numeri con prodotto 66 e somma $-35$: sono $-2$ e $-33$. Dunque
$$ (x - 2)(x - 33) = 0, $$
e $x = 2$ oppure $x = 33$. Un sentiero di 33 m sarebbe più largo del campo, quindi scartiamo questa radice. I sentieri sono larghi 2 m. Verifica: $18 \cdot 13 = 234$.
:::

::: figure fig:zp-paths {fig=s15-zp-paths width=0.75}
(a) Due sentieri larghi $x$ m attraversano un campo di 20 m per 15 m. (b) I quattro pezzi d'erba, spinti gli uni contro gli altri, formano un rettangolo di $20 - x$ m per $15 - x$ m.
:::

In questo esempio entrambe le radici sono positive eppure solo una risponde al problema. L'equazione non sa che il sentiero sta dentro il campo. Dobbiamo essere noi a ricordarlo alla fine.

## Movimento

Quando lanci una palla verticalmente verso l'alto, la palla sale, rallenta, si ferma per un istante in cima e ricade. I libri di fisica ne danno l'altezza con un polinomio di secondo grado nel tempo. Per una palla che lascia la mano a 20 metri al secondo, un modello semplice dà l'altezza dopo $t$ secondi come
$$ h = 20t - 5t^2 $$
metri sopra la mano. Il numero 5 è la metà di 10, un valore approssimato dell'accelerazione di un corpo che cade vicino alla superficie della Terra. Il valore reale è vicino a 9.8 metri al secondo per secondo, e usiamo 10 per tenere i numeri piccoli.

::: example ex:zp-throw
Quando la palla del modello si trova a 15 m sopra la mano? Quando torna alla mano?

Per la prima domanda, $20t - 5t^2 = 15$. Portiamo tutti i termini al membro di destra, così che il coefficiente di $t^2$ sia positivo: $5t^2 - 20t + 15 = 0$. Dividiamo per 5:
$$ t^2 - 4t + 3 = 0, \qquad (t - 1)(t - 3) = 0. $$
Quindi $t = 1$ oppure $t = 3$ (@fig:zp-throw). Entrambe le radici rispondono alla domanda: la palla è alta 15 m dopo 1 secondo, in salita, e di nuovo dopo 3 secondi, in discesa.

Per la seconda domanda, $h = 0$, quindi $20t - 5t^2 = 0$ e $5t(4 - t) = 0$. Quindi $t = 0$ oppure $t = 4$. La radice 0 è l'istante in cui la palla lascia la mano, e la radice 4 è l'istante in cui torna alla mano.
:::

::: figure fig:zp-throw {fig=s15-zp-throw width=0.55}
L'altezza $h = 20t - 5t^2$ della palla. Vale 15 m per $t = 1$ e $t = 3$, è massima per $t = 2$, e torna alla mano per $t = 4$.
:::

La @fig:zp-throw mostra le due domande. La retta $h = 15$ interseca la curva in due punti. Il vertice della curva è in $t = 2$, a metà tra 1 e 3. Non è un caso: per l'@eq:zp-sum-of-roots le due radici hanno somma $-\frac{b}{a} = 4$, e nel Capitolo 9 si vede che il vertice è sempre a metà tra loro.

::: pitfall pit:zp-forget-problem (Torna al problema)
Le radici dell'equazione non sono ancora la risposta. Chiediti, per ciascuna radice, se sia compatibile con il problema: lunghezze e tempi sono positivi, e un sentiero non è più largo del campo in cui si trova. Poi scrivi la risposta a parole, con l'unità di misura.
:::

::: check chk:zp-problems
1. Un rettangolo ha area 40 metri quadrati e il suo lato lungo è 3 m più del lato corto. Trova i lati.
2. La somma di un numero e del suo quadrato è 42. Trova tutti i numeri che soddisfano questa condizione.
3. Nel modello $h = 20t - 5t^2$, quando la palla si trova a 20 m sopra la mano?
:::
