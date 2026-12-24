---
title: "La media di una somma"
source: content/S21-counting-and-probability/11-numbers-from-chance/04-rvr-linearity.md
source_hash: "8da94793"
translator: agent
reviewed_by: ""
---

Per trovare $E(X)$ dalla definizione, serve la distribuzione completa di $X$. Per il numero di studenti che ricevono la propria carta nella domanda iniziale, la distribuzione richiede le dismutazioni del Capitolo 6. In questa sezione troviamo la media senza conoscere la distribuzione. Lo strumento è una sola regola: la media di una somma è la somma delle medie.

## La linearità del valore atteso

::: theorem thm:rvr-linearity (La media di una somma)
Siano $X$ e $Y$ variabili aleatorie definite sullo stesso spazio campionario. Allora
$$ E(X + Y) = E(X) + E(Y). $$
Più in generale, $E(X_1 + X_2 + \dots + X_n) = E(X_1) + E(X_2) + \dots + E(X_n)$ per variabili aleatorie $X_1, \dots, X_n$ definite sullo stesso spazio campionario.
:::

::: proof
Per il @thm:rvr-outcomes,
$$ E(X + Y) = \sum_{\omega} \big(X(\omega) + Y(\omega)\big)\, p(\omega) = \sum_{\omega} X(\omega)\, p(\omega) + \sum_{\omega} Y(\omega)\, p(\omega) = E(X) + E(Y). $$
Per $n$ variabili aleatorie, applichiamo $n - 1$ volte la regola per due variabili: $E(X_1 + \dots + X_n) = E(X_1 + \dots + X_{n-1}) + E(X_n)$, e così via.
:::

Questa regola è la **linearità del valore atteso**. Con la @prop:rvr-linear dà $E(aX + bY + c) = aE(X) + bE(Y) + c$. La regola vale senza nessuna condizione. Le variabili aleatorie $X$ e $Y$ possono essere legate in qualsiasi modo. Per esempio, $Y$ può essere una funzione di $X$.

Con due dadi, la somma è $S = R + B$, il numero rosso più il numero blu. Ciascuno ha media 3.5, quindi $E(S) = 3.5 + 3.5 = 7$, senza alcuna tabella. Con dieci dadi, la somma attesa è $10 \cdot 3.5 = 35$, benché per trovare la distribuzione di quella somma serva parecchio lavoro.

## Variabili indicatrici

::: definition def:rvr-indicator (Variabile indicatrice) {lean="none: the school name for the indicator function of an event, Set.indicator with the value 1 in Mathlib"}
Sia $A$ un evento. La **variabile indicatrice** di $A$ è la variabile aleatoria $I_A$ con $I_A(\omega) = 1$ se $\omega$ appartiene ad $A$, e $I_A(\omega) = 0$ se $\omega$ non appartiene ad $A$.
:::

Quindi $I_A = 1$ quando $A$ si verifica e $I_A = 0$ quando non si verifica. La sua distribuzione ha due valori: $P(I_A = 1) = P(A)$ e $P(I_A = 0) = 1 - P(A)$. Quindi
$$ E(I_A) = 1 \cdot P(A) + 0 \cdot (1 - P(A)) = P(A). $$

Ora supponiamo che $X$ conti quanti tra gli eventi $A_1, \dots, A_n$ si verificano. Per ogni esito, la somma $I_{A_1} + \dots + I_{A_n}$ aggiunge 1 per ogni evento che si verifica e 0 per ogni evento che non si verifica. Quindi $X = I_{A_1} + \dots + I_{A_n}$, e per linearità
$$ E(X) = P(A_1) + P(A_2) + \dots + P(A_n). $$
Per trovare la media di un conteggio, si sommano le probabilità degli eventi che si contano. Non serve sapere come gli eventi sono legati tra loro.

