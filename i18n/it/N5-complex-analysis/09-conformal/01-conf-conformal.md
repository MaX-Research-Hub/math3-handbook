---
title: Applicazioni conformi
source: content/N5-complex-analysis/09-conformal/01-conf-conformal.md
source_hash: "ef92f85f"
translator: agent
reviewed_by: ""
---

Siano $\gamma_1$ e $\gamma_2$ due curve passanti per un punto $a$, con $\gamma_1(0) = \gamma_2(0) = a$ e velocità non nulle $v_1 = \gamma_1'(0)$ e $v_2 = \gamma_2'(0)$. L'angolo da $\gamma_1$ a $\gamma_2$ in $a$ è l'angolo da $v_1$ a $v_2$, cioè un argomento di $\frac{v_2}{v_1}$. È un numero a meno di $2\pi$, e ha un segno: l'angolo da $\gamma_2$ a $\gamma_1$ è il suo opposto.

## Applicazioni che conservano gli angoli

Sia $U \subseteq \mathbb{C}$ aperto e sia $f \colon U \to \mathbb{C}$ differenziabile in $a$ come applicazione di $\mathbb{R}^2$. La sua derivata è un'applicazione lineare reale $Df(a)$, la cui matrice è la [[jacobian-matrix|matrice jacobiana]]. Per la regola della catena la curva $f \circ \gamma_j$ ha velocità $Df(a) v_j$ in $f(a)$. Quindi gli angoli in $a$ si conservano quando l'applicazione lineare $Df(a)$ conserva gli angoli tra vettori.

::: definition def:conf-conformal (Applicazione conforme)
Sia $U \subseteq \mathbb{C}$ aperto. Una funzione $f \colon U \to \mathbb{C}$ è *conforme in* $a \in U$ se $f$ è differenziabile in $a$ come applicazione di $\mathbb{R}^2$ e l'applicazione lineare $Df(a)$ è invertibile. Inoltre, per ogni $v_1, v_2 \in \mathbb{C}$ non nulli, l'angolo da $Df(a) v_1$ a $Df(a) v_2$ è l'angolo da $v_1$ a $v_2$. Un'**applicazione conforme** su $U$ è una funzione conforme in ogni punto di $U$.
:::

::: lean def:conf-conformal
:::

L'angolo nella definizione ha un segno. Un'applicazione che conserva l'ampiezza di ogni angolo ma ne inverte il segno, come $z \mapsto \bar z$, non è conforme in questo senso. Alcuni testi chiamano anticonformi le applicazioni di questo tipo.

::: theorem thm:conf-holomorphic-conformal (Le applicazioni olomorfe sono conformi)
Sia $U$ aperto, sia $f \colon U \to \mathbb{C}$ differenziabile in $a \in U$ come applicazione di $\mathbb{R}^2$, e sia $Df(a)$ invertibile. Allora $f$ è conforme in $a$ esattamente quando $f$ è olomorfa in $a$. In tal caso $f'(a) \ne 0$, e $Df(a)$ è la moltiplicazione per $f'(a)$, una rotazione di $\arg f'(a)$ seguita da una dilatazione di fattore $|f'(a)|$.
:::

::: proof
Poniamo $L = Df(a)$. Se $f$ è olomorfa in $a$, allora $L v = f'(a) v$ per ogni $v$ (@thm:hol-cauchy-riemann), e $f'(a) \ne 0$ poiché $L$ è invertibile. Allora $\frac{L v_2}{L v_1} = \frac{v_2}{v_1}$, quindi gli angoli si conservano.

Viceversa, supponiamo che $L$ conservi gli angoli e poniamo $w = L(1) \ne 0$. L'angolo da $1$ a $i$ è $\frac{\pi}{2}$, quindi $\frac{L(i)}{w}$ ha argomento $\frac{\pi}{2}$, e $L(i) = t i w$ per un certo $t > 0$. L'angolo da $1$ a $1 + i$ è $\frac{\pi}{4}$. Poiché $L(1 + i) = w (1 + ti)$, il numero $1 + ti$ ha argomento $\frac{\pi}{4}$, quindi $t = 1$. Allora $L(x + iy) = x w + y i w = w (x + iy)$ per $x$ e $y$ reali. Dunque $L$ è la moltiplicazione per $w$, e $f$ è olomorfa in $a$ con $f'(a) = w$ (@def:hol-complex-differentiable).
:::

::: lean thm:conf-holomorphic-conformal
:::

Quindi una [[holomorphic-function|funzione olomorfa]] è conforme in ogni punto dove la sua derivata non è $0$. La @fig:conf-angles mostra l'applicazione $z \mapsto z^2$ vicino a $a = 1 + 0.5i$. Le due rette per $a$ vanno in due parabole per $a^2$, e le parabole si incontrano con lo stesso angolo delle rette.

