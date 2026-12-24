---
title: "Risparmio e prestito con rate uguali"
source: content/S18-exponentials-and-logarithms/05-compound-interest/04-cmpd-saving.md
source_hash: "83215cc4"
translator: agent
reviewed_by: ""
---

Poche persone depositano una somma sola e aspettano. La maggior parte mette da parte un po' ogni anno o ogni mese. Mai versa 1000 in un conto alla fine di ogni anno, al 5% l'anno. Quanti soldi ha dopo 10 anni? Ogni deposito matura interessi per un numero diverso di anni, quindi ci serve la somma di molte potenze.

## Molti depositi

La @fig:cmpd-deposits mostra quattro depositi di 1000 su una linea del tempo. Il deposito alla fine dell'anno 1 matura interessi per 3 anni e cresce fino a $1000 \cdot 1.05^3$. Il deposito dell'anno 2 cresce fino a $1000 \cdot 1.05^2$, il deposito dell'anno 3 cresce fino a $1000 \cdot 1.05$, e l'ultimo deposito non ha tempo per maturare interessi.

::: figure fig:cmpd-deposits {fig=s18-cmpd-deposits width=0.95}
Quattro depositi di 1000 alla fine degli anni da 1 a 4, al 5% l'anno. Ogni freccia trasporta un deposito alla fine dell'anno 4, dove vale $1000 \cdot 1.05^k$ dove $k$ è il numero di anni rimanenti. La somma dei quattro valori è 4310.13.
:::

Quindi il montante dopo 4 anni è $1000\left(1 + 1.05 + 1.05^2 + 1.05^3\right)$. Nel Capitolo 1 hai sommato le potenze di 2 raddoppiando la somma (@prop:dbl-sum). Lo stesso ragionamento funziona con qualsiasi fattore.

::: proposition prop:cmpd-sum (La somma delle potenze)
Sia $m \ne 1$ e sia $n \ge 1$ un numero intero. Allora
$$ 1 + m + m^2 + \dots + m^{n-1} = \frac{m^n - 1}{m - 1}. $$
:::

::: proof
Sia $S$ la somma. Allora $mS = m + m^2 + \dots + m^{n-1} + m^n$. Le due somme hanno in comune i termini $m, m^2, \dots, m^{n-1}$, che si annullano nella sottrazione:
$$ mS - S = m^n - 1. $$
Quindi $(m - 1)S = m^n - 1$. Poiché $m \ne 1$, possiamo dividere per $m - 1$.
:::

Per $m = 2$ questa è la somma dei raddoppi $1 + 2 + \dots + 2^{n-1} = 2^n - 1$ del Capitolo 1.

::: proposition prop:cmpd-savings (Un piano di risparmio)
Una somma $D$ viene versata alla fine di ogni anno per $n$ anni, al tasso $r > 0$ annuo. Subito dopo l'ultimo deposito il conto contiene
$$ S = D \cdot \frac{(1 + r)^n - 1}{r}. $$
:::

::: proof
Il deposito dell'anno $k$ matura interessi per $n - k$ anni, quindi alla fine vale $D(1 + r)^{n-k}$, per la @prop:cmpd-yearly. Al variare di $k$ da $n$ a 1, l'esponente varia da 0 a $n - 1$. Quindi $S = D\left(1 + m + \dots + m^{n-1}\right)$ con $m = 1 + r$. Per la @prop:cmpd-sum, $S = D \cdot \frac{m^n - 1}{m - 1}$, e $m - 1 = r$.
:::

Per Mai, $S = 1000 \cdot \frac{1.05^{10} - 1}{0.05} \approx 12\,577.89$. Ha versato 10 000, quindi 2577.89 sono interessi. Dopo 20 anni ha versato 20 000 e possiede circa 33 065.95. La @fig:cmpd-savings mostra che la parte degli interessi cresce ogni anno.

::: figure fig:cmpd-savings {fig=s18-cmpd-savings width=0.9}
Il conto di Mai alla fine di ogni anno per 20 anni, con 1000 versati ogni anno al 5%. La parte chiara di ogni barra è la somma dei depositi, quella scura sono gli interessi. Dopo 20 anni gli interessi ammontano a 13 065.95, quasi due terzi dei depositi.
:::

## Rimborsare un prestito

Un prestito funziona al contrario. Leo prende in prestito 10 000 all'8% annuo. Rimborsa la stessa rata $R$ alla fine di ogni anno per 5 anni. Ogni anno il debito prima cresce dell'8%, poi il pagamento lo riduce. Quale rata $R$ estingue il debito dopo il quinto pagamento?

::: proposition prop:cmpd-loan (Il debito residuo di un prestito)
Un prestito $L$ al tasso $r > 0$ annuo viene rimborsato con rate di $R$ alla fine di ogni anno. Sia $m = 1 + r$. Subito dopo il $k$-esimo pagamento il debito è
$$ B_k = L m^k - R \cdot \frac{m^k - 1}{m - 1}. $$
Il debito è nullo dopo $n$ pagamenti quando $R = \dfrac{L r m^n}{m^n - 1}$.
:::

::: proof
Nell'anno $k + 1$ il debito cresce fino a $m B_k$, e poi il pagamento sottrae $R$, quindi $B_{k+1} = m B_k - R$. La formula è vera per $k = 0$, poiché $B_0 = L$ e la frazione vale 0. Supponiamo che sia vera per un certo $k$. Allora
$$ B_{k+1} = m\left(L m^k - R \cdot \frac{m^k - 1}{m - 1}\right) - R = L m^{k+1} - R \cdot \frac{m^{k+1} - m + (m - 1)}{m - 1}, $$
che è la formula per $k + 1$. Quindi è vera per ogni $k$. Infine, $B_n = 0$ significa $L m^n = R \cdot \frac{m^n - 1}{r}$, e ricaviamo $R$.
:::

Per Leo, $R = \frac{10\,000 \cdot 0.08 \cdot 1.08^5}{1.08^5 - 1} \approx 2504.56$. In 5 anni paga $5 \cdot 2504.56 = 12\,522.80$, quindi il prestito gli costa 2522.80 di interessi. La @fig:cmpd-loan mostra il debito. Il debito sale con gli interessi e scende con ogni pagamento, e alla fine vincono i pagamenti.

::: figure fig:cmpd-loan {fig=s18-cmpd-loan width=0.9}
Il debito di Leo durante 5 anni. Ogni anno gli interessi aumentano il debito dell'8%, e la rata di 2504.56 lo riduce. Subito dopo i pagamenti il debito è 8295.44, 6454.51, 4466.30, 2319.04 e 0.
:::

::: example ex:cmpd-target (Risparmiare per un obiettivo)
Kim vuole 20 000 in 8 anni. Può risparmiare la stessa somma alla fine di ogni anno al 4%. Quanto deve risparmiare ogni anno?

Per la @prop:cmpd-savings, $D \cdot \frac{1.04^8 - 1}{0.04} = 20\,000$. La frazione vale circa 9.2142, quindi $D \approx \frac{20\,000}{9.2142} \approx 2170.56$.
:::

::: check chk:cmpd-saving
1. Calcola $1 + 3 + 9 + \dots + 3^7$ con la @prop:cmpd-sum.
2. Trova il valore di un piano di 500 alla fine di ogni anno per 6 anni, al 3% annuo.
3. Un prestito di 4000 al 6% annuo viene rimborsato in 3 rate annuali uguali. Trova la rata.
4. Nella @fig:cmpd-loan, perché il debito diminuisce di più ogni anno, anche se la rata resta la stessa?
:::
