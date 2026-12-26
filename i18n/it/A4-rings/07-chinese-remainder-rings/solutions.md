---
title: Soluzioni
source: content/A4-rings/07-chinese-remainder-rings/solutions.md
source_hash: "a0214575"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rcrt-coprime
1. $22 = 15 + 7$ e $15 = 2 \cdot 7 + 1$, quindi $1 = 15 - 2(22 - 15) = 3 \cdot 15 - 2 \cdot 22$. Prendi $a = 45$ e $b = -44$.
2. $x^2 + 1 = (x + 1)(x - 1) + 2$, e $2$ è un elemento invertibile di $\mathbb{Q}$, quindi $(x^2 + 1)$ e $(x + 1)$ sono coprimi. Poiché $x + 1$ divide $x^2 - 1$, la somma $(x^2 - 1) + (x + 1)$ è $(x + 1)$, che non è $\mathbb{Q}[x]$. Questi due ideali non sono coprimi.
3. Per $10\mathbb{Z}$ e $15\mathbb{Z}$: $IJ = 150\mathbb{Z}$ e $I \cap J = 30\mathbb{Z}$. Per $10\mathbb{Z}$ e $21\mathbb{Z}$, che sono coprimi: $IJ = I \cap J = 210\mathbb{Z}$.
:::

::: answer chk:rcrt-theorem
1. $M = 36$. $M_1 = 9 \equiv 1 \pmod 4$, quindi $e_1 = 9$. $M_2 = 4$ ha l'inverso $7$ modulo $9$, quindi $e_2 = 28$. Allora $x = 3 \cdot 9 + 7 \cdot 28 = 223 \equiv 7 \pmod{36}$. Verifica: $7 \equiv 3 \pmod 4$.
2. $f = 5 e_1 + e_2 = \tfrac52 (x + 1) + \tfrac12 (1 - x) = 2x + 3$. Allora $f(1) = 5$ e $f(-1) = 1$.
3. $6 \cdot 10 \cdot 15 = 900 = 30 \cdot 30$. Modulo $2$ i fattori $6$ e $10$ sono $0$, modulo $3$ i fattori $6$ e $15$ sono $0$, e modulo $5$ i fattori $10$ e $15$ sono $0$. Quindi il prodotto appartiene a $2\mathbb{Z} \cap 3\mathbb{Z} \cap 5\mathbb{Z} = 30\mathbb{Z}$. I numeri $15$, $10$, $6$ sono gli $e_i$ per i moduli $2$, $3$, $5$, e $e_i e_j = 0$ per $i \neq j$.
:::

::: answer chk:rcrt-products
1. $\mathbb{Z}^\times = \{\pm 1\}$ e $(\mathbb{Z}/4)^\times = \{1, 3\}$, quindi gli elementi invertibili sono $(1, 1)$, $(1, 3)$, $(-1, 1)$, $(-1, 3)$. Entrambi i fattori hanno come soli idempotenti $0$ e $1$, quindi gli idempotenti sono $(0, 0)$, $(1, 0)$, $(0, 1)$, $(1, 1)$.
2. Un campo ha come ideali $0$ e l'intero campo. Quindi gli ideali sono $0 \times 0$, $\mathbb{Q} \times 0$, $0 \times \mathbb{Q}$ e $\mathbb{Q} \times \mathbb{Q}$. Quelli massimali sono $\mathbb{Q} \times 0$ e $0 \times \mathbb{Q}$.
3. $5^2 = 25 \equiv 5$, quindi $e = 5$ funziona, e $1 - e = -4 = 6$. Allora $5 \cdot \mathbb{Z}/10 = \{0, 5\}$, con identità $5$, è $\mathbb{Z}/2$, e $6 \cdot \mathbb{Z}/10 = \{0, 2, 4, 6, 8\}$, con identità $6$, è $\mathbb{Z}/5$.
:::

::: answer chk:rcrt-interpolation
1. Sia $f = ax^2 + bx + c$. Allora $c = 1$, $a - b + 1 = 4$ e $a + b + 1 = 0$, quindi $a = 1$, $b = -2$ e $f = x^2 - 2x + 1 = (x - 1)^2$.
2. $f$ si annulla in $2$ e $3$, quindi $f = c(x - 2)(x - 3)$. Allora $f(1) = 2c = 1$ dà $c = 3$, e $f = 3x^2 - 15x + 18 = 3x^2 + 3$ su $\mathbb{F}_5$.
3. $f \equiv 1 + 2x \pmod{x^2}$, quindi $f = 1 + 2x + cx^2$. Allora $f(1) = 3 + c = 0$, e $f = 1 + 2x - 3x^2$.
:::

