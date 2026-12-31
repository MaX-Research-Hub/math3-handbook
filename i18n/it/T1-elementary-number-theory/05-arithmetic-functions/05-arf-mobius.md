---
title: Inversione di Möbius
source: content/T1-elementary-number-theory/05-arithmetic-functions/05-arf-mobius.md
source_hash: "4505c771"
translator: agent
reviewed_by: ""
---

La funzione costante $\mathbf{1}$ ha $\mathbf{1}(1) = 1$, quindi ha un inverso di Dirichlet. L'inverso è la funzione di Möbius. Basta questo fatto per invertire ogni somma sui divisori.

::: proposition prop:arf-mobius-sum (La somma di mu sui divisori)
Per ogni $n \geq 1$,
$$
\sum_{d \mid n} \mu(d) = \begin{cases} 1 & \text{se } n = 1, \\ 0 & \text{se } n > 1. \end{cases}
$$
In altre parole, $\mu * \mathbf{1} = \varepsilon$.
:::

::: proof
Tutti e due i membri sono funzioni moltiplicative, il primo membro per il @thm:arf-multiplicative-sum. Per una potenza di un primo $p^a$ con $a \geq 1$, il primo membro è $\mu(1) + \mu(p) = 1 - 1 = 0$, poiché $\mu(p^j) = 0$ per $j \geq 2$. Ciò coincide con $\varepsilon(p^a) = 0$.
:::

Per vederlo direttamente, sia $n > 1$ con $r \geq 1$ fattori primi distinti. I divisori privi di quadrati di $n$ sono i prodotti di sottinsiemi di questi primi, e quelli con $j$ fattori sono $\binom{r}{j}$. Quindi la somma è $\sum_j (-1)^j \binom{r}{j} = (1 - 1)^r = 0$.

::: theorem thm:arf-mobius-inversion (Inversione di Möbius)
Siano $f$ e $g$ funzioni aritmetiche. Allora
$$
g(n) = \sum_{d \mid n} f(d) \ \text{ per ogni } n \quad \text{se e solo se} \quad f(n) = \sum_{d \mid n} \mu(d) \, g(n/d) \ \text{ per ogni } n .
$$
:::

::: proof
Il primo enunciato dice $g = f * \mathbf{1}$, il secondo dice $f = g * \mu$. Se $g = f * \mathbf{1}$, allora $g * \mu = f * (\mathbf{1} * \mu) = f * \varepsilon = f$ per la @prop:arf-convolution-rules e la @prop:arf-mobius-sum. Se $f = g * \mu$, allora $f * \mathbf{1} = g * (\mu * \mathbf{1}) = g$ nello stesso modo.
:::

Questa equivalenza è la **formula di inversione di Möbius**. Möbius la trovò nel 1832, in un articolo sull'inversione di serie [@mobius1832]. Ogni volta che una quantità $g(n)$ è una somma di una quantità più semplice $f(d)$ sui divisori $d$ di $n$, la formula recupera $f$. La @fig:arf-mobius mostra i valori di $\mu$ che la formula usa.

::: figure fig:arf-mobius {fig=t1-arf-mobius width=0.95}
La funzione di Möbius per $n \leq 100$: una tacca blu verso l'alto dove $\mu(n) = 1$ (31 volte), una tacca verde verso il basso dove $\mu(n) = -1$ (30 volte) e un punto grigio dove $\mu(n) = 0$ (39 volte). La linea arancione è la somma parziale $M(n) = \mu(1) + \dots + \mu(n)$, che qui resta tra $-4$ e 2.
:::

La somma parziale $M(x) = \sum_{n \leq x} \mu(n)$ è la funzione di Mertens. Nella figura resta piccola. Si sa che «$M(x)/x$ tende a 0» è equivalente al teorema dei numeri primi, che il Capitolo 10 enuncia.

::: proposition prop:arf-phi-mobius (Phi per inversione)
Per ogni $n \geq 1$,
$$
\varphi(n) = \sum_{d \mid n} \mu(d) \, \frac{n}{d} = n \prod_{p \mid n} \Big( 1 - \frac{1}{p} \Big) .
$$
:::

::: proof
Il @thm:ord-sum-phi dice $\mathrm{id} = \varphi * \mathbf{1}$, quindi $\varphi = \mathrm{id} * \mu$ per il @thm:arf-mobius-inversion. Questa è la somma. Solo i divisori privi di quadrati contribuiscono, e questi sono i prodotti dei sottinsiemi dei primi di $n$. Quindi la somma è $n$ volte lo sviluppo del prodotto $\prod_{p \mid n} (1 - 1/p)$.
:::

::: example ex:arf-mangoldt-inversion (La funzione di von Mangoldt per inversione)
Sia $n = p_1^{a_1} \cdots p_r^{a_r}$. I divisori $d$ con $\Lambda(d) \neq 0$ sono le potenze $p_i^j$ con $1 \leq j \leq a_i$, e ognuna contribuisce $\log p_i$. Quindi
$$
\sum_{d \mid n} \Lambda(d) = \sum_{i=1}^{r} a_i \log p_i = \log n .
$$
Per inversione, $\Lambda(n) = \sum_{d \mid n} \mu(d) \log(n/d) = -\sum_{d \mid n} \mu(d) \log d$, dove l'ultimo passaggio usa $\sum_{d \mid n} \mu(d) \log n = 0$ per $n > 1$. Il Capitolo 10 parte da questa identità.
:::

