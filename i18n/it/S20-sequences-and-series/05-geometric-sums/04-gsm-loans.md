---
title: "Valore attuale e rimborso di un prestito"
source: content/S20-sequences-and-series/05-geometric-sums/04-gsm-loans.md
source_hash: "82badd6a"
translator: agent
reviewed_by: ""
---

Chi risparmia paga ora e riceve il denaro più tardi. Chi chiede un prestito riceve il denaro ora e paga più tardi. Per confrontare denaro in momenti diversi, riportiamo ogni importo a un unico istante. Per chi risparmia questo istante è la fine, per chi chiede un prestito è l'inizio.

## Il valore attuale

::: definition def:gsm-present-value (Valore attuale)
Sia $i > 0$ il tasso per un periodo. Il **valore attuale** di un importo $A$ pagato dopo $k$ periodi è
$$ \frac{A}{(1 + i)^k} = A(1 + i)^{-k}. $$
È l'importo che cresce fino ad $A$ in $k$ periodi al tasso $i$.
:::

Hai già visto i valori attuali in S18 (@sec:cmpd-yearly). Per esempio, al 5% annuo il valore attuale di 1000 tra 3 anni è $1000 \cdot 1.05^{-3} \approx 863.84$. Se metti in banca 863.84 ora, fra 3 anni hai 1000. Spostare un importo indietro di $k$ periodi significa dividerlo per $(1 + i)^k$, e spostarlo in avanti di $k$ periodi significa moltiplicarlo per $(1 + i)^k$.

::: theorem thm:gsm-present (Valore attuale di una rendita)
Una rendita ha $n$ pagamenti $P$ alla fine dei periodi $1, 2, \dots, n$, al tasso $i > 0$ per un periodo. La somma dei valori attuali dei pagamenti è
$$ V = P \cdot \frac{1 - (1 + i)^{-n}}{i}. $$
:::

::: proof
Il pagamento alla fine del periodo $k$ ha valore attuale $P(1 + i)^{-k}$. Quindi
$$ V = P(1 + i)^{-1} + P(1 + i)^{-2} + \dots + P(1 + i)^{-n}. $$
Questa è una serie geometrica con $n$ termini, primo termine $P(1 + i)^{-1}$ e ragione $(1 + i)^{-1}$, che è minore di 1. Per il @thm:gsm-sum,
$$ V = \frac{P}{1 + i} \cdot \frac{1 - (1 + i)^{-n}}{1 - (1 + i)^{-1}}. $$
Il denominatore è $1 - \frac{1}{1 + i} = \frac{i}{1 + i}$, quindi i fattori $1 + i$ si semplificano e $V = P \cdot \frac{1 - (1 + i)^{-n}}{i}$.
:::

La @fig:gsm-present mostra i cinque termini della somma per 1000 l'anno al 6%. Più il pagamento è lontano, minore è il suo valore attuale. Tutti insieme oggi valgono $1000 \cdot \frac{1 - 1.06^{-5}}{0.06} \approx 4212.36$.

::: figure fig:gsm-present {fig=s20-gsm-present width=0.95}
Cinque pagamenti di 1000 alla fine degli anni da 1 a 5 su una linea del tempo, al 6% annuo. Ciascuna freccia riporta un pagamento all'anno 0. Le barre all'anno 0 sono i valori attuali 943.40, 890.00, 839.62, 792.09 e 747.26. La loro somma è 4212.36.
:::

Il valore $V$ all'inizio e il valore $A$ alla fine del @thm:gsm-annuity sono collegati: $V(1 + i)^n = P \cdot \frac{(1 + i)^n - 1}{i} = A$. Quindi $V$ è il valore attuale di $A$, come dev'essere.

## Il rimborso di un prestito

Una banca presta ora $L$ e riceve indietro $n$ pagamenti uguali $P$. Al tasso $i$ del prestito, i pagamenti devono valere ora $L$. In S18 hai dimostrato questo fatto nell'@exr:cmpd-loan-present. Quindi $L = V$ e risolviamo rispetto a $P$.

::: proposition prop:gsm-payment (Rimborso di un prestito)
Un prestito $L$ al tasso $i > 0$ per un periodo viene rimborsato con $n$ pagamenti uguali alla fine dei periodi. Ciascun pagamento è
$$ P = \frac{L i}{1 - (1 + i)^{-n}}. $$
:::

::: proof
Il debito è zero dopo l'ultimo pagamento esattamente quando i pagamenti valgono ora $L$, come nella @prop:cmpd-loan e nell'@exr:cmpd-loan-present. Per il @thm:gsm-present questo significa $P \cdot \frac{1 - (1 + i)^{-n}}{i} = L$. Moltiplichiamo per $i$ e dividiamo per $1 - (1 + i)^{-n}$, che è positivo.
:::

Moltiplicando numeratore e denominatore per $(1 + i)^n$ si ottiene $P = \frac{L i (1 + i)^n}{(1 + i)^n - 1}$, la forma della @prop:cmpd-loan.

## Un piano di ammortamento