::: answer chk:rcrt-computing
1. I resti sono $123 \cdot 45 \equiv 4 \cdot 3 \equiv 5 \pmod 7$, $\equiv 2 \cdot 1 = 2 \pmod{11}$ e $\equiv 6 \cdot 6 \equiv 10 \pmod{13}$. Il numero ricostruito è $530$. Ma $123 \cdot 45 = 5535 > 1001$, quindi $M$ è troppo piccolo, e $530 = 5535 - 5 \cdot 1001$. Un quarto primo $17$ dà $M = 17017$, che è sufficiente.
2. Il prodotto ha al più $200$ cifre. Un primo tra $9000$ e $10^4$ ha più di $3{,}95$ cifre, e $51 \cdot 3{,}95 > 201$. Quindi $51$ primi di questo tipo sono sufficienti. Cinquanta primi minori di $10^4$ non sono sempre sufficienti, poiché il loro prodotto è minore di $10^{200}$, e il prodotto dei due numeri può essere maggiore.
3. $18$ è $3$ modulo $5$ e $4$ modulo $7$. Nell'intervallo da $-17{,}5$ a $17{,}5$ questo è $18 - 35 = -17$.
:::

::: answer chk:rcrt-zn
1. $45 = 9 \cdot 5$, quindi $(\mathbb{Z}/45)^\times \cong (\mathbb{Z}/9)^\times \times (\mathbb{Z}/5)^\times \cong \mathbb{Z}/6 \times \mathbb{Z}/4$, e $\varphi(45) = 24$.
2. $36 = 4 \cdot 9$ ha due fattori primi, quindi ci sono $4$ idempotenti: $0$, $1$, $9$ (che è $1$ modulo $4$ e $0$ modulo $9$) e $28$ (che è $0$ modulo $4$ e $1$ modulo $9$).
3. $24 = 8 \cdot 3$, quindi ci sono $4 \cdot 2 = 8$ radici quadrate di $1$. Sono $1, 5, 7, 11, 13, 17, 19, 23$, tutti gli elementi invertibili di $\mathbb{Z}/24$.
:::

## Esercizi

::: solution exr:rcrt-system
1. $M = 180$. $M_1 = 45 \equiv 1 \pmod 4$, quindi $e_1 = 45$. $M_2 = 20 \equiv 2 \pmod 9$, con inverso $5$, quindi $e_2 = 100$. $M_3 = 36 \equiv 1 \pmod 5$, quindi $e_3 = 36$. Allora $x = 45 + 200 + 108 = 353 \equiv 173 \pmod{180}$. Verifica: $173 = 43 \cdot 4 + 1 = 19 \cdot 9 + 2 = 34 \cdot 5 + 3$.
2. La congruenza $x \equiv 5 \pmod 6$ è la coppia $x \equiv 1 \pmod 2$ e $x \equiv 2 \pmod 3$. La prima segue da $x \equiv 3 \pmod 4$. Quindi il sistema è $x \equiv 3 \pmod 4$, $x \equiv 2 \pmod 3$, con moduli coprimi, e le sue soluzioni sono $x \equiv 11 \pmod{12}$.
3. $x \equiv 1 \pmod 4$ rende $x$ dispari, e $x \equiv 2 \pmod 6$ rende $x$ pari.
:::

::: solution exr:rcrt-idempotents-z12
1. I quadrati di $0, 1, \dots, 11$ modulo $12$ sono $0, 1, 4, 9, 4, 1, 0, 1, 4, 9, 4, 1$. Quindi $x^2 = x$ per $x = 0, 1, 4, 9$.
2. $12 = 4 \cdot 3$ ha due fattori primi, quindi ci sono $2^2 = 4$ idempotenti. $4$ è $0$ modulo $4$ e $1$ modulo $3$, e $9$ è $1$ modulo $4$ e $0$ modulo $3$.
3. $4 \cdot \mathbb{Z}/12 = \{0, 4, 8\}$ ha identità $4$, poiché $4 \cdot 4 = 16 = 4$ e $4 \cdot 8 = 32 = 8$. È $\mathbb{Z}/3$. E $9 \cdot \mathbb{Z}/12 = \{0, 3, 6, 9\}$ ha identità $9$, poiché $9 \cdot 3 = 27 = 3$, $9 \cdot 6 = 54 = 6$ e $9 \cdot 9 = 81 = 9$. È ciclico di ordine $4$ rispetto all'addizione, generato da $9$, quindi è $\mathbb{Z}/4$. Questo dà $\mathbb{Z}/12 \cong \mathbb{Z}/3 \times \mathbb{Z}/4$.
:::

