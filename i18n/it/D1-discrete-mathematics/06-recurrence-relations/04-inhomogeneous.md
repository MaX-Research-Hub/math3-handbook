---
title: Ricorrenze con un termine aggiuntivo
source: content/D1-discrete-mathematics/06-recurrence-relations/04-inhomogeneous.md
source_hash: "99e46bec"
translator: agent
reviewed_by: ""
---

La regola di Hanoi $T_n = 2T_{n-1} + 1$ e la regola $L_n = L_{n-1} + n$ per le rette hanno un termine aggiuntivo $f(n)$ che non contiene la successione. Una regola così si dice non omogenea. Il metodo di questa sezione trova prima una soluzione e poi tutte le altre dalla regola omogenea.

## Soluzioni particolari

Data una ricorrenza lineare @eq:rec-linear, la sua parte omogenea è la stessa regola con $f(n)$ sostituito da 0. Ha lo stesso polinomio caratteristico.

::: theorem thm:inhomogeneous-solution (Ricorrenze non omogenee)
Sia $(u_n)$ una soluzione di una ricorrenza lineare. Allora una successione $(a_n)$ è soluzione se e solo se $(a_n - u_n)$ è soluzione della sua parte omogenea.
:::

::: proof
Scrivi la regola per $a_n$ e per $u_n$ e sottrai. I termini $f(n)$ si cancellano e ciò che resta è la regola omogenea per $a_n - u_n$. Lo stesso calcolo letto al contrario dimostra il viceversa: se $a_n - u_n$ soddisfa la regola omogenea, allora sommando la regola per $u_n$ si ottiene la regola completa per $a_n$.
:::

::: lean thm:inhomogeneous-solution
:::

Una singola soluzione $(u_n)$ è detta soluzione particolare. Le soluzioni sono quindi
$$ a_n = u_n + h_n , $$
dove $(h_n)$ percorre le soluzioni della parte omogenea, descritte nelle Sezioni 2 e 3. Le condizioni iniziali fissano le costanti in $h_n$ alla fine, dopo che la soluzione particolare è stata trovata.

Come si trova una soluzione particolare? Per il caso comune in cui $f(n)$ è un polinomio moltiplicato per una potenza, la teoria della Sezione 3 dice che cosa provare.

::: proposition prop:rec-particular (Una soluzione particolare)
Sia il termine aggiuntivo $f(n) = Q(n) s^n$, dove $Q$ è un polinomio di grado $d$ e $s \ne 0$. Sia $m$ la molteplicità di $s$ come radice del polinomio caratteristico $p$, con $m = 0$ quando $p(s) \ne 0$. Allora la ricorrenza ha una soluzione particolare della forma $u_n = n^m q(n) s^n$, con un polinomio $q$ di grado al più $d$.
:::

::: proof
Sia $(a_n)$ una soluzione qualsiasi. La regola @eq:rec-linear per $n + k$ al posto di $n$ dice che $L_p a$ è la successione $g$ con $g_n = f(n + k) = Q(n + k) s^k \cdot s^n$, un polinomio di grado $d$ moltiplicato per $s^n$. Per la parte 2 del @lem:rec-step, applicare $\Delta_s$ a $g$ abbassa il grado del polinomio, quindi $d + 1$ passi danno la successione nulla. Per il @lem:rec-peel, usata $d + 1$ volte,
$$ L_{p(x)(x - s)^{d+1}} \, a = \Delta_s \bigl( \Delta_s ( \cdots \Delta_s (L_p a) \cdots ) \bigr) = 0 , $$
quindi $a$ soddisfa $p(x)(x - s)^{d+1}$, in cui $s$ è una radice di molteplicità $m + d + 1$. Per il @thm:repeated-roots-solution, $a_n$ è la somma di $q^*(n) s^n$, con $\deg q^* < m + d + 1$, e di termini $q_j(n) r_j^n$ per le altre radici $r_j$ di $p$, con $\deg q_j$ minore della loro molteplicità in $p$. Questi termini, e i termini $c_i n^i s^n$ di $q^*(n) s^n$ con $i < m$, soddisfano la parte omogenea, ancora per il @thm:repeated-roots-solution. Toglili da $a_n$. Ciò che resta è ancora una soluzione, per il @thm:inhomogeneous-solution, ed ha la forma $\sum_{i=m}^{m+d} c_i n^i s^n = n^m q(n) s^n$.
:::

