---
title: Divide et impera
source: content/D1-discrete-mathematics/16-asymptotics/05-master-theorem.md
source_hash: "72fed018"
translator: agent
reviewed_by: ""
---

La ricerca binaria e l'ordinamento per fusione seguono un piano chiamato divide et impera. Dividi l'input in parti della stessa dimensione, risolvi ogni parte con lo stesso metodo e combina le risposte. Se un input di dimensione $n$ comporta $a$ chiamate su input di dimensione $n/b$, e la divisione e la combinazione richiedono $f(n)$ passi, allora il tempo di esecuzione soddisfa
$$ T(n) = a \, T(n/b) + f(n) . $$ {#eq:asy-divide-conquer}
Nella ricerca binaria si ha $a = 1$, $b = 2$ e $f(n) = 1$: un confronto, poi una metà. Nell'ordinamento per fusione si ha $a = 2$, $b = 2$ e $f(n) = n$. Questa sezione risolve queste ricorrenze, come annunciato nel Capitolo 6.

## Un terzo esempio

Due numeri con $n$ cifre ciascuno si possono moltiplicare con il metodo della scuola con circa $n^2$ prodotti tra cifre. Nel 1960 A. Karatsuba trovò un metodo più veloce [@karatsuba1962]. Sia $n$ pari e $B = 10^{n/2}$, e scrivi i numeri come $x = x_1 B + x_0$ e $y = y_1 B + y_0$, con $x_0, x_1, y_0, y_1$ di $n/2$ cifre. Allora
$$ x y = x_1 y_1 B^2 + (x_1 y_0 + x_0 y_1) B + x_0 y_0 , $$
e il coefficiente centrale è
$$ x_1 y_0 + x_0 y_1 = (x_1 + x_0)(y_1 + y_0) - x_1 y_1 - x_0 y_0 . $$
Bastano quindi tre prodotti tra numeri di circa $n/2$ cifre: $x_1 y_1$, $x_0 y_0$ e $(x_1 + x_0)(y_1 + y_0)$. Le addizioni e gli spostamenti dovuti alle potenze di $B$ richiedono $c n$ passi. Se ciascuno dei tre prodotti è calcolato con lo stesso metodo, il tempo di esecuzione soddisfa $T(n) = 3 T(n/2) + c n$. È meglio di $n^2$?

## Il teorema master

Risolviamo l'@eq:asy-divide-conquer quando $f(n)$ è una costante per una potenza di $n$, e prima di tutto per le dimensioni $n = b^k$, dove la divisione dà sempre un intero. La @fig:master-cases mostra l'idea. Sviluppa la ricorrenza in un albero di chiamate: la radice esegue $f(n)$ passi, i suoi $a$ figli eseguono ciascuno $f(n/b)$ passi, gli $a^2$ nipoti eseguono ciascuno $f(n/b^2)$ passi, e così via. La risposta dipende dal fatto che il lavoro per livello decresca, rimanga invariato o cresca dalla radice alle foglie.

::: figure fig:master-cases {fig=d1-master-cases width=1.0}
I tre casi del teorema master come alberi di chiamate. La barra a destra di ogni livello mostra il lavoro del livello. (a) I livelli si riducono del fattore $1/2$, e la radice domina. (b) Tutti i livelli eseguono lo stesso lavoro $n$. (c) I livelli crescono del fattore 2, e le foglie dominano.
:::

::: theorem thm:master-theorem (Il teorema master, forma semplice)
Siano $a \ge 1$ e $b \ge 2$ e $d \ge 0$ interi, e siano $c > 0$ e $c_0 \ge 0$ numeri reali. Sia $T(1) = c_0$ e
$$ T(n) = a \, T(n/b) + c \, n^d \qquad \text{per } n = b, b^2, b^3, \dots $$
Allora, per $n$ che percorre le potenze di $b$,
$$ T(n) = \begin{cases} \Theta(n^d) & \text{se } a < b^d , \\ \Theta(n^d \log n) & \text{se } a = b^d , \\ \Theta(n^{\log_b a}) & \text{se } a > b^d . \end{cases} $$
Qui $n^{\log_b a}$ significa $a^k$ per $n = b^k$.
:::

::: proof
Sia $n = b^k$ con $k \ge 1$. Applica la ricorrenza $k$ volte:
$$ T(b^k) = c \, b^{dk} + a \, T(b^{k-1}) = c \, b^{dk} + a c \, b^{d(k-1)} + a^2 \, T(b^{k-2}) = \dots = a^k c_0 + c \sum_{j=0}^{k-1} a^j \, b^{d(k-j)} . $$
Il termine di indice $j$ è il lavoro del livello $j$ dell'albero: $a^j$ chiamate su input di dimensione $b^{k-j}$. Sia $r = a / b^d$, il fattore da un livello al successivo. Allora $a^j b^{d(k-j)} = b^{dk} r^j = n^d r^j$, e
$$ T(n) = a^k c_0 + c \, n^d \sum_{j=0}^{k-1} r^j . $$ {#eq:asy-master-sum}
La somma è una somma geometrica.

Se $r < 1$, la somma è compresa tra il suo primo termine 1 e $1/(1 - r)$. Inoltre $a^k = r^k b^{dk} \le n^d$. Quindi $c \, n^d \le T(n) \le (c_0 + c/(1 - r)) \, n^d$, e $T(n) = \Theta(n^d)$.

Se $r = 1$, allora $a^k = b^{dk} = n^d$, e ciascuno dei $k$ termini della somma è 1. Quindi $T(n) = n^d (c_0 + c k)$ con $k = \log_b n$. Per $n \ge b$ si ha $k \ge 1$, quindi $c \, n^d \log_b n \le T(n) \le (c_0 + c) \, n^d \log_b n$, e $T(n) = \Theta(n^d \log n)$.

Se $r > 1$, la somma è $(r^k - 1)/(r - 1) \le r^k/(r - 1)$, e $n^d r^k = b^{dk} r^k = a^k$. Quindi $T(n) \le (c_0 + c/(r - 1)) \, a^k$. Per una stima dal basso, considera l'ultimo termine $j = k - 1$ della somma: $T(n) \ge c \, n^d r^{k-1} = (c/r) \, a^k$. Quindi $T(n) = \Theta(a^k)$.
:::

::: lean thm:master-theorem
:::

La dimostrazione dice più di quanto affermi il teorema. Nel primo caso il lavoro alla radice, $c n^d$, determina già la crescita. Nel terzo caso la determinano le $a^k$ foglie dell'albero, ed è $a^k = n^{\log_b a}$ poiché $\log_b n = k$.

::: example ex:asy-master-examples (Quattro ricorrenze)
- Ricerca binaria: $a = 1$, $b = 2$, $d = 0$. Qui $a = b^d = 1$, quindi $T(n) = \Theta(\log n)$.
- Ordinamento per fusione: $a = 2$, $b = 2$, $d = 1$. Qui $a = b^d$, quindi $T(n) = \Theta(n \log n)$, come abbiamo trovato nella Sezione 4.
- Karatsuba: $a = 3$, $b = 2$, $d = 1$. Qui $a > b^d$, quindi $T(n) = \Theta(n^{\log_2 3})$, e $\log_2 3 \approx 1.585$. È molto meno di $n^2$ per $n$ grande.
- Il metodo di Strassen moltiplica due matrici $n \times n$ con 7 prodotti di matrici di dimensione $n/2$, invece di 8 [@strassen1969]. Quindi $T(n) = 7 T(n/2) + c n^2$, con $a = 7 > 4 = b^d$, e $T(n) = \Theta(n^{\log_2 7})$, con $\log_2 7 \approx 2.807$, meno dell'esponente 3 del metodo usuale.
:::

## Tutte le dimensioni

Il teorema parla solo delle potenze di $b$. Gli input reali hanno tutte le dimensioni, e le ricorrenze contengono allora $\lfloor n/b \rfloor$ e $\lceil n/b \rceil$. Quando $T$ è non decrescente, le potenze di $b$ bastano.

::: corollary cor:asy-master-all-n (Teorema master per tutte le dimensioni)
Sia $T(n)$ definito per ogni $n \ge 1$ e non decrescente, e soddisfi le ipotesi del @thm:master-theorem per le potenze di $b$. Allora la conclusione del teorema vale per ogni $n \ge b$, dove $n^{\log_b a}$ significa $a^{\log_b n}$.
:::

::: proof
Lasciamo la dimostrazione all'@exr:asy-master-all-n.
:::

::: lean cor:asy-master-all-n
:::

In pratica si verifica spesso direttamente dall'algoritmo che $T$ è non decrescente. Per esempio, nella ricerca binaria un input più grande non richiede mai meno passi nel caso peggiore, poiché l'intervallo di una lista più lunga non è mai più corto.

::: pitfall pit:asy-master-not-all (Non tutte le ricorrenze rientrano)
Il teorema richiede $f(n) = c n^d$. Per $T(n) = 2 T(n/2) + n \log_2 n$ il lavoro al livello $j$ è $n (\log_2 n - j)$, che non è costante e nemmeno cambia di un fattore costante da un livello all'altro. Sommando i livelli ottieni $\Theta(n \log^2 n)$, un caso che la forma semplice non copre. Le ricorrenze con parti di dimensioni diverse, come $T(n) = T(n/3) + T(2n/3) + n$, richiedono il teorema di Akra e Bazzi (@exr:asy-akra-bazzi).
:::

::: check chk:asy-master
1. Risolvi $T(n) = 4 T(n/2) + n^2$, $T(n) = 8 T(n/2) + n^2$ e $T(n) = T(n/2) + n$ con il teorema master.
2. Nella dimostrazione, quale livello dell'albero esegue più lavoro quando $r > 1$?
3. Un metodo divide un problema in 9 parti di un terzo della dimensione e le combina in $c n^2$ passi. Qual è il suo tempo di esecuzione?
:::
