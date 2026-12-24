---
title: Soluzioni
source: content/S21-counting-and-probability/05-binomial-expansion/solutions.md
source_hash: "97365255"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:bnt-expand
1. $(a + b)^5 = a^5 + 5a^4 b + 10a^3 b^2 + 10a^2 b^3 + 5ab^4 + b^5$.
2. $baaa$, $abaa$, $aaba$ e $aaab$. Sono 4, quindi il coefficiente è 4.
3. $2^6 = 64$ prodotti. Il prodotto $a^3 b^3$ viene dalle stringhe con tre lettere b, e ce ne sono $\binom{6}{3} = 20$.
4. No. $(x + 2)^2 = x^2 + 4x + 4$, e questa è uguale a $x^2 + 4$ solo quando $4x = 0$, quindi solo per $x = 0$.
:::

::: answer chk:bnt-theorem
1. $(x + 1)^6 = x^6 + 6x^5 + 15x^4 + 20x^3 + 15x^2 + 6x + 1$.
2. $(x - 2)^3 = x^3 - 6x^2 + 12x - 8$ e $(3 + y)^4 = 81 + 108y + 54y^2 + 12y^3 + y^4$.
3. Il termine $a \cdot 3ab^2$ da $a(a + b)^3$ e il termine $b \cdot 3a^2 b$ da $b(a + b)^3$. Insieme danno $6a^2 b^2$, come dice la regola di Tartaglia $\binom{4}{2} = \binom{3}{2} + \binom{3}{1}$.
4. Per $x = 1$: $(-1)^3 = -1$ e $1 - 6 + 12 - 8 = -1$. Per $y = 1$: $4^4 = 256$ e $81 + 108 + 54 + 12 + 1 = 256$.
:::

::: answer chk:bnt-terms
1. Il termine con $x^3$ in $(x + 3)^6$ ha $k = 3$: $\binom{6}{3} \cdot 3^3 = 20 \cdot 27 = 540$. Il termine con $x^2$ in $(1 - 2x)^7$ ha $k = 2$: $\binom{7}{2}(-2)^2 = 21 \cdot 4 = 84$.
2. Il quinto termine ha $k = 4$: $\binom{9}{4} a^5 (-b)^4 = 126a^5 b^4$.
3. Il termine generale è $\binom{6}{k} x^{6-k} \left(\frac{2}{x}\right)^k = \binom{6}{k} 2^k x^{6 - 2k}$. Non c'è $x$ per $k = 3$, e il termine è $20 \cdot 8 = 160$.
4. $1.01^6 \approx 1 + 6 \cdot 0.01 + 15 \cdot 0.0001 = 1.0615$. Il termine successivo è $20 \cdot 0.000001 = 0.00002$, quindi la quarta cifra decimale è corretta.
5. $1$, $1 \cdot \frac{8}{1} = 8$, $8 \cdot \frac{7}{2} = 28$, $28 \cdot \frac{6}{3} = 56$, $56 \cdot \frac{5}{4} = 70$, e per simmetria 56, 28, 8, 1.
:::

::: answer chk:bnt-sums
1. $2^7 = 128$, e la somma sui valori pari di $k$ è la metà, cioè $2^6 = 64$, per la @prop:bnt-alternating.
2. $1 \cdot 3 + 2 \cdot 3 + 3 \cdot 1 = 12$ e $3 \cdot 2^2 = 12$.
3. $(100 + 1)^3 = 100^3 + 3 \cdot 100^2 + 3 \cdot 100 + 1 = 1\,000\,000 + 30\,000 + 300 + 1 = 1\,030\,301$.
4. Con $x = 0.1$ e $n = 20$: $1.1^{20} \ge 1 + 20 \cdot 0.1 = 3$.
:::

## Esercizi

::: solution exr:bnt-expand
(a) $x^4 + 4x^3 + 6x^2 + 4x + 1$. (b) $x^4 - 8x^3 + 24x^2 - 32x + 16$. (c) $32 + 80y + 80y^2 + 40y^3 + 10y^4 + y^5$. Verifica: con $x = 1$ e $y = 1$ le somme sono $2^4 = 16$, $(-1)^4 = 1$ e $3^5 = 243$.
:::

::: solution exr:bnt-six
La riga 6 è 1, 6, 15, 20, 15, 6, 1. Quindi $(a + b)^6 = a^6 + 6a^5 b + 15a^4 b^2 + 20a^3 b^3 + 15a^2 b^4 + 6ab^5 + b^6$, e $(a - b)^6 = a^6 - 6a^5 b + 15a^4 b^2 - 20a^3 b^3 + 15a^2 b^4 - 6ab^5 + b^6$.
:::

::: solution exr:bnt-coefficients
(a) La potenza di $x$ è $7 - k = 4$ per $k = 3$, quindi il coefficiente è $\binom{7}{3} 3^3 = 35 \cdot 27 = 945$. (b) $\binom{6}{2}(-2)^2 = 15 \cdot 4 = 60$.
:::

::: solution exr:bnt-third
Il terzo termine ha $k = 2$: $\binom{10}{2} x^8 (-2)^2 = 45 \cdot 4x^8 = 180x^8$.
:::

