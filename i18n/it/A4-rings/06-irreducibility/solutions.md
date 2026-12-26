---
title: Soluzioni
source: content/A4-rings/06-irreducibility/solutions.md
source_hash: "a0481cef"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:irrt-small-degree
1. I candidati sono $\pm 1$ e $\pm 3$, e $f(-1) = -1 - 2 + 3 = 0$. Quindi $x^3 + 2x + 3 = (x + 1)(x^2 - x + 3)$ è riducibile su $\mathbb{Q}$, e la stessa scomposizione vale su $\mathbb{F}_5$.
2. Un polinomio quadratico monico è irriducibile quando non ha radici. Su $\mathbb{F}_3$ questi sono $x^2 + 1$, $x^2 + x + 2$ e $x^2 + 2x + 2$.
3. Una radice razionale sarebbe un intero che divide 2, e $(\pm 1)^4 + 2$ e $(\pm 2)^4 + 2$ non sono 0. Il criterio delle radici non dimostra nulla per il grado 4, poiché $x^4 + 2$ potrebbe essere prodotto di due polinomi di secondo grado. Non lo è, poiché è un polinomio di Eisenstein in 2 (@sec:irrt-eisenstein).
4. Su $\mathbb{F}_2$: $x^3 + 1 = (x + 1)(x^2 + x + 1)$, e il polinomio di secondo grado non ha radici. Su $\mathbb{F}_3$: $x^3 + 1 = (x + 1)^3$, per l'applicazione di Frobenius.
:::

::: answer chk:irrt-mod-p
1. Modulo 2: $\overline{f} = x + 1$. Modulo 3: $\overline{f} = x^2$. Modulo 5: $\overline{f} = x^3 + 4x^2 + 2x + 4$. Il grado si conserva solo modulo 5, poiché 2 e 3 dividono 6.
2. Modulo 2 il polinomio diventa $x^3 + x^2 + 1$, che assume il valore 1 in 0 e in 1. Quindi non ha radici ed è irriducibile su $\mathbb{F}_2$ (@thm:irrt-degree-three). Il polinomio originale è monico, quindi si applica il @thm:irrt-mod-p.
3. Sì. Il primo primo ammette solo un fattore di grado 3, e il secondo primo ammette solo i gradi 1 e 5. Nessun grado tra 1 e 5 appartiene a entrambi gli insiemi.
4. Il primo 2 divide il coefficiente direttore 2, quindi la riduzione $x + 1$ ha grado minore, e il teorema non si applica.
:::

::: answer chk:irrt-eisenstein
1. $x^4 - 6x + 3$ in 3. $x^4 + 4x^2 + 8$ per nessun primo: solo 2 divide tutti i coefficienti 4 e 8, e $4 \mid 8$. $5x^3 + 7x + 14$ in 7. $x^3 + 9x + 18$ per nessun primo: solo 3 divide 9 e 18, e $9 \mid 18$.
2. $f(x + a) = x^2 + (2a + 1)x + a^2 + a + 2$. Per $a = 3$ si ottiene $x^2 + 7x + 14$, un polinomio di Eisenstein in 7.
3. È un polinomio di Eisenstein in 2, e anche in 3.
4. $\Phi_3(x + 1) = (x + 1)^2 + (x + 1) + 1 = x^2 + 3x + 3$. Il primo 3 divide 3 e 3, non divide 1, e $9 \nmid 3$.
:::

::: answer chk:irrt-finite-fields
1. $N_3(2) = (9 - 3)/2 = 3$ e $N_5(2) = (25 - 5)/2 = 10$. Su $\mathbb{F}_3$ i tre sono $x^2 + 1$, $x^2 + x + 2$ e $x^2 + 2x + 2$.
2. $64 = N_2(1) + 2N_2(2) + 3N_2(3) + 6N_2(6) = 2 + 2 + 6 + 6N_2(6)$, quindi $N_2(6) = 9$.
3. $x^4 - x = x(x^3 - 1) = x(x + 1)(x^2 + x + 1)$. Questi sono i polinomi irriducibili monici di grado 1 e 2 su $\mathbb{F}_2$, ciascuno una volta.
4. Il polinomio di terzo grado $x^3 - x + 1$ assume il valore 1 in 0, 1 e 2, quindi è irriducibile di grado 3. Il suo grado non divide 2, quindi non è un fattore di $x^9 - x$ (@prop:irrt-frobenius-product).
:::

