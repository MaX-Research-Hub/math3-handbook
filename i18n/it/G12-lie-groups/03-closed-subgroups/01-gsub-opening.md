---
title: Una retta su un toro
source: content/G12-lie-groups/03-closed-subgroups/01-gsub-opening.md
source_hash: "104dcca6"
translator: agent
reviewed_by: ""
---

Sia $T^2 = \mathbb{R}^2/\mathbb{Z}^2$. Questo è un gruppo di Lie rispetto alla somma, e G4 ha incontrato le sue rette (la @prop:sie-dense-line). Per un numero reale $a$ sia
$$ L_a = \{ (t, at) \bmod \mathbb{Z}^2 : t \in \mathbb{R} \} . $$ {#eq:gsub-line}
È l'immagine dell'omomorfismo $t \mapsto (t, at)$ da $\mathbb{R}$ a $T^2$, quindi è un sottogruppo. Ci chiediamo quando $L_a$ ritorna al punto di partenza $(0, 0)$.

**Pendenza $2/3$.** Il punto $(t, 2t/3)$ sta in $\mathbb{Z}^2$ esattamente quando $t$ è un multiplo di $3$. Quindi $L_{2/3}$ è l'immagine di una circonferenza. La retta compie $3$ giri nella prima direzione e $2$ nella seconda, poi si chiude. Sul piano questa è il segmento da $(0, 0)$ a $(3, 2)$, quindi la sua lunghezza è $\sqrt{9 + 4} = \sqrt{13} \approx 3.606$.

**Pendenza $\sqrt 2$.** Ora $(t, \sqrt 2 \, t)$ sta in $\mathbb{Z}^2$ solo per $t = 0$, poiché $\sqrt 2$ non è razionale. La retta non si chiude mai. Agli istanti $t = n$ essa incontra la circonferenza $\{0\} \times \mathbb{R}/\mathbb{Z}$, il lato sinistro del quadrato, all'altezza $n\sqrt 2$ modulo $1$. Scrivi questa altezza come un numero tra $-1/2$ e $1/2$:

| $n$ | $1$ | $2$ | $5$ | $12$ | $29$ | $70$ |
| --- | --- | --- | --- | --- | --- | --- |
| altezza | $0.4142$ | $-0.1716$ | $0.0711$ | $-0.0294$ | $0.0122$ | $-0.0051$ |

::: example ex:gsub-closures (Le chiusure delle due rette)
La retta $L_{2/3}$ è l'immagine di una circonferenza compatta, quindi è chiusa.

La chiusura di $L_{\sqrt 2}$ è tutto $T^2$. La chiusura $\bar L$ di un sottogruppo è un sottogruppo, perché il prodotto e l'inverso sono continui. Le altezze $n\sqrt 2$ modulo $1$ sono tutte diverse, e infiniti punti diversi su una circonferenza si avvicinano arbitrariamente tra loro. Prendine due a distanza minore di $\varepsilon$. La loro differenza è $(0, s) \in L_{\sqrt 2}$ con $0 < |s| < \varepsilon$. I multipli di $(0, s)$ si avvicinano meno di $\varepsilon$ a ogni punto di $\{0\} \times \mathbb{R}/\mathbb{Z}$. Quindi $\bar L$ contiene questa circonferenza. Contiene anche $(t, \sqrt 2 \, t)$ per ogni $t$, e quindi contiene la somma delle due, che è $T^2$.
:::

Costruiamo ora i quozienti. Il gruppo $T^2/L_{2/3}$ è una circonferenza: l'applicazione $(u, v) \mapsto 3v - 2u$ da $T^2$ a $\mathbb{R}/\mathbb{Z}$ è suriettiva e ha nucleo $L_{2/3}$. Invece $T^2/L_{\sqrt 2}$ con la topologia quoziente è inutile come spazio. Un insieme aperto di $T^2$ che è unione di classi laterali di $L_{\sqrt 2}$ è vuoto o è tutto, perché ogni classe laterale è densa. Quindi il quoziente ha infiniti punti e solo due insiemi aperti.

Questo capitolo risponde a due domande su un sottogruppo $H$ di un gruppo di Lie $G$.

1. Quando $H$ è esso stesso un gruppo di Lie, con la struttura liscia che ha come sottoinsieme di $G$?
2. Quando l'insieme $G/H$ delle classi laterali è una varietà su cui $G$ agisce in modo liscio?

La risposta a tutte e due è: esattamente quando $H$ è chiuso. L'algebra $\mathfrak{g}$ non vede la differenza. Le rette $L_{2/3}$ e $L_{\sqrt 2}$ appartengono alle sott/algebre $\mathbb{R}(1, 2/3)$ e $\mathbb{R}(1, \sqrt 2)$ di $\mathbb{R}^2$, e un automorfismo dell'algebra di Lie $\mathbb{R}^2$ manda una nell'altra.

::: check chk:gsub-opening
1. Quante volte la retta di pendenza $3/5$ gira attorno al toro in ogni direzione prima di chiudersi?
2. Quale $n \le 12$ dà il ritorno di $L_{\sqrt 2}$ più vicino al punto di partenza?
3. Il sottogruppo $\{ (t, 0) : t \in \mathbb{Q} \}$ di $T^2$ è chiuso? Qual è la sua chiusura?
:::