::: example ex:rvr-own-cards (Alunni con la propria carta)
Si distribuiscono a caso $n$ carte con i nomi di $n$ alunni, una carta a ogni alunno. Sia $A_i$ l'evento «l'alunno $i$ riceve la propria carta». Le distribuzioni in cui succede corrispondono alle permutazioni delle altre $n - 1$ carte, quindi $P(A_i) = \frac{(n - 1)!}{n!} = \frac{1}{n}$. Il numero $X$ di alunni con la propria carta è $I_{A_1} + \dots + I_{A_n}$, quindi
$$ E(X) = n \cdot \frac{1}{n} = 1. $$
Questa è la risposta alla domanda iniziale, per ogni $n$. La @fig:rvr-table la verifica per $n = 3$. Per $n = 5$, la @prop:inx-fixed dà i numeri di distribuzioni con $k = 0, 1, \dots, 5$ nomi al proprio posto, che sono 44, 45, 20, 10, 0 e 1, e infatti $\frac{45 + 2 \cdot 20 + 3 \cdot 10 + 5 \cdot 1}{120} = \frac{120}{120} = 1$.
:::

::: figure fig:rvr-table {fig=s21-rvr-table width=0.75}
Le 6 distribuzioni di 3 carte a 3 alunni, una distribuzione per riga. Le colonne $I_1$, $I_2$ e $I_3$ valgono 1 quando l'alunno 1, 2 o 3 riceve la propria carta, e l'ultima colonna è la loro somma $X$. Ciascuna delle colonne $I_1$, $I_2$ e $I_3$ contiene due 1, quindi la somma della colonna $X$ è $2 + 2 + 2 = 6$, e $E(X) = \frac{6}{6} = 1$.
:::

::: example ex:rvr-faces (Facce in sei lanci)
Lancia un dado 6 volte. Quante facce diverse ti aspetti di vedere? Sia $A_j$ l'evento «la faccia $j$ esce almeno una volta». Per la regola del complementare, $P(A_j) = 1 - \left(\frac{5}{6}\right)^6 = 1 - \frac{15\,625}{46\,656} \approx 0.665$. Il numero di facce diverse è $I_{A_1} + \dots + I_{A_6}$, quindi il suo valore atteso è $6 \cdot 0.665 \approx 3.99$. In media, sei lanci mostrano solo circa 4 delle 6 facce.
:::

::: example ex:rvr-aces-five (Assi in cinque carte)
Si danno 5 carte e sia $A$ il numero di assi. Sia $C_i$ l'evento «la carta numero $i$ è un asso». Ciascuna carta è un asso con probabilità $\frac{4}{52} = \frac{1}{13}$, come nell'@ex:eql-second-card. Quindi $E(A) = \frac{5}{13}$. Con due carte la regola dà $\frac{2}{13}$, la risposta del punto 4 del @chk:rvr-expected.
:::

::: pitfall pit:rvr-product (La media di un prodotto)
La linearità è una regola per le somme. Per un prodotto, $E(XY) = E(X)E(Y)$ in generale è falso. Si lancia una moneta e sia $X = Y$ l'indicatrice di testa. Allora $XY = X$, perché $1 \cdot 1 = 1$ e $0 \cdot 0 = 0$. Quindi $E(XY) = \frac{1}{2}$, ma $E(X)E(Y) = \frac{1}{4}$. La @sec:rvr-spread mostra quando la regola per i prodotti è vera.
:::

::: check chk:rvr-linearity
1. Trova la somma attesa dei numeri su 4 dadi.
2. Un test ha 20 domande, ciascuna con 4 risposte tra cui scegliere. Lan indovina ogni risposta a caso. Trova il numero atteso di risposte esatte.
3. Si lancia una moneta 10 volte. Un «cambio» è una posizione in cui un lancio differisce dal lancio precedente. Trova il numero atteso di cambi.
4. Sei amici giocano a Babbo Natale segreto. Usa il numero $D_6 = 265$ del Capitolo 6 per trovare la probabilità che nessuno peschi il proprio nome. Qual è il numero atteso di amici che pescano il proprio nome?
:::
