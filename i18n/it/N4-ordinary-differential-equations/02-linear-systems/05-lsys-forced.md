---
title: Sistemi forzati
source: content/N4-ordinary-differential-equations/02-linear-systems/05-lsys-forced.md
source_hash: "c5095bcf"
translator: agent
reviewed_by: ""
---

Una forza che agisce dall'esterno aggiunge un termine $\mathbf{b}(t)$ al sistema. Per la @sec:lsys-systems ci basta una sola soluzione particolare di $\mathbf{x}' = A\mathbf{x} + \mathbf{b}(t)$, e il metodo del Capitolo 1 per un'equazione lineare la fornisce. Lì la soluzione di $x' = ax + b(t)$ si otteneva con il fattore integrante $e^{-at}$. Per i sistemi il fattore è la matrice $e^{-tA}$.

## Variazione delle costanti

::: theorem thm:lsys-variation-constants (Variazione delle costanti)
Sia $A$ una matrice reale $n \times n$, sia $\mathbf{b}$ continua su un intervallo $J$, e siano $t_0 \in J$ e $\mathbf{x}_0 \in \mathbb{R}^n$. L'unica soluzione di $\mathbf{x}' = A\mathbf{x} + \mathbf{b}(t)$ su $J$ con $\mathbf{x}(t_0) = \mathbf{x}_0$ è
$$ \mathbf{x}(t) = e^{(t - t_0)A}\mathbf{x}_0 + \int_{t_0}^{t} e^{(t - s)A}\mathbf{b}(s) \, ds . $$ {#eq:lsys-variation}
:::

::: proof
L'integrale di una funzione vettoriale si calcola componente per componente. Sia $\mathbf{x}$ una qualsiasi soluzione e poniamo $\mathbf{z}(t) = e^{-tA}\mathbf{x}(t)$. Per la regola del prodotto e per la @prop:lsys-exp-derivative,
$$ \mathbf{z}'(t) = -Ae^{-tA}\mathbf{x}(t) + e^{-tA}\big(A\mathbf{x}(t) + \mathbf{b}(t)\big) = e^{-tA}\mathbf{b}(t) . $$
Il membro di destra è continuo, quindi per il teorema fondamentale del calcolo, componente per componente, $\mathbf{z}(t) = \mathbf{z}(t_0) + \int_{t_0}^{t} e^{-sA}\mathbf{b}(s) \, ds$. Moltiplichiamo per $e^{tA}$, usiamo $\mathbf{z}(t_0) = e^{-t_0 A}\mathbf{x}_0$ e l'@eq:lsys-group, e portiamo la matrice costante $e^{tA}$ dentro l'integrale: si ottiene l'@eq:lsys-variation. Quindi ogni soluzione ha questa forma. Viceversa, la funzione @eq:lsys-variation soddisfa $e^{-tA}\mathbf{x}(t) = e^{-t_0 A}\mathbf{x}_0 + \int_{t_0}^{t} e^{-sA}\mathbf{b}(s) \, ds$, la cui derivata è $e^{-tA}\mathbf{b}(t)$; leggendo all'inverso il calcolo sopra si vede che $\mathbf{x}$ è una soluzione.
:::

Il nome deriva da un altro modo di trovare la formula. Le soluzioni del sistema omogeneo sono $e^{tA}\mathbf{c}$ con $\mathbf{c}$ vettore costante. Proviamo $\mathbf{x}(t) = e^{tA}\mathbf{c}(t)$, con un vettore $\mathbf{c}$ variabile. Allora $\mathbf{x}' = A\mathbf{x} + e^{tA}\mathbf{c}'$, e $\mathbf{x}$ è una soluzione esattamente quando $\mathbf{c}' = e^{-tA}\mathbf{b}$. Questo è il metodo di **variazione delle costanti**, e l'@eq:lsys-variation è il suo risultato. Il Capitolo 5 usa la stessa idea per coefficienti variabili.

La formula si legge come una somma di risposte. Su un intervallo di tempo breve $[s, s + ds]$ la forza aggiunge allo stato il piccolo vettore $\mathbf{b}(s) \, ds$. Poi il sistema evolve liberamente, e al tempo $t$ questa piccola spinta è diventata $e^{(t - s)A}\mathbf{b}(s) \, ds$. La soluzione somma il moto libero da $\mathbf{x}_0$ e gli effetti di tutte le spinte.

## La risposta a un gradino

Sia la forza un vettore costante $\mathbf{b}$ dal tempo $0$ in poi, e sia $A$ invertibile. Allora l'integrale nell'@eq:lsys-variation con $t_0 = 0$ è
$$ \int_0^t e^{(t - s)A}\mathbf{b} \, ds = \int_0^t e^{uA} \, du \ \mathbf{b} = A^{-1}(e^{tA} - I)\mathbf{b} , $$
perché la derivata di $A^{-1}e^{uA}$ è $e^{uA}$. Quindi
$$ \mathbf{x}(t) = e^{tA}(\mathbf{x}_0 + A^{-1}\mathbf{b}) - A^{-1}\mathbf{b} . $$ {#eq:lsys-step}
La costante $\mathbf{x}_\ast = -A^{-1}\mathbf{b}$ è l'equilibrio del sistema forzato, dove $A\mathbf{x}_\ast + \mathbf{b} = \mathbf{0}$, e l'@eq:lsys-step dice che $\mathbf{x} - \mathbf{x}_\ast$ risolve il sistema libero. Se tutti gli autovalori di $A$ hanno parte reale negativa, allora $e^{tA} \to 0$ e ogni soluzione tende al nuovo equilibrio. Per una molla tirata da una forza costante $f$, l'equilibrio è la posizione allungata $y = f/k$, e la massa vi si assesta, dopo qualche oscillazione se l'attrito è piccolo. La @sec:lsys-laplace ricalcola questa risposta per un circuito.

## Forze periodiche

Sia ora la forza periodica, $\mathbf{b}(t) = \cos(\omega t)\mathbf{c}$ con $\mathbf{c}$ vettore reale e $\omega > 0$. È più comodo lavorare con $e^{i\omega t}\mathbf{c}$, la cui parte reale è $\mathbf{b}$, e cercare una soluzione della stessa forma, $\mathbf{x}(t) = e^{i\omega t}\mathbf{p}$ con $\mathbf{p}$ vettore complesso. Poiché $\mathbf{x}' = i\omega e^{i\omega t}\mathbf{p}$, questa è una soluzione di $\mathbf{x}' = A\mathbf{x} + e^{i\omega t}\mathbf{c}$ esattamente quando
$$ (i\omega I - A)\mathbf{p} = \mathbf{c} . $$
Se $i\omega$ non è un autovalore di $A$, la matrice $i\omega I - A$ è invertibile e $\mathbf{p} = (i\omega I - A)^{-1}\mathbf{c}$. La parte reale di una soluzione complessa di un sistema reale è una soluzione reale, con la parte reale della forza. Dunque:

::: proposition prop:lsys-periodic (La risposta periodica)
Se nessun autovalore di $A$ ha la forma $ik\omega$ con $k$ intero, allora $\mathbf{x}' = A\mathbf{x} + \cos(\omega t)\mathbf{c}$ ha esattamente una soluzione di periodo $2\pi/\omega$, cioè
$$ \mathbf{x}_p(t) = \operatorname{Re}\big( e^{i\omega t}(i\omega I - A)^{-1}\mathbf{c} \big) . $$ {#eq:lsys-periodic}
Se tutti gli autovalori di $A$ hanno parte reale negativa, ogni soluzione tende a $\mathbf{x}_p$ per $t \to \infty$.
:::

::: proof
Abbiamo mostrato che $\mathbf{x}_p$ è una soluzione, e ha periodo $2\pi/\omega$. Ogni altra soluzione è $\mathbf{x}_p + e^{tA}\mathbf{y}_0$. Se è periodica con lo stesso periodo, allora anche la differenza $e^{tA}\mathbf{y}_0$ lo è, e $e^{(2\pi/\omega)A}\mathbf{y}_0 = \mathbf{y}_0$. Allora $\mathbf{y}_0$ è nullo oppure è un autovettore di $e^{(2\pi/\omega)A}$ con autovalore $1$. Gli autovalori di $e^{TA}$ sono i numeri $e^{T\lambda}$ per gli autovalori $\lambda$ di $A$, perché $e^{TJ}$ è triangolare con questi numeri sulla diagonale, essendo $J$ la forma di Jordan di $A$. Con $T = 2\pi/\omega$, $e^{T\lambda} = 1$ significa $\lambda = ik\omega$ per un intero $k$, caso che abbiamo escluso. Quindi $\mathbf{y}_0 = \mathbf{0}$. Per l'ultima affermazione, $e^{tA}\mathbf{y}_0 \to \mathbf{0}$ quando tutti gli autovalori hanno parte reale negativa, per l'@eq:lsys-jordan-exp.
:::

La formula @eq:lsys-periodic richiede solo che $i\omega$ non sia un autovalore. La condizione più forte serve per l'unicità: se per esempio $A$ ha autovalore $0$, si può aggiungere a $\mathbf{x}_p$ una soluzione costante del sistema libero.

Quando il sistema è stabile, la soluzione si divide così in una parte [transitoria]{.idx}, il termine $e^{tA}\mathbf{y}_0$, che si spegne, e lo [regime permanente]{.idx} $\mathbf{x}_p$ che la forza mantiene. Il regime permanente non dipende dal dato iniziale. Dopo molto tempo il sistema dimentica da dove è partito e segue la forza, alla frequenza della forza, non alla propria. La @fig:lsys-forced lo mostra per una molla smorzata.

::: figure fig:lsys-forced {fig=n4-lsys-forced width=0.9}
La molla smorzata $y'' + 0.4y' + y = \cos 1.5t$ con $y(0) = 2$ e $y'(0) = 0$ (linea continua), e il suo regime permanente (tratteggiato, in colore). La differenza, la parte transitoria, decade come $e^{-0.2t}$, e dopo $t \approx 25$ la soluzione segue il regime permanente, con il periodo $2\pi/1.5$ della forza.
:::

::: example ex:lsys-forced-spring (Il regime permanente di una molla)
Per $y'' + cy' + \omega_0^2 y = \cos \omega t$ possiamo saltare il sistema e cercare $y = \operatorname{Re}(Ye^{i\omega t})$ con $Y$ numero complesso. Sostituendo si ottiene $(-\omega^2 + ic\omega + \omega_0^2)Y = 1$, quindi
$$ Y = \frac{1}{\omega_0^2 - \omega^2 + ic\omega}, \qquad |Y| = \frac{1}{\sqrt{(\omega_0^2 - \omega^2)^2 + c^2\omega^2}} . $$ {#eq:lsys-amplitude}
Il regime permanente è $|Y|\cos(\omega t - \varphi)$, con lo sfasamento $\varphi$, cioè l'argomento di $\omega_0^2 - \omega^2 + ic\omega$. Per la @fig:lsys-forced, $\omega_0 = 1$, $c = 0.4$ e $\omega = 1.5$ danno $|Y| = 1/\sqrt{1.5625 + 0.36} = 0.721$. L'ampiezza @eq:lsys-amplitude è l'oggetto della @sec:lsys-order-n.
:::

::: check chk:lsys-forced
1. Risolvi $x' = -x + 1$ con $x(0) = 0$ usando l'@eq:lsys-variation, e confronta con il Capitolo 1.
2. Per $\mathbf{x}' = A\mathbf{x} + \mathbf{b}$ con $\mathbf{b}$ costante e $A$ stabile, qual è il limite di $\mathbf{x}(t)$?
3. Perché la @prop:lsys-periodic esclude il caso in cui $i\omega$ è un autovalore? Fai un esempio con $n = 2$ in cui non esiste alcuna soluzione periodica.
:::
