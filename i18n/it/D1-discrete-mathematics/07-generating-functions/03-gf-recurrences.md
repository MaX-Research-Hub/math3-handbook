---
title: Ricorrenze e fratti semplici
source: content/D1-discrete-mathematics/07-generating-functions/03-gf-recurrences.md
source_hash: "34aa4b92"
translator: agent
reviewed_by: ""
---

Il Capitolo 6 ha risolto le ricorrenze lineari indovinando una soluzione della forma $r^n$ e con un teorema che afferma che tutte le soluzioni sono somme di questi termini. Le funzioni generatrici trovano le stesse soluzioni senza bisogno di indovinare. Il metodo ha quattro passi, e le torri di Hanoi li mostrano.

::: example ex:gf-hanoi (Di nuovo le torri di Hanoi)
Il numero di mosse soddisfa $T_0 = 0$ e $T_n = 2T_{n-1} + 1$ per $n \ge 1$. Sia $T(x) = \sum_{n \ge 0} T_n x^n$.

1. Moltiplica la regola per $n$ per $x^n$ e somma su tutti gli $n \ge 1$: $\sum_{n \ge 1} T_n x^n = 2x \sum_{n \ge 1} T_{n-1} x^{n-1} + \sum_{n \ge 1} x^n$.
2. Scrivi ogni somma con $T(x)$ e serie note: $T(x) - T_0 = 2x T(x) + \frac{x}{1 - x}$.
3. Risolvi rispetto a $T(x)$: $T(x) = \frac{x}{(1 - x)(1 - 2x)}$.
4. Scomponi la frazione in fratti semplici e leggi i coefficienti. Qui $x = (1 - x) - (1 - 2x)$, quindi
$$ T(x) = \frac{1}{1 - 2x} - \frac{1}{1 - x} = \sum_{n \ge 0} (2^n - 1) x^n , $$
e $T_n = 2^n - 1$, come nel Capitolo 6.
:::

## Funzioni generatrici razionali

Il passo 2 funziona per ogni ricorrenza lineare a coefficienti costanti, e dà sempre un rapporto di due polinomi.

::: theorem thm:gf-rational (Ricorrenze e frazioni)
Sia $k \ge 1$, siano $c_1, \dots, c_k$ dei numeri e sia $Q(x) = 1 - c_1 x - c_2 x^2 - \dots - c_k x^k$. Una successione $(a_n)$ soddisfa
$$ a_n = c_1 a_{n-1} + c_2 a_{n-2} + \dots + c_k a_{n-k} \qquad \text{per ogni } n \ge k $$
esattamente quando $A(x) Q(x)$ è un polinomio $P(x)$ di grado minore di $k$. Allora $A(x) = \frac{P(x)}{Q(x)}$ e i coefficienti di $P$ derivano da $a_0, \dots, a_{k-1}$.
:::

::: proof
Poni $a_m = 0$ per $m < 0$. Per l'@eq:gf-convolution, il coefficiente di $x^n$ in $A(x) Q(x)$ è $a_n - c_1 a_{n-1} - \dots - c_k a_{n-k}$. Questo coefficiente è 0 per ogni $n \ge k$ esattamente quando la regola vale per ogni $n \ge k$, e questo è ciò che significa che $A(x)Q(x)$ è un polinomio di grado minore di $k$. Poiché $Q$ ha termine noto 1, è invertibile (@prop:gf-inverse), e $A = P/Q$. I coefficienti di $P$ sono i coefficienti di $x^n$ in $AQ$ per $n < k$, e usano solo $a_0, \dots, a_{n}$.
:::

::: lean thm:gf-rational
:::

Il polinomio $Q$ è il polinomio caratteristico del Capitolo 6 scritto al contrario. Il polinomio caratteristico della regola è $\chi(x) = x^k - c_1 x^{k-1} - \dots - c_k$ (@def:recurrence-characteristic-polynomial), e $Q(x) = x^k \chi(1/x)$. Se $\chi(x) = (x - r_1)^{m_1} \cdots (x - r_s)^{m_s}$ con radici distinte $r_i$, allora
$$ Q(x) = x^{m_1}\Bigl(\frac{1}{x} - r_1\Bigr)^{m_1} \cdots \, x^{m_s} \Bigl(\frac{1}{x} - r_s\Bigr)^{m_s} = (1 - r_1 x)^{m_1} \cdots (1 - r_s x)^{m_s} , $$
dato che $m_1 + \dots + m_s = k$. Quindi le radici di $\chi$ compaiono in $Q$ come fattori $1 - r x$. Se $c_k \ne 0$, nessuna radice è 0.

