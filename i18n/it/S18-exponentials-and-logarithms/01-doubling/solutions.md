---
title: Soluzioni
source: content/S18-exponentials-and-logarithms/01-doubling/solutions.md
source_hash: "1d344419"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dbl-chessboard
1. La casella 10 contiene $2^9 = 512$ chicchi. Le caselle da 1 a 10 contengono $2^{10} - 1 = 1023$ chicchi.
2. $1024 = 2^{10}$, quindi la somma è $1 + 2 + \dots + 2^{10} = 2^{11} - 1 = 2047$.
3. $2^{30} = \left(2^{10}\right)^3 \approx 10^9$. Il valore esatto $1\,073\,741\,824$ è maggiore, poiché $1024 > 1000$.
4. Dopo $n$ giorni Lan ha $2^n - 1$ monete. Poiché $2^9 - 1 = 511$ e $2^{10} - 1 = 1023$, il totale supera 1000 per la prima volta il giorno 10.
:::

::: answer chk:dbl-growth-factor
1. $7 \cdot 2^n$, e $7 \cdot 2^5 = 224$.
2. I rapporti sono $\frac64 = \frac96 = \frac{13.5}{9} = 1.5$. Quindi sì: $Q_n = 4 \cdot 1.5^n$.
3. $1.08$, e $2$.
4. $1.05^2 = 1.1025$, quindi il prezzo è cresciuto del 10.25%.
:::

::: answer chk:dbl-halving
1. Il fattore di decadimento è $0.85$, quindi il valore è $12\,000 \cdot 0.85^n$.
2. I rapporti sono $\frac{54}{81} = \frac{36}{54} = \frac{24}{36} = \frac23$. Quindi $Q_n = 81 \cdot \left(\frac23\right)^n$.
3. Serve $2^n > 1000$. Poiché $2^9 = 512$ e $2^{10} = 1024$, servono dieci dimezzamenti.
4. Il fattore $0.5$ viene annullato dal fattore $2$, un aumento del 100%.
:::

::: answer chk:dbl-linear
1. Confrontiamo $1000 + 50n$ con $3^n$. Per $n = 6$: $1300 > 729$. Per $n = 7$: $1350 < 2187$. La seconda riga supera la prima al passo 7.
2. $1.5^4 = 5.0625$ e $1 + 4 \cdot 0.5 = 3$. Il divario è $2.0625$.
3. $(1 - 4)^3 = -27$ e $1 + 3 \cdot (-4) = -11$. Poiché $-27 < -11$, la disuguaglianza non vale per $r = -4$.
4. Sì. Qui $\frac{1}{0.9} = 1 + \frac19$, quindi $r = \frac19$, e la dimostrazione richiede $n > \frac{1}{r\varepsilon} = 9000$. Quindi $n = 9001$ va bene. In realtà basta già $n = 66$.
:::

::: answer chk:dbl-back-in-time
1. $640 \cdot 2^{-4} = 40$.
2. $\left(\frac13\right)^{-2} = 9$ e $3^{-2} = \frac19$.
3. $1.02^{12} \approx 1.268$.
4. Due ore sono 4 passi di 30 minuti, quindi il fattore è $3^4 = 81$. Per 15 minuti serve $c^2 = 3$, quindi $c = \sqrt3 \approx 1.732$.
:::

## Esercizi

::: solution exr:dbl-squares
La casella $n$ contiene $2^{n-1}$ chicchi: 16 nella casella 5, $2^{11} = 2048$ nella casella 12 e $2^{19} = 524\,288$ nella casella 20. Le caselle da 1 a 20 contengono $2^{20} - 1 = 1\,048\,575$ chicchi.
:::

::: solution exr:dbl-tables
(a) Rapporti 5: $Q_n = 2 \cdot 5^n$, una crescita. (b) Rapporti $\frac34$: $Q_n = 64 \cdot 0.75^n$, un decadimento. (c) Rapporti 4, poi $\frac94$: nessun fattore fisso. (d) Rapporti $0.7$, poi $\frac47$: nessun fattore fisso. Le differenze sono tutte $-3$, quindi questa riga è lineare.
:::

::: solution exr:dbl-factors
(a) $1.12$, crescita. (b) $0.88$, decadimento. (c) $3$, crescita. (d) $0.975$, decadimento.
:::

::: solution exr:dbl-values
$P_0 = 3$, $P_4 = 48$, $P_{10} = 3072$. $R_0 = 50$, $R_1 = 40$, $R_3 = 50 \cdot 0.512 = 25.6$.
:::

::: solution exr:dbl-past
$Q(-1) = 24$, $Q(-3) = 6$ e $Q(-4) = 3$. Sono i valori della quantità 1, 3 e 4 anni fa.
:::

