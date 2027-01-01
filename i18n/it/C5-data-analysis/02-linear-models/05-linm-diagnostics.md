---
title: Diagnostica su dati reali
source: content/C5-data-analysis/02-linear-models/05-linm-diagnostics.md
source_hash: "258e04e8"
translator: agent
reviewed_by: ""
---

P2 nel Capitolo 10 ha dato tre strumenti per verificare un adattamento: il grafico dei residui (@fig:ols-residual-plot), gli [[hat-value|valori di leva]] (@def:ols-hat-value) e la [[cooks-distance|distanza di Cook]] (@def:ols-cooks-distance). Qui li usiamo su 392 automobili.

## Una curva nei residui

Adatta la percorrenza con la retta rispetto alla potenza, $\hat y = 39.936 - 0.1578\, \text{hp}$. Se il modello è giusto, i residui si disperdono attorno a 0 senza alcuno schema rispetto ai valori adattati. La @fig:linm-residuals mostra che non è così.

::: figure fig:linm-residuals {fig=c5-linm-residuals width=0.85}
I residui della retta della percorrenza rispetto alla potenza, in funzione dei valori adattati, che vanno da 3.6 a 32.7 miglia al gallone. I punti stanno per lo più sopra 0 a entrambe le estremità e sotto 0 al centro. La curva in colore è l'adattamento quadratico meno la retta. Scende da 11.1 all'estremità sinistra a $-2.35$ vicino al valore adattato 20.2 e risale a 5.4 all'estremità destra.
:::

Lo schema è una U. Il residuo medio è $+2.82$ per le 85 automobili sotto i 75 cavalli, $-1.33$ per le 240 automobili da 75 a 149 e $+1.17$ per le 67 automobili da 150 in su.

Ci sono due rimedi. Un'espansione in una base aggiunge curvatura: il polinomio di secondo grado dà $R^2 = 0.688$ e la spline della @fig:linm-spline-fit 0.702, contro 0.606 della retta. Anche una trasformazione del predittore aiuta: la retta $\hat y = 108.70 - 18.582 \log \text{hp}$ ha $R^2 = 0.668$, e ogni raddoppio della potenza costa 12.9 miglia al gallone.

## Una dispersione che cresce

La @fig:linm-residuals mostra un secondo schema. I residui si disperdono di più a destra, dove la percorrenza adattata è alta. Per la retta del peso, ordina le automobili per valore adattato e dividile in tre gruppi di 131, 130 e 131 automobili. Le deviazioni standard campionarie dei residui sono 2.67, 4.34 e 5.35 dal terzo più basso al più alto.

Una dispersione che cresce con la media viola l'ipotesi di varianza costante. Lo stimatore resta non distorto, ma i suoi errori standard di P2 sono sbagliati. I [[weighted-least-squares|minimi quadrati pesati]] con varianze note sono una cura (@def:nlm-gls). Un cambio di scala della risposta è un'altra cura.

## Trasformazioni della risposta

La percorrenza $y$ è una distanza per gallone. Il consumo $100/y$, in galloni per 100 miglia, è 100 volte il reciproco. La fisica suggerisce che il consumo sia approssimativamente lineare nel peso, poiché la resistenza al rotolamento e il lavoro per accelerare l'automobile crescono con la sua massa. Il logaritmo $\log y$ sta tra le due scale. La tabella adatta ciascuna risposta al peso, alla potenza o a entrambi.

| risposta | $R^2$ sul peso | $R^2$ sulla potenza | $R^2$ su entrambi |
| --- | --- | --- | --- |
| $y$ | 0.693 | 0.606 | 0.706 |
| $\log y$ | 0.767 | 0.689 | 0.788 |
| $100/y$ | 0.783 | 0.731 | 0.815 |

Questi valori di $R^2$ misurano risposte diverse. Riportati alle miglia al gallone, l'adattamento di $\log y$ sul peso dà $R^2 = 0.711$ e quello di $100/y$ dà 0.697, contro 0.693. Decide di più la dispersione. Con le automobili divise in terzi per il valore adattato di ciascun adattamento, fatto nello stesso modo, i residui hanno queste deviazioni standard.

| risposta | terzo più basso | terzo medio | terzo più alto | massimo su minimo |
| --- | --- | --- | --- | --- |
| $y$ | 2.67 | 4.34 | 5.35 | 2.0 |
| $\log y$ | 0.141 | 0.178 | 0.172 | 1.3 |
| $100/y$ | 0.591 | 0.777 | 0.916 | 1.5 |

Il consumo inverte lo schema: ora le automobili pesanti sono le più disperse. Il logaritmo dà la dispersione più uniforme. La sua retta è $\log y = 4.142 - 0.3505\, x$, con $x$ in 1000 libbre, quindi ogni 1000 libbre in più abbassa la percorrenza di circa il 29.6 per cento. Il consumo ha la retta $100/y = -0.380 + 1.734\, x$, con un'intercetta vicina a 0, come suggerisce la fisica. Teniamo $y$ stesso, poiché gli adattamenti di Huber e dei quantili trattano a modo loro una dispersione variabile.

## Valori di leva e distanza di Cook

Per la retta di $y$ nel peso, i valori di leva sommano a $p = 2$ e stanno tra 0.0026 e 0.0191 (@prop:ols-hat-value-bounds). Il più grande è quello della station wagon Pontiac Safari, a 5140 libbre l'automobile più pesante. Una regola comune contrassegna le automobili con $h_{ii} > 2p/n = 0.0102$, e 23 automobili la superano, tutte dalla parte dei pesi grandi, da 4456 a 5140 libbre.

P2 ha scritto la distanza di Cook come $D_i = e_i^2 h_{ii} / (p s^2 (1 - h_{ii})^2)$, con il residuo $e_i$ (@eq:ols-cook-formula). I cinque più grandi sono questi.

| automobile | $D_i$ | $h_{ii}$ | residuo | peso | mpg |
| --- | --- | --- | --- | --- | --- |
| Mazda GLC | 0.0383 | 0.0052 | 16.52 | 2110 | 46.6 |
| Honda Civic 1500 GL | 0.0299 | 0.0071 | 12.53 | 1850 | 44.6 |
| VW Rabbit C (diesel) | 0.0285 | 0.0054 | 14.03 | 2085 | 44.3 |
| VW Pickup | 0.0272 | 0.0051 | 14.07 | 2130 | 44.0 |
| VW Dasher (diesel) | 0.0244 | 0.0040 | 15.04 | 2335 | 43.4 |

Tutte e cinque sono automobili leggere con un residuo positivo grande e un valore di leva piccolo, e due hanno motori diesel. Nessun $D_i$ si avvicina a 1. Le automobili non sono errori, ma il file non ha una colonna per il tipo di carburante. Un modello non dovrebbe né scartarle in silenzio né lasciarle guidare l'adattamento, e se ne occupa la @sec:linm-robust.

::: check chk:linm-diagnostics
1. Quale schema in un grafico dei residui indica che il modello trascura una curva, e quale schema indica che la varianza non è costante?
2. Perché un'automobile con un residuo grande può avere una distanza di Cook piccola?
3. Un coefficiente di $\log y$ su $x$ è $-0.35$. Di che percentuale varia $y$ quando $x$ cresce di 1?
:::
