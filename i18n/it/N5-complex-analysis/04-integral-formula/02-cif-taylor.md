---
title: Le funzioni olomorfe sono analitiche
source: content/N5-complex-analysis/04-integral-formula/02-cif-taylor.md
source_hash: "68872f76"
translator: agent
reviewed_by: ""
---

Il Capitolo 2 ha mostrato che una serie di potenze è olomorfa nel suo disco di convergenza (@thm:cps-holomorphic). La formula di Cauchy dà il viceversa. Una funzione olomorfa è una serie di potenze vicino a ogni punto, e la serie converge nel disco più grande centrato nel punto che sta nel dominio.

## La serie di Taylor

L'idea è di sviluppare il peso $1/(\zeta - z)$ dell'@eq:cif-formula come serie geometrica in $z - a$. Per $|z - a| < |\zeta - a|$,
$$ \frac{1}{\zeta - z} = \frac{1}{(\zeta - a) - (z - a)} = \frac{1}{\zeta - a} \cdot \frac{1}{1 - \frac{z - a}{\zeta - a}} = \sum_{n = 0}^{\infty} \frac{(z - a)^n}{(\zeta - a)^{n + 1}} . $$ {#eq:cif-geometric}

::: theorem thm:cif-analytic (Le funzioni olomorfe sono analitiche)
Sia $f$ olomorfa su un insieme aperto $U$ e sia $D(a, R) \subseteq U$ con $0 < R \le \infty$. Allora
$$ f(z) = \sum_{n = 0}^{\infty} a_n (z - a)^n \quad \text{per } |z - a| < R, \qquad a_n = \frac{1}{2\pi i} \oint_{C(a, r)} \frac{f(\zeta)}{(\zeta - a)^{n + 1}} \, d\zeta , $$ {#eq:cif-coefficients}
dove $r$ è un raggio qualsiasi con $0 < r < R$. I coefficienti non dipendono da $r$ e $a_n = f^{(n)}(a)/n!$.
:::

::: proof
Fissa $z$ con $|z - a| < R$ e scegli $r$ con $|z - a| < r < R$. Il disco chiuso $\bar D(a, r)$ sta in $U$, quindi vale l'@eq:cif-formula. Per $\zeta$ su $C(a, r)$ poni $q = |z - a|/r < 1$. L'$n$-esimo termine dell'@eq:cif-geometric moltiplicato per $f(\zeta)$ ha modulo al più $M q^n / r$, dove $M$ è il valore massimo di $|f|$ sulla circonferenza. Per il criterio di Weierstrass (@prop:cps-m-test) la serie converge uniformemente in $\zeta$ sulla circonferenza. Quindi si può integrare termine a termine (@prop:cint-uniform-limit):
$$ f(z) = \frac{1}{2\pi i} \oint_{C(a, r)} \sum_{n = 0}^{\infty} \frac{f(\zeta) (z - a)^n}{(\zeta - a)^{n + 1}} \, d\zeta = \sum_{n = 0}^{\infty} a_n(r) (z - a)^n , $$
con $a_n(r)$ l'integrale dell'@eq:cif-coefficients su $C(a, r)$. Quindi su $D(a, r)$ la funzione $f$ è la somma di una serie di potenze, e per la @prop:cps-coefficients i suoi coefficienti sono $a_n(r) = f^{(n)}(a)/n!$. Questo non dipende da $r$, quindi un'unica serie vale per tutti gli $z$ in $D(a, R)$.
:::

::: lean thm:cif-analytic
:::

Questo è il teorema che rende l'analisi complessa diversa dall'analisi reale. Per una funzione reale, l'esistenza della derivata in ogni punto non garantisce l'esistenza della derivata seconda, e anche una funzione con tutte le derivate non è necessariamente la somma della sua serie di Taylor (@ex:ps-flat). Per una funzione complessa, una derivata complessa in ogni punto di un insieme aperto le dà tutte.

::: corollary cor:cif-smooth (Derivate di ogni ordine)
Una funzione olomorfa su un insieme aperto $U$ ha derivate complesse di ogni ordine su $U$, e ciascuna di esse è olomorfa. La sua parte reale e la sua parte immaginaria hanno derivate parziali continue di ogni ordine, e sono armoniche.
:::

::: proof
Vicino a ogni punto $f$ è una serie di potenze, e una serie di potenze ha derivate di ogni ordine nel suo disco (@cor:cps-smooth). Le derivate parziali di $u$ e $v$ si ottengono da $f' = u_x + i v_x = v_y - i u_y$ per il @thm:hol-cauchy-riemann, applicato di nuovo a $f'$, $f''$ e così via. Quindi tutte sono continue, e il @cor:hol-harmonic-parts si applica senza la sua ipotesi aggiuntiva.
:::

::: lean cor:cif-smooth
:::

Quindi le parole olomorfa e analitica designano le stesse funzioni sugli insiemi aperti. Una direzione è il @cor:cps-analytic-holomorphic, l'altra è il @thm:cif-analytic.

## La formula per le derivate

La formula dei coefficienti @eq:cif-coefficients dà $f^{(n)}(a)$ come integrale su una circonferenza centrata in $a$. Lo stesso ragionamento, con lo sviluppo centrato in $z$ al posto di $a$, dà una formula per punti che non sono il centro.

::: theorem thm:cif-derivative-formula (Formula di Cauchy per le derivate)
Sia $f$ olomorfa su un insieme aperto che contiene $\bar D(a, r)$. Allora per ogni $n \ge 0$ e ogni $z$ con $|z - a| < r$,
$$ f^{(n)}(z) = \frac{n!}{2\pi i} \oint_{C(a, r)} \frac{f(\zeta)}{(\zeta - z)^{n + 1}} \, d\zeta . $$ {#eq:cif-derivatives}
:::

::: proof
Sia $F(z)$ il secondo membro dell'@eq:cif-formula. Per $n = 0$ l'enunciato è il @thm:cif-integral-formula. Il rapporto incrementale dell'integrale è
$$ \frac{F(z + h) - F(z)}{h} = \frac{1}{2\pi i} \oint_{C(a, r)} \frac{f(\zeta)}{(\zeta - z - h)(\zeta - z)} \, d\zeta . $$
Per $h \to 0$ la funzione integranda converge uniformemente sulla circonferenza a $f(\zeta)/(\zeta - z)^2$, poiché $|\zeta - z|$ resta almeno $r - |z - a| > 0$. Quindi $f'(z)$ è l'integrale con il quadrato, per la @prop:cint-uniform-limit. Lo stesso passaggio, applicato all'integrale con la potenza $n + 1$, dà la derivata successiva con il fattore $n + 1$, e l'induzione su $n$ completa la dimostrazione.
:::

::: lean thm:cif-derivative-formula
:::

La formula si può leggere in due modi. Calcola le derivate a partire dai valori su una circonferenza, e calcola gli integrali a partire dalle derivate. Per esempio,
$$ \oint_{|\zeta| = 1} \frac{e^{\zeta}}{\zeta^3} \, d\zeta = \frac{2\pi i}{2!} \, \frac{d^2}{d\zeta^2} e^\zeta \Big|_{\zeta = 0} = \pi i , \qquad \oint_{|\zeta| = 2} \frac{\sin \zeta}{(\zeta - 1)^2} \, d\zeta = 2\pi i \cos 1 . $$

## Il raggio della serie di Taylor

Il @thm:cif-analytic dà una stima inferiore per il raggio di convergenza della serie di Taylor centrata in $a$: è almeno il raggio del disco più grande centrato in $a$ contenuto in $U$. Quando $U \neq \mathbb{C}$ questa è la distanza da $a$ al complementare di $U$. Per una funzione intera il raggio è $\infty$, quindi la serie di $e^z$, di $\sin z$ e di ogni polinomio converge su tutto $\mathbb{C}$.

::: example ex:cif-radius (Perché la serie di $1/(1 + x^2)$ si ferma a $1$)
Sulla retta reale $f(x) = 1/(1 + x^2)$ ha derivate di ogni ordine, e nulla nel suo grafico suggerisce un problema in $|x| = 1$. Eppure la sua serie $\sum_n (-1)^n x^{2n}$ centrata in $0$ ha raggio $1$. Nel piano complesso il motivo è evidente. La funzione $1/(1 + z^2)$ è olomorfa su $\mathbb{C} \setminus \{i, -i\}$, e $|\pm i| = 1$. La serie non può convergere in un disco più grande, poiché una serie di potenze è limitata sui dischi chiusi più piccoli, mentre $|f(z)| \to \infty$ per $z \to i$. Attorno a $a = 1.5$ il raggio è $|1.5 - i| = \sqrt{3.25} \approx 1.80$.
:::

La @fig:cif-taylor-disc mostra i due dischi. Lo stesso ragionamento dà il raggio esatto in molti casi: se $f$ è olomorfa su $D(a, R)$ e non è limitata vicino a un punto della circonferenza $C(a, R)$, il raggio della sua serie centrata in $a$ è esattamente $R$.

::: figure fig:cif-taylor-disc {fig=n5-cif-taylor-disc width=0.55}
La funzione $1/(1 + z^2)$ è olomorfa eccetto nei due punti $\pm i$, disegnati come buchi. Il disco più grande centrato in $0$ nella regione ha raggio $1$, e il disco più grande centrato in $1.5$, colorato, ha raggio $\sqrt{3.25} \approx 1.80$. Questi sono i raggi delle due serie di Taylor.
:::

::: check chk:cif-taylor
1. Trova il raggio di convergenza della serie di Taylor di $\frac{1}{z^2 - 3z + 2}$ centrata in $0$, in $3i$ e in $1.5$.
2. Calcola $\oint_{|\zeta| = 1} \frac{\cos \zeta}{\zeta^5} \, d\zeta$.
3. La funzione $|x|^3$ su $\mathbb{R}$ ha due derivate continue. Spiega perché nessuna funzione olomorfa su un disco $D(0, r)$ coincide con questa sull'intervallo $(-r, r)$.
:::