::: figure fig:conf-angles {fig=n5-conf-angles width=0.66 panels=2}
(a) La retta orizzontale per $a = 1 + 0.5i$ e la retta per $a$ con angolo $\frac{\pi}{3}$. (b) Le loro immagini mediante $z \mapsto z^2$, che sono parabole per $a^2 = 0.75 + i$. Le loro tangenti in $a^2$ hanno direzioni $\arg f'(a) = 0.464$ e $0.464 + \frac{\pi}{3}$, quindi si incontrano con angolo $\frac{\pi}{3}$.
:::

In uno zero di $f'$ gli angoli non si conservano. Se $f(z) - f(a)$ ha uno zero di ordine $m \ge 2$ in $a$, allora $f(z) - f(a) = (z - a)^m g(z)$ con $g(a) \ne 0$ (@prop:cif-factor). Una curva che lascia $a$ nella direzione $v$ va in una curva che lascia $f(a)$ nella direzione $g(a) v^m$, e ogni angolo in $a$ viene moltiplicato per $m$. Per $z \mapsto z^2$ in $0$ l'angolo tra i due assi, $\frac{\pi}{2}$, diventa l'angolo $\pi$ tra l'asse reale positivo e quello negativo.

## Equivalenza conforme

Un'applicazione conforme può non essere iniettiva: l'esponenziale è conforme su $\mathbb{C}$, e ha periodo $2\pi i$. Per confrontare due regioni chiediamo un'applicazione che sia anche una biiezione.

::: definition def:conf-equivalent (Equivalenza conforme)
Due regioni $U$ e $V$ sono **conformemente equivalenti** se esiste un'applicazione olomorfa biettiva $f \colon U \to V$ con $f'(z) \ne 0$ per ogni $z \in U$. Un'applicazione di questo tipo si dice applicazione conforme di $U$ su $V$. Un'applicazione conforme di $U$ in se stessa è un *automorfismo* di $U$.
:::

::: lean def:conf-equivalent
:::

Il Capitolo 7 dimostra che una funzione olomorfa iniettiva ha derivata priva di zeri, quindi la condizione $f' \ne 0$ segue dalle altre. Nella definizione la teniamo comunque.

::: proposition prop:conf-inverse (L'inversa è olomorfa)
Sia $f \colon U \to V$ un'applicazione conforme di $U$ su $V$. Allora $f^{-1} \colon V \to U$ è olomorfa, e $(f^{-1})'(f(z)) = \frac{1}{f'(z)}$. Quindi l'equivalenza conforme è simmetrica, ed è transitiva, poiché la composizione di applicazioni conformi è conforme.
:::

::: proof
Sia $b = f(a)$. La derivata $f'$ è continua (@cor:cif-smooth), quindi $f$ è di classe $C^1$ come applicazione di $\mathbb{R}^2$, e $Df(a)$ è la moltiplicazione per $f'(a) \ne 0$, che è invertibile. Per il teorema della funzione inversa (@thm:inverse-function) $f$ ha un'inversa di classe $C^1$ vicino a $b$, e questa inversa è $f^{-1}$, poiché $f$ è iniettiva. La sua derivata in $b$ è l'inversa di $Df(a)$, cioè la moltiplicazione per $\frac{1}{f'(a)}$. Un'applicazione lineare reale che è moltiplicazione per un numero complesso soddisfa le equazioni di Cauchy-Riemann, quindi $f^{-1}$ è olomorfa in $b$ con derivata $\frac{1}{f'(a)}$.
:::

::: lean prop:conf-inverse
:::

::: example ex:conf-plane-disc (Il piano e il disco)
Il piano $\mathbb{C}$ e il disco unitario $\mathbb{D}$ non sono conformemente equivalenti. Un'applicazione olomorfa $f \colon \mathbb{C} \to \mathbb{D}$ è una funzione intera limitata, quindi è costante per il teorema di Liouville (@thm:cif-liouville), e non è una biiezione. Tuttavia $z \mapsto \frac{z}{1 - |z|}$ è un omeomorfismo di $\mathbb{D}$ su $\mathbb{C}$.
:::

Questo capitolo trova applicazioni esplicite di semipiani, strisce, settori, semidischi e poligoni sul disco. Il Capitolo 10 dimostra il teorema di rappresentazione conforme di Riemann: ogni regione semplicemente connessa diversa da $\mathbb{C}$ è conformemente equivalente a $\mathbb{D}$.

::: check chk:conf-conformal
1. Dove è conforme $f(z) = z^3 - 3z$? In un punto dove non lo è, per quale fattore moltiplica gli angoli?
2. $f(z) = z |z|^2$ è conforme in $1$? Usa la sua derivata come applicazione di $\mathbb{R}^2$.
3. Dimostra che la striscia $\{ z : 0 < \operatorname{Im} z < \pi \}$ e il semipiano superiore sono conformemente equivalenti, usando la @prop:cps-exp-strip.
:::
