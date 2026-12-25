---
title: "Potenze, reciproco e radice quadrata"
source: content/S24-precalculus/01-twelve-functions/01-twf-powers.md
source_hash: "2f253110"
translator: agent
reviewed_by: ""
---

Questo libro chiama dodici funzioni le **funzioni fondamentali**: $x$, $x^2$, $x^3$, $\frac{1}{x}$, $\sqrt{x}$, $e^x$, $\ln x$, $\sin x$, $\cos x$, $|x|$, $\lfloor x \rfloor$ e la funzione logistica della @sec:twf-exp-log. Una funzione fondamentale è una di queste dodici. Il Capitolo 2 ne costruisce di nuove con somme, prodotti, quozienti e composizioni. Questa sezione tratta le prime cinque: tre potenze, il reciproco e la radice quadrata.

## Tre potenze

La funzione $x$ è l'identità: restituisce ogni numero invariato. Il suo grafico è la retta che passa per l'origine con pendenza 1. La funzione $x^2$ ha come grafico la parabola di S15, con vertice nell'origine. La funzione $x^3$ ha un grafico che sale dal basso a sinistra, si appiattisce passando per l'origine e poi sale ancora. La @fig:twf-powers le disegna tutte e tre sugli stessi assi.

Tutte e tre sono definite per ogni numero reale. L'immagine di $x$ e di $x^3$ è l'insieme di tutti i numeri reali. L'immagine di $x^2$ è l'insieme dei numeri $y \ge 0$, poiché un quadrato non è mai negativo e ogni $y \ge 0$ è il quadrato di $\sqrt{y}$. Ciascuna delle tre ha esattamente uno zero, in $x = 0$.

Ricorda da S17 che $f$ è pari quando $f(-x) = f(x)$ per ogni $x$ del suo dominio, e dispari quando $f(-x) = -f(x)$. Il grafico di una funzione pari è simmetrico rispetto all'asse $y$. Il grafico di una funzione dispari si trasforma in sé stesso con una rotazione di mezzo giro attorno all'origine.

::: example ex:twf-parity (Potenze pari e dispari)
Poiché $(-x)^2 = x^2$, la funzione $x^2$ è pari. Poiché $(-x)^3 = -x^3$ e $-x = -(x)$, le funzioni $x^3$ e $x$ sono dispari. Nella @fig:twf-powers i punti $(1, 1)$ e $(-1, 1)$ della parabola sono immagini simmetriche rispetto all'asse $y$, e i punti $(1, 1)$ e $(-1, -1)$ della cubica si corrispondono con la rotazione di mezzo giro.
:::

::: figure fig:twf-powers {fig=s24-twf-powers width=0.95}
I grafici di $x$, $x^2$ e $x^3$. Tutte e tre passano per $(0, 0)$ e $(1, 1)$. A destra, un ingrandimento: tra 0 e 1 la cubica è la più bassa e la retta la più alta, e oltre 1 l'ordine si inverte.
:::

## Quale potenza è maggiore?

Il numero $x^3$ è maggiore di $x^2$? Dipende da $x$. Per $x = 2$ si ottiene $8 > 4$, ma per $x = \frac{1}{2}$ si ottiene $\frac{1}{8} < \frac{1}{4}$. La parte destra della @fig:twf-powers mostra la regola.