::: solution exr:rcrt-three-values
1. Per i nodi $-1$, $1$, $2$:
   $$ l_0 = \frac{(x - 1)(x - 2)}{6}, \qquad l_1 = -\frac{(x + 1)(x - 2)}{2}, \qquad l_2 = \frac{(x + 1)(x - 1)}{3} . $$
   Quindi $f = 2 l_0 + 5 l_2 = \frac13 (x^2 - 3x + 2) + \frac53 (x^2 - 1) = 2x^2 - x - 1$. Verifica: $f(2) = 8 - 2 - 1 = 5$.
2. Sia $f = ax^2 + bx + c$. Allora $c = 1$, $a + b = 1$ e $4a + 2b = 3$. Quindi $2a = 3 - 2 = 1$, $a = 4$ e $b = -3 = 4$. Quindi $f = 4x^2 + 4x + 1 = (2x + 1)^2$, e $f(2) = 25 = 4$ in $\mathbb{F}_7$.
:::

::: solution exr:rcrt-x-and-x-minus-1
1. $x - (x - 1) = 1$. Il loro prodotto è $(x(x - 1)) = (x^2 - x)$.
2. La valutazione in $0$ dà $\mathbb{Z}[x]/(x) \cong \mathbb{Z}$, e la valutazione in $1$ dà $\mathbb{Z}[x]/(x - 1) \cong \mathbb{Z}$ (@prop:pring-factor-theorem). Il @thm:rcrt-crt dà l'isomorfismo.
3. Da $1 = x + (1 - x)$ con $x \in (x)$ e $1 - x \in (x - 1)$, l'elemento per l'ideale $(x)$ è $e_1 = 1 - x$, con valori $(1, 0)$, e l'elemento per $(x - 1)$ è $e_2 = x$, con valori $(0, 1)$. Modulo $x^2 - x$ si ha $x^2 \equiv x$, e $(1 - x)^2 = 1 - 2x + x^2 \equiv 1 - x$.
4. $f(2) - f(0)$ è una somma di termini $a_j 2^j$ con $j \geq 1$, quindi è pari. Quindi $(0, 1)$ non è una coppia $(f(0), f(2))$. Gli ideali $(x)$ e $(x - 2)$ non sono coprimi (@ex:rcrt-coprime-poly).
:::

::: solution exr:rcrt-product-intersection
1. $(I \cap J)(I + J)$ è generato dai prodotti $c(a + b)$ con $c \in I \cap J$, $a \in I$ e $b \in J$. Qui $ca = ac$ appartiene a $IJ$, poiché $c \in J$, e $cb$ appartiene a $IJ$, poiché $c \in I$.
2. Se $I + J = R$, allora $I \cap J = (I \cap J)R \subseteq IJ \subseteq I \cap J$.
3. $IJ = (x^2, xy)$ e $I \cap J = (x)$, poiché $(x) \subseteq (x, y)$. Ogni termine di un elemento di $(x^2, xy)$ ha grado totale almeno $2$, quindi $x \notin IJ$. Qui $I + J = (x, y)$ non è l'intero anello.
:::

::: solution exr:rcrt-gaussian-5
1. Per la @prop:ufd-gaussian-mod-p, $\mathbb{Z}[i]/(5) \cong \mathbb{F}_5[x]/(x^2 + 1)$. In $\mathbb{F}_5$, $x^2 + 1 = x^2 - 4 = (x - 2)(x + 2)$. I due fattori sono coprimi, poiché $(x + 2) - (x - 2) = 4$ è un elemento invertibile. Quindi $\mathbb{F}_5[x]/(x^2 + 1) \cong \mathbb{F}_5 \times \mathbb{F}_5$, tramite $f \mapsto (f(2), f(-2))$, con $i$ mandato in $(2, -2)$.
2. L'elemento con valori $(1, 0)$ è $(x + 2)/4 = 4(x + 2) = 4x + 3$, cioè $3 + 4i$. Infatti $(3 + 4i)^2 = -7 + 24i \equiv 3 + 4i \pmod 5$. L'altro è $1 - (3 + 4i) \equiv 3 + i$, e $(3 + i)^2 = 8 + 6i \equiv 3 + i$.
3. $\mathbb{Z}[i]/(3) \cong \mathbb{F}_3[x]/(x^2 + 1)$. Il polinomio $x^2 + 1$ ha valori $1, 2, 2$ in $0, 1, 2$, quindi non ha radici ed è irriducibile su $\mathbb{F}_3$. Il quoziente è un campo con $9$ elementi. Un campo ha solo gli idempotenti $0$ e $1$, quindi per la @prop:rcrt-idempotent-split non è un prodotto di due anelli non nulli.
:::

