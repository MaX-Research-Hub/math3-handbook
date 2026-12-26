---
title: Caratteri di Dirichlet
source: content/N8-fourier-analysis/09-finite-abelian-groups/04-fagr-dirichlet.md
source_hash: "2d5b1686"
translator: agent
reviewed_by: ""
---

Esistono infiniti numeri primi che finiscono con la cifra $7$? A Dirichlet serviva un modo per selezionare i primi di una classe di resto in una somma su tutti i primi.

Sia $q \ge 1$. Le classi $a$ modulo $q$ con $\gcd(a, q) = 1$ formano il gruppo moltiplicativo $(\mathbb{Z}/q\mathbb{Z})^\times$. Ha $\varphi(q)$ elementi (@def:euler-phi). Per $q = 1$ è il gruppo con un solo elemento.

::: definition def:fagr-dirichlet-character (Carattere di Dirichlet)
Sia $\chi$ un carattere di $(\mathbb{Z}/q\mathbb{Z})^\times$. La funzione su $\mathbb{Z}$, indicata ancora con $\chi$, definita da
$$ \chi(n) = \begin{cases} \chi(n \bmod q) & \text{se }  \gcd(n, q) = 1 , \\ 0 & \text{altrimenti} \end{cases} $$ {#eq:fagr-dirichlet-character}
è un **carattere di Dirichlet** modulo $q$.
:::

::: lean def:fagr-dirichlet-character
:::

Un [[dirichlet-character|carattere di Dirichlet]] ha periodo $q$, e $\chi(mn) = \chi(m)\chi(n)$ per tutti gli interi $m, n$: se uno dei due ha un fattore comune con $q$ maggiore di $1$, ce l'ha anche $mn$, ed entrambi i membri sono $0$. Per l'@eq:fagr-dual-size esistono $\varphi(q)$ caratteri di Dirichlet modulo $q$. Quello che viene dal carattere banale è $\chi_0$. Vale $1$ per gli $n$ con $\gcd(n, q) = 1$ e $0$ per gli altri.

::: example ex:fagr-mod-five (I caratteri modulo 5)
Le potenze di $2$ modulo $5$ sono $2^0 = 1$, $2^1 = 2$, $2^2 = 4$, $2^3 = 3$, e di nuovo $2^4 = 1$. Quindi $m \mapsto 2^m$ è un isomorfismo da $\mathbb{Z}/4\mathbb{Z}$ a $(\mathbb{Z}/5\mathbb{Z})^\times$. Per la @prop:fagr-cyclic-characters i caratteri sono dati da $\chi_k(2^m) = i^{km}$ per $k = 0, 1, 2, 3$:

| $n \bmod 5$ | $0$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- | --- |
| $\chi_0(n)$ | $0$ | $1$ | $1$ | $1$ | $1$ |
| $\chi_1(n)$ | $0$ | $1$ | $i$ | $-i$ | $-1$ |
| $\chi_2(n)$ | $0$ | $1$ | $-1$ | $-1$ | $1$ |
| $\chi_3(n)$ | $0$ | $1$ | $-i$ | $i$ | $-1$ |

Il carattere $\chi_2$ vale $1$ nei quadrati $1$ e $4$, e $-1$ in $2$ e $3$. La @fig:fagr-dirichlet mostra due periodi.
:::

::: figure fig:fagr-dirichlet {fig=n8-fagr-dirichlet width=0.9}
I quattro caratteri di Dirichlet modulo $5$ in $n = 0, \dots, 9$, costruiti a partire dal generatore $2$ di $(\mathbb{Z}/5\mathbb{Z})^\times$, le cui potenze danno tutti gli elementi del gruppo. Valori uguali hanno lo stesso colore, e i valori nei multipli di $5$ sono $0$. Lo schema si ripete dopo cinque colonne.
:::

::: proposition prop:fagr-progression (Una classe di resto come combinazione lineare di caratteri)
Sia $\gcd(a, q) = 1$. Per ogni intero $n$
$$ \frac{1}{\varphi(q)} \sum_{\chi} \overline{\chi(a)} \, \chi(n) = \begin{cases} 1 & \text{se }  n \equiv a \pmod q , \\ 0 & \text{altrimenti,} \end{cases} $$ {#eq:fagr-progression}
dove $\chi$ percorre i $\varphi(q)$ caratteri di Dirichlet modulo $q$.
:::

::: proof
Se $\gcd(n, q) = 1$, questa è l'@eq:fagr-dual-orthogonality sul gruppo $G = (\mathbb{Z}/q\mathbb{Z})^\times$, per le classi di $a$ e $n$. Se $\gcd(n, q) > 1$, allora tutti i $\chi(n) = 0$, e $n \equiv a$ è impossibile perché $\gcd(a, q) = 1$.
:::

::: lean prop:fagr-progression
:::

Per $q = 5$ e $a = 2$ i valori $\overline{\chi_k(2)}$ sono $1, -i, -1, i$. In $n = 2$ la somma è $\frac14(1 + 1 + 1 + 1) = 1$, e in $n = 3$ è $\frac14(1 - 1 + 1 - 1) = 0$.

## Primi in progressioni

Il teorema di Dirichlet dice che per $\gcd(a, q) = 1$ esistono infiniti primi $p \equiv a \pmod q$ [@dirichlet1837]. Vediamo dove entrano in gioco i caratteri, senza dimostrare il passo più difficile. Per $s > 1$ reale la serie $\sum_p p^{-s}$ sui primi converge. Moltiplica l'@eq:fagr-progression, con $n = p$, per $p^{-s}$ e somma su tutti i primi. Tutte le serie convergono assolutamente, quindi
$$ \sum_{p \equiv a \, (q)} \frac{1}{p^s} = \frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \sum_p \frac{\chi(p)}{p^s} . $$ {#eq:fagr-prime-sum}
Il termine con $\chi_0$ è $\frac{1}{\varphi(q)} \sum_{p \nmid q} p^{-s}$. Tende a infinito per $s \to 1$, perché $\sum_p \frac1p$ diverge per un teorema di Eulero. Se tutti gli altri termini restano limitati, anche il primo membro tende a infinito, e allora i suoi termini sono infiniti.

Per $\chi \ne \chi_0$ Dirichlet confrontò la somma interna con il logaritmo di
$$ L(s, \chi) = \sum_{n=1}^\infty \frac{\chi(n)}{n^s} . $$ {#eq:fagr-l-series}
Per l'ortogonalità i valori di $\chi$ su un periodo hanno somma $0$. Quindi le somme parziali di $\chi(n)$ sono limitate, e per sommazione per parti la serie converge per ogni $s > 0$ a una funzione continua. La somma sui primi nell'@eq:fagr-prime-sum differisce da un logaritmo di $L(s, \chi)$ di una quantità limitata. Resta quindi limitata per $s \to 1$ purché
$$ L(1, \chi) \ne 0 \quad \text{per ogni }  \chi \ne \chi_0 . $$ {#eq:fagr-nonvanishing}
Questo è il passo difficile. Per il carattere $\chi_2$ modulo $5$ il valore è $1 - \frac12 - \frac13 + \frac14 + \cdots = 0.4304\ldots$. T1, *Teoria elementare dei numeri*, dimostra il caso $a = 1$ del teorema senza caratteri; la dimostrazione dell'@eq:fagr-nonvanishing si trova in T3, *Teoria analitica dei numeri*.

I $168$ primi fino a $1000$ comprendono il $5$ e poi $40$, $47$, $42$, $38$ primi nelle classi $1, 2, 3, 4$ modulo $5$. Fino a $10^6$ i quattro numeri sono $19617$, $19622$, $19665$ e $19593$, quindi i primi si dividono quasi in parti uguali tra le classi. Per l'ultima cifra $7$ usa $q = 10$ e $a = 7$.

::: check chk:fagr-dirichlet
1. Quanti caratteri di Dirichlet ci sono modulo $12$?
2. Per quali $n$ vale $\chi_1(n) = -1$, dove $\chi_1$ è il carattere modulo $5$ della tabella?
3. Perché l'@eq:fagr-progression non vale quando $\gcd(a, q) > 1$ e $n = a$?
:::