::: answer chk:irrt-x4-plus-1
1. Modulo 11, i quadrati sono $1, 3, 4, 5, 9$. Quindi $-1 \equiv 10$ e $2$ sono non quadrati, e $-2 \equiv 9 = 3^2$. Con $c = 3$: $x^4 + 1 \equiv (x^2 + 3x - 1)(x^2 - 3x - 1)$.
2. Le radici sono gli elementi di ordine 8 in $\mathbb{F}_{41}^\times$: $3, 14, 27, 38$. Per esempio $3^4 = 81 \equiv -1$.
3. Solo modulo 2. La divisione dà $x^4 + 1 = (x^2 + 1)(x^2 - 1) + 2$, quindi $x^2 + 1$ divide $x^4 + 1$ modulo $p$ solo quando $p \mid 2$. Modulo 2 entrambi sono potenze di $x + 1$.
4. $x^4 + 64 = (x^2 + 8)^2 - 16x^2 = (x^2 + 4x + 8)(x^2 - 4x + 8)$. Lo stesso passo dà $x^4 + 1 = (x^2 + 1)^2 - 2x^2$, e $2x^2$ non è il quadrato di un polinomio su $\mathbb{Q}$.
:::

::: answer chk:irrt-factoring
1. $f = (x + 1)^3$ e $Df = 3x^2 + 2x + 1 = x^2 + 1 = (x + 1)^2$. Quindi $\gcd(f, Df) = (x + 1)^2$, e il fattore ripetuto è $x + 1$.
2. Il massimo comune divisore è $x^4 + 1$ stesso, poiché $x^4 + 1$ divide $x^9 - x$ (è $(x^2 + x + 2)(x^2 + 2x + 2)$). Quindi tutti i suoi fattori hanno grado 1 o 2. Non ha radici modulo 3, quindi ci sono due fattori di grado 2.
3. $B = 1 + 5/2 = 7/2$, quindi $\lvert b_0 \rvert \leq 7/2$, cioè $\lvert b_0 \rvert \leq 3$. Infatti $x - 1$ è un fattore.
4. I coefficienti di un fattore sono compresi tra $-\text{limite}$ e $\text{limite}$. Sono $2 \cdot \text{limite} + 1$ interi, e hanno residui distinti modulo $p^k$ solo quando $p^k$ è maggiore del doppio del limite.
:::

## Esercizi

::: solution exr:irrt-cubic
1. Una radice razionale è un intero che divide 7: $\pm 1$ oppure $\pm 7$. I valori sono $f(1) = 6$, $f(-1) = 8$, $f(7) = 336$ e $f(-7) = -322$. Quindi $f$ non ha radici razionali, ed è irriducibile per il @thm:irrt-degree-three.
2. Modulo 5, $f \equiv x^3 + 3x + 2$, con valori $2, 1, 1, 3, 3$ in $0, 1, 2, 3, 4$. Non c'è alcuna radice, quindi la riduzione è irriducibile, e si applica il @thm:irrt-mod-p.
3. Modulo 2, $f \equiv x^3 + 1$ ha la radice 1. Modulo 3, $f \equiv x^3 + x + 1$ ha la radice 1. Un polinomio di terzo grado con una radice modulo $p$ è riducibile modulo $p$, quindi il teorema non dice nulla.
:::

::: solution exr:irrt-eisenstein-check
Il primo 5 divide i coefficienti inferiori $0, 0, 0, 15, 10$, non divide $3$, e $25 \nmid 10$. In 2 il coefficiente 15 è dispari, e in 3 il primo divide il coefficiente direttore ma non 10. Il contenuto è $\gcd(3, 15, 10) = 1$, quindi il polinomio è primitivo, ed è irriducibile in $\mathbb{Z}[x]$ per il @thm:irrt-eisenstein.
:::

