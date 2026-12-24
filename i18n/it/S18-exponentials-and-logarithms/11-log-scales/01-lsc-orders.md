---
title: Ordini di grandezza
source: content/S18-exponentials-and-logarithms/11-log-scales/01-lsc-orders.md
source_hash: "4f3bcb4b"
translator: agent
reviewed_by: ""
---

Un batterio è lungo circa 2 micrometri, cioè $2 \cdot 10^{-6}$ m. La Terra è larga circa $1.27 \cdot 10^7$ m. Prova a rappresentare entrambe queste lunghezze, e alcune lunghezze intermedie, su un'unica retta dei numeri ordinaria. La @fig:lsc-linear (a) mostra il risultato: il batterio, una formica, una persona, la Torre Eiffel e il Monte Everest sono tutti sul segno 0. Su questa retta, l'Everest sta a meno di un millesimo della distanza dal segno della Terra.

::: figure fig:lsc-linear {fig=s18-lsc-linear width=1}
Sei lunghezze in metri su due scale. (a) Su una scala lineare da 0 a 13 milioni di metri, cinque di esse cadono su 0. (b) Su una scala logaritmica, ogni lunghezza $x$ si trova in $\log x$, e le sei lunghezze sono ben distanziate.
:::

Nella @fig:lsc-linear (b) ogni lunghezza $x$ si trova invece nella posizione $\log x$. Il batterio è in $\log(2 \cdot 10^{-6}) \approx -5.7$, la persona in $\log 1.7 \approx 0.23$ e la Terra in $\log(1.27 \cdot 10^7) \approx 7.1$. Ora tutte e sei le lunghezze sono visibili, e la retta ci dice quanti fattori di 10 le separano.

## La scala logaritmica

::: definition def:lsc-scale (Scala logaritmica)
Scegliamo una lunghezza $k > 0$. Una **scala logaritmica** mette ogni numero $x > 0$ alla distanza $k \log x$ dal segno del numero 1. I numeri maggiori di 1 vanno a destra, e i numeri tra 0 e 1 vanno a sinistra.
:::

Il Capitolo 7 ha disegnato questa scala nella @fig:logd-common, e il Capitolo 8 l'ha usata per il regolo calcolatore. I segni $1, 10, 100, 1000$ stanno alle distanze $0, k, 2k, 3k$. Il segno $0.1$ sta a $-k$. Non esiste alcun segno per 0 né per i numeri negativi, perché $\log x$ esiste solo per $x > 0$.

::: proposition prop:lsc-ratios (Rapporti uguali, distanze uguali)
Su una scala logaritmica di lunghezza $k$, la distanza dal segno di $x$ al segno di $y$ è $k \log \frac{y}{x}$, per ogni $x, y > 0$. Quindi due coppie di numeri con lo stesso rapporto si trovano alla stessa distanza, e moltiplicare un numero per 10 sposta il suo segno di $k$.
:::

::: proof
Il segno di $y$ è in $k \log y$ e il segno di $x$ è in $k \log x$. La distanza è $k \log y - k \log x = k \log \frac{y}{x}$, per la proprietà del quoziente (@thm:logl-quotient). Dipende solo dal rapporto $\frac{y}{x}$. Per $y = 10x$ vale $k \log 10 = k$.
:::

Su una retta ordinaria, passi uguali sommano lo stesso numero. Su una scala logaritmica, passi uguali moltiplicano per lo stesso numero. Questo è il senso del titolo del capitolo.

## L'ordine di grandezza

Quando due numeri sono molto lontani, spesso ci interessa solo la potenza di 10 più vicina a ciascuno di essi.

::: definition def:lsc-order (Ordine di grandezza)
L'**ordine di grandezza** di un numero $x > 0$ è il numero intero $n$ più vicino a $\log x$. Se $\log x$ è esattamente a metà tra due interi, prendiamo quello maggiore. Due numeri differiscono di $m$ ordini di grandezza quando i loro ordini di grandezza differiscono di $m$.
:::

Quindi $10^n$ è la potenza di 10 più vicina a $x$ su una scala logaritmica. Per esempio, $\log 450 \approx 2.65$, quindi 450 ha ordine di grandezza 3, e 1000 è la potenza di 10 più vicina. Una persona e la Terra differiscono di $7 - 0 = 7$ ordini di grandezza, poiché $\log 1.7 \approx 0.23$ si arrotonda a 0 e $\log(1.27 \cdot 10^7) \approx 7.10$ si arrotonda a 7.

Dove sta il confine tra l'ordine 2 e l'ordine 3? È in $\log x = 2.5$, cioè in $x = 10^{2.5} = 100\sqrt{10} \approx 316$. In generale:

::: proposition prop:lsc-cut (I confini in $\sqrt{10}$)
Un numero $x > 0$ ha ordine di grandezza $n$ se e solo se
$$ 10^{n - 1/2} \le x < 10^{n + 1/2}, \qquad \text{cioè} \qquad \frac{10^n}{\sqrt{10}} \le x < 10^n \sqrt{10}. $$
:::

