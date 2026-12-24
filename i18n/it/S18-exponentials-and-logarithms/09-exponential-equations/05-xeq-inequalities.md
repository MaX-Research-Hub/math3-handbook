---
title: "Disequazioni esponenziali"
source: content/S18-exponentials-and-logarithms/09-exponential-equations/05-xeq-inequalities.md
source_hash: "1f1de98d"
translator: agent
reviewed_by: ""
---

Molte domande chiedono «quando è più di» oppure «quando è meno di», non «quando è uguale». Un farmaco è sicuro quando ne resta meno dell'1%. Un deposito è sufficiente quando supera un prezzo. Le risposte sono disequazioni, e i loro insiemi delle soluzioni sono intervalli.

## Il verso dipende dalla base

Una funzione esponenziale con base $b > 1$ è crescente, e con base $0 < b < 1$ è decrescente (@thm:expf-shape). Questo determina il verso della disequazione.

::: proposition prop:xeq-compare-ineq (Confronto tra potenze)
Sia $b > 0$ con $b \ne 1$, e siano $s$ e $t$ numeri reali.

1. Se $b > 1$, allora $b^s < b^t \iff s < t$.
2. Se $0 < b < 1$, allora $b^s < b^t \iff s > t$.
:::

::: proof
Per $b > 1$ la funzione $x \mapsto b^x$ è crescente, quindi $s < t$ dà $b^s < b^t$. Viceversa, se $s \ge t$ allora $b^s \ge b^t$, quindi $b^s < b^t$ dà $s < t$. Per $0 < b < 1$ la funzione è decrescente, e lo stesso ragionamento dà il verso opposto.
:::

Lo stesso vale per i logaritmi, perché la [[log-function|funzione logaritmica]] $\log_b$ è crescente per $b > 1$ e decrescente per $0 < b < 1$, come mostra il suo grafico nel Capitolo 7 (@thm:logd-inverse). Con il logaritmo decimale, che ha base $10 > 1$, prendere i logaritmi mantiene il verso della disuguaglianza tra numeri positivi.

::: example ex:xeq-ineq-up
Risolvi $2^{x - 1} > 8$.

Poiché $8 = 2^3$ e la base $2 > 1$, la disequazione è equivalente a $x - 1 > 3$, quindi $x > 4$.
:::

::: example ex:xeq-ineq-down
Risolvi $\left(\frac{1}{3}\right)^x \ge 9$.

Poiché $9 = \left(\frac{1}{3}\right)^{-2}$ e la base $\frac{1}{3} < 1$, la disequazione è equivalente a $x \le -2$. Il verso si inverte. La @fig:xeq-ineq-bases confronta i due casi.
:::

::: figure fig:xeq-ineq-bases {fig=s18-xeq-ineq-bases width=0.95}
(a) La curva $y = 2^{x - 1}$ sta sopra la retta $y = 8$ per $x > 4$. (b) La curva $y = \left(\frac{1}{3}\right)^x$ sta sulla retta o sopra la retta $y = 9$ per $x \le -2$. Gli insiemi delle soluzioni sono sull'asse $x$.
:::

## Prendere i logaritmi in una disequazione

Quando il membro di destra non è una potenza della base, prendiamo i logaritmi, come nella @sec:xeq-take-logs. Il logaritmo decimale mantiene il verso. Ma spesso dividiamo poi per $\log b$, e $\log b < 0$ quando $b < 1$. Dividere per un numero negativo inverte il verso, come nelle disequazioni di primo grado.

::: example ex:xeq-medicine
Ogni ora nel sangue resta l'80% del farmaco presente un'ora prima. Dopo quante ore intere ne resta meno dell'1%?

Dopo $n$ ore resta la frazione $0.8^n$. Dobbiamo avere $0.8^n < 0.01$. Prendiamo i logaritmi decimali; il verso si mantiene:
$$ n \log 0.8 < \log 0.01 = -2. $$
Ora $\log 0.8 \approx -0.09691$ è negativo, quindi la divisione inverte il verso:
$$ n > \frac{-2}{\log 0.8} \approx 20.64. $$
Il primo numero intero è $n = 21$. Verifica: $0.8^{20} \approx 0.0115$ e $0.8^{21} \approx 0.0092$. La @fig:xeq-medicine mostra i passi.
:::

::: figure fig:xeq-medicine {fig=s18-xeq-medicine width=0.85}
La frazione $0.8^n$ che resta dopo $n$ ore, da $n = 14$ a $n = 24$. I valori scendono sotto la soglia $0.01$ per la prima volta a $n = 21$.
:::

::: pitfall pit:xeq-negative-log (Dimenticare che $\log 0.8 < 0$)
Lin ottiene $n < 20.64$ per l'@ex:xeq-medicine. Vorrebbe dire che il farmaco è quasi scomparso fin dall'inizio, ed è falso: $0.8^0 = 1$. L'errore è la divisione per $\log 0.8$ senza invertire il verso. Una verifica con un solo numero, come $n = 0$, scopre l'errore.
:::

::: example ex:xeq-deposit
Un deposito di 1000 cresce del 5% all'anno. Dopo quanti anni interi supera 2000?

Dobbiamo avere $1000 \cdot 1.05^t > 2000$, quindi $1.05^t > 2$. Qui $\log 1.05 > 0$, quindi $t > \frac{\log 2}{\log 1.05} \approx 14.21$. Dopo 15 anni il deposito supera 2000.
:::

## Disequazioni logaritmiche e di secondo grado

Per una disequazione logaritmica, il dominio è di nuovo il primo passo.

::: example ex:xeq-log-ineq
Risolvi $\log_2 (x - 1) < 3$.

Dominio: $x > 1$. Sul dominio, la base $2 > 1$ mantiene il verso: $x - 1 < 2^3 = 8$, quindi $x < 9$. Con il dominio, l'insieme delle soluzioni è $1 < x < 9$. La @fig:xeq-log-line mostra entrambe le condizioni.
:::

::: figure fig:xeq-log-line {fig=s18-xeq-log-line width=0.7}
Il dominio $x > 1$ e la condizione $x < 9$ su una retta dei numeri. L'insieme delle soluzioni è l'intervallo dove valgono entrambe, $1 < x < 9$.
:::

Se dimentichiamo il dominio, otteniamo $x < 9$, che include $x = 0$, dove $\log_2 (-1)$ non è definito.

::: example ex:xeq-quadratic-ineq
Risolvi $4^x - 3 \cdot 2^x - 4 < 0$.

Con $u = 2^x > 0$: $u^2 - 3u - 4 = (u - 4)(u + 1) < 0$. Poiché $u + 1 > 0$, questo è equivalente a $u - 4 < 0$, quindi $2^x < 4$ e $x < 2$.
:::

## Scegliere un metodo

Ora abbiamo quattro metodi per le equazioni, e ognuno vale anche per le disequazioni. La @fig:xeq-methods mostra quale forma di equazione porta a quale metodo. Prima di iniziare, guarda la forma, non solo i numeri.

::: figure fig:xeq-methods {fig=s18-xeq-methods width=0.85}
Quattro forme di equazione e il metodo per ciascuna, con la sezione in cui viene spiegato.
:::

::: check chk:xeq-inequalities
1. Risolvi $3^{2x} \le 27$.
2. Risolvi $0.5^x > 0.1$. Dai l'estremo esatto e un valore decimale.
3. Dopo quanti anni interi un'automobile che perde il 15% del suo valore ogni anno ha meno della metà del valore iniziale?
4. Risolvi $\log_{0.5} x > -2$.
:::
