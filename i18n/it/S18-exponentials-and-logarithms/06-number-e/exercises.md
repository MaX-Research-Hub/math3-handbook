---
title: Esercizi
source: content/S18-exponentials-and-logarithms/06-number-e/exercises.md
source_hash: "f76ef715"
translator: agent
reviewed_by: ""
---

::: exercise exr:enum-table {level=1}
Calcola $a_5$, $b_5$, $a_6$ e $b_6$ con tre decimali. Quale intervallo per $e$ ottieni? Quale dei due intervalli è più breve?
:::

::: exercise exr:enum-daily {level=1}
La banca dell'inizio del capitolo paga il 100% all'anno e accredita gli interessi ogni giorno. Quanto diventa 1 dopo un anno? Quanto dista questo importo da $e$?
:::

::: exercise exr:enum-three-banks {level=1}
Depositi 2500 in una banca all'8% annuo per 3 anni. Calcola l'importo se la banca accredita gli interessi ogni trimestre, ogni mese e in modo continuo.
:::

::: exercise exr:enum-powers {level=1}
Usa una calcolatrice per calcolare $2^{1.5}$, $e^{1.5}$ e $3^{1.5}$, poi $2^{-2}$, $e^{-2}$ e $3^{-2}$. In quale ordine stanno i tre numeri in ogni riga? Spiega i due ordini con la @prop:rexp-base-order.
:::

::: exercise exr:enum-factorials {level=1}
Calcola $7!$ e $s_7 = 1 + 1 + \frac{1}{2!} + \dots + \frac{1}{7!}$. Usa il @thm:enum-series per dare un intervallo per $e$ di lunghezza $\frac{1}{7! \cdot 7}$.
:::

::: exercise exr:enum-present {level=1}
Quale importo devi mettere in banca oggi per avere 5000 dopo 6 anni, al 3% annuo con capitalizzazione continua?
:::

::: exercise exr:enum-offers {level=1}
Tre banche fanno offerte per un anno: 7% pagato una volta, 6.8% con capitalizzazione continua e 6.9% con capitalizzazione mensile. Calcola la crescita effettiva di ciascuna offerta. Quale offerta è la migliore?
:::

::: exercise exr:enum-chord-bounds {level=1}
Usa la @prop:enum-chord per dare un intervallo per $e^{0.5}$, per $e^{0.25}$ e per $e^{0.1}$. Confronta con i valori di una calcolatrice.
:::

::: exercise exr:enum-any-rate {level=2}
Sia $r > 0$ e $c_n = \left(1 + \frac{r}{n}\right)^n$. Dimostra che $c_{n-1} < c_n$ per $n \ge 2$. Segui la dimostrazione della @prop:enum-rise e dimostra prima che
$$\frac{1 + \frac{r}{n}}{1 + \frac{r}{n-1}} = 1 - \frac{r}{n(n - 1 + r)}.$$
:::

::: exercise exr:enum-ratio-one {level=2}
Sia $r > 0$ e sia $k$ un numero intero con $k \ge r$. Sia $m$ un numero intero con $m \ge k$.

(a) Spiega perché $\left(1 + \frac1m\right)^r \le \left(1 + \frac1m\right)^k$.

(b) Usa $1 + \frac1m = \frac{1}{1 - \frac{1}{m+1}}$ e la disuguaglianza di Bernoulli per dimostrare che $\left(1 + \frac1m\right)^k \le \frac{m + 1}{m + 1 - k}$.

(c) Perché questo dimostra che $\left(1 + \frac1m\right)^r$ si avvicina a 1 al crescere di $m$? Per $r = 0.05$, quale $m$ rende il rapporto minore di $1.0001$?
:::

::: exercise exr:enum-left-chords {level=2}
Sia $h = \frac1k$ con $k \ge 2$. La corda di $y = e^x$ da $(-h, e^{-h})$ a $(0, 1)$ ha pendenza $\frac{1 - e^{-h}}{h}$. Usa la @prop:enum-chord per dimostrare che questa pendenza sta tra $\frac{1}{1+h}$ e $1$.
:::

::: exercise exr:enum-minus {level=2}
(a) Calcola $\left(1 - \frac1n\right)^n$ per $n = 2$, $10$ e $100$, e confronta con $\frac1e \approx 0.3679$.

(b) Mostra che $\left(1 - \frac1n\right)^n = \frac{1}{b_{n-1}}$ per $n \ge 2$. Spiega con la @prop:enum-fall perché questi numeri crescono verso $\frac1e$.
:::

::: exercise exr:enum-e-squared {level=2}
(a) Mostra che $\left(1 + \frac{2}{2m}\right)^{2m} = a_m^2$. Perché questo numero è minore di $e^2$?

(b) Calcola $\left(1 + \frac{2}{1000}\right)^{1000}$ e la somma $1 + 2 + \frac{2^2}{2!} + \dots + \frac{2^{10}}{10!}$. Confronta entrambi con $e^2$ su una calcolatrice.
:::

::: exercise exr:enum-doubling-time {level=2}
Il denaro cresce del 5% all'anno con capitalizzazione continua. Calcola $e^{0.65}$ e $e^{0.7}$, e mostra che il denaro raddoppia tra l'anno 13 e l'anno 14. Al tasso $p$ %, perché il denaro raddoppia dopo circa $\frac{70}{p}$ anni?
:::

::: exercise exr:enum-not-fraction {level=3}
Dimostra che $e$ non è una frazione. Supponiamo che $e = \frac{p}{q}$ con numeri interi $p$ e $q \ge 2$. Usa il @thm:enum-series con $j = q$ e moltiplica per $q!$.
:::

::: exercise exr:enum-factorial-bounds {level=3}
(a) Mostra che $a_1 a_2 \cdots a_{n-1} = \frac{n^n}{n!}$ e $b_1 b_2 \cdots b_{n-1} = \frac{n^n}{(n-1)!}$.

(b) Usa la @prop:enum-between per dimostrare che $e \left(\frac{n}{e}\right)^n < n! < e\,n \left(\frac{n}{e}\right)^n$ per $n \ge 2$. Verifica le due stime per $n = 5$ e $n = 10$.
:::

::: exercise exr:enum-pi {level=3}
Quale numero è più grande, $e^\pi$ o $\pi^e$? Prendi per buono che $e^x > 1 + x$ per ogni numero reale $x \ne 0$, un fatto che N1, *Analisi*, dimostra. Usa $x = \frac{\pi}{e} - 1$.
:::

## Parliamone

1. Le banche indicano due tassi: il tasso nominale e il tasso annuo effettivo. Perché esistono entrambi? Trova due offerte reali e confrontale.
2. L'inizio del capitolo mostra che accrediti più frequenti danno più denaro, ma non senza limite. Spiega il motivo a un amico senza formule.
3. Perché i matematici chiamano $e$ naturale, quando 10 è la base del nostro sistema di numerazione? Usa le pendenze della @sec:enum-natural-exp nella tua risposta.
4. Progetto: su un foglio di calcolo, calcola $a_n$, $b_n$ e $s_j$ in tre colonne per $n, j = 1, \dots, 30$. Quante cifre decimali di $e$ dà ciascuna colonna? Quale colonna è la più veloce e perché?