::: proof
Per definizione, $x$ ha ordine $n$ esattamente quando $n - \frac12 \le \log x < n + \frac12$. Le funzioni $\log$ e $t \mapsto 10^t$ sono entrambe crescenti (@thm:logd-inverse), quindi ciò vale esattamente quando $10^{n - 1/2} \le 10^{\log x} = x < 10^{n + 1/2}$. Infine $10^{1/2} = \sqrt{10} \approx 3.16$.
:::

La @fig:lsc-orders mostra i numeri di ordine 3. Vanno da circa 316 a circa 3162, e su una retta ordinaria 1000 non sta nel mezzo. Sta nel mezzo, invece, sulla scala logaritmica.

::: figure fig:lsc-orders {fig=s18-lsc-orders width=1}
I numeri di ordine di grandezza 3 si trovano nella banda in ombra, da $10^{2.5} \approx 316$ a $10^{3.5} \approx 3162$. I numeri 450 e 2500 si arrotondano a 1000, e 4000 si arrotonda a 10000.
:::

::: pitfall pit:lsc-order-exponent
Nella [[scientific-notation|notazione scientifica]], $4000 = 4 \cdot 10^3$ ha esponente 3, ma il suo ordine di grandezza è 4, perché $4 > \sqrt{10}$. Alcuni libri usano l'esponente della notazione scientifica come ordine di grandezza. Le due convenzioni coincidono quando il primo fattore è minore di circa 3.16. Quando la differenza conta, specifica quale delle due usi.
:::

::: example ex:lsc-heartbeats (Una stima sui battiti cardiaci)
Un cuore batte circa 70 volte al minuto. Quante volte batte, all'incirca, in una vita di 80 anni?

Moltiplichiamo: $70 \cdot 60 \cdot 24 \cdot 365 \cdot 80 \approx 2.9 \cdot 10^9$. Poiché $\log(2.9 \cdot 10^9) \approx 9.47$, l'ordine di grandezza è 9. Con una vita di 60 anni il logaritmo è $9.34$ e l'ordine è lo stesso. Ma $9.47$ è vicino al confine $9.5$: una vita di 95 anni dà $9.54$, e il suo ordine di grandezza è 10. Tutti e tre i numeri sono compresi tra 2 e 4 miliardi, quindi vicino a un confine il numero stesso dice più del suo ordine.
:::

## Il punto medio di una scala logaritmica

Dove sta il punto medio tra i segni 1 e 100 su una scala logaritmica? Su una retta ordinaria il punto medio è $\frac{1 + 100}{2} = 50.5$. Sulla scala logaritmica è 10, perché da ciascun estremo 10 dista un fattore 10.

::: proposition prop:lsc-middle (Il punto medio è la media geometrica)
Siano $a, b > 0$. Su una scala logaritmica, il punto a metà tra i segni di $a$ e $b$ è il segno di $\sqrt{ab}$.
:::

::: proof
Il punto medio si trova alla distanza $\frac{k \log a + k \log b}{2}$. Per le proprietà dei logaritmi (@thm:logl-product e @thm:logl-power),
$$ \frac{\log a + \log b}{2} = \frac12 \log(ab) = \log (ab)^{1/2} = \log \sqrt{ab}. $$
Quindi il punto medio è il segno di $\sqrt{ab}$.
:::

Il numero $\sqrt{ab}$ è la media geometrica di $a$ e $b$. Dista lo stesso fattore da ciascun estremo: $\frac{\sqrt{ab}}{a} = \frac{b}{\sqrt{ab}}$. Per esempio, il punto medio tra un suono di intensità $10^{-6}$ e uno di intensità $10^{-2}$ watt per metro quadrato è l'intensità $10^{-4}$.

## Due assi logaritmici

Un grafico può usare scale logaritmiche su entrambi gli assi. Sia $y = c x^k$ con $c > 0$ e $x > 0$. Le proprietà dei logaritmi danno $\log y = \log c + k \log x$. Quindi su un grafico con $\log x$ in orizzontale e $\log y$ in verticale, la potenza $y = c x^k$ diventa una retta con pendenza $k$. Per esempio, il volume $y = x^3$ di un cubo dà una retta di pendenza 3. Gli scienziati usano questi grafici per ricavare dai dati l'esponente $k$ di una legge.

::: check chk:lsc-orders
1. Trova l'ordine di grandezza di 2500, 0.004 e $8 \cdot 10^{-5}$.
2. Su una scala logaritmica con $k = 5$ cm, a quale distanza stanno i segni di 3 e 300? E di 7 e 70?
3. Qual è il punto medio tra 4 e 400 su una scala logaritmica? E tra 2 e 50?
4. L'esponente di 2500 in notazione scientifica è 3. Anche il suo ordine di grandezza è 3?
:::