## Fratti semplici

Il passo 4 usa un fatto dell'algebra dei polinomi. Lo usiamo qui senza dimostrazione; la dimostrazione richiede la divisione tra polinomi con resto.

::: remark rem:gf-partial-fractions (Fratti semplici)
Sia $Q(x) = (1 - r_1 x)^{m_1} \cdots (1 - r_s x)^{m_s}$ con numeri non nulli distinti $r_i$, e sia $P$ un polinomio di grado minore di $m_1 + \dots + m_s$. Allora esistono numeri $b_{ij}$ tali che
$$ \frac{P(x)}{Q(x)} = \sum_{i=1}^{s} \sum_{j=1}^{m_i} \frac{b_{ij}}{(1 - r_i x)^j} . $$
:::

Per trovare i numeri $b_{ij}$, moltiplica entrambi i membri per $Q(x)$ e confronta i coefficienti, oppure sostituisci valori opportuni di $x$ nell'identità polinomiale che si ottiene. Per l'@eq:gf-negative-powers ogni fratto semplice ha una serie nota:
$$ [x^n] \frac{1}{(1 - r x)^j} = \binom{n + j - 1}{j - 1} r^n , $$
e $\binom{n + j - 1}{j - 1}$ è un polinomio in $n$ di grado $j - 1$. Quindi $a_n$ è una somma di termini $q_i(n) r_i^n$, dove $q_i$ è un polinomio di grado minore di $m_i$. Questo è di nuovo il @thm:distinct-roots-solution e il @thm:repeated-roots-solution del Capitolo 6, ma ora senza indovinare e senza un trattamento separato per le radici ripetute.

