---
title: "Asintoti obliqui"
source: content/S17-functions-and-graphs/11-rational-functions/04-rfn-slant.md
source_hash: "0e826ab1"
translator: agent
reviewed_by: ""
---

Quando il numeratore ha grado superiore a quello del denominatore, il grafico esce da ogni striscia orizzontale. Se il grado è superiore esattamente di 1, il grafico si avvicina comunque a una retta, ma questa retta è obliqua. Ne abbiamo già incontrato uno nel Capitolo 7: il grafico di $\frac{x^2 + 1}{x - 1}$ si avvicina alla retta $y = x + 1$ (@fig:pdiv-fraction-graphs).

## La definizione

::: definition def:rfn-slant (Asintoto obliquo)
Sia $f$ una funzione definita in ogni $x > r$, per un certo numero $r$, e siano $m \ne 0$ e $c$ due numeri. La retta $y = mx + c$ è un asintoto obliquo del grafico di $f$ all'estremo destro quando per ogni numero $\varepsilon > 0$ esiste un numero $M$ tale che
$$ |f(x) - (mx + c)| < \varepsilon \quad \text{per ogni } x > M. $$
All'estremo sinistro la definizione è la stessa, con $x < -M$.
:::

Un **asintoto obliquo** è la stessa idea di un asintoto orizzontale, con una retta di pendenza $m \ne 0$ al posto di una retta orizzontale. La distanza si misura in verticale, dal punto $(x, f(x))$ al punto $(x, mx + c)$ della retta, non perpendicolarmente alla retta.

::: theorem thm:rfn-slant (Asintoti obliqui dalla divisione tra polinomi)
Sia $f(x) = \frac{p(x)}{q(x)}$, dove il grado di $p$ è di uno superiore al grado di $q$. Sia $mx + c$ il quoziente e $r$ il resto della divisione di $p$ per $q$. Allora $m \ne 0$, e la retta $y = mx + c$ è un asintoto obliquo del grafico di $f$ a entrambi gli estremi. La pendenza $m$ è il quoziente dei coefficienti direttori di $p$ e $q$.
:::

::: proof
Per la @prop:pdiv-quotient-degree il quoziente ha grado 1 e coefficiente direttore $m = \frac ab$, dove $a$ e $b$ sono i coefficienti direttori di $p$ e $q$. Quindi $m \ne 0$. Per la @prop:pdiv-fraction,
$$ f(x) - (mx + c) = \frac{r(x)}{q(x)}, $$
e $\frac rq$ è una frazione propria. Per la @prop:pdiv-proper-small esistono numeri positivi $C$ e $M_0$ tali che $\left|\frac{r(x)}{q(x)}\right| \le \frac{C}{|x|}$ per $|x| \ge M_0$. Dato $\varepsilon > 0$, come $M$ va bene il più grande tra $M_0$ e $\frac{C}{\varepsilon}$, a entrambi gli estremi.
:::

Come per gli asintoti orizzontali, il segno della differenza $\frac{r(x)}{q(x)}$ ci dice da quale parte della retta si trova il grafico, e le radici di $r$ ci dicono dove il grafico interseca la retta. La dimostrazione della @prop:rfn-side vale senza modifiche.

::: example ex:rfn-slant-find (Asintoti con la divisione tra polinomi)
Sia $f(x) = \frac{x^2 + 1}{x - 1}$. La divisione dà $x^2 + 1 = (x - 1)(x + 1) + 2$, quindi
$$ f(x) = x + 1 + \frac{2}{x - 1}. $$
La retta $x = 1$ è un asintoto verticale, poiché il numeratore vale 2 per $x = 1$. La retta $y = x + 1$ è un asintoto obliquo. Il termine $\frac{2}{x - 1}$ è positivo per $x > 1$ e negativo per $x < 1$, quindi il grafico sta sopra la retta obliqua a destra di 1 e sotto a sinistra. Non incontra mai la retta, poiché il resto 2 non è mai nullo (@fig:rfn-slant).
:::

::: figure fig:rfn-slant {fig=s17-rfn-slant width=1}
(a) Il grafico di $y = \frac{x^2 + 1}{x - 1}$ con i suoi asintoti $x = 1$ e $y = x + 1$, tratteggiati. (b) Il grafico di $y = x + \frac1x$ con i suoi asintoti $x = 0$ e $y = x$. Il suo punto più basso sul ramo destro è $(1, 2)$, e il suo punto più alto sul ramo sinistro è $(-1, -2)$.
:::