::: proposition prop:twf-order (L'ordine delle potenze)
Se $0 < x < 1$, allora $x^3 < x^2 < x$. Se $x > 1$, allora $x < x^2 < x^3$.
:::

::: proof
Sia $0 < x < 1$. Moltiplichiamo la disuguaglianza $x < 1$ per il numero positivo $x$. Si ottiene $x^2 < x$. Moltiplichiamo $x < 1$ per il numero positivo $x^2$. Si ottiene $x^3 < x^2$. Quindi $x^3 < x^2 < x$.

Sia $x > 1$. Moltiplichiamo $x > 1$ per $x > 0$ e per $x^2 > 0$. Si ottiene $x^2 > x$ e $x^3 > x^2$, quindi $x < x^2 < x^3$.
:::

La stessa dimostrazione mostra che le potenze superiori $x^4$, $x^5$ e così via proseguono lo schema. Tra 0 e 1 ogni potenza è minore della precedente, e oltre 1 ogni potenza è maggiore. Vicino a 0 il grafico di una potenza alta è quasi piatto, e oltre 1 è quasi verticale.

## Il reciproco

La funzione $\frac{1}{x}$ è definita per ogni $x \neq 0$. Il suo grafico, nella @fig:twf-reciprocal, ha due rami: uno nel primo quadrante e uno nel terzo. Per $x$ positivo piccolo il valore $\frac{1}{x}$ è grande, e per $x$ grande è piccolo. Quindi il grafico si avvicina all'asse $y$ vicino a $x = 0$ e all'asse $x$ lontano dall'origine. I due assi sono gli asintoti del grafico, come in S17.

La funzione non assume mai il valore 0, poiché $\frac{1}{x} = 0$ non ha soluzioni. Ogni $y \neq 0$ è il valore assunto in $x = \frac{1}{y}$. Quindi l'immagine è l'insieme di tutti i $y \neq 0$, e $\frac{1}{x}$ non ha zeri.

::: figure fig:twf-reciprocal {fig=s24-twf-reciprocal width=0.6}
Il grafico di $y = \frac{1}{x}$. Gli assi sono i suoi asintoti. I punti $(2, \frac{1}{2})$ e $(-2, -\frac{1}{2})$ mostrano che la funzione è dispari. I punti $(2, \frac{1}{2})$ e $(\frac{1}{2}, 2)$ sono immagini simmetriche rispetto alla retta tratteggiata $y = x$.
:::

Poiché $\frac{1}{-x} = -\frac{1}{x}$, la funzione è dispari. Il suo grafico ha una seconda simmetria. L'equazione $y = \frac{1}{x}$ equivale a $xy = 1$, e lo stesso vale per $x = \frac{1}{y}$. Quindi un punto $(a, b)$ appartiene al grafico esattamente quando vi appartiene $(b, a)$. La trasformazione $(a, b) \mapsto (b, a)$ è la riflessione rispetto alla retta $y = x$, quindi il grafico è simmetrico rispetto a questa retta. Nel linguaggio di S17, $\frac{1}{x}$ è l'inversa di sé stessa.

::: pitfall pit:twf-decreasing-pieces (Decrescente solo su ogni ramo)
Il reciproco decresce nell'intervallo $x > 0$: se $0 < a < b$, allora $\frac{1}{a} > \frac{1}{b}$. Decresce anche nell'intervallo $x < 0$. Ma non decresce su tutto il dominio. Per esempio, $-1 < 1$ e $\frac{1}{-1} = -1 < 1 = \frac{1}{1}$. Il salto in $x = 0$ porta il grafico da molto in basso a molto in alto. Indica sempre l'intervallo quando dici che una funzione cresce o decresce.
:::

## La radice quadrata

La radice quadrata $\sqrt{x}$ è definita per $x \ge 0$. È il numero $y \ge 0$ con $y^2 = x$. Quindi annulla l'effetto dell'elevamento al quadrato sui numeri $x \ge 0$: è l'inversa della funzione $x^2$ con dominio ristretto a $x \ge 0$. Per S17, il grafico di una funzione inversa è l'immagine simmetrica del grafico della funzione rispetto alla retta $y = x$. La @fig:twf-root-mirror mostra i due grafici.

::: figure fig:twf-root-mirror {fig=s24-twf-root-mirror width=0.5}
La metà destra di $y = x^2$ e il grafico di $y = \sqrt{x}$ sono immagini simmetriche rispetto alla retta $y = x$. Il segmento da $(1.5, 2.25)$ a $(2.25, 1.5)$ è tagliato a metà, ad angolo retto, dall'asse di simmetria.
:::

La radice quadrata non è né pari né dispari. Entrambe le proprietà confrontano i valori in $x$ e in $-x$, e per $x > 0$ il numero $-x$ non appartiene al dominio. Il dominio di una funzione pari o dispari deve essere simmetrico rispetto a 0.

::: example ex:twf-root-larger (Sotto 1 la radice supera il numero)
Confronta $\sqrt{x}$ e $x$. Per $x = 0.25$ si ottiene $\sqrt{0.25} = 0.5 > 0.25$. Per $x = 4$ si ottiene $\sqrt{4} = 2 < 4$. In generale, poni $y = \sqrt{x}$. Se $0 < x < 1$, allora $0 < y < 1$, e per la @prop:twf-order $y^2 < y$, cioè $x < \sqrt{x}$. Se $x > 1$, allora $y > 1$ e $y^2 > y$, cioè $x > \sqrt{x}$. Nella @fig:twf-root-mirror la curva della radice sta sopra la retta $y = x$ tra 0 e 1, e sotto di essa oltre 1.
:::

La radice cresce senza limite, ma lentamente. Per raggiungere il valore 10 serve $x = 100$, e per raggiungere 1000 serve $x = 1\,000\,000$.

::: check chk:twf-powers
1. Metti in ordine $x^4$, $x$ e $x^3$ per $x = 0.3$ e per $x = 3$.
2. Trova tutti gli $x$ con $x^3 = x$. Usa la @fig:twf-powers per controllare la tua risposta.
3. La funzione $\frac{1}{x^2}$ è pari, dispari o nessuna delle due? Trova il dominio e l'immagine.
4. Per quali $x$ vale $\sqrt{x} > x$?
:::