::: example ex:gf-fibonacci (I numeri di Fibonacci)
La regola $F_n = F_{n-1} + F_{n-2}$ con $F_0 = 0$ e $F_1 = 1$ dà $Q(x) = 1 - x - x^2$ e $P(x) = F_0 + (F_1 - F_0) x = x$, quindi
$$ F(x) = \sum_{n \ge 0} F_n x^n = \frac{x}{1 - x - x^2} . $$ {#eq:gf-fibonacci}
Il polinomio caratteristico $x^2 - x - 1$ ha per radici $\phi$ e $\psi$ (@def:golden-ratio), quindi $1 - x - x^2 = (1 - \phi x)(1 - \psi x)$. Dato che $\phi - \psi = \sqrt{5}$,
$$ \frac{1}{1 - \phi x} - \frac{1}{1 - \psi x} = \frac{(\phi - \psi) x}{(1 - \phi x)(1 - \psi x)} = \sqrt{5} \, F(x) . $$
Per l'@eq:gf-geometric, $F_n = (\phi^n - \psi^n)/\sqrt{5}$, che è la formula di Binet (@thm:binet).
:::

::: example ex:gf-repeated-root (Una radice ripetuta)
Sia $a_0 = 1$, $a_1 = 4$ e $a_n = 4a_{n-1} - 4a_{n-2}$ per $n \ge 2$. Qui $Q(x) = 1 - 4x + 4x^2 = (1 - 2x)^2$ e $P(x) = a_0 + (a_1 - 4a_0) x = 1$. Quindi $A(x) = \frac{1}{(1 - 2x)^2}$, e per l'@eq:gf-negative-powers $a_n = (n + 1) 2^n$. I primi termini $1, 4, 12, 32$ sono coerenti con la regola.
:::

## Regole con un termine aggiuntivo

Un termine aggiuntivo $f(n)$ nella regola aggiunge all'equazione la funzione generatrice di $f$. Se quella serie è un rapporto di polinomi, come per $f(n) = Q(n) s^n$ con $Q$ polinomio, il metodo funziona senza cambiamenti.

::: example ex:gf-extra-term (Un termine aggiuntivo)
Sia $a_0 = 1$ e $a_n = 2a_{n-1} + 3^n$ per $n \ge 1$. I passi 1 e 2 danno $A(x) - 1 = 2x A(x) + \frac{1}{1 - 3x} - 1$, quindi
$$ A(x) = \frac{1}{(1 - 2x)(1 - 3x)} = \frac{3}{1 - 3x} - \frac{2}{1 - 2x} , $$
dato che $3(1 - 2x) - 2(1 - 3x) = 1$. Quindi $a_n = 3^{n+1} - 2^{n+1}$. Verifica: $a_1 = 9 - 4 = 5 = 2 \cdot 1 + 3$.
:::

## Pagare con le monete

Le funzioni generatrici contano anche quando non c'è nessuna ricorrenza in vista. In quanti modi si possono pagare $n$ centesimi con monete da 1 e 2 centesimi, quando l'ordine delle monete non conta? Un modo di pagare è una coppia $(e_1, e_2)$ di interi $e_1, e_2 \ge 0$ con $e_1 + 2e_2 = n$. Le monete da 1 centesimo danno la serie $\sum_{e} x^{e} = \frac{1}{1 - x}$, le monete da 2 centesimi danno $\sum_e x^{2e} = \frac{1}{1 - x^2}$, e per il significato combinatorio del prodotto la risposta è
$$ [x^n] \frac{1}{(1 - x)(1 - x^2)} . $$
Qui $(1 - x)(1 - x^2) = (1 - x)^2 (1 + x)$, e i fratti semplici sono
$$ \frac{1}{(1 - x)^2 (1 + x)} = \frac{1/2}{(1 - x)^2} + \frac{1/4}{1 - x} + \frac{1/4}{1 + x} . $$
Quindi il numero di modi è $\frac{n + 1}{2} + \frac14 + \frac{(-1)^n}{4}$, che vale $\lfloor n/2 \rfloor + 1$. Un conteggio diretto dà la stessa risposta: il numero $e_2$ di monete da 2 centesimi varia da 0 a $\lfloor n/2 \rfloor$.

::: proposition prop:gf-change (Pagare con le monete)
Siano $v_1, \dots, v_s$ interi positivi distinti. Il numero di modi per pagare $n$ con monete di valori $v_1, \dots, v_s$, ciascuna usata un numero qualsiasi di volte e ignorando l'ordine, è
$$ [x^n] \frac{1}{(1 - x^{v_1}) (1 - x^{v_2}) \cdots (1 - x^{v_s})} . $$
:::

::: proof
Un modo di pagare è una tupla $(e_1, \dots, e_s)$ di interi $e_i \ge 0$, dove $e_i$ è il numero di monete di valore $v_i$, con $e_1 v_1 + \dots + e_s v_s = n$. Il fattore $\frac{1}{1 - x^{v_i}} = \sum_{e \ge 0} x^{e v_i}$ è la funzione generatrice delle scelte di $e_i$, contate per il loro valore $e_i v_i$. Per la @prop:convolution-product, il coefficiente di $x^n$ nel prodotto è il numero di tuple con valore totale $n$.
:::

::: lean prop:gf-change
:::

Con le cinque monete da 1, 5, 10, 25 e 50 centesimi, un computer moltiplica le cinque serie fino a $x^{100}$. Trova 292 modi per pagare un dollaro, e senza la moneta da 50 centesimi ce ne sono 242. La funzione `Change` di `examples/D1/partitions` fa questo, un fattore alla volta, come la Sezione 5 spiega per le partizioni.

::: check chk:gf-recurrences
1. Trova $Q(x)$ e $P(x)$ del @thm:gf-rational per $a_n = 3a_{n-1} - 2a_{n-2}$ con $a_0 = 2$ e $a_1 = 3$.
2. Scomponi $\frac{1}{(1 - x)(1 - 2x)}$ in fratti semplici e trova i suoi coefficienti.
3. In quanti modi si possono pagare 10 centesimi con monete da 1 e 2 centesimi?
:::