::: solution exr:dbl-fold-metre
Dopo 7 pieghe lo spessore è $128 \cdot 0.1 = 12.8$ mm. Serve $2^n \cdot 0.1 > 1000$, cioè $2^n > 10\,000$. Poiché $2^{13} = 8192$ e $2^{14} = 16\,384$, la risposta è 14 pieghe.
:::

::: solution exr:dbl-half-sum
Dividi l'identità $1 + 2 + \dots + 2^{n-1} = 2^n - 1$ per $2^n$. I termini a sinistra diventano $\frac{1}{2^n}, \frac{1}{2^{n-1}}, \dots, \frac12$, e a destra diventa $1 - \frac{1}{2^n}$.
:::

::: solution exr:dbl-triple-sum
(a) Sia $S = 1 + 3 + \dots + 3^{n-1}$. Allora $3S = 3 + 9 + \dots + 3^n$, e $3S - S = 3^n - 1$. Quindi $2S = 3^n - 1$. (b) Allo stesso modo, $bS - S = b^n - 1$, quindi $(b - 1)S = b^n - 1$. Dividi per $b - 1 \ne 0$.
:::

::: solution exr:dbl-two-values
$ab^2 = 18$ e $ab^5 = 486$. Dividendo si ottiene $b^3 = 27$, quindi $b = 3$, e poi $a = \frac{18}{9} = 2$.
:::

::: solution exr:dbl-offers
Nell'anno $n + 1$, il lavoro A paga $2000 + 100n$ e il lavoro B paga $2000 \cdot 1.04^n$. Per $n = 11$: $3100$ e circa $3079$. Per $n = 12$: $3200$ e circa $3202$. Il lavoro B paga di più per la prima volta nell'anno 13.
:::

::: solution exr:dbl-up-down
Entrambi terminano a $1.1 \cdot 0.9 = 0.9 \cdot 1.1 = 0.99$ volte il valore iniziale, l'1% in meno. In generale, con $q = \frac{p}{100}$, il fattore è $(1 + q)(1 - q) = 1 - q^2 < 1$, poiché $q \ne 0$.
:::

::: solution exr:dbl-bernoulli-two
Per $n = 0$ entrambi i membri valgono 1. Supponiamo che la disuguaglianza valga per $n$. Moltiplica per $1 + r \ge 1 > 0$:
$$ (1 + r)^{n+1} \ge \left(1 + nr + \tfrac{n(n-1)}{2} r^2\right)(1 + r) = 1 + (n + 1)r + \left(\tfrac{n(n-1)}{2} + n\right) r^2 + \tfrac{n(n-1)}{2} r^3. $$
Qui $\frac{n(n-1)}{2} + n = \frac{(n+1)n}{2}$, e l'ultimo termine non è negativo. Quindi la disuguaglianza vale per $n + 1$.
:::

::: solution exr:dbl-medicine-tenth
Serve $0.7^n < 0.1$. Poiché $0.7^6 \approx 0.118$ e $0.7^7 \approx 0.082$, la risposta è 7 ore. Non dipende dalla dose, perché la dose $a$ si semplifica in $a \cdot 0.7^n < 0.1a$.
:::

::: solution exr:dbl-century
Un secolo è fatto di 4 passi di 25 anni, quindi il fattore è $2^4 = 16$. Nel 2000: 16 milioni. Nel 1850, due passi indietro: $10^6 \cdot 2^{-2} = 250\,000$.
:::

::: hint exr:dbl-rows
(a) Usa la @prop:dbl-sum per le caselle da 1 a $8k$ e per le caselle da 1 a $8k - 8$, e sottrai. (b) L'ultima riga contiene $2^{64} - 2^{56}$ chicchi. Confronta con $2^{64} - 1$.
:::

::: hint exr:dbl-hanoi
Per liberare il disco più grande, gli altri $n$ dischi devono tutti trovarsi su un unico perno. Questo richiede almeno $M_n$ mosse, poi una mossa per il disco più grande, poi almeno $M_n$ mosse per portare gli altri sopra di esso. Poi usa il metodo della @prop:dbl-sum, oppure dimostra che $M_n + 1$ raddoppia a ogni passo.
:::

::: hint exr:dbl-equality
Guarda il termine $nr^2$ che la dimostrazione della @prop:dbl-bernoulli trascura. Prova prima con $n = 0$, $n = 1$ e $r = 0$.
:::

::: hint exr:dbl-slow-factor
Prendi $b = 1.01$, $c = 0$ e $d = 1000$. La dimostrazione scarta i termini con $r^3, r^4, \dots$, e per $r = 0.01$ contano solo quando $n$ è grande.
:::

::: hint exr:dbl-squaring
(a) $\left(2^{k-1}\right)^2 = 2^{2k-2}$. (b) La catena è 2, 3, 5, 9, 17, 33, e un altro elevamento al quadrato dà $2^{64}$. (c) Conta cinque elevamenti al quadrato e poi i prodotti dei sei fattori.
:::