::: solution exr:irrt-f2-quartic
1. $f(0) = f(1) = 1$, quindi non c'è alcuna radice. L'unico polinomio di secondo grado irriducibile è $q = x^2 + x + 1$, e $x^4 + x + 1 = (x^2 + x)q + 1$. Quindi $q \nmid f$, e $f$ è irriducibile.
2. $x^4 + x^2 + 1 = (x^2 + x + 1)^2$, poiché il quadrato di $x^2 + x + 1$ è $x^4 + x^2 + 1$ per l'applicazione di Frobenius.
3. $x^4 + x^3 + x + 1 = x^3(x + 1) + (x + 1) = (x + 1)(x^3 + 1) = (x + 1)^2 (x^2 + x + 1)$.
:::

::: solution exr:irrt-x4-plus-1-q
Una radice razionale sarebbe $\pm 1$, e $(\pm 1)^4 + 1 = 2$. Una scomposizione su $\mathbb{Q}$ in due polinomi di secondo grado ne dà una su $\mathbb{Z}$ per la @prop:pring-irreducible-over-fraction-field, e possiamo supporre entrambi i fattori monici, dopo un cambio di segno. Confrontando i coefficienti in $(x^2 + ax + b)(x^2 + cx + d)$ si ottiene $a + c = 0$, $b + d + ac = 0$, $ad + bc = 0$ e $bd = 1$. Quindi $c = -a$ e $a(d - b) = 0$. Se $a = 0$, allora $b + d = 0$ e $bd = 1$, quindi $b^2 = -1$, il che è impossibile. Se $a \neq 0$, allora $b = d = \pm 1$ e $a^2 = b + d = \pm 2$, il che è anch'esso impossibile.
:::

::: solution exr:irrt-artin-schreier-root
Per $c \in \mathbb{F}_p$ si ha $c^p = c$ (@cor:idom-fermat), quindi $c^p - c - a = -a \neq 0$. Per $p = 2$ e $a = 1$ il polinomio è $x^2 - x - 1 = x^2 + x + 1$. Per $p = 3$ e $a = 1$ è $x^3 - x - 1$. Entrambi hanno grado al più 3 e nessuna radice, quindi sono irriducibili per il @thm:irrt-degree-three.
:::

::: solution exr:irrt-cubics-f3
Un polinomio di terzo grado $x^3 + ax^2 + bx + c$ richiede $c \neq 0$, e nessuna radice in 1 o 2. La ricerca dà gli otto polinomi di terzo grado
$$ \begin{gathered} x^3 + 2x + 1, \; x^3 + 2x + 2, \; x^3 + x^2 + 2, \; x^3 + x^2 + x + 2, \\ x^3 + x^2 + 2x + 1, \; x^3 + 2x^2 + 1, \; x^3 + 2x^2 + x + 1, \; x^3 + 2x^2 + 2x + 2 . \end{gathered} $$
La formula dà $N_3(3) = (27 - 3)/3 = 8$. Per la @prop:irrt-frobenius-product, $x^{27} - x$ è il prodotto dei tre polinomi lineari, il cui prodotto è $x^3 - x$, e degli otto polinomi di terzo grado. I gradi coincidono: $3 + 8 \cdot 3 = 27$.
:::

::: solution exr:irrt-quintic
1. Una radice razionale è un intero che divide 12. I valori in $\pm 1, \pm 2, \pm 3, \pm 4, \pm 6, \pm 12$ sono tutti non nulli; per esempio $f(1) = 8$, $f(-1) = 16$, $f(2) = 34$ e $f(-2) = -10$, e per $\lvert x \rvert \geq 3$ il termine $x^5$ è maggiore di $\lvert 5x - 12 \rvert$.
2. Un primo $p$ dovrebbe dividere 5 e 12, e nessun primo divide entrambi.
3. Modulo 3, $f \equiv x^5 + x = x(x^4 + 1) = x(x^2 + x + 2)(x^2 + 2x + 2)$. I gradi $1, 2, 2$ permettono un fattore di ogni grado da 1 a 4.
4. `FactorDegrees(f, 7)` restituisce `[5]`, quindi $\overline{f}$ è irriducibile su $\mathbb{F}_7$, e $f$ è irriducibile su $\mathbb{Q}$ per il @thm:irrt-mod-p. I test del pacchetto confermano questo risultato, insieme ai gradi modulo gli altri primi minori di 50.
:::

