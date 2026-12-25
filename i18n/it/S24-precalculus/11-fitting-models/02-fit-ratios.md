---
title: "Rapporti costanti e grafici semilogaritmici"
source: content/S24-precalculus/11-fitting-models/02-fit-ratios.md
source_hash: "59ab0976"
translator: agent
reviewed_by: ""
---

Il deposito alla fine della @sec:fit-differences cresceva ogni anno dello stesso fattore 1.1, e le sue differenze non si stabilizzavano mai. Per una crescita così si divide, invece di sottrarre. Poi si prendono i logaritmi, che trasformano la divisione di nuovo in una sottrazione, e la curva in una retta.

## Rapporti costanti

::: proposition prop:fit-ratios (Modelli esponenziali da tabelle)
Sia data una tabella con passi uguali $h$ e valori positivi $y_i$. I suoi punti stanno sul grafico di un [[exponential-model|modello esponenziale]] $y = a \cdot b^x$, con $a > 0$ e $b > 0$, esattamente quando tutti i rapporti $\frac{y_{i+1}}{y_i}$ sono uguali a un numero $r$. In tal caso $b = r^{1/h}$ e $a = y_1 \, b^{-x_1}$.
:::

::: proof
Se $y_i = a\,b^{x_i}$ per ogni $i$, allora $\frac{y_{i+1}}{y_i} = \frac{a\,b^{x_i + h}}{a\,b^{x_i}} = b^h$ per ogni $i$.

Viceversa, siano tutti i rapporti uguali a $r$. Allora i valori formano una [[geometric-sequence|successione geometrica]] e $y_i = y_1 r^{i-1}$. Con $i - 1 = \frac{x_i - x_1}{h}$ e $b = r^{1/h}$, si ha $y_i = y_1\,b^{x_i - x_1} = \left(y_1 b^{-x_1}\right) b^{x_i}$.
:::

Quindi, se a passi uguali in $x$ il valore di $y$ viene moltiplicato per lo stesso fattore, il modello è esponenziale; se a $y$ si aggiunge la stessa quantità, è lineare. Anche le differenze di un modello esponenziale si comportano allo stesso modo.

::: proposition prop:fit-exp-differences (Differenze di un esponenziale)
Sia data una tabella con passi uguali $h$ e $y_i = a\,b^{x_i}$. Allora $y_{i+1} - y_i = (b^h - 1)\,y_i$. Quindi le prime differenze sono proporzionali ai valori e formano una successione geometrica con lo stesso rapporto $b^h$.
:::

::: proof
$y_{i+1} - y_i = a\,b^{x_i}\,b^h - a\,b^{x_i} = (b^h - 1)\,a\,b^{x_i} = (b^h - 1)\,y_i$. Ogni differenza è lo stesso multiplo di un valore, quindi il rapporto tra due differenze consecutive è il rapporto $b^h$ tra due valori consecutivi.
:::

Ecco perché il deposito aveva differenze 100, 110, 121, ciascuna un decimo di un valore, e perché ogni riga di differenze ripete la crescita della riga superiore.

## Il grafico semilogaritmico

I rapporti tra valori misurati non sono mai esattamente uguali. Un grafico mostra subito se sono quasi uguali, purché si rappresenti la grandezza giusta.

::: definition def:fit-semilog (Grafico semilogaritmico)
Siano $(x_1, y_1), \dots, (x_n, y_n)$ dei dati con $y_i > 0$ per ogni $i$. Il **grafico semilogaritmico** dei dati è il grafico dei punti $(x_i, \log y_i)$. L'asse orizzontale ha la scala ordinaria, mentre l'asse verticale porta $\log y$.
:::

Qui $\log$ è il [[logarithm|logaritmo]] decimale, in base 10, come in S18. Se sull'asse verticale si segnano i valori di $y$ alle altezze $\log y$, il grafico è il [[semi-log-graph|grafico semilogaritmico]] di S18, disegnato su carta semilogaritmica. L'immagine è la stessa, cambiano solo le etichette.

::: theorem thm:fit-semilog (I modelli esponenziali sono rette in un grafico semilogaritmico)
Siano $a > 0$ e $b > 0$. I punti $(x, y)$ stanno sul grafico di $y = a \cdot b^x$ esattamente quando i punti $(x, \log y)$ stanno sulla retta $Y = mx + c$ con
$$ m = \log b, \qquad c = \log a. $$
Viceversa, se i punti $(x, \log y)$ stanno sulla retta $Y = mx + c$, allora $y = 10^c \cdot \left(10^m\right)^x$.
:::

::: proof
Per le proprietà del prodotto e della potenza (@thm:logl-product e @thm:logl-power) si ha $\log\left(a\,b^x\right) = \log a + x \log b$. Quindi $y = a\,b^x$ dà $\log y = mx + c$ con i valori di $m$ e $c$ indicati. Viceversa, $\log y = mx + c$ significa $y = 10^{mx + c} = 10^c \cdot \left(10^m\right)^x$, per la definizione di logaritmo e le proprietà delle potenze.
:::

La retta ci dice qual è il modello. La sua pendenza $m$ dà il fattore di crescita $b = 10^m$ per ogni unità di $x$, e la sua altezza $c$ in $x = 0$ dà il valore iniziale $a = 10^c$. Una retta crescente, $m > 0$, significa crescita del $100(b - 1)$ per cento per ogni unità. Il [[doubling-time|tempo di raddoppio]] è l'intervallo nel quale la retta sale di $\log 2$, quindi è $\frac{\log 2}{m}$. Una retta decrescente, $m < 0$, significa decadimento, con [[half-life|tempo di dimezzamento]] $\frac{\log 2}{-m}$.

