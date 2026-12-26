---
title: Il piano del volume
source: content/N6-measure/01-riemann-not-enough/07-riem-plan.md
source_hash: "6e42c093"
translator: agent
reviewed_by: ""
---

Questa sezione espone la riparazione, capitolo per capitolo, e il teorema verso cui il volume è diretto.

## Misurare alcuni insiemi, non tutti

La @sec:riem-vitali lascia aperta una via: mantenere la lunghezza, l'invarianza per traslazioni e l'additività numerabile, e rinunciare a misurare ogni insieme. Gli insiemi misurati devono comunque permettere ogni operazione che i limiti richiedono. Le fette di un limite sono unioni numerabili (@eq:riem-union-of-slices), e $\{f \le t\}$ è il complementare di $\{f > t\}$. Quindi gli insiemi misurabili dovrebbero contenere gli intervalli ed essere chiusi per complementari e per unioni numerabili. Il Capitolo 2 chiama σ-algebra una famiglia di questo tipo (la $\sigma$ sta per «somma numerabile») e chiama misura una funzione numerabilmente additiva definita su una σ-algebra. La più piccola σ-algebra che contiene gli intervalli è la famiglia degli insiemi di Borel. Contiene ogni insieme incontrato in questo capitolo, tranne l'insieme di Vitali e i pezzi della @sec:riem-paradoxes: $\mathbb{Q}$, gli insiemi aperti $\{f > t\}$ della @prop:riem-level-sets-open, l'insieme di Cantor magro, l'insieme $U$ della @sec:riem-length.

## La strada

I capitoli seguono questi passi, nell'ordine.

| Passo | Che cosa ripara | Capitolo |
| --- | --- | --- |
| σ-algebre e misure | grandezza degli insiemi che i limiti producono | 2 |
| misura di Lebesgue | lunghezza sugli insiemi di Borel, con L1, L2 e L3 | 3 |
| funzioni misurabili | funzioni con fette misurabili | 4 |
| integrale di Lebesgue | somme di Lebesgue rese esatte | 5 |
| teoremi di convergenza | @thm:riem-limit-not-integrable | 6 |
| Fubini-Tonelli | aree da sezioni, @eq:riem-layer-cake | 7 |
| spazi $L^p$ | @thm:riem-not-complete | 8 |
| Radon-Nikodym | densità delle misure | 9 |
| derivazione | la funzione di Volterra, @rem:riem-volterra | 10 |
| cambio di variabili | integrali sotto applicazioni regolari | 11 |
| rappresentazione di Riesz | misure come funzionali | 12 |
| misura di Hausdorff | dimensioni degli insiemi frattali | 13 |

## Il traguardo

Il volume chiude la sua linea principale nel Capitolo 10 con un teorema sulle medie. La @fig:riem-milestone mostra il caso più semplice. Sia $f = \mathbf{1}_{[0, 1]}$ e, per $h > 0$, sia
$$ A_h f(x) = \frac{1}{2h} \int_{x - h}^{x + h} f = \frac{|[x - h, x + h] \cap [0, 1]|}{2h} , $$
la media di $f$ sulla finestra di semilarghezza $h$ intorno a $x$. Per $x = \frac12$ la finestra sta dentro $[0, 1]$ quando $h \le \frac12$, quindi $A_h f(\frac12) = 1$. Per $x = -\frac14$ la finestra non tocca $[0, 1]$ quando $h < \frac14$, quindi $A_h f(-\frac14) = 0$. Per $x = 0$ metà di ogni finestra con $h \le 1$ sta in $[0, 1]$, quindi $A_h f(0) = \frac12$.

::: figure fig:riem-milestone {fig=n6-riem-milestone width=0.95}
A sinistra: $f = \mathbf{1}_{[0, 1]}$, e sotto l'asse le finestre di semilarghezza $h = 0.2$ attorno a $x = -\frac14$, $0$ e $\frac12$. A destra: le medie $A_h f(x)$ al variare di $h$ per gli stessi tre punti. Per $h \to 0$ tendono a $0 = f(-\frac14)$, a $1 = f(\frac12)$ e a $\frac12$ nel salto in $x = 0$, dove $f(0) = 1$.
:::

Le medie ricostruiscono $f(x)$ ovunque, tranne nei due salti $0$ e $1$, un insieme di misura nulla. Il traguardo dice che è ciò che accade per ogni funzione integrabile.

::: remark rem:riem-milestone (Teorema di differenziazione di Lebesgue)
Per ogni funzione $f$ integrabile secondo Lebesgue su $\mathbb{R}$,
$$ \lim_{h \to 0} \frac{1}{2h} \int_{x - h}^{x + h} f = f(x) \qquad \text{per quasi ogni } x . $$
Il Capitolo 10 dimostra questo risultato tramite la funzione massimale di Hardy e Littlewood. Fornisce il teorema fondamentale del calcolo integrale per l'integrale di Lebesgue: se $F(x) = \int_a^x f$, allora $F' = f$ quasi ovunque. Inoltre, per una funzione $F$ con derivata limitata, come la funzione di Volterra dell'@rem:riem-volterra, dà $\int_a^b F' = F(b) - F(a)$, con l'integrale di Lebesgue al posto di quello di Riemann che non esiste.
:::

Per la funzione di Dirichlet le medie valgono $0$, e tendono a $D(x)$ in ogni irrazionale $x$.

::: check chk:riem-plan
1. Calcola $A_h f(1)$ per $f = \mathbf{1}_{[0, 1]}$ e $0 < h \le 1$.
2. Quale capitolo risponde a ciascuno dei tre problemi della @sec:riem-limits?
3. L'insieme $\{D > t\}$ è un insieme di Borel per ogni $t$? Che cos'è?
:::