::: solution exr:irrt-phi9
1. Poni $u = (x + 1)^3 = x^3 + 3x^2 + 3x + 1$. Allora $\Phi_9(x + 1) = u^2 + u + 1 = x^6 + 6x^5 + 15x^4 + 21x^3 + 18x^2 + 9x + 3$. Il primo 3 divide tutti i coefficienti tranne il primo, e $9 \nmid 3$.
2. Le radici primitive $p^k$-esime dell'unità sono le radici di $x^{p^k} - 1$ che non sono radici di $x^{p^{k-1}} - 1$. Quindi $\Phi_{p^k} = (x^{p^k} - 1)/(x^{p^{k-1}} - 1)$, e con $y = x^{p^{k-1}}$ questa è $(y^p - 1)/(y - 1) = \Phi_p(y)$. Modulo $p$, l'applicazione di Frobenius dà $\Phi_p(x^{p^{k-1}}) \equiv \Phi_p(x)^{p^{k-1}} \equiv (x - 1)^{(p-1)p^{k-1}}$, poiché $\Phi_p(x) \equiv (x - 1)^{p - 1}$. Quindi $\Phi_{p^k}(x + 1) \equiv x^{\varphi(p^k)}$.
3. $\Phi_{p^k}(1) = \Phi_p(1) = p$. Quindi $\Phi_{p^k}(x + 1)$ è monico, i suoi altri coefficienti sono divisibili per $p$ per il punto 2, e il suo termine noto è $p$. È un polinomio di Eisenstein rispetto a $p$, e la @prop:irrt-shift completa la dimostrazione.
:::

::: solution exr:irrt-non-monic-mod-p
1. Modulo 2 il polinomio diventa $x^3 + x + 1$, che non ha radici, e 2 non divide 5. Il contenuto è 1. Quindi si applica il @thm:irrt-mod-p.
2. $3x^2 + 7x + 2 = (3x + 1)(x + 2)$. Modulo 3 diventa $x + 2$, che è irriducibile. Ma 3 divide il coefficiente direttore, e il fattore $3x + 1$ è diventato l'elemento invertibile 1.
3. Sia $f = gh$ con $\deg g, \deg h \geq 1$. Allora $\overline{f} = \overline{g} \, \overline{h}$, e i gradi diminuiscono in totale di 1. Poiché $\overline{f}$ è irriducibile, un fattore, diciamo $\overline{g}$, è una costante non nulla. Quindi il grado di $g$ è sceso a 0, diminuendo al più di 1, e $\deg g = 1$.
:::

::: solution exr:irrt-degree-patterns
1. Modulo 2 un fattore ha grado 3 o 4, e modulo 3 ha grado 1 o 6. Nessun grado appartiene a entrambi gli insiemi.
2. Le somme di alcuni dei numeri $1, 2, 4$ sono $1, 2, 3, 4, 5, 6$, quindi il primo 5 non esclude nulla. Con il primo 2, un fattore di grado 3 o 4 resta possibile, cioè una scomposizione in un polinomio di terzo grado e un polinomio di quarto grado.
3. Per esempio, i gradi $1, 3$ modulo un primo e $2, 2$ modulo un altro. Il primo ammette i gradi 1 e 3, il secondo ammette solo 2.
:::

::: solution exr:irrt-eisenstein-domain
1. Sia $f$ primitivo con $\pi \mid a_i$ per $i < n$, $\pi \nmid a_n$ e $\pi^2 \nmid a_0$. Allora $f$ è irriducibile in $R[x]$ e in $K[x]$. La dimostrazione del @thm:irrt-eisenstein funziona con $D = R/(\pi)$, un dominio poiché $\pi$ è primo. Se $f = gh$ con gradi $m, k \geq 1$, allora $\overline{g} \, \overline{h} = \overline{a_n} x^n$ in $D[x]$. Sia $D \subseteq L$ il suo campo delle frazioni. In $L[x]$ la fattorizzazione unica dà $\overline{g} = u x^m$ e $\overline{h} = v x^k$. Quindi $\pi$ divide $g(0)$ e $h(0)$, e $\pi^2 \mid a_0$, una contraddizione. Su $K$ si usa la @prop:pring-irreducible-over-fraction-field.
2. In $(F[y])[x]$ il polinomio $x^n - y$ è monico, e l'elemento primo $y$ di $F[y]$ divide una volta il termine noto $-y$. Quindi è un polinomio di Eisenstein in $y$.
3. In $(\mathbb{Q}[y])[x]$, $x^2 + y^2 - 1 = x^2 + (y - 1)(y + 1)$. L'elemento $y - 1$ è primo, divide i coefficienti $0$ e $(y - 1)(y + 1)$, e $(y - 1)^2$ non divide $(y - 1)(y + 1)$, poiché $y + 1$ non è divisibile per $y - 1$.
:::

