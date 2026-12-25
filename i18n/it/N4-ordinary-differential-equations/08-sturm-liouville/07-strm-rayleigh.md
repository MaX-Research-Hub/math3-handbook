---
title: Il quoziente di Rayleigh
source: content/N4-ordinary-differential-equations/08-sturm-liouville/07-strm-rayleigh.md
source_hash: "05805493"
translator: agent
reviewed_by: ""
---

Per una matrice simmetrica il più piccolo autovalore è il minimo del quoziente di Rayleigh, per il @thm:rayleigh. Rayleigh usò la stessa idea per le corde e le lastre nel suo libro sul suono. Una congettura sulla forma del modo fondamentale dà una maggiorazione della sua frequenza, e una buona congettura dà una buona maggiorazione. Questa sezione dimostra il principio per i problemi di Sturm-Liouville e lo usa per confrontare problemi con coefficienti diversi.

## Il quoziente

Per condizioni di Dirichlet $y(a) = y(b) = 0$ chiamiamo una funzione ammissibile quando è continua su $[a, b]$, a tratti di classe $C^1$, non identicamente nulla, e si annulla in $a$ e in $b$. Il suo quoziente di Rayleigh è
$$ R[y] = \frac{\displaystyle \int_a^b \big( p \, y'^2 + q \, y^2 \big) \, dt}{\displaystyle \int_a^b w \, y^2 \, dt} . $$ {#eq:strm-rayleigh}
Per un'autofunzione $\varphi$ con autovalore $\lambda$, l'integrazione per parti dà $\int (p \varphi'^2 + q \varphi^2) \, dt = \int \varphi \, L \varphi \, dt = \lambda \int w \varphi^2 \, dt$, poiché il termine di bordo $p \varphi' \varphi$ si annulla a entrambi gli estremi. Quindi $R[\varphi] = \lambda$. Il numeratore è l'energia della corda con forma $y$, e il denominatore è la sua energia cinetica nel modo, a meno del fattore $\omega^2$. A una funzione ammissibile $y$ non si chiede la derivata seconda: la tenda della @fig:strm-expansion è ammissibile.

::: theorem thm:strm-rayleigh (Principio di Rayleigh)
Consideriamo un problema regolare di Sturm-Liouville.

1. Con condizioni di Dirichlet, $R[y] \ge \lambda_1$ per ogni $y$ ammissibile, con uguaglianza esattamente per i multipli della prima autofunzione $\varphi_1$.
2. Per condizioni qualsiasi @eq:strm-conditions, sia $y \ne 0$ una funzione di classe $C^2$ che soddisfa le condizioni e tale che $\langle y, \varphi_j \rangle_w = 0$ per $j < k$. Allora $\int_a^b y \, L y \, dt \ge \lambda_k \| y \|_w^2$, con uguaglianza esattamente per i multipli di $\varphi_k$.
:::

::: proof
Parte 1. Per il @thm:strm-oscillation, $\varphi_1$ non ha zeri in $(a, b)$, e possiamo supporre che lì $\varphi_1 > 0$. I suoi zeri in $a$ e $b$ sono semplici, quindi per una $y$ ammissibile il rapporto $v = y / \varphi_1$ è limitato vicino agli estremi ed è continuo e a tratti $C^1$ su $(a, b)$. Con $y = \varphi_1 v$ si ha $p y'^2 = p \varphi_1'^2 v^2 + 2 p \varphi_1 \varphi_1' v v' + p \varphi_1^2 v'^2$, e l'equazione $(p \varphi_1')' = (q - \lambda_1 w) \varphi_1$ dà
$$ \big( p \varphi_1 \varphi_1' v^2 \big)' = (q - \lambda_1 w) \, y^2 + p \varphi_1'^2 v^2 + 2 p \varphi_1 \varphi_1' v v' . $$
Insieme,
$$ p y'^2 + q y^2 = \lambda_1 w y^2 + p \varphi_1^2 v'^2 + \big( p \varphi_1 \varphi_1' v^2 \big)' . $$
Integriamo su $[a + \delta, b - \delta]$. L'ultimo termine dà valori nei due estremi, che tendono a $0$ per $\delta \to 0$, poiché lì $\varphi_1 \to 0$ mentre $v$ e $\varphi_1'$ restano limitati. Negli spigoli di $y$ la funzione $v$ è continua, quindi i contributi dei tratti si annullano. Dunque
$$ \int_a^b \big( p y'^2 + q y^2 \big) \, dt = \lambda_1 \int_a^b w y^2 \, dt + \int_a^b p \, \varphi_1^2 \, v'^2 \, dt \ge \lambda_1 \int_a^b w y^2 \, dt , $$
con uguaglianza esattamente quando $v' = 0$ su ogni tratto, cioè quando $y$ è un multiplo di $\varphi_1$.

Parte 2. Sia $c_j = \langle y, \varphi_j \rangle_w$, e sia $d_j = \langle L y / w, \varphi_j \rangle_w = \int \varphi_j \, L y \, dt$. Per la @prop:strm-lagrange, $d_j = \int y \, L \varphi_j \, dt = \lambda_j c_j$. L'identità di Parseval del @thm:strm-expansion, applicata a $y + L y / w$ e $y - L y / w$ e sottratta, dà
$$ \int_a^b y \, L y \, dt = \langle y, L y / w \rangle_w = \sum_j c_j d_j = \sum_{j \ge k} \lambda_j c_j^2 \ge \lambda_k \sum_{j \ge k} c_j^2 = \lambda_k \| y \|_w^2 . $$
L'uguaglianza vale esattamente quando $c_j = 0$ per tutti i $j$ con $\lambda_j > \lambda_k$, cioè quando $y = c_k \varphi_k$.
:::

Per condizioni diverse da quelle di Dirichlet il termine di bordo dell'integrazione per parti non si annulla. Con $p(a) y'(a) = \cot\alpha \, y(a)$ e $p(b) y'(b) = \cot\beta \, y(b)$ si ottiene
$$ \int_a^b y \, L y \, dt = \int_a^b \big( p y'^2 + q y^2 \big) \, dt + \cot\alpha \, y(a)^2 - \cot\beta \, y(b)^2 , $$
dove un termine va omesso quando $\alpha = 0$ o $\beta = \pi$. Le condizioni di Neumann non danno alcun termine di bordo. La parte 2 del teorema è enunciata con questo membro di sinistra, quindi per tali condizioni il numeratore del quoziente contiene i due termini di bordo.

## Maggiorazioni da funzioni di prova

La parte 1 trasforma ogni funzione ammissibile in una maggiorazione di $\lambda_1$. Per la corda dell'@ex:strm-euler, con $\lambda_1 = 20.7923$, la forma $\sin \pi t$ della corda uniforme dà $R[\sin \pi t] = 21.2242$, e la parabola $t (1 - t)$ dà
$$ R[t (1 - t)] = \frac{\int_0^1 (1 - 2t)^2 \, dt}{\int_0^1 t^2 (1 - t)^2 (1 + t)^{-2} \, dt} = \frac{1/3}{0.015567} = 21.4126 . $$
La densità è maggiore all'estremo sinistro, quindi il modo fondamentale ha il massimo a sinistra del centro, in $t = 0.45$. La @fig:strm-rayleigh mostra il quoziente della famiglia $y_c = t (1 - t)(1 + c t)$, che può spostare il suo massimo. Il suo minimo è $20.976$ per $c = -0.35$, entro lo $0.9$ per cento da $\lambda_1$. L'errore sull'autovalore è molto minore dell'errore sulla forma. Vicino a $\varphi_1$, il quoziente cambia solo con il quadrato della variazione della funzione, come per una matrice simmetrica.

::: figure fig:strm-rayleigh {fig=n4-strm-rayleigh width=1.0}
Il quoziente di Rayleigh $R[y_c]$ di $y_c = t(1 - t)(1 + ct)$ per la corda $-y'' = \lambda y / (1 + t)^2$ con $y(0) = y(1) = 0$, per $-0.84 \le c \le 0.66$ (linea continua), e il primo autovalore $\lambda_1 = 20.792$ (linea tratteggiata). Ogni valore sta sopra $\lambda_1$. Il minimo $20.976$ per $c = -0.35$ lo supera di meno dell'1 per cento, e $R[y_0] = 21.413$.
:::

Una minorazione richiede un altro ragionamento. Qui $w \le 1$, quindi $R[y] \ge \int y'^2 / \int y^2 \ge \pi^2$ per ogni $y$ ammissibile, per la parte 1 relativa alla corda uniforme $-y'' = \lambda y$ su $[0, 1]$. Perciò $9.87 \le \lambda_1 \le 20.98$. Allo stesso modo $w \ge \frac14$ dà $\lambda_1 \le 4 \pi^2$.

## Confronto tra autovalori

Le stime appena trovate sono un caso di una regola generale. Se i coefficienti di due problemi con condizioni di Dirichlet su $[a, b]$ soddisfano $p \le \tilde p$, $q \le \tilde q$ e $w \ge \tilde w$, allora $R[y] \le \tilde R[y]$ per ogni $y$ ammissibile, e la parte 1 dà $\lambda_1 \le \tilde\lambda_1$. Quindi una corda più rigida, una forza di richiamo più intensa o una corda più leggera ha un suono fondamentale più acuto. La regola vale per tutti gli autovalori, per il principio min-max di Courant [@courant1920]:
$$ \lambda_k = \min_{E} \ \max \big\{ R[y] : y \in E , \ y \ne 0 \big\} , $$ {#eq:strm-minmax}
dove $E$ varia tra i sottospazi di dimensione $k$ dello spazio delle funzioni continue, a tratti $C^1$, che si annullano in $a$ e in $b$. Questa è la forma dell'@exr:sym-courant-fischer per gli operatori, e non chiede di conoscere le autofunzioni. Con essa, $\lambda_k \le \tilde\lambda_k$ per ogni $k$, e le stime $k^2 \pi^2 \le \lambda_k \le 4 k^2 \pi^2$ per la corda dell'@ex:strm-euler seguono da $\frac14 \le w \le 1$. N7 dimostra l'@eq:strm-minmax per operatori autoaggiunti con inverso compatto, e N9 lo usa per gli autovalori del laplaciano.

::: check chk:strm-rayleigh
1. Calcola $R[\sin \pi t]$ per $-y'' = \lambda y$ su $[0, 1]$ con condizioni di Dirichlet.
2. Perché la funzione a tenda $\min(t, 1 - t)$ è ammissibile e qual è il suo quoziente di Rayleigh per $-y'' = \lambda y$?
3. Una corda ha densità $1 \le w \le 2$ su $[0, 1]$. Dai una stima di $\lambda_1$ dall'alto e dal basso.
:::