::: solution exr:rcrt-hermite-one
1. $f = 2 - (x - 1) + 2(x - 1)^2 = 2x^2 - 5x + 5$, poiché $c_2 = f''(1)/2 = 2$.
2. $f \equiv 1 \pmod{x^2}$ significa $f(0) = 1$ e $f'(0) = 0$, quindi $f = 1 + cx^2$. Allora $f(1) = 1 + c = 0$, e $f = 1 - x^2$.
3. Per un punto $a$ con molteplicità $m$, l'unico polinomio $f$ di grado minore di $m$ è la classe di $f$ modulo $(x - a)^m$, che è $\sum_{j < m} \frac{f^{(j)}(a)}{j!} (x - a)^j$. Questa è la formula di Taylor in $a$, troncata dopo il termine di grado $m - 1$.
:::

::: solution exr:rcrt-roots-105
1. $e_1 = 70$, $e_2 = 21$, $e_3 = 15$, come nell'@ex:rcrt-sunzi.
2. Le somme $\pm 70 \pm 21 \pm 15$ modulo $105$ sono
   $$ 1, \ 76, \ 64, \ 34, \ 71, \ 41, \ 29, \ 104 $$
   per i segni $+++$, $++-$, $+-+$, $+--$, $-++$, $-+-$, $--+$, $---$. Per esempio $29^2 = 841 = 8 \cdot 105 + 1$.
3. $\gcd(28, 105) = 7$, $\gcd(33, 105) = 3$, $\gcd(40, 105) = 5$, $\gcd(63, 105) = 21$, $\gcd(70, 105) = 35$, $\gcd(75, 105) = 15$, per $u = 29, 34, 41, 64, 71, 76$. Ciascuno è il prodotto dei primi $p$ con $u \equiv 1 \pmod p$.
:::

::: solution exr:rcrt-crt-induction
1. Sia $a + b = 1$ con $a \in I$, $b \in J$. La coppia $(r + I, s + J)$ è l'immagine di $rb + sa$, poiché $b \equiv 1$ e $a \equiv 0$ modulo $I$, e $b \equiv 0$ e $a \equiv 1$ modulo $J$. Il nucleo è $I \cap J = IJ$ per la @prop:rcrt-product-inter.
2. $I_k$ è coprimo con ciascuno di $I_1, \dots, I_{k-1}$, quindi è coprimo con il loro prodotto $J$ per il @lem:rcrt-coprime-product. Il caso $k = 2$ dà $R/JI_k \cong R/J \times R/I_k$.
3. Per induzione $R/J \cong R/I_1 \times \dots \times R/I_{k-1}$. Combina i due isomorfismi. Entrambi mandano la classe di $r$ nelle classi di $r$ in ogni posizione, quindi il risultato è l'applicazione dell'@eq:rcrt-map.
:::

::: solution exr:rcrt-split-direct
1. $re + se = (r + s)e$ e $(re)(se) = (rs)e^2 = (rs)e$, quindi $Re$ è chiuso. Contiene $0 = 0e$ e $-re = (-r)e$. Per ogni $re$, $e \cdot re = re^2 = re$, quindi $e$ è la sua identità. Gli assiomi dell'anello valgono poiché valgono in $R$.
2. L'applicazione rispetta le somme. Rispetta i prodotti, poiché $(rs)e = (re)(se)$ e $(rs)(1 - e) = (r(1 - e))(s(1 - e))$, e manda $1$ in $(e, 1 - e)$, l'identità. Se $re = 0$ e $r(1 - e) = 0$, allora $r = re + r(1 - e) = 0$. Per la suriettività, $ae + b(1 - e)$ viene mandato in $(ae, b(1 - e))$, poiché $e(1 - e) = 0$.
3. In un dominio d'integrità $e(1 - e) = 0$ dà $e = 0$ oppure $e = 1$. Un prodotto $R \times S$ di due anelli non nulli ha l'idempotente $(1, 0)$, che non è né $0$ né $1$.
4. $(e + f)^2 = e^2 + 2ef + f^2 = e + f$.
:::

