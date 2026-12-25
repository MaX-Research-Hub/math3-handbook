---
title: Vero ma non dimostrabile nell'aritmetica di Peano
source: content/F2-logic/10-peano-arithmetic/07-pa-independent.md
source_hash: "9c1411e4"
translator: agent
reviewed_by: ""
---

Ogni assioma di $\mathsf{PA}$ è vero in $\mathfrak{N}$, quindi ogni teorema di $\mathsf{PA}$ è vero in $\mathfrak{N}$. Il viceversa non vale. Questa sezione enuncia tre teoremi su $\mathsf{PA}$ e i suoi modelli che lo mostrano da punti di vista diversi. Le loro dimostrazioni vanno oltre questo libro. Il primo riguarda successioni di numeri che crescono molto a lungo prima di raggiungere $0$.

## Successioni di Goodstein

Sia $b \geq 2$. Ogni $n \geq 1$ è una somma $d_k b^{e_k} + \dots + d_1 b^{e_1}$ con $e_k > \dots > e_1$ e cifre $1 \leq d_i < b$. Se scriviamo ogni esponente $e_i$ nello stesso modo, e anche i suoi esponenti, otteniamo una notazione per $n$ in cui non compare nessun numero più grande di $b$.

::: definition def:pa-goodstein (Successione di Goodstein)
La *notazione ereditaria in base $b$* di $n$ scrive $n$ come somma di termini $d \cdot b^{e}$ con $1 \leq d < b$, e scrive ogni esponente $e$ a sua volta in notazione ereditaria in base $b$. Sia $\beta_b(n)$ il numero che si ottiene sostituendo ogni $b$ in questa notazione con $b + 1$. La **successione di Goodstein** che parte da $m$ è $g_0 = m$ e $g_{k + 1} = \beta_{k + 2}(g_k) - 1$ finché $g_k > 0$. Si ferma quando raggiunge $0$.
:::

::: example ex:pa-hereditary (Notazione ereditaria)
In base $2$ vale $266 = 2^8 + 2^3 + 2$, e $8 = 2^3$ e $3 = 2 + 1$. Quindi
$$ 266 = 2^{2^{2 + 1}} + 2^{2 + 1} + 2 , \qquad \beta_2(266) = 3^{3^{3 + 1}} + 3^{3 + 1} + 3 = 3^{81} + 84 . $$
Il termine successivo della successione di Goodstein che parte da $266$ è $3^{81} + 83$, un numero con $39$ cifre. In base $3$ è $3^{3^{3 + 1}} + 3^{3 + 1} + 2$.
:::

::: example ex:pa-goodstein-3 (Successioni di Goodstein brevi)
Da $3 = 2 + 1$: l'aumento dà $3 + 1$, quindi $g_1 = 3$, che è $3$ in base $3$. L'aumento dà $4$, quindi $g_2 = 3$, una cifra in base $4$. Poi la base non conta più, e $g_3 = 2$, $g_4 = 1$, $g_5 = 0$. La successione che parte da $2$ è $2, 2, 1, 0$, e da $1$ è $1, 0$.

Da $4 = 2^2$ la successione inizia con $4, 26, 41, 60, 83, 109, 139, 173, 211$. Per esempio, $26 = 2 \cdot 3^2 + 2 \cdot 3 + 2$ diventa $2 \cdot 4^2 + 2 \cdot 4 + 2 = 42$, e $42 - 1 = 41$.
:::

La @fig:pa-goodstein mostra i primi termini delle successioni da $3$ a $6$ su scala logaritmica.

::: figure fig:pa-goodstein {fig=f2-pa-goodstein width=0.95}
I primi $12$ termini delle successioni di Goodstein da $3$, $4$, $5$ e $6$, con il valore su scala logaritmica. La successione da $3$ raggiunge $0$ dopo $5$ passi. Le altre sono ancora in crescita al passo $11$; la successione da $6$ ha superato i due milioni.
:::

::: algorithm alg:pa-goodstein (Un passo di una successione di Goodstein)
Ingresso: numeri $n \geq 0$ e $b \geq 2$. Uscita: $\beta_b(n)$.

1. Poni $s = 0$ e $e = 0$
2. finché $n > 0$: sia $d$ il resto della divisione di $n$ per $b$ e sostituisci $n$ con il quoziente; se $d > 0$, aggiungi $d \cdot (b + 1)^{\beta_b(e)}$ a $s$, calcolando $\beta_b(e)$ con questo algoritmo; aumenta $e$ di $1$
3. restituisci $s$
:::

La funzione `Bump` in examples/F2/arith esegue l'algoritmo con interi di qualsiasi dimensione:

