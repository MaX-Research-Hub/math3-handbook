---
title: "Leggi di potenza e grafici bilogaritmici"
source: content/S24-precalculus/11-fitting-models/03-fit-power-laws.md
source_hash: "013e02a3"
translator: agent
reviewed_by: ""
---

Torniamo ai pianeti della domanda iniziale. Le loro distanze $a$ non hanno passi uguali, quindi le differenze e i rapporti della tabella dicono poco. I rapporti $\frac{T}{a}$ sono $0.62$, $0.85$, $1$, $1.23$, $2.28$ e $3.09$, quindi $T$ non è proporzionale ad $a$. La regola salta fuori quando prendiamo il logaritmo di entrambe le grandezze.

## Modelli di potenza

::: definition def:fit-power-model (Modello di potenza)
Un **modello di potenza** è una funzione
$$ y = a\,x^k \qquad \text{per } x > 0, $$
con costanti $a > 0$ e $k$. Il numero $k$ è l'*esponente* del modello, e può essere negativo o una frazione.
:::

Le funzioni di potenza della @sec:twf-powers sono modelli di potenza con $a = 1$. L'area di un quadrato, $A = s^2$, e il volume di una sfera, $V = \frac43\pi r^3$, sono modelli di potenza con $k = 2$ e $k = 3$. Il tempo di un'oscillazione di un pendolo è un modello di potenza della lunghezza con $k = \frac12$. L'intensità della luce alla distanza $r$ da una lampada è un modello di potenza di $r$ con $k = -2$, come mostra la @sec:fit-laws.

Un modello di potenza si riconosce in un modo tutto suo. Un modello esponenziale moltiplica $y$ per un fattore fisso quando *aggiungiamo* una quantità fissa a $x$. Un modello di potenza moltiplica $y$ per un fattore fisso quando *moltiplichiamo* $x$ per un fattore fisso.

::: proposition prop:fit-scaling (Cambiare scala in un modello di potenza)
Sia $y = a\,x^k$ e $t > 0$. Se si moltiplica $x$ per $t$, allora $y$ viene moltiplicato per $t^k$, qualunque sia il valore di $x$. In particolare, raddoppiando $x$ si moltiplica $y$ per $2^k$.
:::

::: proof
$a\,(tx)^k = a\,t^k x^k = t^k \cdot a\,x^k$, per le proprietà delle potenze.
:::

Quindi in una tabella i cui valori di $x$ formano una progressione geometrica, come $1, 2, 4, 8$, anche i valori di $y$ di un modello di potenza formano una progressione geometrica. Per $y = 2x^3$ sono $2, 16, 128, 1024$: ogni raddoppio di $x$ moltiplica $y$ per 8.

## Il grafico bilogaritmico

::: definition def:fit-loglog (Grafico bilogaritmico)
Siano $(x_1, y_1), \dots, (x_n, y_n)$ dei dati con $x_i > 0$ e $y_i > 0$ per ogni $i$. Il **grafico bilogaritmico** dei dati è il grafico dei punti $(\log x_i, \log y_i)$. Entrambi gli assi riportano logaritmi.
:::

::: theorem thm:fit-loglog (I modelli di potenza sono rette in un grafico bilogaritmico)
Sia $a > 0$. I punti $(x, y)$ con $x > 0$ stanno sul grafico del modello di potenza $y = a\,x^k$ esattamente quando i punti $(\log x, \log y)$ stanno sulla retta $Y = kX + c$ con $c = \log a$. Viceversa, se stanno sulla retta $Y = kX + c$, allora $y = 10^c\,x^k$.
:::

::: proof
Per le proprietà del prodotto e della potenza, $\log\left(a\,x^k\right) = \log a + k\log x$. Quindi $y = a\,x^k$ dà $Y = kX + c$ con $X = \log x$, $Y = \log y$ e $c = \log a$. Viceversa, se $\log y = k\log x + c$, allora $y = 10^{k\log x + c} = 10^c \cdot \left(10^{\log x}\right)^k = 10^c\,x^k$.
:::

La pendenza della retta è l'esponente $k$, e l'altezza della retta in $X = 0$, che corrisponde a $x = 1$, è $\log a$. La @fig:fit-powers mostra cinque funzioni di potenza. Su assi ordinari sono curve che passano per $(1, 1)$. Nel grafico bilogaritmico sono rette per l'origine e le loro pendenze sono i loro esponenti.

::: figure fig:fit-powers {fig=s24-fit-powers width=0.9}
(a) I grafici di $x^{-1}$, $x^{1/2}$, $x$, $x^2$ e $x^3$ passano tutti per $(1, 1)$. (b) Nel grafico bilogaritmico ciascuno è una retta per l'origine, con pendenza $-1$, $\frac12$, 1, 2 oppure 3.
:::

## La terza legge di Keplero

::: example ex:fit-kepler (I pianeti in un grafico bilogaritmico)
I logaritmi delle distanze e dei periodi dei sei pianeti sono i seguenti.

| pianeta | Mercurio | Venere | Terra | Marte | Giove | Saturno |
|---|---|---|---|---|---|---|
| $\log a$ | $-0.412$ | $-0.141$ | 0 | 0.183 | 0.716 | 0.979 |
| $\log T$ | $-0.618$ | $-0.211$ | 0 | 0.274 | 1.074 | 1.469 |

La retta per Mercurio e Saturno ha pendenza
$$ k = \frac{1.469 - (-0.618)}{0.979 - (-0.412)} = \frac{2.087}{1.391} = 1.500. $$
La Terra si trova nell'origine, quindi la retta passa per $(0, 0)$ e $c = 0$. Per il @thm:fit-loglog il modello è $T = a^{3/2}$. Elevando al quadrato entrambi i membri si ottiene
$$ T^2 = a^3. $$
Per ogni pianeta, $T^2$ e $a^3$ differiscono meno dello 0.3 per cento.
:::