::: solution exr:rcrt-x4-minus-1
1. $x^4 - 1 = (x - 1)(x + 1)(x - i)(x + i)$, quattro fattori di primo grado coprimi a due a due, quindi l'anello è $\mathbb{C}^4$, con $16$ idempotenti.
2. $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$, e $x^2 + 1$ è irriducibile su $\mathbb{R}$. I tre fattori sono coprimi a due a due, quindi l'anello è $\mathbb{R} \times \mathbb{R} \times \mathbb{C}$, con $8$ idempotenti.
3. Su $\mathbb{F}_5$ gli elementi $1, 2, 3, 4$ sono radici, quindi $x^4 - 1 = (x - 1)(x - 2)(x - 3)(x - 4)$ e l'anello è $\mathbb{F}_5^4$, con $16$ idempotenti. Su $\mathbb{F}_3$, $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$ con $x^2 + 1$ irriducibile, quindi l'anello è $\mathbb{F}_3 \times \mathbb{F}_3 \times \mathbb{F}_3[x]/(x^2 + 1)$, un prodotto di campi con $3$, $3$ e $9$ elementi, con $8$ idempotenti.
:::

::: solution exr:rcrt-needs-coprime
1. Se $r$ viene mandato in $(1, 0)$, allora $1 - r \in I$ e $r \in J$, quindi $1 = (1 - r) + r \in I + J$. Viceversa, se $I + J = R$ l'applicazione è suriettiva per il @thm:rcrt-crt.
2. Se $\gcd(m, n) = 1$ questo è il @cor:rcrt-f1. Se $\gcd(m, n) = d > 1$, allora $\operatorname{lcm}(m, n) = mn/d < mn$ viene mandato in $(0, 0)$ ma non è $0$ in $\mathbb{Z}/mn$. Quindi l'applicazione non è iniettiva, e poiché entrambi gli anelli hanno $mn$ elementi, non è nemmeno suriettiva.
3. Un elemento con immagine $(1, 0)$ sarebbe un multiplo $xg$ di $x$ che è $1$ modulo $2$. Il suo termine noto è $0$, mentre un polinomio che è $1$ modulo $2$ ha un termine noto dispari.
:::

::: solution exr:rcrt-sunzi
1. $70 = 2 \cdot 35$ con $2 \cdot 35 \equiv 1 \pmod 3$, $21 = 1 \cdot 21$ con $21 \equiv 1 \pmod 5$, e $15 = 1 \cdot 15$ con $15 \equiv 1 \pmod 7$. Ciascuno è $0$ modulo gli altri due moduli. Modulo $105$: $70^2 = 4900 = 46 \cdot 105 + 70$, $21^2 = 441 = 4 \cdot 105 + 21$ e $15^2 = 225 = 2 \cdot 105 + 15$.
2. $2 \cdot 70 + 3 \cdot 21 + 2 \cdot 15 = 233$, e $233 - 2 \cdot 105 = 23$. Verifica: $23 = 7 \cdot 3 + 2 = 4 \cdot 5 + 3 = 3 \cdot 7 + 2$.
3. $M = 180$. I numeri sono $45$ per il modulo $4$ (poiché $45 \equiv 1 \pmod 4$), $36$ per $5$ (poiché $36 \equiv 1 \pmod 5$) e $100$ per $9$ (poiché $100 \equiv 1 \pmod 9$). Ciascuno è $0$ modulo gli altri due.
:::

