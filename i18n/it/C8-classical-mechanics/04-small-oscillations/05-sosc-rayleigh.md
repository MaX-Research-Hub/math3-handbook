---
title: Il principio di Rayleigh
source: content/C8-classical-mechanics/04-small-oscillations/05-sosc-rayleigh.md
source_hash: "41557d65"
translator: agent
reviewed_by: ""
---

Come cambiano le pulsazioni di un ponte quando una trave viene irrigidita, o quando si fissa un punto? Le pulsazioni sono valori estremi di una funzione, e questo dà la risposta.

## Le pulsazioni come valori estremi

Per una colonna $x \ne 0$ sia
$$ R(x) = \frac{U_2(x)}{T_2(x)} = \frac{x \cdot U_0x}{x \cdot T_0x} . $$ {#eq:sosc-quotient}
Per $T_0 = I$ questo è il [[rayleigh-quotient|rapporto di Rayleigh]] di A1. Se $s$ è la forma di un modo, allora $R(s) = \lambda = \nu^2$. Il gradiente è
$$ \nabla R(x) = \frac{2}{x \cdot T_0x}\bigl( U_0x - R(x)\,T_0x \bigr) . $$ {#eq:sosc-stationary}
Quindi $R$ è stazionario in $x$ esattamente quando $x$ risolve $U_0x = \lambda T_0x$ con $\lambda = R(x)$. Questo è il principio di Rayleigh: le forme dei modi sono i punti stazionari di $R$.

::: proposition prop:sosc-minmax (I quadrati delle pulsazioni come valori min-max)
Siano $\lambda_1 \le \dots \le \lambda_n$ e $s_1, \dots, s_n$ come nel @thm:sosc-normal-modes. Per $k = 1, \dots, n$,
$$ \lambda_k = \min_{\dim S = k}\ \max_{x \in S, \, x \ne 0} R(x) = \max_{\dim S = n - k + 1}\ \min_{x \in S, \, x \ne 0} R(x) , $$ {#eq:sosc-minmax}
dove $S$ varia tra i sottospazi di $\mathbb{R}^n$ della data dimensione. In particolare $\lambda_1 = \min R$ e $\lambda_n = \max R$.
:::

::: proof
Per $x = \sum_i y_is_i$ si ha $R(x) = \sum_i\lambda_iy_i^2 \big/ \sum_iy_i^2$ per l'@eq:sosc-diagonal, una media dei $\lambda_i$ con pesi $y_i^2$. Sia $S_k$ lo spazio generato da $s_1, \dots, s_k$, e sia $S_k'$ lo spazio generato da $s_k, \dots, s_n$. Su $S_k$ il valore massimo di $R$ è $\lambda_k$, e su $S_k'$ il valore minimo è $\lambda_k$.

Sia $\dim S = k$. Allora $\dim S + \dim S_k' = n + 1$, quindi $S$ e $S_k'$ hanno un vettore comune $x \ne 0$. Per questo vettore $R(x) \ge \lambda_k$. Quindi il massimo di $R$ su $S$ è almeno $\lambda_k$, con uguaglianza per $S = S_k$. Per la seconda formula, sia $\dim S = n - k + 1$. Allora $S$ e $S_k$ hanno un vettore comune $x \ne 0$, e $R(x) \le \lambda_k$. Quindi il minimo su $S$ è al più $\lambda_k$, con uguaglianza per $S = S_k'$.
:::

::: lean prop:sosc-minmax
:::

Per $T_0 = I$ l'ultima frase è il @thm:rayleigh, e l'@eq:sosc-minmax è la forma reale del teorema di Courant e Fischer (@thm:man-courant-fischer).

Una forma di prova $x$ dà una stima: $\lambda_1 \le R(x)$. La stima è buona anche se la forma è approssimata: in $x = s_1$ il gradiente è $0$, quindi un errore di grandezza $\varepsilon$ nella forma cambia $R$ solo di un multiplo di $\varepsilon^2$.

::: example ex:sosc-trial (La pulsazione più bassa della catena da una sola prova)
Per la catena di cinque masse con $k = m = 1$ prendi la parabola $x_i = i(6 - i)$, cioè $x = (5, 8, 9, 8, 5)$. Le differenze tra masse vicine, con le pareti a $0$, sono $5, 3, 1, -1, -3, -5$. Quindi $R(x) = \frac{70}{259}$, la somma dei quadrati delle differenze divisa per la somma dei quadrati degli elementi, e $\sqrt{R(x)} = 0.519875$. Il valore esatto è $\nu_1 = 0.517638$, meno di mezzo percento in meno.
:::

## Sistemi più rigidi e più pesanti

::: proposition prop:sosc-stiffer (Sistemi più rigidi e più pesanti)
Siano $\lambda_k$ gli autovalori per $(T_0, U_0)$.

1. Se $U_0' - U_0$ è semidefinita positiva, allora gli autovalori $\lambda_k'$ per $(T_0, U_0')$ soddisfano $\lambda_k' \ge \lambda_k$ per ogni $k$.
2. Se $T_0' - T_0$ e $U_0$ sono semidefinite positive, allora gli autovalori $\lambda_k'$ per $(T_0', U_0)$ soddisfano $\lambda_k' \le \lambda_k$ per ogni $k$.
:::

::: lean prop:sosc-stiffer
:::

Quindi una maggiore rigidità non abbassa mai una pulsazione, e una maggiore massa non la alza mai. La dimostrazione è l'@exr:sosc-stiffer. Nella parte 2 la condizione su $U_0$ è necessaria: se $U_0$ è definita negativa, i $\lambda_k$ sono negativi, e una maggiore massa può avvicinarli a $0$, cioè alzarli.

## Un vincolo

Ora blocca un punto del sistema, oppure unisci due punti con un'asta. Un vincolo olonomo che passa per $p$ ha la parte del primo ordine $c \cdot q = 0$ con una colonna $c \ne 0$. Il sistema vincolato è di nuovo un sistema naturale, su una varietà con una dimensione in meno. Le sue parti quadratiche in $p$ sono le forme $T_2$ e $U_2$, ristrette all'iperpiano $H = \{ q : c \cdot q = 0 \}$. Per $U$ si usa che $p$ è un punto critico: allora i termini del secondo ordine del vincolo non contano.

::: proposition prop:sosc-interlace (Un vincolo)
Sia $n \ge 2$, e siano $\lambda_1' \le \dots \le \lambda_{n-1}'$ gli autovalori per le restrizioni di $T_2$ e $U_2$ a un iperpiano $H$. Allora
$$ \lambda_1 \le \lambda_1' \le \lambda_2 \le \lambda_2' \le \dots \le \lambda_{n-1}' \le \lambda_n . $$ {#eq:sosc-interlace}
Ogni forma $s_k$ che appartiene a $H$ è anche la forma di un modo del sistema vincolato, con lo stesso $\lambda_k$.
:::

::: lean prop:sosc-interlace
:::

Lo dimostri nell'@exr:sosc-interlace usando la @prop:sosc-minmax. Le nuove pulsazioni stanno tra le vecchie, ma non sempre strettamente. Se $\lambda_k = \lambda_{k+1}$ è un autovalore ripetuto, allora $\lambda_k' = \lambda_k$ per ogni vincolo. E se un modo soddisfa già il vincolo, allora il vincolo non lo cambia.

::: example ex:sosc-interlace (Bloccare una massa di una catena)
Prendi la catena di cinque masse con $k/m = 1$ e blocca la prima massa. Resta una catena di quattro masse con estremità fisse, con le pulsazioni $0.618034$, $1.175571$, $1.618034$ e $1.902113$. Separano i cinque numeri dell'@ex:sosc-chain-five.

Ora invece blocca la massa centrale. Restano due catene di due masse, ognuna con le pulsazioni $1$ e $\sqrt3$. Quindi le quattro pulsazioni sono $1, 1, \sqrt3, \sqrt3$. I modi $2$ e $4$ della catena completa hanno la massa centrale ferma, quindi soddisfano il vincolo e restano. La @fig:sosc-interlace mostra tutti e due i casi.
:::

::: figure fig:sosc-interlace {fig=c8-sosc-interlace width=0.95}
Le pulsazioni della catena di cinque masse (riga centrale), con la prima massa bloccata (riga superiore) e con la massa centrale bloccata (riga inferiore). Un punto cerchiato rappresenta due pulsazioni uguali. Le linee tratteggiate indicano le pulsazioni della catena completa.
:::

::: check chk:sosc-rayleigh
1. Usa la forma di prova $(1, 1)$ per il pendolo doppio. Quale limite per $\nu_1$ ottieni?
2. Una catena con estremità fisse riceve una molla in più tra due delle sue masse. Che cosa succede alle sue pulsazioni?
3. Blocca la prima massa della molecola nell'@ex:sosc-co2. Quali dei numeri $0, 1, \frac{11}{3}$ possono restare?
:::