::: solution exr:irrt-count-formula
1. Applica l'inversione di Möbius a $g(n) = p^n$ e $h(d) = d N_p(d)$, che soddisfano $g(n) = \sum_{d \mid n} h(d)$ per il @thm:irrt-count.
2. $N_2(12) = (2^{12} - 2^6 - 2^4 + 2^2)/12 = (4096 - 64 - 16 + 4)/12 = 335$. $N_3(6) = (3^6 - 3^3 - 3^2 + 3)/6 = 696/6 = 116$.
3. La somma è $n N_p(n)$. Per un primo $n = \ell$ è $p^\ell - p$, e la divisibilità per $\ell$ è il piccolo teorema di Fermat.
:::

::: solution exr:irrt-biquadratic
1. Una radice razionale è $\pm 1$, e $f(\pm 1) = -8$. Supponiamo $f = (x^2 + ax + b)(x^2 + cx + d)$ su $\mathbb{Z}$. Allora $c = -a$, $a(d - b) = 0$, $bd = 1$ e $b + d - a^2 = -10$. Se $a = 0$, allora $b + d = -10$ con $bd = 1$, impossibile. Se $a \neq 0$, allora $b = d = \pm 1$ e $a^2 = 10 \pm 2$, che è 8 o 12, non un quadrato.
2. Sviluppa: ogni espressione è uguale a $x^4 - 10x^2 + 1$.
3. Modulo 2, $f \equiv (x + 1)^4$. Modulo 3, $f \equiv (x^2 + 1)^2$. Per $p \geq 5$, per il @lem:irrt-squares uno tra $2$, $3$ e $6$ è un quadrato. Se $2 = b^2$, allora $8 = (2b)^2$ e $f = (x^2 - 2bx - 1)(x^2 + 2bx - 1)$. Se $3 = c^2$, allora $12 = (2c)^2$ e $f = (x^2 - 2cx + 1)(x^2 + 2cx + 1)$. Se $6 = d^2$, allora $24 = (2d)^2$ e $f = (x^2 - 5 - 2d)(x^2 - 5 + 2d)$. I test del pacchetto confermano che $f$ non ha riduzioni irriducibili modulo i primi minori di 100.
:::

::: solution exr:irrt-artin-schreier
1. $(\alpha + c)^p - (\alpha + c) - a = \alpha^p + c - \alpha - c - a = 0$, per l'applicazione di Frobenius e $c^p = c$. Le $p$ radici $\alpha + c$ sono distinte, quindi $f$ è il prodotto degli $x - \alpha - c$ (@thm:pring-roots).
2. In $K[x]$, $g$ è un prodotto di $k$ tra i fattori, $g = \prod_{c \in S} (x - \alpha - c)$ con $\lvert S \rvert = k$, per la fattorizzazione unica. Il coefficiente di $x^{k-1}$ è $-(k\alpha + \sum_{c \in S} c)$, e appartiene a $\mathbb{F}_p$. Poiché $1 \leq k < p$, l'elemento $k$ è invertibile in $\mathbb{F}_p$, quindi $\alpha \in \mathbb{F}_p$.
3. Allora $\alpha$ è una radice di $f$ in $\mathbb{F}_p$, il che è escluso dall'@exr:irrt-artin-schreier-root. Quindi $f$ è irriducibile. Per $p = 5$ e $a = 1$ si ottiene $x^5 - x - 1$ modulo 5.
:::