::: definition def:gsm-repayment-table (Piano di ammortamento)
Un **piano di ammortamento** di un prestito ha una riga per ciascun pagamento. Una riga mostra il pagamento, gli interessi del periodo, la parte del pagamento che rimborsa il debito e il debito dopo il pagamento.
:::

In ogni periodo gli interessi sono $i$ volte il debito all'inizio del periodo. Il pagamento copre prima questi interessi. Il resto del pagamento rimborsa una parte del debito. Kenji chiede in prestito 20 000 al 6% annuo per 5 anni. Per la @prop:gsm-payment, paga $P = \frac{20\,000 \cdot 0.06}{1 - 1.06^{-5}} \approx 4747.93$ ogni anno. Ecco il suo piano di ammortamento, con ogni importo arrotondato a due cifre decimali.

| anno | pagamento | interessi | rimborsato | debito dopo |
|---|---|---|---|---|
| 1 | 4747.93 | 1200.00 | 3547.93 | 16 452.07 |
| 2 | 4747.93 | 987.12 | 3760.81 | 12 691.26 |
| 3 | 4747.93 | 761.48 | 3986.45 | 8704.81 |
| 4 | 4747.93 | 522.29 | 4225.64 | 4479.17 |
| 5 | 4747.92 | 268.75 | 4479.17 | 0.00 |

L'arrotondamento lascia un'eccedenza di 0.01 alla fine, quindi l'ultimo pagamento è più piccolo di 0.01. In tutto Kenji paga $5 \cdot 4747.93 - 0.01 = 23\,739.64$, quindi il prestito gli costa 3739.64 di interessi.

Guarda la colonna «rimborsato»: $3760.81 \approx 1.06 \cdot 3547.93$ e $3986.45 \approx 1.06 \cdot 3760.81$. Le parti che rimborsano il debito si moltiplicano ogni anno per 1.06.

::: proposition prop:gsm-principal (Le parti che rimborsano il debito)
Un prestito $L$ al tasso $i > 0$ per un periodo viene rimborsato con $n$ pagamenti uguali $P$. Sia $c_k$ la parte del pagamento $k$ che rimborsa il debito. Allora $c_1 = P - iL$ e $c_{k+1} = (1 + i)c_k$ per ogni $k$. Quindi $c_1, c_2, \dots, c_n$ è una progressione geometrica di ragione $1 + i$, e la sua somma è $L$.
:::

::: proof
Sia $B_k$ il debito dopo il pagamento $k$, con $B_0 = L$. Il pagamento $k + 1$ copre gli interessi $iB_k$, quindi $c_{k+1} = P - iB_k$ e il debito scende a $B_k - c_{k+1}$. In particolare $c_1 = P - iL$. Poiché $B_k = B_{k-1} - c_k$,
$$ c_{k+1} = P - iB_k = P - iB_{k-1} + ic_k = c_k + ic_k = (1 + i)c_k. $$
Le parti $c_1, \dots, c_n$ insieme rimborsano tutto il debito, perché il debito è zero dopo l'ultimo pagamento. Quindi la loro somma è $L$.
:::

La proposizione dà una verifica della @prop:gsm-payment. Per il @thm:gsm-sum le parti hanno somma $c_1 \cdot \frac{(1 + i)^n - 1}{i}$. Con $c_1 = P - iL$ questa somma è $L$ esattamente quando $P\left((1 + i)^n - 1\right) = iL(1 + i)^n$, che è di nuovo il pagamento della @prop:cmpd-loan.

## Prestiti lunghi

In un prestito lungo gli interessi assorbono la maggior parte dei primi pagamenti. Ana e Tom comprano un appartamento con un prestito di 200 000 al 4% annuo per 25 anni. Il loro pagamento è $\frac{200\,000 \cdot 0.04}{1 - 1.04^{-25}} \approx 12\,802.39$ l'anno. Gli interessi del primo anno sono 8000, quindi solo 4802.39 del primo pagamento rimborsa il debito. In tutto pagano $25 \cdot 12\,802.39 \approx 320\,060$, cioè 120 060 in più del prestito. La @fig:gsm-split mostra come si suddivide ciascun pagamento. All'inizio il debito scende lentamente: dopo 15 dei 25 anni, il debito residuo è ancora 103 838.87, più della metà del prestito.

::: figure fig:gsm-split {fig=s20-gsm-split width=0.9}
I 25 pagamenti annuali di 12 802.39 per un prestito di 200 000 al 4%. In ogni barra la parte scura sono gli interessi, e la parte chiara rimborsa il debito. Le parti chiare si moltiplicano ogni anno per 1.04, da 4802.39 a circa 12 310.
:::

::: check chk:gsm-loans
1. Calcola il valore attuale di 5000 tra 4 anni al 3% annuo.
2. Calcola il valore attuale di 60 pagamenti di 300, uno alla fine di ogni mese, allo 0.5% mensile.
3. Un prestito di 9000 all'1% mensile viene rimborsato con 24 rate mensili uguali. Calcola la rata e la prima riga del piano di ammortamento.
4. Nella tabella di Kenji, la prima parte che rimborsa il debito è 3547.93. Usa la @prop:gsm-principal per calcolare la parte dell'anno 5 senza usare la tabella.
:::