È la terza legge di Keplero: i quadrati dei periodi stanno tra loro come i cubi delle distanze. La scoprì nel 1618 e la pubblicò un anno dopo [@oconnor1999ke]. La @sec:fdx-orbits l'ha usata per trovare il periodo della cometa di Halley. La @fig:fit-kepler mostra i sei pianeti sulla loro retta, insieme a Urano e Nettuno, scoperti molto più tardi. Urano ha $a = 19.19$ e la legge predice $19.19^{3/2} = 84.1$ anni, mentre il periodo misurato è $84.0$ anni.

::: figure fig:fit-kepler {fig=s24-fit-kepler width=0.85}
Il grafico bilogaritmico dei pianeti. I sei pianeti noti a Keplero stanno sulla retta di pendenza $\frac32$ per l'origine, e così Urano e Nettuno, disegnati con pallini vuoti.
:::

## Cambi di scala in natura

I modelli di potenza con esponenti frazionari semplici vengono dalla geometria. Se un solido viene ingrandito di un fattore $t$ in ogni direzione, ogni lunghezza viene moltiplicata per $t$, ogni area per $t^2$ e il volume per $t^3$. Quindi tra corpi della stessa forma, l'area della superficie è un modello di potenza del volume, $S = c\,V^{2/3}$.

::: example ex:fit-giant (Perché i giganti si spezzerebbero)
Galileo si chiese perché gli animali e gli alberi non possano crescere a qualsiasi dimensione mantenendo la stessa forma [@galilei1914]. Un gigante alto dieci volte un uomo, con la stessa forma, peserebbe $10^3 = 1000$ volte tanto. Le sue ossa sarebbero dieci volte più spesse, con una sezione trasversale $10^2 = 100$ volte più grande. Ogni centimetro quadrato di osso dovrebbe sopportare un carico $\frac{1000}{100} = 10$ volte maggiore, e le ossa si spezzerebbero. In proporzione alla loro altezza, gli animali grandi hanno infatti ossa più spesse.
:::

L'energia che un animale consuma a riposo in un dato tempo, il suo metabolismo basale $P$, dipende dalla sua massa $m$. Un corpo perde calore attraverso la superficie, quindi ci si potrebbe aspettare il modello di potenza $P = a\,m^{2/3}$. Nel 1932 Max Kleiber confrontò in un grafico bilogaritmico i dati di animali che andavano dai topi ai bovini, e trovò invece una pendenza vicina a $\frac34$ [@kleiber1932].

::: example ex:fit-kleiber (Topo ed elefante)
La legge di Kleiber si scrive spesso come $P \approx 70\,m^{3/4}$, con $m$ in chilogrammi e $P$ in kilocalorie al giorno. Per un topo di $0.02$ kg dà $70 \cdot 0.02^{3/4} \approx 3.7$ kilocalorie al giorno, e per un elefante di 4000 kg dà circa $35\,000$. L'elefante ha una massa $200\,000$ volte maggiore, ma per la @prop:fit-scaling consuma solo $200\,000^{3/4} \approx 9500$ volte più energia. Per chilogrammo, il topo brucia $200\,000^{1/4} \approx 21$ volte più dell'elefante.
:::

::: pitfall pit:fit-straight-piece (Un tratto breve di retta non prova molto)
Su un intervallo breve di $x$, molte curve sembrano rette in un grafico bilogaritmico, proprio come su assi ordinari. Se tra la $x$ più piccola e la più grande c'è solo un fattore 2, i dati non bastano a mettere alla prova un modello di potenza. Tra le distanze dei pianeti di Keplero c'è un fattore 25, e tra le masse degli animali di Kleiber un fattore maggiore di $10\,000$. Anche un modello esponenziale si incurva verso l'alto in un grafico bilogaritmico.
:::

## Quale grafico raddrizza quale modello

I tre tipi di grafico mettono alla prova tre famiglie. Una retta su assi ordinari significa un modello lineare, una retta in un grafico semilogaritmico significa un modello esponenziale e una retta in un grafico bilogaritmico significa un modello di potenza. Un quarto caso completa lo schema: una retta nel grafico di $y$ in funzione di $\log x$ significa un modello $y = c + k\log x$, un modello logaritmico, in cui moltiplicare $x$ per un fattore aggiunge una quantità fissa a $y$.

| variazione di $x$ | variazione di $y$ | modello | grafico rettilineo |
|---|---|---|---|
| aggiungere $h$ | aggiungere $d$ | $y = mx + c$ | $y$ in funzione di $x$ |
| aggiungere $h$ | moltiplicare per $r$ | $y = a\,b^x$ | $\log y$ in funzione di $x$ |
| moltiplicare per $t$ | moltiplicare per $t^k$ | $y = a\,x^k$ | $\log y$ in funzione di $\log x$ |
| moltiplicare per $t$ | aggiungere $k\log t$ | $y = c + k\log x$ | $y$ in funzione di $\log x$ |

::: check chk:fit-power-laws
1. Un grafico bilogaritmico di alcuni dati sta sulla retta $\log y = 2\log x + 0.5$. Trova il modello.
2. Per $y = 5x^3$, per quale fattore varia $y$ quando $x$ raddoppia? Quando $x$ viene moltiplicato per 10?
3. La tabella ha $x = 1, 2, 4, 8$ e $y = 3, 12, 48, 192$. Il modello è esponenziale o è un modello di potenza? Trovalo.
4. Un pianeta gira attorno a una stella come il Sole, a una distanza quadrupla di quella della Terra dal Sole. Trova il suo periodo.
:::