## Un estremo trovato esattamente

Nel Capitolo 10 le radici doppie ci hanno dato i massimi e i minimi dei grafici dei polinomi (@prop:pgr-level-touch). La stessa idea vale per le funzioni razionali.

::: example ex:rfn-x-plus (La somma di un numero e il suo reciproco)
Sia $f(x) = x + \frac1x$ per $x \ne 0$. È una funzione dispari, ha l'asintoto verticale $x = 0$ e per il @thm:rfn-slant ha l'asintoto obliquo $y = x$, poiché $f(x) = \frac{x^2 + 1}{x}$. Per $x > 0$,
$$ f(x) - 2 = \frac{x^2 - 2x + 1}{x} = \frac{(x - 1)^2}{x} \ge 0, $$
con uguaglianza solo per $x = 1$. Quindi $(1, 2)$ è il punto più basso del ramo destro. Poiché $f$ è dispari, $(-1, -2)$ è il punto più alto del ramo sinistro. La somma di un numero positivo e del suo reciproco è sempre almeno 2. L'@exr:rfn-x-plus-a usa la stessa idea per trovare la recinzione rettangolare più corta.
:::

## Una sola retta per estremo

Una funzione non può avvicinarsi a due rette diverse allo stesso estremo. Quindi per ciascun estremo, un grafico ha al più un asintoto orizzontale o obliquo.

::: proposition prop:rfn-unique-line (La retta asintoto è unica)
Se le rette $y = m_1 x + c_1$ e $y = m_2 x + c_2$ sono entrambe asintoti del grafico di $f$ all'estremo destro, dove $m_1$ e $m_2$ possono anche valere 0, allora $m_1 = m_2$ e $c_1 = c_2$. Lo stesso vale all'estremo sinistro.
:::

::: proof
Sia $\varepsilon > 0$. Per $x$ maggiore di entrambi i numeri $M$ delle definizioni, si ha $|f(x) - (m_1 x + c_1)| < \varepsilon$ e $|f(x) - (m_2 x + c_2)| < \varepsilon$, quindi
$$ |(m_1 - m_2)x + (c_1 - c_2)| < 2\varepsilon. $$
Supponiamo che $m_1 \ne m_2$. Allora il membro di sinistra è il valore assoluto di una funzione lineare con pendenza non nulla, e supera 1 per tutti gli $x$ sufficientemente grandi. Questo è falso per $\varepsilon = \frac12$. Quindi $m_1 = m_2$, e allora $|c_1 - c_2| < 2\varepsilon$ per ogni $\varepsilon > 0$. Un numero il cui valore assoluto è minore di ogni numero positivo è 0, quindi $c_1 = c_2$.
:::

Per $m \ge n + 2$ nessuna retta non verticale è un asintoto: il quoziente $s$ ha grado $m - n \ge 2$, e il grafico si avvicina alla curva $y = s(x)$. Per esempio, $\frac{x^3 + 1}{x} = x^2 + \frac1x$, e il suo grafico si avvicina alla parabola $y = x^2$.

::: pitfall pit:rfn-leading-only (I termini di grado massimo danno solo la pendenza)
Per $x$ grande, $\frac{x^2 + 1}{x - 1}$ è vicino a $\frac{x^2}{x} = x$ nel senso che il loro quoziente è vicino a 1. Ma la differenza tra $\frac{x^2 + 1}{x - 1}$ e $x$ tende a 1, non a 0. L'asintoto obliquo è $y = x + 1$, non $y = x$. I termini di grado massimo danno la pendenza; il termine noto della retta richiede la divisione completa.
:::

::: check chk:rfn-slant
1. Trova l'asintoto obliquo di $\frac{x^2 - 3x + 1}{x - 2}$, di $\frac{2x^3 + x}{x^2 - 1}$ e di $\frac{x^3 + 1}{x^2 + x + 1}$.
2. Il grafico di $\frac{x^2 - 3x + 1}{x - 2}$ sta sopra o sotto il suo asintoto obliquo per $x$ grande e positivo? Per $x$ negativo e grande in valore assoluto?
3. Spiega perché il grafico di una funzione razionale non può avere un asintoto orizzontale e un asintoto obliquo allo stesso estremo.
:::
