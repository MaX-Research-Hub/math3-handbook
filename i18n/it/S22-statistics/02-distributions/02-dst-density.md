---
title: "Istogrammi su scala di densità"
source: content/S22-statistics/02-distributions/02-dst-density.md
source_hash: "a43164ed"
translator: agent
reviewed_by: ""
---

Da maggio a settembre 1973, una stazione di New York misurò l'ozono nell'aria ogni pomeriggio, in parti per miliardo (ppb). Abbiamo letture per 116 giorni [@chambers1983]. La maggior parte delle letture è bassa, ma alcune sono molto più alte. È quindi naturale raggrupparle in classi strette dove i dati sono fitti e in classi larghe dove sono radi. La tabella usa le classi 0-20, 20-40, 40-60, 60-100 e 100-170.

| Ozono (ppb) | 0-20 | 20-40 | 40-60 | 60-100 | 100-170 |
| --- | --- | --- | --- | --- | --- |
| Frequenza | 33 | 37 | 15 | 24 | 7 |
| Percentuale | 28.4 | 31.9 | 12.9 | 20.7 | 6.0 |

## Il problema delle classi di ampiezza diversa

Se disegniamo queste frequenze come altezze delle barre, otteniamo la @fig:dst-unequal (a). La barra da 60 a 100 sembra grande quanto le prime due barre messe insieme, e la barra da 100 a 170 sembra più grande della barra da 40 a 60. Ma solo 7 giorni superano 100, mentre 15 giorni cadono tra 40 e 60. L'occhio giudica una barra dalla sua area, e una classe larga ottiene un'area grande anche quando i suoi valori sono radi. In S13 tutte le classi avevano la stessa ampiezza, quindi l'area di ogni barra era proporzionale alla sua frequenza (@prop:dph-area). Con ampiezze diverse questo non è più vero.

::: figure fig:dst-unequal {fig=s22-dst-unequal width=1}
Le letture dell'ozono di 116 giorni a New York nel 1973 [@chambers1983]. (a) I conteggi disegnati come altezze fanno sembrare le classi larghe troppo grandi. (b) Su scala di densità l'area di ogni barra è la sua percentuale. L'area colorata, da 30 a 50 ppb, è circa il 22% del totale.
:::

## La scala di densità

La soluzione è scegliere le altezze in modo che le aree siano giuste.

::: definition def:dst-density (Scala di densità)
In un istogramma su **scala di densità**, l'altezza della barra su una classe è la frequenza relativa della classe divisa per l'ampiezza della classe. Questa altezza si chiama densità della classe.
:::

Con la frequenza relativa espressa in percentuale, l'unità dell'altezza è «per cento per unità della variabile». Per l'ozono, la classe da 60 a 100 contiene il 20.7% dei giorni e ha ampiezza 40 ppb, quindi la sua altezza è $20.7 \div 40 \approx 0.52$ per cento per ppb. La classe da 0 a 20 ha altezza $28.4 \div 20 = 1.42$ per cento per ppb. La @fig:dst-unequal (b) mostra tutte e cinque le barre.

::: proposition prop:dst-area (L'area è la percentuale)
Su scala di densità, l'area di ogni barra è la frequenza relativa della sua classe, e le aree di tutte le barre hanno somma 1. In percentuale, le aree sono le percentuali delle classi e hanno somma 100.
:::

::: proof
Una barra su una classe di ampiezza $w_j$ con frequenza relativa $p_j$ è un rettangolo con base $w_j$ e altezza $\frac{p_j}{w_j}$. La sua area è $w_j \cdot \frac{p_j}{w_j} = p_j$. L'area totale è $\sum_j p_j$, che vale 1 per la @prop:dst-relative-sum.
:::

Quindi la scala di densità dà all'occhio proprio ciò che l'occhio giudica. L'asse verticale di un istogramma così non mostra frequenze né percentuali. Mostra quanto i dati sono fitti: la percentuale di dati per ogni unità lungo l'asse. Dove i dati sono fitti le barre sono alte, dove sono radi sono basse, indipendentemente dall'ampiezza delle classi.

::: pitfall pit:dst-height (Un'altezza non è una percentuale)
Su scala di densità, l'altezza 1.42 non significa che l'1.42% dei giorni cade nella classe da 0 a 20. Quella classe contiene il 28.4% dei giorni. Moltiplica l'altezza per l'ampiezza per ottenere la percentuale.
:::

## Leggere le percentuali come aree

Un istogramma su scala di densità ci permette anche di stimare la percentuale dei dati compresa tra due valori qualsiasi. Supponiamo che i valori siano distribuiti uniformemente all'interno di ogni classe. Allora una parte della classe contiene la stessa frazione della percentuale della barra.

::: example ex:dst-between (Ozono da 30 a 50)
Quale percentuale dei giorni ebbe tra 30 e 50 ppb di ozono? L'intervallo copre la metà destra della classe da 20 a 40 e la metà sinistra della classe da 40 a 60. La stima è l'area colorata nella @fig:dst-unequal (b):
$$ \tfrac12 \cdot 31.9\% + \tfrac12 \cdot 12.9\% = 22.4\% . $$
Nella lista ci sono 26 letture da 30 a 50, e anche $\frac{26}{116} \approx 22.4\%$. È una coincidenza fortunata. La stima può essere sbagliata quando i valori si addensano verso un estremo della classe.
:::

Quando i dati provengono da una misura, molti libri disegnano solo l'istogramma e non forniscono alcuna tabella. Allora le aree sono l'unica informazione che abbiamo. Il Capitolo 4 sostituisce le barre con una curva liscia, e le aree sotto quella curva svolgeranno lo stesso ruolo.

::: check chk:dst-density
1. Una classe da 10 a 25 contiene il 30% dei dati. Qual è la sua altezza su scala di densità?
2. Su scala di densità, una barra sulla classe da 4 a 6 ha altezza 7.5 per cento per unità. Quale percentuale dei dati cade in quella classe?
3. Usa la tabella dell'ozono per stimare la percentuale dei giorni con più di 80 ppb.
:::
