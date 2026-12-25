---
title: "Le regole dell'ordine"
source: content/S24-precalculus/03-inequalities-and-means/01-ieq-rules.md
source_hash: "3ee23d43"
translator: agent
reviewed_by: ""
---

Tutte le regole per le disuguaglianze derivano da un'idea sola. Il numero $a$ è minore di $b$ esattamente quando la differenza $b - a$ è positiva. Usiamo due fatti sui numeri positivi: la somma di due numeri positivi è positiva, e il prodotto di due numeri positivi è positivo. Tutto il resto di questa sezione è una dimostrazione a partire da questi fatti.

## Mosse che mantengono o invertono l'ordine

::: proposition prop:ieq-rules (Le regole dell'ordine)
Siano $a$, $b$, $c$ e $d$ numeri reali.

1. Se $a < b$ e $b < c$, allora $a < c$.
2. Se $a < b$, allora $a + c < b + c$.
3. Se $a < b$ e $c < d$, allora $a + c < b + d$.
4. Se $a < b$ e $c > 0$, allora $ac < bc$.
5. Se $a < b$ e $c < 0$, allora $ac > bc$.
6. Se $0 < a < b$, allora $\frac{1}{a} > \frac{1}{b} > 0$.
:::

::: proof
1. Le differenze $b - a$ e $c - b$ sono positive, quindi la loro somma $c - a$ è positiva.
2. $(b + c) - (a + c) = b - a > 0$.
3. $(b + d) - (a + c) = (b - a) + (d - c)$ è una somma di due numeri positivi.
4. $bc - ac = (b - a)c$ è un prodotto di due numeri positivi.
5. $ac - bc = (b - a)(-c)$ è un prodotto di due numeri positivi, poiché $-c > 0$.
6. $\frac{1}{a} - \frac{1}{b} = \frac{b - a}{ab}$. Il numeratore è positivo, e il denominatore $ab$ è positivo per la quarta regola. Un numero positivo diviso per un numero positivo è positivo, quindi $\frac{1}{a} > \frac{1}{b}$. Inoltre $\frac{1}{b} > 0$ perché $b \cdot \frac{1}{b} = 1 > 0$ e $b > 0$.
:::

Le stesse regole valgono con $\le$ al posto di $<$, con le stesse dimostrazioni. S11 ha usato la seconda, la quarta e la quinta regola per risolvere le disequazioni lineari. La terza regola dice che si possono sommare disuguaglianze con lo stesso verso. Non esiste una regola per sottrarle, e il @pit:ieq-subtract mostra il perché.

La quarta regola ha una conseguenza per quadrati e radici. Per numeri non negativi, elevare al quadrato ed estrarre la radice quadrata mantengono l'ordine.

::: proposition prop:ieq-squares (Quadrati e radici mantengono l'ordine)
Siano $a \ge 0$ e $b \ge 0$. Allora $a < b$ esattamente quando $a^2 < b^2$, ed esattamente quando $\sqrt{a} < \sqrt{b}$.
:::

::: proof
Si ha $b^2 - a^2 = (b - a)(b + a)$. Se $a < b$, allora $b + a > 0$, e il prodotto è positivo. Se $a \ge b$, allora $b - a \le 0$ e $b + a \ge 0$, quindi il prodotto non è positivo. Questo dimostra la prima parte. Per la seconda, applichiamo la prima parte ai numeri $\sqrt{a}$ e $\sqrt{b}$, i cui quadrati sono $a$ e $b$.
:::

La condizione $a, b \ge 0$ è essenziale. Da $-3 < 2$ non si può concludere $9 < 4$.

::: example ex:ieq-compare (Qual è più grande?)
Qual è più grande, $\sqrt{2} + \sqrt{3}$ oppure $\sqrt{10}$? Una calcolatrice dà $3.146$ e $3.162$. Per dimostrarlo, osserva che entrambi i numeri sono positivi, quindi per la @prop:ieq-squares possiamo confrontare i loro quadrati:
$$ \left(\sqrt{2} + \sqrt{3}\right)^2 = 5 + 2\sqrt{6}, \qquad \left(\sqrt{10}\right)^2 = 10. $$
Ora confronta $2\sqrt{6}$ con 5. Entrambi sono positivi, e i loro quadrati sono 24 e 25. Quindi $2\sqrt{6} < 5$, da cui $5 + 2\sqrt{6} < 10$ e $\sqrt{2} + \sqrt{3} < \sqrt{10}$. Ogni passo è un'equivalenza, quindi la dimostrazione funziona in entrambe le direzioni.
:::

## Stime

Spesso non conosciamo esattamente un numero, ma conosciamo un intervallo che lo contiene. Una lunghezza misurata come 2.5 cm al millimetro più vicino è compresa tra 2.45 e 2.55. Le regole dell'ordine dicono che cosa possiamo concluderne su somme, differenze, prodotti e quozienti.

::: example ex:ieq-chain (Stima a partire da due intervalli)
Siano $2 < x < 3$ e $1 < y < 2$.

1. La somma: sommando le due disuguaglianze si ottiene $3 < x + y < 5$.
2. La differenza: prima moltiplica $1 < y < 2$ per $-1$. L'ordine si inverte, quindi $-2 < -y < -1$. Ora somma: $0 < x - y < 2$.
3. Il prodotto: tutti i numeri sono positivi, quindi per la quarta regola applicata due volte, $x y < 3y < 3 \cdot 2 = 6$, e $xy > 2y > 2 \cdot 1 = 2$. Quindi $2 < xy < 6$.
4. Il quoziente: per la sesta regola, $\frac{1}{2} < \frac{1}{y} < 1$. Moltiplicando come nel punto 3 si ottiene $1 < \frac{x}{y} < 3$.
:::

La @fig:ieq-estimate mostra il secondo punto. Le coppie $(x, y)$ riempiono un rettangolo nel piano, e la differenza $x - y$ è costante lungo ogni retta di pendenza 1. Il rettangolo è compreso tra le rette $x - y = 0$ e $x - y = 2$, e le tocca solo in due angoli.

::: figure fig:ieq-estimate {fig=s24-ieq-estimate width=0.6}
Il rettangolo $2 < x < 3$, $1 < y < 2$, e le rette $x - y = 0$, 1 e 2. Il rettangolo è compreso tra le rette esterne, quindi $0 < x - y < 2$. Il limite 0 deriva dall'angolo $(2, 2)$, e il limite 2 dall'angolo $(3, 1)$.
:::

::: pitfall pit:ieq-subtract (Non sottrarre le disuguaglianze)
Da $2 < x < 3$ e $1 < y < 2$, sottraendo tra loro gli estremi sinistri e quelli destri si ottiene $1 < x - y < 1$, il che è impossibile. I limiti corretti, $0 < x - y < 2$, derivano dal valore minimo di $x$ con il valore massimo di $y$, e dal valore massimo di $x$ con il valore minimo di $y$. Trasforma sempre una differenza in una somma, $x + (-y)$, e prima ricava la disuguaglianza per $-y$. Lo stesso vale per i quozienti: trasforma $\frac{x}{y}$ in $x \cdot \frac{1}{y}$, e ricava la disuguaglianza per $\frac{1}{y}$.
:::

## Moltiplicare per un'espressione

Per risolvere $\frac{1}{x} < 2$, viene la tentazione di moltiplicare entrambi i membri per $x$ e ottenere $1 < 2x$, quindi $x > \frac{1}{2}$. Ma la quarta regola richiede un fattore positivo, e $x$ può essere negativo. Per $x = -1$ la disequazione è soddisfatta, poiché $-1 < 2$, eppure $-1$ non appartiene alla soluzione $x > \frac{1}{2}$.

::: example ex:ieq-reciprocal (Una disequazione con una frazione)
Risolvi $\frac{1}{x} < 2$. Porta tutto da una parte e usa una sola frazione:
$$ \frac{1}{x} - 2 = \frac{1 - 2x}{x} < 0. $$
Il numeratore è 0 per $x = \frac{1}{2}$, e il denominatore è 0 per $x = 0$. Un [[sign-chart|diagramma dei segni]] con questi due valori dà la risposta. Per $x < 0$ il numeratore è positivo e il denominatore negativo, quindi la frazione è negativa. Per $0 < x < \frac{1}{2}$ sono positivi entrambi. Per $x > \frac{1}{2}$ il numeratore è negativo e il denominatore positivo. La soluzione è $x < 0$ oppure $x > \frac{1}{2}$.
:::

La @fig:ieq-reciprocal mostra la soluzione nel grafico: l'iperbole $y = \frac{1}{x}$ sta sotto la retta $y = 2$ su tutto il ramo sinistro, e sul ramo destro dopo il punto $\left(\frac{1}{2}, 2\right)$.

::: figure fig:ieq-reciprocal {fig=s24-ieq-reciprocal width=0.85}
Il grafico di $y = \frac{1}{x}$ e la retta $y = 2$. Il grafico sta sotto la retta per $x < 0$ e per $x > \frac{1}{2}$, cioè sulle parti spesse dell'asse $x$. Moltiplicare $\frac{1}{x} < 2$ per $x$ fa perdere la parte sinistra.
:::

::: pitfall pit:ieq-unknown-sign (Moltiplicare per un'espressione di segno ignoto)
Non moltiplicare mai una disequazione per un'espressione di cui non conosci il segno. O dividi in casi, uno per ogni segno, oppure porta tutto da una parte e usa un diagramma dei segni, come nell'@ex:ieq-reciprocal. Elevare al quadrato i due membri ha lo stesso pericolo: è lecito solo quando nessuno dei due è negativo, per la @prop:ieq-squares.
:::

::: check chk:ieq-rules
1. Siano $-1 < x < 2$ e $3 < y < 4$. Trova i limiti migliori per $x + y$, $y - x$ e $2x - y$.
2. Qual è più grande, $\sqrt{5} + \sqrt{7}$ oppure $\sqrt{3} + 3$? Dimostralo senza calcolatrice.
3. Risolvi $\frac{3}{x - 1} > 1$.
4. Vero o falso: se $a < b$, allora $a^2 < b^2$. Dai una dimostrazione o un controesempio.
:::
