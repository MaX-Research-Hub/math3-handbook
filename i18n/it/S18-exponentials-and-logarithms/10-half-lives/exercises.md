---
title: Esercizi
source: content/S18-exponentials-and-logarithms/10-half-lives/exercises.md
source_hash: "394d6fca"
translator: agent
reviewed_by: ""
---

::: exercise exr:hlf-compute {level=1}
Trova il tempo di raddoppio o il tempo di dimezzamento di ciascun modello, con $t$ in ore.
1. $Q(t) = 4 \cdot 1.2^t$
2. $Q(t) = 1.07^t$
3. $Q(t) = 2 \cdot 3^t$
4. $Q(t) = 900 \cdot 0.95^t$
5. $Q(t) = 100 \cdot 0.5^{t/3}$
6. $Q(t) = 20\,e^{-0.1t}$
:::

::: exercise exr:hlf-table {level=1}
Un campione di 640 g di una sostanza radioattiva ha tempo di dimezzamento 3 giorni. Costruisci una tabella della massa dopo 0, 3, 6, 9, 12 e 15 giorni. Dopo quanti giorni resta meno di 1 g?
:::

::: exercise exr:hlf-forms {level=1}
Scrivi $Q(t) = 5 \cdot 1.26^t$ nella forma $a \cdot 2^{t/T}$ e $R(t) = 80 \cdot 0.8^t$ nella forma $a \left(\frac12\right)^{t/H}$.
:::

::: exercise exr:hlf-mental {level=1}
Usa la regola del 70 per stimare il tempo di raddoppio all'1%, al 3.5%, al 7% e al 35% all'anno. Calcola i valori esatti e stabilisci per quali tassi la regola va bene.
:::

::: exercise exr:hlf-carbon-quick {level=1}
Senza calcolatrice, trova l'età di campioni che contengono $\frac12$, $\frac18$ e $\frac{1}{16}$ del loro carbonio-14. Quale frazione resta dopo 11 460 anni?
:::

::: exercise exr:hlf-caffeine {level=1}
Riprendi l'inizio del capitolo, con un tempo di dimezzamento di 5 ore per la caffeina.
1. Quando resta 1 mg della prima tazza?
2. Bevi una seconda tazza da 100 mg alle 13:00. Quanta caffeina c'è nel tuo corpo alle 23:00?
:::

::: exercise exr:hlf-two-doses {level=2}
Un paziente ha 120 mg di un farmaco nel sangue 1 ora dopo una dose, e 45 mg dopo 4 ore. Supponiamo che il decadimento sia esponenziale. Trova il tempo di dimezzamento e la quantità della dose al tempo 0.
:::

::: exercise exr:hlf-factor-k {level=2}
Sia $T$ il tempo di raddoppio di un modello. Dimostra che il tempo per moltiplicarsi per $k > 1$ è $T \log_2 k$. Trova il tempo per triplicare al 6% all'anno.
:::

::: exercise exr:hlf-transistors {level=2}
Il primo microprocessore, nel 1971, aveva circa 2300 transistor. Un chip grande del 2021 ne aveva circa 57 000 milioni. Supponiamo che la crescita sia stata esponenziale. Trova il tempo di raddoppio.
:::

::: exercise exr:hlf-any-interval {level=2}
Un paziente prende una dose $D$ di un farmaco ogni $\tau$ ore. In $\tau$ ore la quantità scende alla frazione $q = \left(\frac12\right)^{\tau/H}$, dove $H$ è il tempo di dimezzamento. Dimostra che subito dopo la $n$-esima dose la quantità è $D\,(1 + q + \cdots + q^{n-1}) = D \, \frac{1 - q^n}{1 - q}$ e che resta sotto $\frac{D}{1 - q}$. Trova questo valore per $D = 100$ mg, $H = 6$ ore e $\tau = 8$ ore.
:::

::: exercise exr:hlf-continuous {level=2}
Una popolazione cresce come $P(t) = P_0 \, e^{0.02t}$, con $t$ in anni. Trova esattamente il suo tempo di raddoppio e confrontalo con la regola del 70 per il 2%.
:::

::: exercise exr:hlf-cloth {level=2}
Un pezzo di stoffa contiene il 92% del carbonio-14 del lino nuovo. Trova la sua età. Se la misurazione ha un errore dell'1% in un verso o nell'altro, tra quali età si trova l'età reale?
:::

::: exercise exr:hlf-fit {level=2}
Una coltura ha 1200, 1900, 3100, 4800, 7900 e 12 500 cellule dalle ore 0 alle 5. Traccia i punti $(t, \log N)$. Traccia una retta di tendenza, trova un modello $N(t) = a \cdot b^t$ e il tempo di raddoppio.
:::

::: exercise exr:hlf-half-from-slope {level=2}
Su un grafico semilogaritmico, la retta di una quantità in decadimento passa per i valori 800 a $t = 2$ e 50 a $t = 14$. Trova il tempo di dimezzamento senza formula, contando i dimezzamenti. Poi trova il modello.
:::

::: exercise exr:hlf-seventy-two {level=3}
Dimostra che il tempo di raddoppio $T$ al $p$ % differisce da $\frac{72}{p}$ di meno di $\ln 2$ quando $p \ge 4$. Per quali valori di $p$ la stima $\frac{69.3}{p} + 0.35$ cade tra le due stime del @thm:hlf-seventy-bounds?
:::

::: exercise exr:hlf-uranium {level=3}
L'uranio naturale di oggi ha 0.72 atomi di uranio-235 ogni 100 atomi di uranio-238. I loro tempi di dimezzamento sono 704 milioni di anni e 4470 milioni di anni. Quando il rapporto era 3 atomi ogni 100? (A quell'epoca, reattori nucleari naturali funzionavano nelle rocce di Oklo, in Gabon.)
:::

::: exercise exr:hlf-not-converse {level=3}
Le cellule si dividono tutte nello stesso istante, una volta all'ora, alle ore piene. Quindi il numero è $Q(t) = 2^n$ per $n \le t < n + 1$, con $n$ intero. Dimostra che $Q(t + 1) = 2\,Q(t)$ per ogni $t$ reale, ma che $Q$ non è un modello esponenziale. Quale parte del @thm:hlf-doubling non vale in senso inverso?
:::

## Parliamone

1. Un amico dice: «Il tempo di dimezzamento è 8 giorni, quindi dopo 16 giorni il campione è sicuro.» Che cosa c'è di sbagliato e che cosa chiederesti prima di dire che un campione è sicuro?
2. La datazione con il carbonio-14 richiede la frazione di carbonio-14 nell'aria del passato. In che modo aiutano gli anelli degli alberi, e che cosa succede al metodo per i campioni successivi al 1950, quando i test di armi nucleari hanno immesso carbonio-14 nell'aria?
3. Progetto: ripeti l'esperimento con i dadi dell'@ex:hlf-dice con monete (scartando le teste) o con dolcetti che hanno una lettera su un lato. Traccia i tuoi conteggi su carta semilogaritmica, adatta una retta e confronta il tempo di dimezzamento con la teoria.