::: solution exr:rcrt-qin
1. Una soluzione soddisfa $x \equiv a$ e $x \equiv b$ modulo $\gcd(12, 18) = 6$, quindi $a \equiv b \pmod 6$. Viceversa, supponiamo $a \equiv b \pmod 6$, e sia $x$ una soluzione di $x \equiv a \pmod 4$, $x \equiv b \pmod 9$, che ha una soluzione per il @cor:rcrt-f1. Allora $x \equiv b \equiv a \pmod 3$, quindi $x \equiv a \pmod{12}$. E $x \equiv a \equiv b \pmod 2$, quindi $x \equiv b \pmod{18}$.
2. Una soluzione del primo sistema soddisfa $x \equiv a \pmod 4$ e $x \equiv b \pmod 9$, e il punto 1 dà il viceversa. Per $a = 5$, $b = 11$: $x \equiv 1 \pmod 4$ e $x \equiv 2 \pmod 9$ danno $x \equiv 29 \pmod{36}$. Verifica: $29 \equiv 5 \pmod{12}$ e $29 \equiv 11 \pmod{18}$.
3. Per ogni primo $p$ che divide almeno un $m_i$, sia $p^e$ la più grande potenza di $p$ che divide uno di essi, e scegliamo un $i$ con $p^e \mid m_i$. Sia $n_i$ il prodotto delle potenze di primi assegnate a $i$. Allora $n_i \mid m_i$, gli $n_i$ sono coprimi a due a due, e il loro prodotto è $\operatorname{lcm}(m_1, \dots, m_k)$. Se il sistema è risolvibile, ha le stesse soluzioni di $x \equiv a_i \pmod{n_i}$, con l'argomento del punto 1 per ogni primo.
:::

::: solution exr:rcrt-garner
1. Modulo $m_1$ ogni termine tranne $v_1$ è $0$, quindi $v_1 = a_1 \bmod m_1$. Modulo $m_2$ resta solo $v_1 + v_2 m_1$, quindi $v_2 m_1 \equiv a_2 - v_1$, e $v_2 = (a_2 - v_1) c \bmod m_2$.
2. $v_i = (a_i - s_i) c_i \bmod m_i$, dove $s_i = v_1 + v_2 m_1 + \dots + v_{i-1} m_1 \cdots m_{i-2}$ e $c_i$ è l'inverso di $m_1 \cdots m_{i-1}$ modulo $m_i$. Calcola $s_i \bmod m_i$ con la regola di Horner, $s = v_{i-1}$, poi $s = s \cdot m_{i-2} + v_{i-2}$, e così via, con ogni passo modulo $m_i$. Ogni numero che compare è minore di $m_i$, oppure è il prodotto di due numeri di questo tipo. Le costanti $c_i$ dipendono solo dai moduli e possono essere calcolate una volta per tutte.
3. $v_1 = 2$. $v_2 = (3 - 2) \cdot 2 \bmod 5 = 2$, poiché $3^{-1} = 2$ modulo $5$, quindi $x \equiv 2 + 2 \cdot 3 = 8 \pmod{15}$. $v_3 = (2 - 8) \cdot 1 \bmod 7 = 1$, poiché $15 \equiv 1 \pmod 7$. Quindi $x = 8 + 1 \cdot 15 = 23$.
4. Le cifre richiedono circa $k^2/2$ operazioni su parole singole. La somma finale richiede circa $k^2/2$ operazioni su parole, con prodotti di un numero lungo per una parola singola. L'@alg:rcrt-integers richiede anch'esso un multiplo di $k^2$ operazioni su parole, ma con divisioni lunghe $M / m_i$ e prodotti lunghi $u_i M_i$. Quindi i conteggi sono dello stesso ordine, e il metodo di Garner ha la costante minore e non richiede divisioni lunghe.
:::

::: solution exr:rcrt-multiply-go
1. Il prodotto è minore di $10^{2000}$, quindi $M$ deve avere più di $2000$ cifre. I $214$ primi più grandi minori di $2^{31}$ hanno un prodotto di $1998$ cifre, che è troppo piccolo, e i $215$ più grandi hanno un prodotto di $2007$ cifre. Quindi servono $215$ primi. `Primes(215, 1<<31)` li trova.
2. In un test con $50$ coppie casuali, ogni risultato ha coinciso con il prodotto di `math/big`. Il test `TestMulModular` del pacchetto fa lo stesso con $5$ coppie e $220$ primi.
3. Con $100$ primi, il risultato è uguale a $ab \bmod M$, che `Mod` di `math/big` conferma.
4. In un test su un server, `MulModular` ha richiesto circa $5$ millisecondi per ciascuna coppia, e il prodotto di `math/big` circa $5$ microsecondi. Il metodo è circa $1000$ volte più lento per un singolo prodotto. Ciascuno dei suoi $215$ passi di ricostruzione lavora con numeri di circa $215$ parole, mentre `math/big` moltiplica direttamente due numeri di circa $52$ parole. Come dice la @sec:rcrt-computing, il metodo conviene quando si fa molto lavoro sui resti prima di una singola ricostruzione.
:::