::: solution exr:bnt-estimate-two
$1.01^8 \approx 1 + 8 \cdot 0.01 + 28 \cdot 0.0001 + 56 \cdot 0.000001 = 1.082856$, quindi $1.01^8 \approx 1.0829$. Inoltre, $0.98^5 = (1 - 0.02)^5 \approx 1 - 5 \cdot 0.02 + 10 \cdot 0.0004 - 10 \cdot 0.000008 = 0.90392$, quindi $0.98^5 \approx 0.9039$. Una calcolatrice dà $1.0828567\dots$ e $0.9039208\dots$.
:::

::: solution exr:bnt-hundred-one
$101^4 = (100 + 1)^4 = 100^4 + 4 \cdot 100^3 + 6 \cdot 100^2 + 4 \cdot 100 + 1 = 104\,060\,401$. Inoltre $1001^3 = 1000^3 + 3 \cdot 1000^2 + 3 \cdot 1000 + 1 = 1\,003\,003\,001$.
:::

::: solution exr:bnt-no-x
(a) Il termine generale è $\binom{8}{k} x^{8-k} x^{-k} = \binom{8}{k} x^{8 - 2k}$. Non c'è $x$ per $k = 4$, e il termine è $\binom{8}{4} = 70$. (b) Il termine generale è $\binom{6}{k} (2x)^{6-k} (-x^{-2})^k = (-1)^k \binom{6}{k} 2^{6-k} x^{6 - 3k}$. Non c'è $x$ per $k = 2$, e il termine è $15 \cdot 16 = 240$.
:::

::: solution exr:bnt-plus-minus
In $(a - b)^4$ i termini con $b$ e $b^3$ cambiano segno, quindi nella somma si eliminano: $(a + b)^4 + (a - b)^4 = 2a^4 + 12a^2 b^2 + 2b^4$. Con $a = \sqrt{2}$ e $b = 1$: $2 \cdot 4 + 12 \cdot 2 + 2 = 34$.
:::

::: solution exr:bnt-find-n
(a) $\binom{n}{2} = \frac{n(n - 1)}{2} = 45$ dà $n(n - 1) = 90 = 10 \cdot 9$, quindi $n = 10$. (b) Il coefficiente di $x$ è $\binom{n}{1} \cdot 2 = 2n = 24$, quindi $n = 12$. Il coefficiente di $x^2$ è $\binom{12}{2} \cdot 4 = 66 \cdot 4 = 264$.
:::

::: solution exr:bnt-middle
Ci sono 11 termini, e quello centrale è il sesto, con $k = 5$: $\binom{10}{5} x^5 \left(-\frac{1}{x}\right)^5 = -252$.
:::

::: solution exr:bnt-largest
Per la @prop:bnt-rise con $n = 15$, che è dispari, i due coefficienti centrali $\binom{15}{7}$ e $\binom{15}{8}$ sono i più grandi. Il loro valore è $\binom{15}{7} = \frac{15 \cdot 14 \cdot 13 \cdot 12 \cdot 11 \cdot 10 \cdot 9}{7!} = 6435$.
:::

::: solution exr:bnt-three
Poni $a = 1$ e $b = 2$ nel teorema binomiale: $3^n = (1 + 2)^n = \sum_{k=0}^{n} \binom{n}{k} 2^k$. Per il conteggio: ogni studente riceve uno tra 3 distintivi, quindi ci sono $3^n$ modi. Conta di nuovo usando l'insieme degli studenti con un distintivo rosso o blu. Se questo insieme ha $k$ studenti, ci sono $\binom{n}{k}$ modi per sceglierlo, e poi $2^k$ modi per assegnare a ciascuno di essi il rosso o il blu. Gli altri studenti ricevono il bianco. Sommando su $k$ si ottiene il primo membro.
:::

::: solution exr:bnt-odd-committee
Per la @prop:bnt-alternating, metà dei $2^{10}$ sottoinsiemi ha un numero dispari di elementi, quindi ci sono $2^9 = 512$ comitati.
:::

::: hint exr:bnt-two-chairs
Conta i modi per formare un comitato e designare un presidente e un segretario, due membri diversi del comitato.
:::

::: solution exr:bnt-two-chairs
Un club ha $n$ membri. Conta i modi per scegliere un comitato con un presidente e un segretario, che sono due membri diversi del comitato. Un comitato con $k$ membri ha $k$ scelte per il presidente e poi $k - 1$ scelte per il segretario, quindi il conteggio è $\sum_{k=2}^{n} k(k - 1) \binom{n}{k}$. Nell'altro ordine: scegli il presidente in $n$ modi e il segretario in $n - 1$ modi, e poi ciascuno degli altri $n - 2$ membri partecipa o meno, in $2^{n-2}$ modi. Quindi il conteggio è anche $n(n - 1) 2^{n-2}$.
:::

::: hint exr:bnt-thousand
Tutti i termini di $(1 + 0.01)^{1000}$ sono positivi. Somma i primi sei.
:::