## Collane e polinomi irriducibili

F1 ha dimostrato il piccolo teorema di Fermat contando stringhe di perline (la @fig:necklaces). L'inversione di Möbius estende quel conteggio a qualsiasi lunghezza. Fissa $a$ colori. Una stringa $s = (c_0, \dots, c_{n-1})$ è primitiva se tutte le sue $n$ rotazioni sono diverse.

::: proposition prop:arf-irreducible-count (Stringhe primitive e collane)
Sia $P_a(n)$ il numero di stringhe primitive di lunghezza $n$ in $a$ colori. Allora
$$
\sum_{d \mid n} P_a(d) = a^n, \qquad P_a(n) = \sum_{d \mid n} \mu(d) \, a^{n/d} ,
$$
e $n$ divide $P_a(n)$. Il quoziente $P_a(n)/n$ è il numero di collane primitive, cioè le classi di stringhe primitive rispetto alla rotazione.
:::

::: proof
Sia $s$ una stringa di lunghezza $n$. Chiama $k$ un periodo di $s$ se la rotazione di $k$ posizioni lascia $s$ invariata, per $0 < k \leq n$. La somma di due periodi, ridotta modulo $n$, è di nuovo un periodo, oppure 0. Sia $d$ il periodo minimo. Dividendo qualsiasi periodo $k$ per $d$ si ottiene un resto che è di nuovo un periodo oppure 0, ed è minore di $d$, quindi è 0. Così i periodi sono i multipli di $d$, e $d \mid n$ poiché $n$ è un periodo.

Quindi $s$ è il blocco $(c_0, \dots, c_{d-1})$ ripetuto $n/d$ volte, e questo blocco è una stringa primitiva di lunghezza $d$. Viceversa, ogni blocco primitivo di lunghezza $d \mid n$, ripetuto, dà una stringa di periodo minimo $d$. Ordinare tutte le $a^n$ stringhe secondo il loro periodo minimo dà la prima formula, e il @thm:arf-mobius-inversion dà la seconda. Le rotazioni di una stringa primitiva sono primitive e tutte diverse, quindi le stringhe primitive si raggruppano in classi di esattamente $n$ elementi.
:::

Per un primo $n = p$, la formula dà $P_a(p) = a^p - a$, e $p \mid a^p - a$ è di nuovo il piccolo teorema di Fermat. Per $a = 2$ e $n = 1, \dots, 8$, i numeri di collane primitive sono $2, 1, 2, 3, 6, 9, 18, 30$. Per esempio $n = 4$ dà $(16 - 4)/4 = 3$: le classi di $0001$, $0011$ e $0111$.

Gli stessi numeri contano i polinomi. Sia $N_p(n)$ il numero di polinomi irriducibili monici di grado $n$ modulo un primo $p$. Un teorema sui campi finiti, dimostrato in A5, dice che $x^{p^n} - x$ è il prodotto di tutti i polinomi irriducibili monici modulo $p$ il cui grado divide $n$. Confrontando i gradi ottieni $\sum_{d \mid n} d \, N_p(d) = p^n$, e l'inversione di Möbius dà
$$
N_p(n) = \frac{1}{n} \sum_{d \mid n} \mu(d) \, p^{n/d} = \frac{P_p(n)}{n} .
$$
Quindi ci sono tanti polinomi irriducibili di grado $n$ modulo $p$ quante collane primitive di lunghezza $n$ in $p$ colori. Modulo 2 ce ne sono 3 di grado 4: $x^4 + x + 1$, $x^4 + x^3 + 1$ e $x^4 + x^3 + x^2 + x + 1$. I test del pacchetto `arith` elencano tutti i polinomi monici di piccolo grado modulo 2, 3 e 5, eliminano i prodotti e confrontano i conteggi con la formula.

## Una forma moltiplicativa

L'inversione di Möbius ha una gemella moltiplicativa. Se $F$ e $G$ assumono valori positivi, allora $G(n) = \prod_{d \mid n} F(d)$ per ogni $n$ esattamente quando $F(n) = \prod_{d \mid n} G(n/d)^{\mu(d)}$ per ogni $n$. Prendi i logaritmi e applica il @thm:arf-mobius-inversion a $\log F$ e $\log G$. Il Capitolo 10 studia i polinomi ciclotomici $\Phi_n(x)$, definiti da $x^n - 1 = \prod_{d \mid n} \Phi_d(x)$. La forma moltiplicativa dà
$$
\Phi_n(x) = \prod_{d \mid n} \big( x^{n/d} - 1 \big)^{\mu(d)}, \qquad \text{quindi} \quad \Phi_6(x) = \frac{(x^6 - 1)(x - 1)}{(x^3 - 1)(x^2 - 1)} = x^2 - x + 1 .
$$

::: check chk:arf-mobius
1. Calcola $\sum_{d \mid 60} \mu(d)$ e $\sum_{d \mid 60} \mu(d) \, 60/d$.
2. Usa la @prop:arf-irreducible-count per contare le collane primitive di lunghezza 6 in 2 colori, ed elencale.
3. Conta i polinomi irriducibili monici di grado 2 modulo 5 e di grado 3 modulo 3.
:::