```go file=examples/F2/arith/goodstein.go region=bump
B, B1 := big.NewInt(b), big.NewInt(b+1)
m := new(big.Int).Set(n)
d := new(big.Int)
sum := new(big.Int)
for e := int64(0); m.Sign() > 0; e++ {
    m.QuoRem(m, B, d) // d is the digit of b^e
    if d.Sign() > 0 {
        exp := Bump(big.NewInt(e), b)
        term := new(big.Int).Exp(B1, exp, nil)
        sum.Add(sum, term.Mul(term, d))
    }
}
return sum
```

I test verificano che le successioni che partono da $1$, $2$ e $3$ raggiungano $0$ dopo $1$, $3$ e $5$ passi, e confrontano i primi termini della successione da $4$ con l'@ex:pa-goodstein-3.

::: theorem thm:pa-goodstein (Teorema di Goodstein, enunciato)
1. Ogni successione di Goodstein raggiunge $0$ [@goodstein1944].
2. L'enunciato di $\mathcal{L}_A$ che esprime il punto 1 non è un teorema di $\mathsf{PA}$ [@kirby1982].
:::

R. Goodstein dimostrò il punto 1 con gli ordinali. Nella notazione ereditaria si sostituisce la base $b$ con l'ordinale $\omega$. L'aumento della base non cambia l'ordinale, e sottrarre $1$ lo rende più piccolo. Gli ordinali sono ben ordinati, quindi la successione di ordinali non può decrescere all'infinito, e i numeri raggiungono $0$. La successione da $4$ raggiunge effettivamente $0$, ma solo dopo più di $2^{400\,000\,000}$ passi.

Il punto 2 richiede un enunciato che esprima il punto 1. La funzione che manda $m$ e $k$ in $g_k$ è calcolabile da un programma, e il Capitolo 11 mostra che ogni funzione così è definita da una formula di $\mathcal{L}_A$. Con questa formula, il punto 1 diventa un enunciato $\forall m \, \exists k \, \gamma(m, k)$. L. Kirby e J. Paris dimostrarono che $\mathsf{PA}$ non lo dimostra.

## Il teorema di Paris-Harrington

Il teorema di Ramsey finito dice: per ogni $n$, $k$ e $m$ esiste $N$ con la seguente proprietà. Per ogni colorazione dei sottoinsiemi di $n$ elementi di $\{1, \dots, N\}$ con $k$ colori, c'è un insieme $H$ con $m$ elementi che ha tutti i suoi sottoinsiemi di $n$ elementi dello stesso colore. La teoria $\mathsf{PA}$ dimostra questo teorema. J. Paris e L. Harrington aggiunsero una condizione: l'insieme $H$ deve avere almeno $\min H$ elementi. L'enunciato rafforzato è comunque vero, per il teorema di Ramsey infinito e per la compattezza. Ma $\mathsf{PA}$ non lo dimostra [@paris1977].

## Il teorema di Tennenbaum

Un modello numerabile di $\mathsf{PA}$ può avere come universo $\mathbb{N}$. Allora $+^{\mathfrak{M}}$ e $\cdot^{\mathfrak{M}}$ sono funzioni su $\mathbb{N}$, e ci si può chiedere se un programma le calcoli. Per $\mathfrak{N}$ la risposta è sì. S. Tennenbaum dimostrò che per i modelli non standard nessun programma lo fa.

::: theorem thm:pa-tennenbaum (Teorema di Tennenbaum, enunciato)
Sia $\mathfrak{M}$ un modello non standard di $\mathsf{PA}$ con universo $\mathbb{N}$. Allora né $+^{\mathfrak{M}}$ né $\cdot^{\mathfrak{M}}$ è calcolabile [@kaye1991].
:::

Quindi possiamo dimostrare che esistono modelli non standard, ma non possiamo scriverne uno come programma. La dimostrazione usa l'overspill per codificare in un solo elemento non standard un insieme che nessun programma decide. F5 definisce le funzioni calcolabili.

Questi risultati collocano $\mathsf{PA}$ in una posizione intermedia. Dimostra le leggi dell'aritmetica che si incontrano nella pratica, e decide ogni enunciato limitato. Ma non decide ogni enunciato. Il teorema di Goodstein e il teorema di Paris-Harrington sono veri ma non dimostrabili in $\mathsf{PA}$. Il Capitolo 11 mostra che questo non è un difetto di questi assiomi in particolare. Ogni insieme di assiomi veri che un programma può elencare lascia qualche enunciato vero non dimostrato.

::: check chk:pa-independent
1. Scrivi $35$ in notazione ereditaria in base $2$, e calcola $\beta_2(35)$.
2. Calcola la successione di Goodstein da $2$, e verifica che ha i termini dell'@ex:pa-goodstein-3.
3. Il teorema di Goodstein è vero in $\mathfrak{N}$, e $\mathsf{PA}$ non lo dimostra. Che cosa dice allora il teorema di completezza sui modelli di $\mathsf{PA}$?
:::
