---
title: Equazioni equivalenti
source: content/S11-expressions-and-equations/05-balance/04-equivalent-equations.md
source_hash: "f2883f9d"
translator: agent
reviewed_by: ""
---

Con la bilancia $x + 2 = 5$ si risolve con una sola mossa: togli 2 unità da entrambi i piatti, e resta $x = 3$. Le due equazioni sembrano diverse, ma pongono la stessa domanda. La @fig:bal-same-set le verifica per i numeri da $0$ a $6$. Sono vere nella stessa colonna e false in tutte le altre.

::: figure fig:bal-same-set {fig=s11-bal-same-set width=0.75}
Le equazioni $x + 2 = 5$ e $x = 3$ da $x = 0$ a $6$. Sono entrambe vere per $x = 3$ e false per tutti gli altri numeri della tabella.
:::

La tabella controlla sette numeri. Ma una mossa deve conservare tutte le soluzioni, qualunque sia il numero, e questo richiede una dimostrazione.

## Stesso insieme delle soluzioni

::: definition def:bal-equivalent-equations (Equazioni equivalenti)
Due equazioni sono **equazioni equivalenti** se hanno lo stesso insieme delle soluzioni.
:::

::: lean def:bal-equivalent-equations
:::

Quindi $x + 2 = 5$ e $x = 3$ sono equivalenti, perché entrambe hanno insieme delle soluzioni $\{3\}$. Anche $2x + 3 = 9$, $2x = 6$ e $x = 3$ sono equivalenti. Una risoluzione è una catena di equazioni equivalenti. La catena termina con un'equazione come $x = 3$, il cui insieme delle soluzioni si legge subito.

Confronta con [[equivalent-expressions|espressioni equivalenti]]. Due espressioni sono equivalenti quando hanno lo stesso valore per ogni numero. Due equazioni sono equivalenti quando sono vere per gli stessi numeri.

Le equazioni $x = 2$ e $x^2 = 4$ non sono equivalenti. Il numero $-2$ risolve $x^2 = 4$, perché $(-2)^2 = 4$, ma non risolve $x = 2$. Gli insiemi delle soluzioni $\{2\}$ e $\{-2, 2\}$ sono diversi.

## Le due mosse conservano le soluzioni

Nel teorema $A$ e $B$ rappresentano i due membri di un'equazione. Sono espressioni nell'incognita $x$.

::: theorem thm:bal-moves (Mosse che conservano l'insieme delle soluzioni)
Sia $A = B$ un'equazione e sia $c$ un numero.

(a) L'equazione $A + c = B + c$ ha lo stesso insieme delle soluzioni di $A = B$.

(b) Se $c \ne 0$, l'equazione $c \cdot A = c \cdot B$ ha lo stesso insieme delle soluzioni di $A = B$.
:::

::: lean thm:bal-moves
:::

Togliere $c$ significa aggiungere $-c$, quindi la parte (a) copre anche la sottrazione dello stesso numero da entrambi i membri. Dividere per $c$ significa moltiplicare per $\frac{1}{c}$, quindi la parte (b) copre anche la divisione di entrambi i membri per un numero diverso da $0$.

::: proof
Dimostriamo per ogni parte che ogni soluzione della prima equazione risolve la seconda, e ogni soluzione della seconda risolve la prima.

(a) Prendiamo un numero che è soluzione di $A = B$. Per quel numero, $A$ e $B$ hanno lo stesso valore. Se aggiungiamo $c$ a due valori uguali, otteniamo valori uguali, quindi $A + c = B + c$ è vera. Ora prendiamo un numero che è soluzione di $A + c = B + c$. Aggiungiamo $-c$ a entrambi i membri. Allora $A + c - c = B + c - c$ è vera, cioè $A = B$. Quindi i due insiemi delle soluzioni sono gli stessi.

(b) Prendiamo un numero che è soluzione di $A = B$. Allora $A$ e $B$ hanno lo stesso valore, e $c$ volte valori uguali dà valori uguali. Quindi $c \cdot A = c \cdot B$ è vera. Ora prendiamo un numero che è soluzione di $c \cdot A = c \cdot B$. Poiché $c \ne 0$, il numero $\frac{1}{c}$ esiste. Moltiplichiamo entrambi i membri per esso. Allora $\frac{1}{c} \cdot c \cdot A = \frac{1}{c} \cdot c \cdot B$ è vera, cioè $A = B$. Quindi i due insiemi delle soluzioni sono gli stessi.
:::

Il ritorno è la parte importante della dimostrazione. Una mossa che va solo in avanti può aggiungere soluzioni. Allora l'ultima equazione ha una risposta che non risolve la prima.

## Perché il numero non deve essere $0$

Moltiplica entrambi i membri di $x = 3$ per $0$. Ottieni $0 \cdot x = 0 \cdot 3$, cioè $0x = 0$. Ogni numero risolve questa equazione. La @fig:bal-times-zero confronta le due equazioni: la mossa per $0$ trasforma l'insieme delle soluzioni $\{3\}$ nell'insieme di tutti i numeri.

::: figure fig:bal-times-zero {fig=s11-bal-times-zero width=0.75}
L'equazione $x = 3$ è vera in una colonna. Dopo aver moltiplicato entrambi i membri per $0$, l'equazione $0x = 0$ è vera in ogni colonna.
:::

La dimostrazione mostra dove la mossa fallisce. Per tornare da $0x = 0$ a $x = 3$, dovremmo moltiplicare per $\frac{1}{0}$, e questo numero non esiste. Andando avanti le soluzioni si conservano, ma non si può più tornare indietro. Su una bilancia, moltiplicare entrambi i piatti per $0$ svuota entrambi i piatti. Una bilancia vuota è in equilibrio per qualsiasi peso della scatola.

::: example ex:bal-solve (Una risoluzione come catena di equazioni equivalenti)
Risolvi $5x - 4 = 11$.

Passo 1. Aggiungi $4$ a entrambi i membri: $5x - 4 + 4 = 11 + 4$, quindi $5x = 15$.

Passo 2. Moltiplica entrambi i membri per $\frac{1}{5}$: $x = 3$.

Ogni passo è una mossa del teorema, quindi tutte e tre le equazioni hanno lo stesso insieme delle soluzioni. L'ultima ha come insieme delle soluzioni $\{3\}$, quindi anche la prima. Verifica: $5 \cdot 3 - 4 = 11$.
:::

::: pitfall pit:bal-divide-by-x (Non dividere per un'espressione che può essere $0$)
Uno studente divide entrambi i membri di $x^2 = 3x$ per $x$ e ottiene $x = 3$. Ma anche $x = 0$ risolve $x^2 = 3x$, perché $0 = 0$. La mossa ha diviso per $x$, e per $x = 0$ è una divisione per $0$. Il teorema ammette solo un numero $c$ diverso da $0$. L'insieme delle soluzioni di $x^2 = 3x$ è $\{0, 3\}$.
:::

::: check chk:bal-equivalent
1. $x + 6 = 10$ e $x = 4$ sono equazioni equivalenti? Indica la mossa.
2. $3x = 12$ e $x = 4$ sono equazioni equivalenti? Indica la mossa.
3. $x = 5$ e $0 \cdot x = 0 \cdot 5$ sono equazioni equivalenti?
4. Risolvi $4x + 7 = 31$ con una catena di equazioni equivalenti.
:::
