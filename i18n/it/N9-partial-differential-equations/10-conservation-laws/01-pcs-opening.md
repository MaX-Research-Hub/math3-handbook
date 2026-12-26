---
title: Un semaforo
source: content/N9-partial-differential-equations/10-conservation-laws/01-pcs-opening.md
source_hash: "59170159"
translator: agent
reviewed_by: ""
---

## Densità e flusso

Guardiamo una lunga strada da lontano e descriviamo le automobili con una densità. Sia $u(x, t)$ il numero di automobili per unità di lunghezza vicino al punto $x$ al tempo $t$, diviso per il suo valore massimo possibile, quindi $0 \le u \le 1$. Il valore $u = 0$ corrisponde a una strada vuota, e $u = 1$ a un ingorgo, con le automobili una attaccata all'altra.

Il numero di automobili che passano davanti a un punto nell'unità di tempo è il flusso: densità per velocità. Gli automobilisti rallentano quando la strada è più piena. La regola più semplice è che la velocità sia $1 - u$, in unità della velocità su una strada vuota. Allora il flusso è
$$ f(u) = u(1 - u) . $$ {#eq:pcs-traffic}
Il flusso è $0$ sia su una strada vuota sia in un ingorgo, e ha valore massimo $\frac14$ in $u = \frac12$. Questo modello è dovuto a Lighthill e Whitham [@lighthillwhitham1955] e a Richards [@richards1956].

Nessuna automobile appare o scompare. Quindi il numero di automobili in un intervallo $[a, b]$ cambia solo per il flusso attraverso gli estremi:
$$ \frac{d}{dt} \int_a^b u(x, t) \, dx = f(u(a, t)) - f(u(b, t)) . $$ {#eq:pcs-balance}
Se $u$ è di classe $C^1$, il primo membro è $\int_a^b u_t \, dx$ e il secondo è $-\int_a^b f(u)_x \, dx$. Questo vale per ogni intervallo, quindi $u_t + f(u)_x = 0$.

Sia $f \in C^1(\mathbb{R})$ e sia $g$ una funzione su $\mathbb{R}$. L'equazione
$$ u_t + f(u)_x = 0 \quad (x \in \mathbb{R}, \; t > 0) , \qquad u(x, 0) = g(x) , $$ {#eq:pcs-law}
è una **legge di conservazione scalare** con flusso $f$ e dato iniziale $g$. L'esempio più famoso è $f(u) = \frac12 u^2$. L'equazione
$$ u_t + uu_x = 0 $$ {#eq:pcs-burgers}
è l'**equazione di Burgers**. Il modello del traffico è la stessa equazione con altre lettere: se $v$ risolve l'@eq:pcs-burgers, allora $u = \frac12 (1 - v)$ risolve l'@eq:pcs-law con il flusso dell'@eq:pcs-traffic, perché $u_t + (1 - 2u)u_x = -\frac12 (v_t + vv_x)$. Una $v$ grande corrisponde a una strada vuota.

## Tre velocità

Dove $u$ è di classe $C^1$, la legge dice $u_t + f'(u)u_x = 0$. Per il Capitolo 2 un valore $u$ si muove lungo una retta con velocità $f'(u)$, nel modello del traffico con velocità $1 - 2u$. Questa è minore della velocità $1 - u$ delle automobili. Per $u > \frac12$ è negativa: nel traffico denso le notizie viaggiano all'indietro.

La coda dell'ingorgo ha una terza velocità. Supponi che le automobili arrivino con densità $\alpha$, dove $0 < \alpha < 1$. Portano $f(\alpha) = \alpha(1 - \alpha)$ automobili per unità di tempo. Nell'ingorgo la densità è $1$, quindi se l'ingorgo cresce di una lunghezza $\ell$, prende $\ell$ automobili, e di queste $\alpha \ell$ erano già su quel tratto di strada. Quindi $(1 - \alpha)\ell' = \alpha(1 - \alpha)$ e $\ell' = \alpha$. La coda dell'ingorgo si muove con velocità $-\alpha$. Per $\alpha = \frac14$ questa è $-\frac14$, come nella @fig:pcs-opening. Non è né la velocità $1 - 2\alpha = \frac12$ dei valori che arrivano né la velocità $1 - 2 = -1$ dei valori nell'ingorgo.

Osserva che cosa abbiamo usato: il bilancio dell'@eq:pcs-balance, non l'equazione differenziale. Il bilancio ha senso anche per una funzione con un salto.

## I salti non si possono evitare

I salti compaiono anche senza un evento improvviso come un semaforo rosso. Sia $f \in C^2(\mathbb{R})$ e $g \in C^1(\mathbb{R})$. Applica il @thm:pfo-breaking con $a = f'$. La funzione $F = f' \circ g$ dà la velocità del valore che parte da $x$. Se $m = \inf F'$ è negativo e finito, allora l'@eq:pcs-law ha una soluzione di classe $C^1$ fino al tempo $T = -\frac1m$ e nessuna su un intervallo più lungo.

::: example ex:pcs-breaking (Dati regolari che si rompono)
1. Per l'equazione di Burgers $F = g$. La soluzione finisce se $g$ decresce da qualche parte. Per $g(x) = \sin x$ finisce in $T = 1$ (@ex:pfo-breaking-sine).
2. Nel modello del traffico $F = 1 - 2g$ e $F' = -2g'$. La soluzione finisce se $g$ cresce da qualche parte, cioè se alcune automobili vanno verso un traffico più denso. Il tempo è $T = \frac{1}{2 \sup g'}$. Se la densità passa da $0.2$ a $0.6$ con pendenza massima $0.1$, allora $T = 5$.
:::

Al tempo $T$ i valori restano limitati. È la pendenza che diventa infinita, e oltre $T$ le rette del Capitolo 2 darebbero tre valori in un punto (@pit:pfo-crossing). Le automobili reali hanno una sola densità in ogni punto, e la densità salta. Ci serve quindi una nozione di soluzione che ammetta salti e conservi il bilancio.

::: check chk:pcs-opening
1. Le automobili lasciano un ingorgo quando il semaforo diventa verde. Con quale velocità si propaga all'indietro, nell'ingorgo, il segnale di partire?
2. La densità delle automobili è $\frac12 + \frac14 \sin x$ per $t = 0$. Quando finisce la soluzione regolare?
3. Sia $v$ soluzione dell'@eq:pcs-burgers. Dimostra che anche $v(x - ct, t) + c$ lo è, per ogni numero $c$.
:::