## Popolazione

::: example ex:fit-census (Gli Stati Uniti, dal 1790 al 1860)
Dai censimenti degli Stati Uniti risultano queste popolazioni, in milioni [@forstall1996].

| anno | 1790 | 1800 | 1810 | 1820 | 1830 | 1840 | 1850 | 1860 |
|---|---|---|---|---|---|---|---|---|
| $P$ | 3.929 | 5.308 | 7.240 | 9.638 | 12.866 | 17.069 | 23.192 | 31.443 |
| $\log P$ | 0.594 | 0.725 | 0.860 | 0.984 | 1.109 | 1.232 | 1.365 | 1.498 |

I rapporti tra valori vicini sono $1.351$, $1.364$, $1.331$, $1.335$, $1.327$, $1.359$ e $1.356$. Sono vicini tra loro, quindi un modello esponenziale è un'ipotesi ragionevole. Sia $n$ il numero di decenni dopo il 1790. La retta passante per il primo e l'ultimo punto del grafico semilogaritmico ha pendenza
$$ m = \frac{1.498 - 0.594}{7} = 0.129 \text{ al decennio}. $$
Quindi $b = 10^{0.129} = 1.346$ al decennio, e il modello è $P = 3.929 \cdot 1.346^n$ milioni. Il fattore annuo è $1.346^{1/10} = 1.030$, una crescita del 3 per cento all'anno. Il tempo di raddoppio è $\frac{0.301}{0.129} = 2.33$ decenni, circa 23 anni.
:::

La @fig:fit-census mostra il grafico semilogaritmico. Ogni punto dista dalla retta meno di $0.015$ in altezza, e un'altezza di $0.015$ corrisponde a un fattore $10^{0.015} = 1.035$. Quindi ogni dato si scosta dal modello meno del 4 per cento.

::: figure fig:fit-census {fig=s24-fit-census width=0.85}
Il grafico semilogaritmico della popolazione degli Stati Uniti dal 1790 al 1860, con la retta per il primo e l'ultimo punto. Ogni decennio la retta sale di $0.129$, un fattore $1.346$.
:::

## Raffreddamento

Una tazza di caffè a 90 gradi si trova in un ambiente a 20 gradi. Una classe ne misura la temperatura $T$ ogni 5 minuti.

| $t$ (min) | 0 | 5 | 10 | 15 | 20 | 25 | 30 |
|---|---|---|---|---|---|---|---|
| $T$ | 90.0 | 79.6 | 70.4 | 63.1 | 56.4 | 51.2 | 46.5 |
| $T - 20$ | 70.0 | 59.6 | 50.4 | 43.1 | 36.4 | 31.2 | 26.5 |

I rapporti tra le temperature sono $0.884$, $0.884$, $0.896$, $0.894$, $0.908$ e $0.908$. Aumentano a poco a poco, quindi $T$ non segue un modello esponenziale. Non sorprende: un modello esponenziale con $b < 1$ decade verso 0, ma il caffè si raffredda verso la temperatura dell'ambiente, 20 gradi. L'eccesso $T - 20$ rispetto all'ambiente ha rapporti $0.851$, $0.846$, $0.855$, $0.845$, $0.857$ e $0.849$, tutti vicini a $0.85$.

::: example ex:fit-cooling (Un modello per il caffè)
Il grafico semilogaritmico dell'eccesso $E = T - 20$ ha altezze $\log 70 = 1.845$ in $t = 0$ e $\log 26.5 = 1.423$ in $t = 30$. La retta per questi due punti ha pendenza
$$ m = \frac{1.423 - 1.845}{30} = -0.0141 \text{ al minuto}, $$
quindi $b = 10^{-0.0141} = 0.968$. L'eccesso perde ogni minuto il 3.2 per cento di sé stesso, e il suo tempo di dimezzamento è $\frac{0.301}{0.0141} = 21$ minuti. Il modello è
$$ T = 20 + 70 \cdot 0.968^t. $$
In $t = 15$ dà $63.1$ gradi, il valore misurato.
:::

La @fig:fit-cooling mostra perché il livello conta. I logaritmi di $T - 20$ stanno su una retta, mentre quelli di $T$ stanno su una curva.

::: figure fig:fit-cooling {fig=s24-fit-cooling width=0.9}
(a) Le temperature del caffè scendono verso la temperatura dell'ambiente, disegnata con una linea tratteggiata. (b) Nel grafico semilogaritmico i punti $(t, \log(T - 20))$ stanno su una retta, mentre i punti $(t, \log T)$ stanno su una curva che si appiattisce.
:::

::: pitfall pit:fit-level (Sottrai prima il livello)
Una grandezza che tende a un valore $L \ne 0$ non è esponenziale, ma la sua distanza $|y - L|$ dal livello può esserlo. Prendi il logaritmo di $y - L$, non di $y$. Allo stesso modo, un grafico semilogaritmico non può rappresentare valori uguali a 0 o negativi, come avverte il @pit:hlf-no-zero in S18.
:::

::: check chk:fit-ratios
1. La tabella ha $x = 0, 1, 2, 3$ e $y = 5, 15, 45, 135$. Trova un modello.
2. La tabella ha $x = 0, 2, 4, 6$ e $y = 80, 20, 5, 1.25$. Trova un modello della forma $y = a \cdot b^x$.
3. Un grafico semilogaritmico di alcuni dati sta sulla retta $\log y = 0.3 + 0.05x$. Trova il modello, la crescita percentuale per ogni unità di $x$ e il tempo di raddoppio.
4. Perché abbiamo sottratto 20 dalle temperature del caffè prima di prendere i logaritmi?
:::
