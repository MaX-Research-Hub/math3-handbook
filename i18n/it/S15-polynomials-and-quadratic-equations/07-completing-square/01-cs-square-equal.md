---
title: Equazioni della forma $(x + h)^2 = k$
source: content/S15-polynomials-and-quadratic-equations/07-completing-square/01-cs-square-equal.md
source_hash: "6fd0a52d"
translator: agent
reviewed_by: ""
---

L'equazione dell'introduzione è diventata $(x + 5)^2 = 64$. In questa forma, un quadrato è uguale a un numero. Risolviamo prima questo tipo di equazioni, perché ogni equazione di secondo grado può essere portata in questa forma, come mostrano le prossime sezioni.

## Un quadrato uguale a un numero

Il Capitolo 2 ha risolto l'equazione $x^2 = c$. Ricordiamo il risultato (@prop:surd-square-equation). Se $c > 0$, ci sono esattamente due soluzioni, $\sqrt{c}$ e $-\sqrt{c}$. Se $c = 0$, l'unica soluzione è 0. Se $c < 0$, non c'è soluzione, perché un quadrato non è mai negativo.

Lo stesso ragionamento funziona quando il quadrato è quello di $x + h$ e non di $x$. Diamo alla parentesi un nome nuovo, risolviamo rispetto alla nuova lettera e poi torniamo indietro.

