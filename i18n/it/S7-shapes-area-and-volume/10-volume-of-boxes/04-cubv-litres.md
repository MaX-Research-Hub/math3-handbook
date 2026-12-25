---
title: Litri e capacità
source: content/S7-shapes-area-and-volume/10-volume-of-boxes/04-cubv-litres.md
source_hash: "02fd4d73"
translator: agent
reviewed_by: ""
---

Hai già misurato bevande e acqua in [[litre|litri]] e [[millilitre|millilitri]]. Un litro è anche un volume, quindi deve avere un legame con i centimetri cubi. In questa sezione scopri quale.

## Quanto contiene un recipiente

Una caraffa, una vasca e una scatola hanno tutte uno spazio dentro. La **capacità** di un recipiente è il volume dello spazio che contiene: quanta acqua, sabbia o aria può contenere. Di solito diamo una capacità in litri o millilitri. Il volume di un solido, come un mattone, lo diamo invece in centimetri cubi o metri cubi.

## Un litro è un cubo

Guarda la @fig:cubv-litre. Costruisci un cubo cavo con spigoli interni di 10 cm. Il fondo contiene uno strato di $10 \times 10 = 100$ cubetti di 1 cm. Il cubo è alto 10 cm, quindi contiene 10 strati, cioè $1000\ \text{cm}^3$. Se riempi d'acqua questo cubo, ce ne sta esattamente un litro.

::: figure fig:cubv-litre {fig=s7-cubv-litre width=0.7}
(a) Uno strato di 10 per 10 cubetti di 1 cm: 100 cm³. (b) Dieci strati formano un cubo con spigoli di 10 cm. Contiene 1000 cm³, che è 1 litro. Il cubo scuro è 1 cm³, che è 1 millilitro.
:::

::: proposition prop:cubv-litre (Litri e centimetri cubi)
$$1\ \mathrm{L} = 1000\ \mathrm{cm}^3 \qquad 1\ \mathrm{mL} = 1\ \mathrm{cm}^3 \qquad 1\ \mathrm{m}^3 = 1000\ \mathrm{L}$$
:::

::: proof (Perché funziona)
Un litro è la capacità di un cubo con spigoli di 10 cm, e questo cubo contiene $10 \times 10 \times 10 = 1000\ \text{cm}^3$. Un litro è anche 1000 mL, quindi 1000 mL e $1000\ \text{cm}^3$ sono la stessa cosa, e $1\ \text{mL} = 1\ \text{cm}^3$. Un cubo di 1 m ha spigoli di 100 cm, e 100 cm è 10 volte 10 cm. Quindi contiene $10 \times 10 \times 10 = 1000$ cubi con spigoli di 10 cm, cioè 1000 L.
:::

Quindi un cubo piccolo di 1 cm contiene 1 mL d'acqua, che corrisponde a circa 20 gocce. Un metro cubo d'acqua riempie 1000 bottiglie da 1 litro.

## Un acquario

::: example ex:cubv-tank (Un acquario)
Un acquario è lungo 50 cm, largo 40 cm e alto 30 cm, come nella @fig:cubv-tank. La sua capacità è
$$50 \times 40 \times 30 = 60\,000\ \text{cm}^3.$$
Ogni litro è $1000\ \text{cm}^3$, quindi la capacità è $60\,000 \div 1000 = 60$ L. L'acqua è profonda 20 cm, quindi riempie una scatola di 50 cm per 40 cm per 20 cm: $50 \times 40 \times 20 = 40\,000\ \text{cm}^3$, che è 40 L.
:::

::: figure fig:cubv-tank {fig=s7-cubv-tank width=0.45}
Un acquario lungo 50 cm, largo 40 cm e alto 30 cm. L'acqua è profonda 20 cm.
:::

Puoi anche andare a ritroso. Kim versa 30 L nell'acquario vuoto. Quanto è profonda l'acqua? 30 L sono $30\,000\ \text{cm}^3$. Il fondo dell'acquario ha area $50 \times 40 = 2000\ \text{cm}^2$. Per la @prop:cubv-missing, la profondità è $30\,000 \div 2000 = 15$ cm.

## Il volume di un sasso

Un sasso non ha spigoli diritti, quindi non puoi moltiplicare tre lunghezze. L'acqua può aiutare. Metti il sasso in una vasca d'acqua. Il sasso occupa spazio, quindi l'acqua sale. L'acqua in più, tra il livello di prima e quello di adesso, ha lo stesso volume del sasso.

::: example ex:cubv-stone (Un sasso in una vasca)
Una vasca di vetro è lunga 20 cm e larga 15 cm. L'acqua è profonda 10 cm. Ben ci mette dentro un sasso, e l'acqua sale a 12 cm, come nella @fig:cubv-stone. L'acqua è salita di $12 - 10 = 2$ cm. Lo spazio in più è una scatola di 20 cm per 15 cm per 2 cm:
$$20 \times 15 \times 2 = 600\ \text{cm}^3.$$
Quindi il sasso ha volume $600\ \text{cm}^3$.
:::

::: figure fig:cubv-stone {fig=s7-cubv-stone width=0.8}
(a) Una vasca lunga 20 cm e larga 15 cm, con acqua profonda 10 cm. (b) Con un sasso dentro, la profondità è 12 cm.
:::

Il sasso deve essere tutto sott'acqua. Se una parte del sasso è fuori dall'acqua, trovi solo il volume della parte sott'acqua.

## Grandi volumi d'acqua

::: example ex:cubv-pool (Una piscina)
Una piscina è lunga 25 m e larga 10 m, e l'acqua è profonda 2 m. Il suo volume è $25 \times 10 \times 2 = 500\ \text{m}^3$. Ogni metro cubo è 1000 L, quindi la piscina contiene $500 \times 1000 = 500\,000$ L di acqua.
:::

::: check chk:cubv-litres
1. Scrivi $3500\ \text{cm}^3$ in litri, e scrivi 2 L in centimetri cubi.
2. Un cartone di succo, all'interno, è lungo 10 cm, largo 5 cm e alto 4 cm. Quanti millilitri contiene?
3. Una vasca è lunga 1 m, larga 50 cm e alta 40 cm. Calcola la sua capacità in litri.
4. Una vasca ha il fondo di 30 cm per 20 cm. Un sasso messo nella vasca fa salire l'acqua di 1 cm. Qual è il volume del sasso?
:::
