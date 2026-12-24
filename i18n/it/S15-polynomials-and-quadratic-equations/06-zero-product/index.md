---
title: Quando un prodotto è zero? Risolvere per scomposizione
source: content/S15-polynomials-and-quadratic-equations/06-zero-product/index.md
source_hash: "317ddeba"
translator: agent
reviewed_by: ""
---

Un rettangolo ha area 24 metri quadrati e un lato è lungo 2 m più dell'altro. Quanto misurano i lati? Se il lato minore è $x$ metri, il lato maggiore è $x + 2$ metri, e l'area dà l'equazione
$$ x(x + 2) = 24. $$
Puoi trovare una risposta provando numeri interi: $4 \times 6 = 24$, quindi $x = 4$ va bene (@fig:zp-opening). Ma un tentativo non ti dà alcun motivo per fermarti. Esiste un secondo rettangolo con la stessa proprietà, magari con lati che non sono numeri interi? E che cosa facciamo quando l'area è 30 metri quadrati, dove nessuna coppia di numeri interi funziona?

::: figure fig:zp-opening {fig=s15-zp-opening width=1}
Un rettangolo di area 24 metri quadrati la cui lunghezza è 2 m più della larghezza. (a) I lati sono $x$ e $x + 2$. (b) Con $x = 4$ il rettangolo contiene $4 \times 6 = 24$ quadrati di 1 metro quadrato.
:::

L'equazione $x(x + 2) = 24$ non è lineare: sviluppando il membro di sinistra otteniamo $x^2 + 2x$, con il quadrato dell'incognita. I metodi di S11 non la risolvono. Questo capitolo dà un metodo che la risolve, e che dimostra anche di aver trovato tutte le soluzioni. Il metodo si basa su un fatto sul numero 0: un prodotto di due numeri è 0 solo quando uno dei due numeri è 0. Con questo fatto, e con la scomposizione del Capitolo 5, scriviamo
$$ x^2 + 2x - 24 = (x - 4)(x + 6) = 0, $$
e leggiamo le soluzioni $x = 4$ e $x = -6$. Solo la prima può essere una lunghezza, quindi i lati misurano 4 m e 6 m, e non esiste nessun altro rettangolo.

## Obiettivi

Dopo questo capitolo saprai:

1. enunciare e dimostrare la legge di annullamento del prodotto, per due fattori e per più di due;
2. riconoscere un'equazione di secondo grado e scriverla nella forma normale $ax^2 + bx + c = 0$;
3. risolvere un'equazione di secondo grado per scomposizione e verificare le radici;
4. dimostrare che un'equazione di secondo grado ha al massimo due radici;
5. evitare i passaggi che perdono radici (divisione per un'incognita) o che ne aggiungono (elevamento al quadrato di entrambi i membri);
6. trasformare un problema su aree, numeri o moto in un'equazione di secondo grado, e tenere solo le radici che rispondono al problema;
7. risolvere equazioni di grado superiore che si scompongono, e scrivere un'equazione con radici assegnate.

## Che cosa ti serve

Devi saper scomporre i polinomi di secondo grado come nel Capitolo 5: fattori comuni, trinomi come $x^2 - x - 6 = (x - 3)(x + 2)$ e i prodotti notevoli del Capitolo 4, come $x^2 - 16 = (x - 4)(x + 4)$. Ti servono i termini di S11 e del Capitolo 5 sulle equazioni: un'equazione, le sue soluzioni, il suo insieme delle soluzioni e i passaggi che danno equazioni equivalenti. In S11, nel Capitolo 12, abbiamo visto che alcuni passaggi possono cambiare l'insieme delle soluzioni (@sec:steps-that-change-solutions); nella Sezione 3 di questo capitolo li incontriamo di nuovo. Nella Sezione 3 ti serve la radice quadrata del Capitolo 2. I grafici di questo capitolo sono grafici di funzioni come in S14, Capitolo 1: i punti $(x, y)$ con $y$ calcolato a partire da $x$.

::: note {for=teachers}
Il capitolo ruota attorno a un teorema, la legge di annullamento del prodotto, e sul suo uso corretto. La dimostrazione nella Sezione 1 usa solo l'inverso di un numero diverso da 0, e gli studenti dovrebbero essere in grado di ripeterla. La Sezione 2 definisce l'equazione di secondo grado e le radici, e dimostra che un'equazione di secondo grado ha al massimo due radici con un calcolo breve che non richiede la formula risolutiva. La Sezione 3 affronta la difficoltà tipica del volume: la divisione per un'incognita che può essere zero. Da $x^2 = 3x$ molti studenti dividono per $x$ e perdono la radice 0 (@pit:zp-divide). Un secondo errore è trattare $(x - 2)(x + 3) = 6$ come se il membro di destra fosse 0 (@pit:zp-not-zero). Chiedi agli studenti di portare tutti i termini da una parte prima di scomporre, e di verificare ogni radice nell'equazione di partenza. La Sezione 4 riguarda la modellazione, la Sezione 5 le equazioni di terzo e quarto grado che si scompongono. Le equazioni che non si scompongono sugli interi aspettano i Capitoli 7 e 8.
:::
