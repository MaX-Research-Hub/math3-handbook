---
title: "Curve normali con media e deviazione standard qualsiasi"
source: content/S22-statistics/04-normal-curve/04-nor-any.md
source_hash: "95337742"
translator: agent
reviewed_by: ""
---

La campana dei lanci di moneta nella @fig:nor-opening ha il vertice a 50 ed è molto più larga e più bassa della curva normale standard. In questa sezione otteniamo una campana di questo tipo dalla curva standard con due trasformazioni di S17: una dilatazione e una traslazione.

## Spostare la curva standard

::: definition def:nor-normal (Curva normale)
Siano $\mu$ un numero e $\sigma > 0$. La **curva normale** con media $\mu$ e deviazione standard $\sigma$ è il grafico di
$$ f(x) = \frac{1}{\sigma} \, \varphi\left(\frac{x - \mu}{\sigma}\right) = \frac{1}{\sigma\sqrt{2\pi}} \, e^{-(x - \mu)^2/(2\sigma^2)} . $$
Per $\mu = 0$ e $\sigma = 1$ si ottiene la curva normale standard. Una distribuzione di dati, o di una grandezza casuale, è normale quando la sua curva di densità è una curva normale.
:::

I nomi «media» e «deviazione standard» della curva derivano dai dati. Quando l'istogramma di una lunga lista segue questa curva, la lista ha una media vicina a $\mu$ e una deviazione standard vicina a $\sigma$. Con l'analisi si definiscono la media e la deviazione standard di una curva di densità, e sono esattamente $\mu$ e $\sigma$ (@rem:nor-mean).

::: theorem thm:nor-any (Ogni curva normale deriva dalla standard)
Sia $f$ la curva normale con media $\mu$ e deviazione standard $\sigma$. Allora:

1. un punto $(z, q)$ appartiene alla curva normale standard esattamente quando il punto $\left(\mu + \sigma z, \frac{q}{\sigma}\right)$ appartiene al grafico di $f$;
2. $f$ è simmetrica rispetto alla retta $x = \mu$, raggiunge il suo valore massimo in $x = \mu$ con altezza $\frac{1}{\sigma\sqrt{2\pi}}$ e decresce da entrambe le parti di $\mu$;
3. per ogni $x$, l'area sotto il grafico di $f$ a sinistra di $x$ è $\Phi\left(\frac{x - \mu}{\sigma}\right)$. In particolare, l'area totale è 1.
:::

::: proof
1. Applichiamo il @thm:tr-combined alla funzione $\varphi$, con $a = \frac{1}{\sigma}$, $b = \frac{1}{\sigma}$, $h = \mu$ e $k = 0$. La funzione $g(x) = a\varphi\big(b(x - h)\big) + k$ è allora $f$. Il teorema dice che $(z, q)$ appartiene al grafico di $\varphi$ esattamente quando $\left(\frac{z}{b} + h, aq + k\right) = \left(\sigma z + \mu, \frac{q}{\sigma}\right)$ appartiene al grafico di $f$.

2. Per ogni $t$, $f(\mu + t) = \frac{1}{\sigma}\varphi\left(\frac{t}{\sigma}\right)$ e $f(\mu - t) = \frac{1}{\sigma}\varphi\left(-\frac{t}{\sigma}\right)$. I due valori sono uguali per il @thm:nor-shape, punto 2. Il punto più alto $(0, \varphi(0))$ della curva standard va in $\left(\mu, \frac{\varphi(0)}{\sigma}\right)$ per il punto 1. L'applicazione $z \mapsto \mu + \sigma z$ conserva l'ordine dei numeri, perché $\sigma > 0$, quindi la curva decresce da entrambe le parti di $\mu$ come $\varphi$ decresce da entrambe le parti di 0.

3. Poniamo $z = \frac{x - \mu}{\sigma}$, così che $x = \mu + \sigma z$. Per il punto 1, la trasformazione $(u, y) \mapsto \left(\mu + \sigma u, \frac{y}{\sigma}\right)$ manda la regione sotto la curva standard a sinistra di $z$ sulla regione sotto $f$ a sinistra di $x$. Questa trasformazione moltiplica ogni larghezza per $\sigma$ e ogni altezza per $\frac{1}{\sigma}$, e poi trasla. Quindi manda un rettangolo con lati $w$ e $v$, parallelo agli assi, in un rettangolo con lati $\sigma w$ e $\frac{v}{\sigma}$, che ha la stessa area $wv$. La regione sotto una curva può essere riempita con rettangoli sottili, come le barre di un istogramma, con un errore sull'area piccolo quanto si vuole. Ogni rettangolo conserva la sua area, quindi la conserva anche la regione. Quindi l'area a sinistra di $x$ è $\Phi(z)$. Al crescere di $x$, $z$ cresce e $\Phi(z)$ si avvicina a 1 quanto si vuole, quindi l'area totale è 1.
:::

