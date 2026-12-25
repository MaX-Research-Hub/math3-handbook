---
title: Semicerchi, quarti di cerchio e figure curve
source: content/S7-shapes-area-and-volume/08-around-a-circle/05-circum-parts-of-circles.md
source_hash: "f0603715"
translator: agent
reviewed_by: ""
---

Molte figure hanno un bordo curvo che è una parte di un cerchio.

## Metà di un cerchio

Un diametro divide un cerchio in due metà uguali. Ogni metà, con il diametro come lato diritto, è un **semicerchio**. Il suo bordo curvo è metà della circonferenza, quindi è lungo $\pi \times d \div 2$. Il perimetro del semicerchio è il bordo curvo insieme al lato diritto. Guarda la @fig:circum-half-quarter.

::: figure fig:circum-half-quarter {fig=s7-circum-half-quarter width=0.9}
(a) Un semicerchio con diametro di 10 cm. Il suo bordo curvo è lungo circa 15.7 cm. (b) Un quarto di cerchio con raggio di 4 cm. Il suo bordo curvo è lungo circa 6.28 cm.
:::

::: example ex:circum-semicircle (Un semicerchio largo 10 cm)
Nella @fig:circum-half-quarter (a), il cerchio intero avrebbe una circonferenza di circa $3.14 \times 10 = 31.4$ cm. Il bordo curvo è la metà: $31.4 \div 2 = 15.7$ cm. Il lato diritto è il diametro, 10 cm. Quindi il perimetro del semicerchio è circa $15.7 + 10 = 25.7$ cm.
:::

## Un quarto di cerchio

Due raggi ad angolo retto tagliano un quarto del cerchio. Il bordo curvo di un quarto di cerchio è un quarto della circonferenza. I suoi lati diritti sono due raggi.

::: example ex:circum-quarter (Un quarto di cerchio con raggio di 4 cm)
Nella @fig:circum-half-quarter (b), il cerchio intero avrebbe una circonferenza di circa $2 \times 3.14 \times 4 = 25.12$ cm. Un quarto è $25.12 \div 4 = 6.28$ cm. I due lati diritti sono $4 + 4 = 8$ cm. Quindi il perimetro è circa $6.28 + 8 = 14.28$ cm.
:::

::: pitfall pit:circum-straight-edge (Non dimenticare i lati diritti)
Il bordo curvo di un semicerchio con diametro di 10 cm è lungo 15.7 cm. Ma «il perimetro del semicerchio» chiede la lunghezza di tutto il giro. Conta anche il lato diritto, quindi la risposta è 25.7 cm. Segui il bordo con il dito e conta ogni parte.
:::

## Figure con lati diritti e curvi

Guarda la @fig:circum-window. Una finestra è un rettangolo largo 1 m e alto 1.5 m, con un semicerchio in cima. Quanto è lungo il telaio, tutto intorno?

::: figure fig:circum-window {fig=s7-circum-window width=0.45}
Una finestra larga 1 m con un semicerchio in cima. Il telaio è lungo circa 5.57 m.
:::

Segui il bordo. I due lati sono di 1.5 m ciascuno e la base è di 1 m. La parte in alto è il bordo curvo di un semicerchio largo 1 m, quindi è lunga circa $3.14 \times 1 \div 2 = 1.57$ m. Il lato in alto del rettangolo è dentro la finestra, quindi non fa parte del telaio. Il telaio è lungo circa $1.5 + 1.5 + 1 + 1.57 = 5.57$ m.

## Una pista di atletica

Una pista di atletica ha due rettilinei e due estremità curve. Ogni estremità è un semicerchio, quindi le due estremità insieme formano un cerchio intero. Guarda la @fig:circum-track. Nella corsia 1, ogni rettilineo è lungo 85 m e le estremità curve hanno diametro di 70 m.

::: figure fig:circum-track {fig=s7-circum-track width=0.85}
Una pista con i rettilinei di 85 m. Le estremità curve della corsia 1 sono larghe 70 m e quelle della corsia 2 sono larghe 72 m. Le corsie sono disegnate più larghe di come sono. La corsia 2 parte davanti alla corsia 1.
:::

Un giro nella corsia 1 è lungo circa $85 + 85 + 3.14 \times 70 = 170 + 219.8 = 389.8$ m. La corsia 2 sta all'esterno della corsia 1, 1 m più in là da ogni parte. Quindi le sue estremità curve sono larghe $70 + 2 = 72$ m e un giro è lungo circa $170 + 3.14 \times 72 = 170 + 226.08 = 396.08$ m. Sono $396.08 - 389.8 = 6.28$ m in più rispetto alla corsia 1.

Quindi in una gara il corridore della corsia 2 parte circa 6.28 m davanti al corridore della corsia 1. Ogni corsia più esterna aggiunge 2 m al diametro e 6.28 m al giro.

## Molti semicerchi piccoli

Guarda la @fig:circum-arcs. A e B distano 8 cm. Kim va da A a B lungo un semicerchio grande. Lan divide AB in 2 parti uguali e disegna un semicerchio su ciascuna. Ben divide AB in 4 parti uguali. Chi fa la strada più corta?

::: figure fig:circum-arcs {fig=s7-circum-arcs width=0.8}
Tre strade da A a B, che distano 8 cm: un semicerchio largo 8 cm, due semicerchi larghi 4 cm e quattro semicerchi larghi 2 cm. Ogni strada è lunga circa 12.56 cm.
:::

La strada di Kim è lunga circa $3.14 \times 8 \div 2 = 12.56$ cm. La strada di Lan è fatta di due semicerchi larghi 4 cm: $2 \times 3.14 \times 4 \div 2 = 12.56$ cm. La strada di Ben è fatta di quattro semicerchi larghi 2 cm: $4 \times 3.14 \times 2 \div 2 = 12.56$ cm. Tutte e tre le strade hanno la stessa lunghezza.

::: proposition prop:circum-equal-parts (Semicerchi su parti uguali)
Dividi un segmento AB in parti uguali e disegna un semicerchio su ciascuna parte. I bordi curvi insieme hanno la stessa lunghezza di un semicerchio su AB, $\pi \times AB \div 2$.
:::

::: proof (Perché funziona)
Supponi che ci siano $n$ parti uguali. Ogni parte è lunga $AB \div n$, quindi il bordo curvo di ogni piccolo semicerchio è $\pi \times (AB \div n) \div 2$. Ce ne sono $n$ e $n$ volte $AB \div n$ fa $AB$. Quindi insieme sono lunghi $\pi \times AB \div 2$, come il grande semicerchio.
:::

::: check chk:circum-parts-of-circles
1. Calcola il perimetro di un semicerchio con diametro di 20 cm.
2. Calcola il perimetro di un quarto di cerchio con raggio di 2 cm.
3. Una pista ha i rettilinei di 100 m e estremità curve larghe 60 m. Quanto è lungo un giro?
4. A e B distano 6 cm. Quanto è lungo il percorso fatto di 3 semicerchi uguali da A a B?
:::
