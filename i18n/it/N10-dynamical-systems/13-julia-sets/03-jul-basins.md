---
title: Cicli e bacini
source: content/N10-dynamical-systems/13-julia-sets/03-jul-basins.md
source_hash: "8e59416f"
translator: agent
reviewed_by: ""
---

Un punto periodico di $f$ (@def:orb-periodic-point) è un $z_0$ tale che $f^n(z_0) = z_0$ per qualche $n \ge 1$, e il suo periodo è il più piccolo di questi $n$. La sua orbita $z_0, z_1, \ldots, z_{n-1}$, con $z_j = f^j(z_0)$, è un ciclo di periodo $n$. La regola della catena dà la forma complessa della @prop:orb-cycle-derivative,
$$ \lambda = (f^n)'(z_0) = \prod_{j=0}^{n-1} f'(z_j) = 2^n z_0 z_1 \cdots z_{n-1} , $$ {#eq:jul-multiplier}
e il prodotto è lo stesso per ogni punto del ciclo. Il numero $\lambda$ è il moltiplicatore del ciclo. Il ciclo è attrattivo se $|\lambda| < 1$, superattrattivo se $\lambda = 0$, repulsivo se $|\lambda| > 1$ e indifferente se $|\lambda| = 1$. Per l'@eq:jul-multiplier un ciclo è superattrattivo se e solo se contiene il punto critico $0$.

## Vicino a un ciclo

Le stesse stime della retta (@thm:orb-attracting, @prop:orb-repelling) valgono in $\mathbb{C}$, con un polinomio al posto dello sviluppo di Taylor. Sia $g = f^n$ e $g(z_0) = z_0$. Poiché $g(z) - z_0$ è un polinomio che in $z_0$ si annulla e ha derivata $\lambda$,
$$ g(z) - z_0 = \lambda (z - z_0) + (z - z_0)^2 q(z) $$ {#eq:jul-local}
per un polinomio $q$. Sia $Q$ un maggiorante di $|q|$ sul disco $|z - z_0| \le 1$, e prendi $0 < r \le 1$.

- Se $|\lambda| < 1$, scegli $k$ con $|\lambda| < k < 1$ e $r$ con $|\lambda| + rQ \le k$. Per $|z - z_0| \le r$, l'@eq:jul-local dà $|g(z) - z_0| \le k|z - z_0|$, quindi $g$ manda il disco in se stesso e $g^m(z) \to z_0$ con velocità $k^m$.
- Se $|\lambda| > 1$, scegli $k$ con $1 < k < |\lambda|$ e $r$ con $|\lambda| - rQ \ge k$. Allora $|g(z) - z_0| \ge k|z - z_0|$ per $|z - z_0| \le r$. L'orbita di ogni $z \ne z_0$ del disco con $g$ esce dal disco, poiché a ogni passo la distanza da $z_0$ viene moltiplicata almeno per $k$ finché l'orbita resta nel disco.

Se $|\lambda| = 1$, l'@eq:jul-local non decide niente, e il comportamento dipende da $q$. Il caso più semplice è $c = 1/4$, con il punto fisso $\frac12$ di moltiplicatore $1$. Sulla retta reale, $y = \frac12 - x$ soddisfa $y \mapsto y - y^2$. Quindi l'orbita di $0$ sale verso $\frac12$, ma lentamente. Il pacchetto Go dà $n(\frac12 - f^n(0)) = 0.6945$, $0.9396$, $0.9914$ e $0.9989$ per $n = 10, 100, 10^3, 10^4$, quindi la distanza diminuisce come $1/n$, non come $k^n$. Per $c = -3/4$ il punto fisso $-\frac12$ ha moltiplicatore $-1$. Con $z = -\frac12 + y$ l'applicazione è $y \mapsto -y + y^2$, e due passi danno $y \mapsto y - 2y^3 + y^4$. Quindi l'orbita di $0$ salta da una parte all'altra e si avvicina ancora più lentamente. Il pacchetto Go dà $\sqrt{2n}\,|f^n(0) + \frac12| = 1.0052$, $1.0028$ e $1.0010$ per $n = 10^3, 10^4, 10^5$. Il @pit:jul-slow torna su questi due avvicinamenti lenti.

Il bacino di attrazione di un ciclo attrattivo è l'insieme degli $z$ la cui orbita tende al ciclo, cioè tale che $\min_j |f^m(z) - z_j| \to 0$ per $m \to \infty$.

Il bacino di un ciclo è aperto. Se $f^m(z)$ sta nel disco aperto di raggio $r$ e centro $z_j$ in cui $f^n$ contrae, allora ci sta anche $f^m(w)$ per ogni $w$ vicino a $z$, poiché $f^m$ è continua. Le orbite nel bacino sono limitate, quindi il bacino, che è aperto, è contenuto in $K_c$ e anche in $\operatorname{int} K_c$. In particolare un ciclo attrattivo non incontra mai $J_c$.

Anche il punto $\infty$ attira. Per il @thm:jul-escape l'orbita di ogni punto fuori da $K_c$ tende a $\infty$, quindi il bacino dell'infinito è
$$ A(\infty) = \{ z : f^n(z) \to \infty \} = \mathbb{C} \setminus K_c . $$
È aperto e contiene tutti i punti fuori da $D_R$. Un insieme e il suo complementare hanno lo stesso bordo, quindi
$$ J_c = \partial K_c = \partial A(\infty) . $$ {#eq:jul-boundary}
Per $c = 0$ il bacino del punto fisso superattrattivo $0$ è il disco unitario aperto, $A(\infty)$ è l'insieme $|z| > 1$, e il loro bordo comune è la circonferenza $J_0$. In generale $J_c$ separa le orbite che fuggono dalle orbite limitate. Ogni punto di $J_c$ è limite di punti che fuggono e di punti con orbita limitata.

## La basilica e il coniglio

Per $c = -1$ l'orbita critica è $0, -1, 0, -1, \ldots$, un ciclo di periodo $2$ con $\lambda = 4 \cdot 0 \cdot (-1) = 0$. È superattrattivo. I punti fissi risolvono $z^2 - z - 1 = 0$. Sono $(1 \mp \sqrt5)/2$, con moltiplicatori $1 \mp \sqrt5$, di moduli $1.2361$ e $3.2361$, quindi tutti e due respingono. La @fig:jul-basilica mostra l'insieme di Julia pieno, chiamato basilica. Il suo interno è una catena di regioni aperte, e le orbite in ogni regione tendono al ciclo.

::: figure fig:jul-basilica {fig=n10-jul-basilica panels=1 width=0.9}
La basilica $K_{-1}$, l'interno della curva $|f^{40}(z)| = 2$. Punti pieni: il ciclo superattrattivo $0 \to -1 \to 0$. Cerchietti vuoti: i punti fissi repulsivi $(1 \mp \sqrt5)/2$, che appartengono a $J_{-1}$.
:::

Per il periodo $3$ chiediamo che $f^3(0) = 0$. L'orbita di $0$ è $c$, $c^2 + c$, $(c^2 + c)^2 + c$, e
$$ (c^2 + c)^2 + c = c\,(c^3 + 2c^2 + c + 1) . $$
La radice $c = 0$ dà un punto fisso. Il polinomio di terzo grado ha una radice reale e due radici complesse coniugate. Il pacchetto Go le trova con il metodo di Newton: $c = -0.1226 \pm 0.7449 i$ e $c = -1.7549$. I primi due valori danno i conigli, e il terzo l'aeroplano, che ritroveremo sulla retta reale nella @sec:jul-mandelbrot.

La @fig:jul-rabbit mostra il coniglio con $\operatorname{Im} c > 0$. Il ciclo $0 \to c \to c^2 + c \to 0$ è superattrattivo, e tre regioni aperte, la testa e due orecchie, si incontrano nel punto fisso
$$ \alpha = \tfrac12 - \sqrt{\tfrac14 - c} = -0.276338 + 0.479728 i . $$
Il suo moltiplicatore $2\alpha$ ha modulo $1.107251$, quindi $\alpha$ respinge, e il suo argomento è $0.333176$ di giro. Vicino ad $\alpha$ l'applicazione ruota di circa un terzo di giro e dilata un poco, e porta ognuna delle tre regioni nella successiva. L'altro punto fisso $\beta = \frac12 + \sqrt{\frac14 - c}$ ha un moltiplicatore di modulo $2.727033$.

::: figure fig:jul-rabbit {fig=n10-jul-rabbit panels=1 width=0.9}
Il coniglio di Douady, $K_c$ per $c = -0.1226 + 0.7449 i$, dove $f^3(0) = 0$. Punti pieni: il ciclo superattrattivo. Cerchietti vuoti: i punti fissi repulsivi $\alpha$, dove le tre parti si incontrano, e $\beta$, sulla punta a destra. L'orbita di $0.2 - 0.1 i$ gira e si avvicina al ciclo.
:::

Nelle due figure il punto critico appartiene al ciclo attrattivo. Se $c$ si sposta di poco, il ciclo sopravvive ma non è più superattrattivo. Per $c = -11/10$ i punti di periodo $2$ sono le radici di $z^2 + z + c + 1 = z^2 + z - \frac1{10}$, come mostra la @sec:jul-mandelbrot. Il loro prodotto è $-\frac1{10}$, quindi il moltiplicatore è $4 \cdot (-\frac1{10}) = -\frac25$. Il ciclo attira, e non contiene più $0$, ma l'orbita di $0$ tende lo stesso al ciclo. Non è un caso.

::: remark rem:jul-one-cycle (Fatou)
Se $f_c$ ha un ciclo attrattivo, allora l'orbita di $0$ tende a questo ciclo. Quindi $f_c$ ha al più un ciclo attrattivo, poiché l'orbita di $0$ non può tendere a due cicli diversi. Fatou dimostrò questo risultato, e l'ultima sezione del capitolo riporta la sua dimostrazione [@fatou1919]. È la forma complessa del @cor:logi-one-cycle, ma la sua dimostrazione usa l'analisi complessa al posto della derivata schwarziana.
:::

L'orbita di un punto decide il destino di tutti. Se $f^n(0) \to \infty$, allora $f_c$ non ha cicli attrattivi. Se l'orbita di $0$ tende a un ciclo, allora quel ciclo è l'unico ciclo attrattivo. Per $c = -1$ si può vedere anche direttamente: l'orbita di $0.3 + 0.3i$ nella basilica si avvicina al ciclo $0, -1$, e il programma della @fig:jul-basilica lo verifica.

::: check chk:jul-basins
1. Trova il moltiplicatore del punto fisso $0$ di $z \mapsto z^2$ e del ciclo $0, -1$ per $c = -1$.
2. Dimostra che i punti fissi di $f_c$ hanno moltiplicatori $\lambda_1, \lambda_2$ con $\lambda_1 + \lambda_2 = 2$.
3. Perché un punto fisso repulsivo non appartiene mai al bacino di un ciclo attrattivo?
:::