::: solution exr:irrt-schonemann
1. $f(x + a) = x^n + pF(x + a)$. Il polinomio $F(x + a)$ ha grado minore di $n$, quindi il coefficiente direttore è 1, tutti gli altri coefficienti sono divisibili per $p$, e il termine noto è $pF(a)$, che $p^2$ non divide. Viceversa, un polinomio di Eisenstein monico è $x^n + pF$ con $F = (f - x^n)/p$, e $p \nmid F(0) = a_0/p$.
2. Supponiamo $f = gh$ con $g$ monico e $h$ di grado positivo. Modulo $p$, $\overline{g} \, \overline{h} = \overline{\varphi}^n$, quindi per la fattorizzazione unica $\overline{g} = \overline{\varphi}^s$ e $\overline{h} = \overline{\varphi}^t$ con $s + t = n$ e $s, t \geq 1$. Quindi $g = \varphi^s + pG$ e $h = \varphi^t + pH$ per opportuni $G, H \in \mathbb{Z}[x]$. Allora
$$ f = \varphi^n + p(G\varphi^t + H\varphi^s) + p^2 GH , $$
quindi $F = G\varphi^t + H\varphi^s + pGH$. Modulo $p$, $\overline{F} = \overline{G} \, \overline{\varphi}^t + \overline{H} \, \overline{\varphi}^s$ è divisibile per $\overline{\varphi}$. Questa è una contraddizione.
3. $x^2 + 1$ non ha radici modulo 3, quindi lì è irriducibile, e $F = x$ non è divisibile per $x^2 + 1$ modulo 3. Quindi $(x^2 + 1)^2 + 3x = x^4 + 2x^2 + 3x + 1$ è irriducibile su $\mathbb{Q}$. Nessuna traslazione lo rende un polinomio di Eisenstein in 3, poiché modulo 3 non è una potenza di un polinomio lineare.
:::

::: solution exr:irrt-lemniscate
1. La norma di $2 + i$ è il primo 5, quindi $2 + i$ è un primo gaussiano. Il polinomio $x^n - (2 + i)$ è monico, $2 + i$ divide tutti i coefficienti inferiori, e $(2 + i)^2$ non divide $2 + i$. Per l'@exr:irrt-eisenstein-domain è irriducibile sul campo delle frazioni $\mathbb{Q}(i)$.
2. $x^4 + 1 = (x^2 - i)(x^2 + i)$. Su $\mathbb{Z}[i]$ si ha $2 = -i(1 + i)^2$, quindi $(1 + i)^2$ divide il termine noto 2, e la terza condizione non è soddisfatta in $1 + i$. Questo è coerente con la scomposizione.
3. L'intero 3 è un primo gaussiano, poiché $3 \equiv 3 \pmod 4$. Divide una volta il termine noto $-3$, e $9 \nmid 3$ in $\mathbb{Z}[i]$, poiché $3/9$ non è un intero gaussiano. Quindi $x^2 - 3$ è irriducibile su $\mathbb{Q}(i)$.
:::

::: solution exr:irrt-count-compute
1. Le due funzioni coincidono in ogni caso. Per $p = 2$ i valori continuano con $N_2(13) = 630$, $N_2(14) = 1161$, $N_2(15) = 2182$ e $N_2(16) = 4080$. Per $p = 3$ i valori sono $3, 3, 8, 18, 48, 116, 312, 810, 2184$.
2. Il rapporto $n N_p(n)/p^n$ tende a 1 e per $p = 2$, $n = 16$ vale $4080 \cdot 16/65536 \approx 0{,}996$. Si trova tra $1 - p^{\lfloor n/2 \rfloor + 1 - n}$ e $1$, come afferma il @cor:irrt-exists.
3. La funzione controlla tutti i $p^n$ polinomi monici di grado $n$. Un polinomio riducibile di solito ha un fattore piccolo e si interrompe presto. Ciascuno dei circa $p^n/n$ polinomi irriducibili viene diviso per tutti i polinomi monici di grado al più $n/2$, che sono circa $2p^{n/2}$ per $p = 2$. Quindi il tempo cresce approssimativamente come $p^{3n/2}/n$. Da $n = 16$ a $n = 24$ per $p = 2$, il tempo cresce di un fattore di qualche migliaio e l'elenco dei $2^{24}$ polinomi richiede inoltre molta memoria.
:::