::: lean prop:rec-particular
:::

In pratica si sostituisce $n^m q(n) s^n$ con coefficienti incogniti nella regola e si confrontano i due membri. La proposizione garantisce che le equazioni ammettono una soluzione.

## Esempi

::: example ex:rec-hanoi-again (Di nuovo Hanoi)
Per $T_n = 2T_{n-1} + 1$, il termine aggiuntivo è $1 = 1 \cdot 1^n$, con $d = 0$ e $s = 1$. Il polinomio caratteristico $x - 2$ non si annulla in 1, quindi si prova una costante $u_n = c$. Allora $c = 2c + 1$ dà $c = -1$. La parte omogenea $T_n = 2T_{n-1}$ ha soluzioni $b 2^n$, quindi $T_n = b 2^n - 1$, e $T_0 = 0$ dà $b = 1$. Questo è di nuovo la @prop:hanoi-moves, trovata ora senza tirare a indovinare.
:::

::: example ex:rec-lines-again (Di nuovo le rette)
Per $L_n = L_{n-1} + n$, il termine aggiuntivo è $n = n \cdot 1^n$, con $d = 1$ e $s = 1$. Ora 1 è una radice di $x - 1$ con $m = 1$, quindi si prova $u_n = n(\alpha n + \beta)$. La regola richiede
$$ n(\alpha n + \beta) - (n - 1)\bigl(\alpha (n - 1) + \beta\bigr) = \alpha (2n - 1) + \beta = n , $$
quindi $2\alpha = 1$ e $\beta - \alpha = 0$, cioè $\alpha = \beta = \frac12$. Le soluzioni omogenee sono le costanti, quindi $L_n = b + \frac{n(n+1)}{2}$, e $L_0 = 1$ dà $b = 1$, come nella @prop:lines-regions. Se avessimo provato $u_n = \alpha n + \beta$ senza il fattore $n^m$, le equazioni non avrebbero avuto soluzione.
:::

::: example ex:rec-exponential-term (Una potenza come termine aggiuntivo)
Risolvi $a_n = 3a_{n-1} + 2^n$ con $a_0 = 0$. Qui $s = 2$ non è una radice di $x - 3$, quindi si prova $u_n = c 2^n$. La regola richiede $c 2^n = 3c 2^{n-1} + 2^n$, quindi $c = \frac32 c + 1$ e $c = -2$. Così $a_n = b 3^n - 2^{n+1}$, e $a_0 = 0$ dà $b = 2$:
$$ a_n = 2 \cdot 3^n - 2^{n+1} . $$
Verifica: $a_1 = 0 + 2 = 2 = 6 - 4$, e $a_2 = 6 + 4 = 10 = 18 - 8$.
:::

Il termine aggiuntivo $2^n$ nell'esempio precedente è il caso $m = 0$. Con la regola $a_n = 2a_{n-1} + 2^n$, dove 2 è una radice, il tentativo $c 2^n$ fallisce, mentre $c n 2^n$ funziona (@exr:rec-inhomogeneous). Quando $f(n)$ è una somma di diversi termini della forma $Q(n) s^n$, trova una soluzione particolare per ogni termine e sommali, poiché la regola è lineare.

::: pitfall pit:rec-constants-first
Fissa le costanti della soluzione omogenea solo dopo aver aggiunto la soluzione particolare. Nell'@ex:rec-hanoi-again, se prima imponi a $b 2^n$ la condizione $T_0 = 0$, ottieni $b = 0$, e poi $0 - 1$ non è la risposta. Le condizioni iniziali si applicano alla soluzione completa $u_n + h_n$, non a una sua parte.
:::

::: check chk:rec-inhomogeneous
1. Quale forma di soluzione particolare dà la @prop:rec-particular per $a_n = 5a_{n-1} + 3$? Trovala.
2. Quale forma dà per $a_n = a_{n-1} + n^2$, e perché il tentativo $\alpha n^2 + \beta n + \gamma$ fallisce?
3. Risolvi $a_n = 2a_{n-1} + 3$ con $a_0 = 1$.
:::
