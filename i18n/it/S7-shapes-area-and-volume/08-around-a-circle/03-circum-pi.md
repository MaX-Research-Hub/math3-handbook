---
title: Il numero pi greco
source: content/S7-shapes-area-and-volume/08-around-a-circle/03-circum-pi.md
source_hash: "206cd09e"
translator: agent
reviewed_by: ""
---

La tabella della sezione precedente ha dato circa 3.14 per ogni oggetto rotondo.

## Lo stesso numero per ogni cerchio

Guarda la @fig:circum-double. Il cerchio piccolo ha un diametro di 2 cm. Il cerchio grande ha un diametro di 4 cm. Il cerchio grande è il cerchio piccolo disegnato grande il doppio. Ogni sua lunghezza è il doppio, quindi anche la sua circonferenza è il doppio. La circonferenza e il diametro raddoppiano tutti e due, quindi la circonferenza divisa per il diametro non cambia.

::: figure fig:circum-double {fig=s7-circum-double width=0.8}
Un cerchio largo 2 cm ha una circonferenza di circa 6.28 cm. Un cerchio largo 4 cm ha una circonferenza di circa 12.56 cm. Tutte e due le lunghezze raddoppiano, e $C \div d$ resta lo stesso.
:::

Lo stesso vale se il cerchio è dieci volte più grande, o grande la metà. Quindi ogni cerchio dà lo stesso numero quando dividi la sua circonferenza per il suo diametro. Questo numero ha un nome. Si chiama **pi greco**, e lo scriviamo con la lettera greca $\pi$:
$$\pi = C \div d.$$
In S12 vedrai una dimostrazione completa: è lo stesso numero per ogni cerchio.

## Tra 3 e 4

Puoi vedere che $\pi$ è più di 3 e meno di 4 con due figure che hanno lati diritti. Guarda la @fig:circum-between.

::: figure fig:circum-between {fig=s7-circum-between width=0.9}
(a) Un [[regular-polygon|poligono regolare]] con 6 lati dentro un cerchio. I suoi lati sono lunghi come il raggio, e il suo perimetro è $6 \times r = 3 \times d$. (b) Un quadrato intorno allo stesso cerchio. Il suo lato è $d$, e il suo perimetro è $4 \times d$.
:::

::: proposition prop:circum-between (Pi greco è tra 3 e 4)
La circonferenza di ogni cerchio è più di 3 diametri e meno di 4 diametri:
$$3 \times d < C < 4 \times d, \qquad \text{quindi} \qquad 3 < \pi < 4.$$
:::

::: proof (Perché funziona)
In (a), un [[hexagon|esagono]] ha i suoi sei vertici sul cerchio. Disegna un raggio fino a ogni vertice. I raggi dividono l'esagono in sei triangoli. Ogni triangolo ha due lati che sono raggi, e il suo angolo al centro è un sesto di un [[full-turn|giro completo]]. Quindi ogni triangolo è un [[equilateral-triangle|triangolo equilatero]], e ogni lato dell'esagono è lungo $r$. Il perimetro dell'esagono è $6 \times r = 3 \times d$. Tra due vertici il cerchio va in fuori con una curva, mentre un lato diritto è il percorso più breve tra i due vertici. Quindi il cerchio è più lungo dell'esagono: $C > 3 \times d$. In (b), un quadrato sta intorno al cerchio, e ogni lato del quadrato è lungo $d$. Il suo perimetro è $4 \times d$. A ogni vertice del quadrato il cerchio taglia l'angolo, mentre il quadrato fa il giro più lungo. Quindi il cerchio è più corto del quadrato: $C < 4 \times d$.
:::

## Sempre più vicino

L'esagono ha dato 3. Per avvicinarti a $\pi$, usa più lati. Guarda la @fig:circum-polygons. Ogni figura ha tutti i vertici su un cerchio largo 1 m. Più lati ha la figura, più segue da vicino il cerchio, e più il suo perimetro si avvicina alla circonferenza.

::: figure fig:circum-polygons {fig=s7-circum-polygons width=0.8}
Poligoni regolari con 6, 12 e 24 lati dentro un cerchio largo 1 m. I loro perimetri sono circa 3.00 m, 3.11 m e 3.13 m.
:::

I perimetri si avvicinano sempre più a 3.14 m.

## Le cifre di pi greco

Le cifre di $\pi$ non finiscono mai, e non si ripetono con regolarità. Il numero comincia con
$$\pi = 3.14159265\ldots$$
Nessuna frazione e nessun decimale che finisce è esattamente uguale a $\pi$. In questo libro usiamo due numeri vicini a $\pi$:

- $\pi \approx 3.14$, arrotondato a 2 cifre decimali;
- $\pi \approx \frac{22}{7}$, che è $3\frac{1}{7}$, cioè circa 3.1429. È comodo quando il diametro è un multiplo di 7.

Il simbolo $\approx$ significa «è circa uguale a». Un risultato che usa 3.14 o $\frac{22}{7}$ è vicino, ma non esatto. Per le misure di tutti i giorni è abbastanza preciso.

::: pitfall pit:circum-pi-exact (3.14 non è pi greco)
Pi greco non è 3.14. È un po' di più: 3.14159... Quando scrivi $C = 3.14 \times 10 = 31.4$ cm, la vera circonferenza è un po' più di 31.4 cm. Quindi di' «circa 31.4 cm».
:::

::: check chk:circum-pi
1. Un cerchio ha un diametro di 10 cm. Senza usare una regola, tra quali due lunghezze sta la sua circonferenza?
2. Quale è più vicino a $\pi$: 3.14 o $\frac{22}{7}$? Usa le cifre 3.14159.
3. Una figura con 12 lati uguali ha i vertici su un cerchio largo 2 m. Il suo perimetro è circa 6.21 m. La circonferenza del cerchio è più o meno di 6.21 m? Perché?
:::
