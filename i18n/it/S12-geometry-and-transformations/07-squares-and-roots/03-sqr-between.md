---
title: Tra due numeri interi
source: content/S12-geometry-and-transformations/07-squares-and-roots/03-sqr-between.md
source_hash: "10f00ca2"
translator: agent
reviewed_by: ""
---

Solo pochi numeri hanno una radice che è un numero intero. Sono i quadrati perfetti: $\sqrt{49} = 7$, ma $\sqrt{40}$ e $\sqrt{50}$ non sono numeri interi. Per una radice di questo tipo, troviamo prima i due numeri interi tra cui essa si trova. Per farlo ci serve una regola sull'ordine delle radici.

::: proposition prop:sqr-root-order (Le radici conservano l'ordine)
Sia $0 \le a < b$. Allora $\sqrt{a} < \sqrt{b}$.
:::

::: proof
Le radici $\sqrt{a}$ e $\sqrt{b}$ sono 0 o positive. Supponiamo che $\sqrt{b} \le \sqrt{a}$. Se $\sqrt{b} = \sqrt{a}$, allora i loro quadrati sono uguali, quindi $b = a$. Se $\sqrt{b} < \sqrt{a}$, allora per la @prop:sqr-order si ha $b < a$. Entrambi i risultati sono falsi, perché $a < b$. Quindi $\sqrt{a} < \sqrt{b}$.
:::

## La radice di 40

I numeri 36 e 49 sono quadrati perfetti, e $36 < 40 < 49$. Per la @prop:sqr-root-order,
$$
\sqrt{36} < \sqrt{40} < \sqrt{49}, \qquad \text{cioè} \qquad 6 < \sqrt{40} < 7.
$$
La @fig:sqr-between mostra la stessa cosa in due modi. In (a), il quadrato di area 40 sta tra i quadrati di area 36 e 49, quindi il suo lato sta tra 6 e 7. In (b), le frecce vanno da ogni area al suo lato e conservano l'ordine.

::: figure fig:sqr-between {fig=s12-sqr-between width=0.85}
(a) Il quadrato di area 40 è più grande del quadrato di area 36 e più piccolo del quadrato di area 49. (b) Le aree 36, 40 e 49 corrispondono ai lati 6, $\sqrt{40}$ e 7 nello stesso ordine.
:::

Quindi il lato del secondo giardino all'inizio del capitolo è tra 6 m e 7 m. Gli stessi passi valgono per ogni numero.

::: algorithm alg:sqr-between (Trovare i numeri interi attorno a una radice)
Sia $a \ge 0$ un numero.
1. Scorri i quadrati perfetti $0, 1, 4, 9, 16$ e così via, e fermati all'ultimo quadrato perfetto $n^2$ che non supera $a$.
2. Allora $n^2 \le a < (n + 1)^2$, quindi $n \le \sqrt{a} < n + 1$.
3. Se $n^2 = a$, allora $\sqrt{a} = n$ è un numero intero.
:::

::: example ex:sqr-between (Radici tra numeri interi)
Poiché $49 < 50 < 64$, la radice $\sqrt{50}$ sta tra 7 e 8. Poiché $121 < 130 < 144$, $11 < \sqrt{130} < 12$. Poiché $0 < 0.5 < 1$, la radice $\sqrt{0.5}$ sta tra 0 e 1.
:::

L'esempio insegna ancora una cosa. Per $0 < a < 1$, la radice è più grande di $a$: $\sqrt{0.5}$ è circa $0.71$. Questo è il fatto $x^2 < x$ per $0 < x < 1$ della @sec:sqr-squares, letto al contrario.

## Altre cifre stringendo l'intervallo

Sappiamo che $6 < \sqrt{40} < 7$. Per trovare la prima cifra decimale, eleviamo al quadrato i numeri $6.1, 6.2, 6.3$ e così via finché il quadrato non supera 40:
$$
6.3^2 = 39.69 < 40 < 40.96 = 6.4^2, \qquad \text{quindi} \qquad 6.3 < \sqrt{40} < 6.4.
$$
Facciamo lo stesso con i centesimi, nell'intervallo da 6.3 a 6.4:
$$
6.32^2 = 39.9424 < 40 < 40.0689 = 6.33^2, \qquad \text{quindi} \qquad 6.32 < \sqrt{40} < 6.33.
$$
La @fig:sqr-squeeze mostra i due passi. Ogni passo divide l'intervallo in 10 parti uguali e ne tiene una sola. Dopo $k$ passi, conosci $\sqrt{40}$ con $k$ cifre decimali.

::: figure fig:sqr-squeeze {fig=s12-sqr-squeeze width=0.9}
La radice di 40 sta tra 6.3 e 6.4 nella riga superiore. La riga inferiore ingrandisce questa parte dieci volte, e la radice sta tra 6.32 e 6.33.
:::

Per $\sqrt{40}$ il procedimento non finisce mai, e le cifre decimali vanno avanti all'infinito. Il motivo è che $\sqrt{40}$ non è una frazione. Il Capitolo 8 mostra come dimostrare un fatto del genere. Scriviamo $\sqrt{40} \approx 6.32$, dove il simbolo $\approx$ significa «è approssimativamente uguale a».

## Una calcolatrice

Una calcolatrice ha un tasto per la radice quadrata. Per 40 mostra $6.32455532$. Questo numero non è $\sqrt{40}$ stesso, ma $\sqrt{40}$ arrotondato a 8 cifre decimali. Puoi verificare il risultato: $6.32455532^2$ è un po' meno di 40, non 40 stesso. Prima di usare una calcolatrice, stima la radice con i numeri interi. Così ti accorgi subito di un errore di battitura.

::: example ex:sqr-field (Il lato di un campo quadrato)
Un campo quadrato ha un'area di $2000\ \text{m}^2$. Quanto è lungo un lato? Poiché $44^2 = 1936$ e $45^2 = 2025$, il lato è tra 44 m e 45 m. È più vicino a 45 m, perché 2000 è più vicino a 2025. Una calcolatrice dà $\sqrt{2000} \approx 44.72$, quindi il lato è circa $44.7$ m.
:::

::: check chk:sqr-between
1. Tra quali due numeri interi si trova $\sqrt{90}$? E $\sqrt{8}$?
2. $\sqrt{196}$ è un numero intero? Usa la tabella dei quadrati.
3. Stringi $\sqrt{20}$ tra due numeri con una cifra decimale.
4. Metti in ordine: $\sqrt{30}$, $5.2$, $\sqrt{26}$.
:::