::: proposition prop:cs-shifted-square (L'equazione $(x + h)^2 = k$)
Siano $h$ e $k$ numeri.

1. Se $k > 0$, l'equazione $(x + h)^2 = k$ ha esattamente due soluzioni, $x = -h + \sqrt{k}$ e $x = -h - \sqrt{k}$.
2. Se $k = 0$, ha esattamente una soluzione, $x = -h$.
3. Se $k < 0$, non ha soluzioni.
:::

::: proof
Poni $u = x + h$. Un numero $x$ è soluzione di $(x + h)^2 = k$ esattamente quando il numero $u = x + h$ è soluzione di $u^2 = k$. Ogni $u$ proviene da un solo $x$, cioè $x = u - h$.

Se $k > 0$, le soluzioni di $u^2 = k$ sono $u = \sqrt{k}$ e $u = -\sqrt{k}$ per la @prop:surd-square-equation. Quindi le soluzioni in $x$ sono $x = \sqrt{k} - h$ e $x = -\sqrt{k} - h$. Sono diverse, perché $\sqrt{k} > 0$.

Se $k = 0$, l'unica soluzione di $u^2 = 0$ è $u = 0$. Quindi l'unica soluzione in $x$ è $x = -h$.

Se $k < 0$, l'equazione $u^2 = k$ non ha soluzioni. Quindi nemmeno $(x + h)^2 = k$ ha soluzioni.
:::

Scriviamo le due soluzioni del primo caso insieme come $x = -h \pm \sqrt{k}$. Il simbolo $\pm$ si legge «più o meno» e rappresenta due numeri.

::: example ex:cs-shifted
(a) $(x - 2)^2 = 9$. Qui $x - 2 = 3$ oppure $x - 2 = -3$. Quindi $x = 5$ oppure $x = -1$. Verifica: $(5 - 2)^2 = 9$ e $(-1 - 2)^2 = 9$.

(b) $(x + 1)^2 = 7$. Qui $x + 1 = \pm\sqrt{7}$, quindi $x = -1 \pm \sqrt{7}$. In decimali, $x \approx 1.65$ oppure $x \approx -3.65$.

(c) $(2x - 3)^2 = 5$. Qui $2x - 3 = \pm\sqrt{5}$, quindi $2x = 3 \pm \sqrt{5}$ e $x = \frac{3 \pm \sqrt{5}}{2}$.

(d) $(x + 4)^2 = 0$. L'unica soluzione è $x = -4$.

(e) $(x + 4)^2 = -1$. Non c'è soluzione: il membro di sinistra non è mai negativo.
:::

In (c) la parentesi è $2x - 3$ e non $x + h$. La dimostrazione funziona con qualsiasi parentesi della forma $px + q$ con $p \ne 0$: prima risolvi rispetto alla parentesi, poi risolvi due equazioni di primo grado.

## La figura: una parabola e una retta

Possiamo vedere i tre casi. Disegna il grafico di $y = (x - 2)^2$. Ha la forma di una tazza, con il punto più basso in $(2, 0)$. Una soluzione di $(x - 2)^2 = k$ è un numero $x$ per cui il grafico ha altezza $k$. Quindi disegniamo la retta orizzontale $y = k$ e cerchiamo i punti dove interseca il grafico (@fig:cs-shifted).

::: figure fig:cs-shifted {fig=s15-cs-shifted width=0.8}
Il grafico di $y = (x - 2)^2$ e tre rette orizzontali. La retta $y = 9$ lo interseca in $x = -1$ e $x = 5$. La retta $y = 0$ lo interseca solo in $x = 2$. La retta $y = -1$ non lo interseca.
:::

La retta $y = 9$ interseca il grafico in due punti, $x = -1$ e $x = 5$. Si trovano dai due lati di 2, entrambi a distanza 3. La retta $y = 0$ tocca il grafico in un solo punto, $x = 2$. La retta $y = -1$ sta sotto tutto il grafico, e non c'è soluzione. Il Capitolo 9 studia questi grafici, chiamati parabole.

## Un secondo metodo: la differenza di due quadrati

Quando $k > 0$, l'equazione $(x + h)^2 = k$ si risolve anche scomponendo. Scrivi $k = \left(\sqrt{k}\right)^2$ e portalo al membro di sinistra:
$$ (x + h)^2 - \left(\sqrt{k}\right)^2 = 0. $$
Il membro di sinistra è una [[difference-of-squares|differenza di due quadrati]], quindi si scompone:
$$ \left(x + h - \sqrt{k}\right)\left(x + h + \sqrt{k}\right) = 0. $$
Per la [[zero-product-property|legge di annullamento del prodotto]] del Capitolo 6, uno dei fattori è 0. Questo dà le stesse due soluzioni $x = -h \pm \sqrt{k}$.

Per esempio, $(x - 2)^2 = 9$ diventa $(x - 2)^2 - 3^2 = 0$, quindi $(x - 5)(x + 1) = 0$, e $x = 5$ oppure $x = -1$. I due metodi coincidono, come devono fare.

::: pitfall pit:cs-one-root
Un errore comune è estrarre la radice quadrata da entrambi i membri e perdere una soluzione. Da $(x - 2)^2 = 9$ alcuni studenti scrivono $x - 2 = 3$ e si fermano a $x = 5$. Ma anche $x = -1$ è una soluzione. La radice quadrata di $(x - 2)^2$ è $|x - 2|$, non $x - 2$ (@prop:surd-sqrt-square). Quindi il passaggio corretto è $|x - 2| = 3$, che significa $x - 2 = 3$ oppure $x - 2 = -3$.
:::

## Equazioni quasi di questa forma

Alcune equazioni richiedono uno o due passaggi prima di avere la forma $(x + h)^2 = k$. Porta i numeri al membro di destra e dividi per il fattore davanti alla parentesi.

::: example ex:cs-almost
(a) $3(x + 2)^2 = 12$. Dividi entrambi i membri per 3: $(x + 2)^2 = 4$. Quindi $x + 2 = \pm 2$, e $x = 0$ oppure $x = -4$.

(b) $2(x - 1)^2 - 7 = 0$. Aggiungi 7 e dividi per 2: $(x - 1)^2 = \frac{7}{2}$. Quindi $x = 1 \pm \sqrt{\frac{7}{2}} = 1 \pm \frac{\sqrt{14}}{2}$.

(c) $5 - (x + 3)^2 = 9$. Allora $(x + 3)^2 = 5 - 9 = -4$. Un quadrato non è mai negativo, quindi non c'è soluzione.

(d) $(x - 1)^2 = (2x + 1)^2$. Questa non è della nostra forma, ma la regola del Capitolo 6 aiuta: $A^2 = B^2$ esattamente quando $A = B$ oppure $A = -B$. Quindi $x - 1 = 2x + 1$, che dà $x = -2$, oppure $x - 1 = -2x - 1$, che dà $x = 0$.
:::

In (b) abbiamo scritto $\sqrt{\frac{7}{2}}$ nella forma semplificata del Capitolo 2: $\sqrt{\frac{7}{2}} = \frac{\sqrt{7}}{\sqrt{2}} = \frac{\sqrt{14}}{2}$.

## Quanto distano le soluzioni dal centro

Le soluzioni $-h + \sqrt{k}$ e $-h - \sqrt{k}$ hanno un significato semplice sulla retta dei numeri. La loro media è
$$ \frac{\left(-h + \sqrt{k}\right) + \left(-h - \sqrt{k}\right)}{2} = -h. $$
Quindi le due soluzioni stanno sui due lati di $-h$, entrambe alla distanza $\sqrt{k}$. L'equazione $(x + h)^2 = k$ chiede: quali numeri hanno il quadrato della distanza da $-h$ uguale a $k$? Infatti $(x + h)^2 = (x - (-h))^2$ è il quadrato della distanza da $x$ a $-h$.

Questo punto di vista spiega i tre casi. Se $k > 0$, ci sono due punti alla distanza $\sqrt{k}$, uno su ciascun lato. Se $k = 0$, l'unico punto alla distanza 0 è $-h$ stesso. Se $k < 0$, nessuna distanza ha quadrato negativo.

::: check chk:cs-square-equal
1. Risolvi $(x + 3)^2 = 16$ e $(x - 5)^2 = 2$.
2. Risolvi $4(x - 1)^2 = 9$.
3. Quante soluzioni ha ciascuna equazione? (a) $(x - 7)^2 = 0$ (b) $(x + 1)^2 + 3 = 0$ (c) $(x + 1)^2 - 3 = 0$
4. Uno studente risolve $(x + 6)^2 = 25$ e scrive $x = -1$. Che cosa manca?
:::