La @fig:nor-moves mostra l'effetto dei due numeri. Una variazione di $\mu$ trasla la curva a sinistra o a destra e non ne cambia la forma. Un $\sigma$ più grande rende la curva più larga del fattore $\sigma$ e più bassa dello stesso fattore, così che l'area resta 1.

::: figure fig:nor-moves {fig=s22-nor-moves width=0.95}
Tre curve normali. La curva tratteggiata è la curva normale standard. La curva con $\mu = 3$ e $\sigma = 1$ è la stessa curva traslata di 3 a destra. La curva con $\mu = 0$ e $\sigma = 2$ è larga il doppio e alta la metà.
:::

## Aree dalla curva standard

Il punto 3 del @thm:nor-any è lo strumento per ogni problema su una distribuzione normale. Per trovare una proporzione, trasforma ogni $x$ in $z = \frac{x - \mu}{\sigma}$, il numero di deviazioni standard dalla media a $x$. Poi usa $\Phi$ e le regole della @prop:nor-rules.

::: example ex:nor-rice (Sacchi di riso)
Una macchina riempie sacchi di riso. Le masse dei sacchi seguono una curva normale con media 1000 g e deviazione standard 8 g. Questi numeri sono inventati.

(a) Quale proporzione di sacchi ha meno di 990 g? Qui $z = \frac{990 - 1000}{8} = -1.25$, e $\Phi(-1.25) = 1 - \Phi(1.25) = 1 - 0.8944 = 0.1056$. Circa il 10.6% dei sacchi è sotto 990 g.

(b) Quale proporzione è compresa tra 990 g e 1010 g? I due valori hanno $z = -1.25$ e $z = 1.25$, quindi la proporzione è $2\Phi(1.25) - 1 = 0.7887$, circa il 79%.

(c) Quale proporzione ha più di 1016 g? Qui $z = \frac{16}{8} = 2$, e $1 - \Phi(2) = 0.0228$, circa il 2.3%.
:::

## La regola 68-95-99.7

::: corollary cor:nor-rule (Entro una, due e tre deviazioni standard)
Per una distribuzione normale con media $\mu$ e deviazione standard $\sigma$, e per $k > 0$, la proporzione tra $\mu - k\sigma$ e $\mu + k\sigma$ è $2\Phi(k) - 1$. Per $k = 1, 2, 3$ vale $0.6827$, $0.9545$ e $0.9973$.
:::

::: proof
I due estremi hanno $z = \frac{(\mu \pm k\sigma) - \mu}{\sigma} = \pm k$. Per il @thm:nor-any, punto 3, e la @prop:nor-rules, punto 4, la proporzione compresa tra gli estremi è $\Phi(k) - \Phi(-k) = 2\Phi(k) - 1$. I tre valori derivano da $\Phi(1)$, $\Phi(2)$ e $\Phi(3)$ con più cifre, come nell'@ex:nor-middle.
:::

In valori arrotondati, questa è la **regola 68-95-99.7**: circa il 68% di una distribuzione normale si trova entro una deviazione standard dalla media, circa il 95% entro due e circa il 99.7% entro tre (@fig:nor-rule). Vale per ogni curva normale, qualunque siano la media e la deviazione standard.

::: figure fig:nor-rule {fig=s22-nor-rule width=0.95}
La regola 68-95-99.7. La fascia più scura, entro una deviazione standard dalla media, contiene il 68% dell'area. Entro due deviazioni standard si trova il 95%, ed entro tre il 99.7%.
:::

::: example ex:nor-rule-rice (La regola per il riso)
Per i sacchi dell'@ex:nor-rice, circa il 68% ha masse comprese tra 992 g e 1008 g, e circa il 95% tra 984 g e 1016 g. Il restante 5% si trova all'esterno, metà da ciascuna parte per la simmetria, quindi circa il 2.5% dei sacchi ha più di 1016 g. La parte (c) dell'@ex:nor-rice ha dato 2.3%, perché 95% è un valore arrotondato di 0.9545.
:::

::: pitfall pit:nor-ninety-five (Due o 1.96)
La regola dice «circa il 95% entro 2 deviazioni standard». La proporzione esatta entro 2 è 0.9545. Il numero di deviazioni standard che dà esattamente il 95% è 1.96, poiché $2\Phi(1.96) - 1 = 0.95$. Per una stima rapida usa 2. Per gli intervalli di confidenza del Capitolo 9 usa 1.96.
:::

::: check chk:nor-any
1. Le altezze di un grande gruppo seguono una curva normale con media 170 cm e deviazione standard 7 cm. Quale proporzione è più alta di 184 cm? Usa la regola 68-95-99.7.
2. Per lo stesso gruppo, trova la proporzione da 163 cm a 180.5 cm con la tabella.
3. La curva normale con $\sigma = 0.5$ ha il vertice all'altezza $\frac{2}{\sqrt{2\pi}} \approx 0.80$. Spiega perché non è un errore, anche se il vertice è più alto di quello della curva standard.
:::