::: solution exr:bnt-thousand
Sì. Tutti i termini di $(1 + 0.01)^{1000}$ sono positivi, quindi $1.01^{1000}$ è maggiore della somma dei suoi primi sei termini:
$$ 1 + 1000 \cdot 0.01 + \binom{1000}{2} 0.01^2 + \binom{1000}{3} 0.01^3 + \binom{1000}{4} 0.01^4 + \binom{1000}{5} 0.01^5. $$
I termini sono $1$, $10$, $49.95$, circa $166.2$, circa $414.2$ e circa $825.0$. La loro somma supera 1400. Infatti $1.01^{1000} \approx 20\,959$.
:::

::: hint exr:bnt-divisible
Scrivi $6 = 5 + 1$ e $9 = 8 + 1$.
:::

::: solution exr:bnt-divisible
$6^n = (1 + 5)^n = 1 + \binom{n}{1} 5 + \binom{n}{2} 5^2 + \dots + 5^n$. Quindi $6^n - 1$ è una somma di termini che contengono tutti il fattore 5, ed è divisibile per 5. Allo stesso modo $9^n - 1 = \binom{n}{1} 8 + \binom{n}{2} 8^2 + \dots + 8^n$ è divisibile per 8.
:::

::: hint exr:bnt-last-digits
Scrivi $11 = 10 + 1$ e $9 = 10 - 1$. Quali termini sono multipli di 100?
:::

::: solution exr:bnt-last-digits
$11^{10} = (1 + 10)^{10} = 1 + 10 \cdot 10 + \binom{10}{2} 10^2 + \dots$, e tutti i termini dal terzo in poi sono multipli di 100. Quindi $11^{10}$ è $1 + 100$ più un multiplo di 100, e le sue ultime due cifre sono 01. Inoltre, $9^{10} = (-1 + 10)^{10} = 1 - 10 \cdot 10 + \binom{10}{2} 10^2 - \dots$, che è 1 più un multiplo di 100. Quindi anche le sue ultime due cifre sono 01. Una calcolatrice conferma: $11^{10} = 25\,937\,424\,601$ e $9^{10} = 3\,486\,784\,401$.
:::

::: hint exr:bnt-vandermonde
Un termine con $x^r$ a primo membro viene da $x^k$ nella prima parentesi e $x^{r-k}$ nella seconda. Per l'ultima parte, usa $m = n = r$ e la simmetria dei coefficienti binomiali.
:::

::: solution exr:bnt-vandermonde
Per il @cor:bnt-special, $(1 + x)^m (1 + x)^n = \left(\sum_{k} \binom{m}{k} x^k\right) \left(\sum_{j} \binom{n}{j} x^j\right)$. Un prodotto $x^k \cdot x^j$ è $x^r$ quando $j = r - k$, quindi il coefficiente di $x^r$ a primo membro è $\sum_{k=0}^{r} \binom{m}{k} \binom{n}{r - k}$. A secondo membro è $\binom{m + n}{r}$. Due polinomi uguali per ogni $x$ hanno gli stessi coefficienti, quindi i due numeri sono uguali.

Per il conteggio, scegli $r$ persone tra $m$ donne e $n$ uomini. Ci sono $\binom{m + n}{r}$ modi. Dividi i comitati secondo il numero $k$ di donne: ci sono $\binom{m}{k}$ modi per scegliere le donne e $\binom{n}{r - k}$ modi per scegliere gli uomini. Sommando su $k$ si ottiene il primo membro.

Con $m = n = r$ e $\binom{n}{n - k} = \binom{n}{k}$, la formula diventa $\sum_{k=0}^{n} \binom{n}{k}^2 = \binom{2n}{n}$.
:::

::: hint exr:bnt-root-three
Sviluppa entrambe le potenze. Che cosa succede ai termini con una potenza dispari di $\sqrt{3}$?
:::

::: solution exr:bnt-root-three
Per il teorema binomiale, $\left(2 + \sqrt{3}\right)^n = \sum_k \binom{n}{k} 2^{n-k} \sqrt{3}^{\,k}$ e $\left(2 - \sqrt{3}\right)^n = \sum_k \binom{n}{k} 2^{n-k} \left(-\sqrt{3}\right)^k$. Nella somma delle due espressioni, i termini con $k$ dispari si eliminano, e i termini con $k$ pari compaiono due volte. Per $k$ pari, $\sqrt{3}^{\,k} = 3^{k/2}$ è un numero intero. Quindi la somma è 2 volte un numero intero, cioè un numero intero pari $S_n$.

Poiché $0 < 2 - \sqrt{3} < 1$, il numero $\left(2 - \sqrt{3}\right)^n$ è compreso tra 0 e 1, e diventa piccolo rapidamente. Quindi $\left(2 + \sqrt{3}\right)^n = S_n - \left(2 - \sqrt{3}\right)^n$ è di poco minore del numero intero $S_n$. Per $n = 5$, i termini con $k = 0, 2, 4$ danno $S_5 = 2\left(32 + 10 \cdot 8 \cdot 3 + 5 \cdot 2 \cdot 9\right) = 2 \cdot 362 = 724$. Quindi $\left(2 + \sqrt{3}\right)^5 \approx 723.9986$, di poco minore di 724.
:::
