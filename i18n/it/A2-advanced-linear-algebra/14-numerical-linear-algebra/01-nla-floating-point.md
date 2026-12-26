---
title: Virgola mobile
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/01-nla-floating-point.md
source_hash: "d8b23d8d"
translator: agent
reviewed_by: ""
---

Un computer conserva un numero reale in un numero fisso di cifre binarie. N1 ha descritto il formato `float64` (@def:num-float): un numero è $\pm m \cdot 2^{E - 52}$ con un intero $m$ di 53 cifre binarie, e il valore conservato $\operatorname{fl}(x)$ di un reale $x$ nell'intervallo di rappresentazione è il numero del formato più vicino a esso. Di questo formato ci serve un solo numero.

::: definition def:nla-machine-epsilon (Epsilon di macchina) {lean="none: the rounding model is an assumption about the hardware; the proofs of backward stability are in C3"}
L'**epsilon di macchina** $\varepsilon_{\mathrm{mach}}$ di un formato a virgola mobile è la distanza da 1 al numero in virgola mobile immediatamente più grande. L'unità di arrotondamento è $u = \varepsilon_{\mathrm{mach}} / 2$.
:::

Per `float64` i numeri tra 1 e 2 hanno passo $2^{-52}$, quindi $\varepsilon_{\mathrm{mach}} = 2^{-52} \approx 2.2 \cdot 10^{-16}$ e $u = 2^{-53}$, secondo la @prop:num-rounding. Alcuni testi, tra cui [@trefethenbau1997], usano il nome epsilon di macchina per $u$. La @fig:nla-floating-line mostra un formato giocattolo con tre cifre binarie, dove i salti sono abbastanza grandi da vedersi.

::: figure fig:nla-floating-line {fig=a2-nla-floating-line width=0.95}
I numeri positivi di un formato giocattolo con tre cifre binarie, $(1.d_1 d_2)_2 \cdot 2^e$ per $e = -2, \dots, 2$. In ogni intervallo $[2^e, 2^{e + 1})$ ci sono quattro numeri, e il salto raddoppia da un intervallo al successivo. Il salto dopo 1 è $\varepsilon_{\mathrm{mach}} = 2^{-2}$. Il salto diviso per il numero resta compreso tra $\varepsilon_{\mathrm{mach}} / 2$ e $\varepsilon_{\mathrm{mach}}$.
:::

Lo standard IEEE arrotonda una sola volta il risultato di ogni operazione (@rem:num-ieee). Quindi per numeri reali $x$ e $y$ conservati esattamente, e per ciascuna delle operazioni $\circ = +, -, \times, /$,
$$ \operatorname{fl}(x \circ y) = (x \circ y)(1 + \delta) , \qquad \lvert \delta \rvert \le u , $$ {#eq:nla-model}
purché il risultato resti nell'intervallo di rappresentazione. Tutta l'analisi di questo capitolo usa solo l'@eq:nla-model. Una catena di operazioni moltiplica fattori di questo tipo, e il prossimo lemma li raccoglie.

::: lemma lem:nla-gamma (Prodotto di fattori di arrotondamento)
Sia $\lvert \delta_i \rvert \le u$ per $i = 1, \dots, n$ e $nu < 1$. Allora $\prod_{i = 1}^{n} (1 + \delta_i) = 1 + \theta$ con
$$ \lvert \theta \rvert \le \gamma_n = \frac{nu}{1 - nu} . $$
:::

::: proof
Ogni fattore è positivo, quindi il prodotto sta tra $(1 - u)^n$ e $(1 + u)^n$. Da $e^{-t} \ge 1 - t$ si ricava $e^{t} \le 1/(1 - t)$ per $0 \le t < 1$. Quindi $(1 + u)^n \le e^{nu} \le 1/(1 - nu) = 1 + \gamma_n$. D'altra parte, per la disuguaglianza di Bernoulli, $(1 - u)^n \ge 1 - nu \ge 1 - \gamma_n$. Quindi $\lvert \theta \rvert \le \gamma_n$.
:::

::: lean lem:nla-gamma
:::

Per $n u \le 0.01$ il limite è $\gamma_n \le 1.01 \, nu$. In `float64` ciò vale fino a $n \approx 10^{14}$, quindi $\gamma_n$ è circa $n$ volte $u$.

::: proposition prop:nla-dot (Errore di arrotondamento di un prodotto scalare) {lean="none: the rounding model is an assumption about the hardware; the proofs of backward stability are in C3"}
Siano $x, y \in \mathbb{R}^n$ numeri in virgola mobile e sia $\hat{s}$ il valore di $s = \sum_i x_i y_i$ calcolato da sinistra a destra secondo l'@eq:nla-model. Allora
$$ \hat{s} = \sum_{i = 1}^{n} x_i y_i (1 + \theta_i) , \quad \lvert \theta_i \rvert \le \gamma_n , \qquad \text{quindi} \qquad \lvert \hat{s} - s \rvert \le \gamma_n \sum_{i = 1}^{n} \lvert x_i y_i \rvert . $$ {#eq:nla-dot}
:::

::: proof
Il prodotto $x_i y_i$ viene arrotondato una volta. La somma parziale che lo contiene per la prima volta viene arrotondata al massimo $n - 1$ volte ancora, una volta per ogni addizione successiva. Quindi $x_i y_i$ arriva a $\hat{s}$ moltiplicato per al massimo $n$ fattori $1 + \delta$, e il @lem:nla-gamma dà $\lvert \theta_i \rvert \le \gamma_n$. Il limite su $\lvert \hat{s} - s \rvert$ segue dalla disuguaglianza triangolare.
:::

Leggiamo l'@eq:nla-dot in due modi. Come limite a priori dice che $\hat{s}$ è vicino a $s$ quando i termini non si annullano, cioè quando $\sum \lvert x_i y_i \rvert$ non è molto più grande di $\lvert s \rvert$. Se si annullano, l'errore relativo di $\hat{s}$ può essere grande. La seconda lettura è migliore. Poniamo $\hat{y}_i = y_i (1 + \theta_i)$. Allora $\hat{s} = x^{\mathsf T} \hat{y}$ esattamente: il valore calcolato è il prodotto scalare esatto di $x$ con un vettore $\hat{y}$ che differisce da $y$ di una quantità relativa al massimo $\gamma_n$ in ogni componente. La prossima sezione trasforma questa seconda lettura in una definizione.

I prodotti $Av$ e $AB$ sono fatti di prodotti scalari, quindi lo stesso limite vale per ogni componente. In particolare $\lvert \operatorname{fl}(Av) - Av \rvert \le \gamma_n \lvert A \rvert \lvert v \rvert$, dove $\lvert A \rvert$ è la matrice dei valori assoluti delle componenti e la disuguaglianza vale componente per componente.

::: check chk:nla-floating
1. Il formato `float32` conserva 24 cifre binarie. Trova il suo $\varepsilon_{\mathrm{mach}}$ e $u$.
2. Trova $\gamma_3$ per `float64` con due cifre.
3. In `float64`, prendi $x = (1, 1)$ e $y = (1, -1 + 2^{-52})$. Che cosa dice l'@eq:nla-dot sull'errore relativo di $\hat{s}$?
:::
