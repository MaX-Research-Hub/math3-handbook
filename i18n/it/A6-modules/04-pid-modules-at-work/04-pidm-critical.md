---
title: Il gruppo critico di un grafo
source: content/A6-modules/04-pid-modules-at-work/04-pidm-critical.md
source_hash: "254071fd"
translator: agent
reviewed_by: ""
---

## Gettoni su un grafo

Sia $G$ un grafo connesso con vertici $1, \dots, n$, senza cappi, e sia $L$ la sua [[graph-laplacian|matrice laplaciana]] (@def:graph-laplacian): $L = D - A$, con i gradi sulla diagonale e $-1$ per ogni lato. Mettiamo alcuni gettoni su ogni vertice. Un vettore $c \in \mathbb{Z}^n$ registra i numeri, e lo chiamiamo configurazione.

::: definition def:pidm-chip-firing (Scatto di un vertice)
Far **scattare** un vertice $v$ di $G$ significa spostare un gettone da $v$ lungo ogni lato uscente da $v$: $v$ perde $\deg v$ gettoni e ogni vicino di $v$ ne guadagna uno. Sulle configurazioni, far scattare $v$ è l'applicazione $c \mapsto c - Le_v$. Il processo in cui si ripetono gli scatti è detto **gioco dei gettoni** (in inglese *chip firing*).
:::

::: lean def:pidm-chip-firing
:::

Se il vertice $v$ scatta $f_v$ volte, in qualsiasi ordine, il risultato è $c - Lf$ con $f = (f_1, \dots, f_n)$, poiché gli spostamenti si sommano. Il numero totale di gettoni si conserva, poiché le colonne di $L$ hanno somma $0$. La @fig:pidm-chip-firing mostra cinque scatti sul ciclo $C_5$.

::: figure fig:pidm-chip-firing {fig=a6-pidm-chip-firing width=0.95}
Il gioco dei gettoni sul ciclo $C_5$ con vertici $0, \dots, 4$, a partire da quattro gettoni sul vertice $0$. Il vertice che scatta è indicato a ogni passo: i vertici $0$, $0$, $1$, $4$, $0$ scattano uno dopo l'altro, e le configurazioni sono $(4, 0, 0, 0, 0)$, $(2, 1, 0, 0, 1)$, $(0, 2, 0, 0, 2)$, $(1, 0, 1, 0, 2)$, $(2, 0, 1, 1, 0)$ e $(0, 1, 1, 1, 1)$. L'ultima è $c - Lf$ con $f = (3, 1, 0, 0, 1)$, e nessun vertice ha abbastanza gettoni per scattare.
:::

Quindi le configurazioni raggiungibili con scatti da $c$ appartengono tutte alla classe laterale $c + L\mathbb{Z}^n$. Gli scatti si possono anche percorrere all'indietro, con $f$ negativo, se si ammettono numeri negativi di gettoni. La domanda «quali configurazioni sono equivalenti?» è allora una domanda sul modulo $\mathbb{Z}^n / L\mathbb{Z}^n$.

## Il gruppo critico

Fissiamo un vertice $q$, e sia $L_q$ la matrice $L$ con la riga e la colonna di $q$ eliminate, il laplaciano ridotto.

::: definition def:pidm-critical-group (Gruppo critico)
Il **gruppo critico** di $G$ è $K(G) = \mathbb{Z}^{n-1} / L_q\mathbb{Z}^{n-1}$.
:::

::: lean def:pidm-critical-group
:::

::: theorem thm:pidm-critical-order (L'ordine del gruppo critico) {lean="none: the proof needs the matrix tree theorem, which Mathlib does not have"}
Sia $G$ un grafo connesso con $n \geq 2$ vertici.

1. $\mathbb{Z}^n / L\mathbb{Z}^n \cong \mathbb{Z} \oplus \mathbb{Z}^{n-1}/L_q\mathbb{Z}^{n-1}$ per ogni vertice $q$.
2. $L_q$ è definita positiva, quindi $\det L_q > 0$.
3. $K(G)$ è finito di ordine $\det L_q$, ed è il sottomodulo di torsione di $\mathbb{Z}^n / L\mathbb{Z}^n$. Quindi non dipende da $q$, a meno di isomorfismo.
:::

::: proof
1. Sia $s: \mathbb{Z}^n \to \mathbb{Z}$ l'applicazione che somma le componenti, e sia $S_0 = \ker s$. L'applicazione $s$ è suriettiva, e $\mathbb{Z}^n = S_0 \oplus \mathbb{Z}e_q$. Ogni colonna di $L$ ha somma $0$, quindi $L\mathbb{Z}^n \subseteq S_0$ e $\mathbb{Z}^n / L\mathbb{Z}^n \cong S_0 / L\mathbb{Z}^n \oplus \mathbb{Z}$. L'applicazione $\delta: S_0 \to \mathbb{Z}^{n-1}$ che elimina la componente $q$ è un isomorfismo, poiché quella componente è l'opposto della somma delle altre. Anche le righe di $L$ hanno somma $0$, quindi la colonna $q$ di $L$ è l'opposto della somma delle altre colonne, e $L\mathbb{Z}^n$ è generato dalle colonne $Le_v$ con $v \neq q$. L'applicazione $\delta$ manda $Le_v$ nella colonna $v$ di $L_q$. Quindi $\delta$ manda $L\mathbb{Z}^n$ su $L_q\mathbb{Z}^{n-1}$, e $S_0 / L\mathbb{Z}^n \cong \mathbb{Z}^{n-1}/L_q\mathbb{Z}^{n-1}$.

2. Sia $x \in \mathbb{R}^{n-1}$, e sia $\hat{x} \in \mathbb{R}^n$ il vettore $x$ con uno $0$ in posizione $q$. Allora $x^{\mathsf T}L_qx = \hat{x}^{\mathsf T}L\hat{x} = \sum_{\text{lati }  \{i, j\}} (\hat{x}_i - \hat{x}_j)^2 \geq 0$ per la @prop:laplacian-form. Se la somma è $0$, allora $\hat{x}$ è costante lungo ogni lato, quindi è costante sul grafo connesso $G$, e $\hat{x} = 0$ poiché $\hat{x}_q = 0$. Quindi $L_q$ è definita positiva. I suoi autovalori sono positivi, e positivo è anche il loro prodotto $\det L_q$.

3. Sia $PL_qQ = \operatorname{diag}(d_1, \dots, d_{n-1})$ la forma normale di Smith. Allora $\det P \det Q = \pm 1$, quindi $d_1 \cdots d_{n-1} = \pm\det L_q \neq 0$, e $K(G) \cong \bigoplus \mathbb{Z}/d_i$ per l'@eq:pidm-presented, un gruppo di ordine $|d_1 \cdots d_{n-1}| = \det L_q$. In $\mathbb{Z} \oplus K(G)$ il sottomodulo di torsione è $0 \oplus K(G)$. Un isomorfismo di moduli manda il sottomodulo di torsione sul sottomodulo di torsione, quindi per il punto 1 ogni $K(G)$, per ogni $q$, è isomorfo al sottomodulo di torsione di $\mathbb{Z}^n / L\mathbb{Z}^n$.
:::

Per il quadrato con una diagonale dell'@ex:lap-square, con lati $12$, $23$, $34$, $41$ e $13$, eliminando il vertice $4$ si ottiene
$$ L_4 = \begin{pmatrix} 3 & -1 & -1 \\ -1 & 2 & -1 \\ -1 & -1 & 3 \end{pmatrix}, \qquad \det L_4 = 8 , $$
ed eliminando il vertice $2$ si ottiene una matrice diversa con determinante $8$ anch'esso. Gli elementi $-1$ di $L_4$ sono elementi invertibili, quindi $\Delta_1 = 1$, e anche $\Delta_2 = 1$. Infatti il minore delle righe $1, 2$ e delle colonne $2, 3$ è $1 + 2 = 3$, e il minore delle righe $1, 2$ e delle colonne $1, 2$ è $5$. Quindi $K(G) \cong \mathbb{Z}/8$. L'@exr:pidm-square-diagonal trova questo risultato con le mosse.

::: algorithm alg:pidm-critical (Il gruppo critico di un grafo) {lean="none: the proof that the method is correct rests on the order of the critical group, which is not in Lean yet"}
Ingressi: un grafo connesso $G$ sui vertici $1, \dots, n$, dato dall'elenco dei suoi lati. Uscita: i fattori invarianti $d_i > 1$ di $K(G)$ e il suo ordine.

1. costruisci $L = D - A$ a partire dai lati, ed elimina la riga e la colonna del vertice $n$
2. calcola la forma normale di Smith di $L_n$ con l'@alg:snf-smith
3. restituisci gli elementi diagonali maggiori di $1$, e il loro prodotto
:::

I passi 2 e 3 in `examples/A6/pidwork`, dove `StructureOf` del pacchetto `smith` restituisce i fattori invarianti di una presentazione:

```go file=examples/A6/pidwork/pidwork.go region=critical
st := smith.StructureOf(g.Reduced(g.N - 1))
order := big.NewInt(1)
for _, d := range st.Invariant {
    order.Mul(order, d)
}
return st.Invariant, order
```

## Cicli e grafi completi

::: proposition prop:pidm-cycle (Il gruppo critico di un ciclo) {lean="none: the proof needs the Smith form of the reduced Laplacian of the cycle, a long computation that is not in Lean yet"}
Per $n \geq 3$, $K(C_n) \cong \mathbb{Z}/n$.
:::

::: proof
Eliminiamo il vertice $n$ del ciclo $1, 2, \dots, n$. La matrice $L_n$ è la matrice $(n-1) \times (n-1)$ con $2$ sulla diagonale, $-1$ immediatamente sopra e sotto, e $0$ altrove, poiché i vertici $1, \dots, n - 1$ formano un cammino. Eliminiamo la sua prima riga e la sua ultima colonna. Ciò che resta è triangolare superiore con $-1$ sulla diagonale, quindi ha determinante $\pm 1$, e $\Delta_{n-2} = 1$. Quindi $d_1 = \dots = d_{n-2} = 1$. Sviluppando lungo l'ultima riga si mostra che il determinante $t_m$ di questa matrice tridiagonale di ordine $m$ soddisfa $t_m = 2t_{m-1} - t_{m-2}$, con $t_1 = 2$ e $t_2 = 3$, quindi $t_m = m + 1$ e $\det L_n = n$. Dunque $d_{n-1} = n$ e $K(C_n) \cong \mathbb{Z}/n$.
:::

::: proposition prop:pidm-complete (Il gruppo critico di un grafo completo) {lean="none: the proof needs the Smith form of the reduced Laplacian of the complete graph, a long computation that is not in Lean yet"}
Per $n \geq 2$, $K(K_n) \cong (\mathbb{Z}/n)^{n-2}$.
:::

::: proof
Ogni vertice di $K_n$ ha grado $n - 1$, quindi $L_q = nI - J$, di ordine $n - 1$, dove $J$ è la matrice con tutti gli elementi uguali a $1$. Ogni riga di $L_q$ ha somma $(n - 1) - (n - 2) = 1$. Sommiamo tutte le altre colonne alla colonna $1$. Allora la colonna $1$ è fatta tutta di $1$, e la riga $1$ è $(1, -1, \dots, -1)$. Sottraiamo la riga $1$ da ogni altra riga $i$: nella colonna $i$ questo dà $(n - 1) - (-1) = n$, nella colonna $1$ dà $0$, e altrove $-1 - (-1) = 0$. Poi sommiamo la colonna $1$ a ogni altra colonna per annullare la riga $1$. Il risultato è $\operatorname{diag}(1, n, \dots, n)$ con $n - 2$ elementi uguali a $n$, che è in forma normale di Smith.
:::

La @fig:pidm-critical mostra $K_4$. Il suo gruppo $(\mathbb{Z}/4)^2$ ha ordine $16$.

::: figure fig:pidm-critical {fig=a6-pidm-critical width=0.9}
A sinistra: il grafo completo $K_4$, con il vertice $4$ scelto come $q$. Al centro: il suo laplaciano ridotto $L_4$, con $3$ sulla diagonale e $-1$ altrove, e la forma normale di Smith $\operatorname{diag}(1, 4, 4)$. A destra: il gruppo critico $\mathbb{Z}/4 \oplus \mathbb{Z}/4$ come griglia $4 \times 4$ di $16$ elementi.
:::

## Configurazioni stabili e ricorrenti

Il gruppo $K(G)$ ha un modello con i gettoni. Teniamo il vertice $q$ come pozzo, che non scatta mai e raccoglie gettoni. Una configurazione $c \geq 0$ sugli altri vertici è stabile quando $c_v < \deg v$ per ogni $v \neq q$, così che nessun vertice diverso da $q$ possa scattare. Per stabilizzare $c$, si fanno scattare i vertici $v \neq q$ con $c_v \geq \deg v$ finché ce ne sono.

::: proposition prop:pidm-stabilize (La stabilizzazione termina) {lean="none: the proof that chip firing stops needs a potential argument on the graph, a long argument that is not in Lean yet"}
Sia $G$ connesso. Da ogni configurazione $c \geq 0$, ogni successione di scatti dei vertici $v \neq q$ con $c_v \geq \deg v$ termina dopo un numero finito di scatti.
:::

::: proof
Supponiamo che una successione prosegua all'infinito. I vertici diversi da $q$ contengono al più il totale iniziale $N$ di gettoni, poiché i gettoni che raggiungono $q$ vi restano. Qualche vertice $v$ scatta infinite volte. Ogni vicino $w$ di $v$ riceve allora un numero infinito di gettoni. Se $w \neq q$, contiene al più $N$ gettoni in ogni momento, quindi anch'esso deve scattare infinite volte. Lungo un cammino da $v$ a $q$ si raggiunge un vicino di $q$ che scatta infinite volte, e ogni scatto invia un gettone a $q$. Allora $q$ raccoglie più di $N$ gettoni, il che è impossibile.
:::

La configurazione stabile in cui una successione termina non dipende dall'ordine degli scatti, e nemmeno il numero di volte in cui ogni vertice scatta. Questa è la proprietà abeliana di Dhar [@dhar1990], che non dimostriamo qui.

::: definition def:pidm-recurrent (Configurazione ricorrente) {lean="none: the definition rests on the fact that stabilization stops, which is not in Lean yet"}
Una configurazione stabile $c$ sui vertici $v \neq q$ è *ricorrente* quando supera la prova seguente: si aggiunge a ogni $c_v$ il numero di lati da $v$ a $q$, e si stabilizza. La prova è superata quando ogni vertice $v \neq q$ scatta esattamente una volta.
:::

Questa è la prova del fuoco di Dhar. Il nome deriva da un fuoco che inizia in $q$. Un vertice brucia quando ha almeno tanti gettoni quanti sono i lati che il fuoco non ha ancora raggiunto. La configurazione $c$ è ricorrente quando il fuoco raggiunge ogni vertice.

::: theorem thm:pidm-recurrent-group (Le configurazioni ricorrenti) {lean="none: the proof rests on recurrent configurations and on the order of the critical group, which are not in Lean yet"}
Sia $G$ connesso, con un pozzo $q$. Ogni classe laterale di $L_q\mathbb{Z}^{n-1}$ in $\mathbb{Z}^{n-1}$ contiene esattamente una configurazione ricorrente. Quindi il numero delle configurazioni ricorrenti è $|K(G)| = \det L_q$.
:::

Non dimostriamo il teorema; vedi [@biggs1999] e l'@exr:pidm-sandpile. Sul ciclo $C_4$ con il pozzo $4$, una configurazione stabile mette $0$ o $1$ gettone su ciascuno dei vertici $1, 2, 3$. Quelle ricorrenti sono le quattro con al più un vertice vuoto (@exr:pidm-cycle-four), in accordo con $K(C_4) \cong \mathbb{Z}/4$. Su $C_5$ con vertici $0, \dots, 4$ e il pozzo $4$, la configurazione $(3, 0, 1, 0)$ sui vertici $0, 1, 2, 3$ non è stabile; uno scatto del vertice $0$ la trasforma in $(1, 1, 1, 0)$, che è stabile.

::: check chk:pidm-critical
1. Trova il laplaciano ridotto del cammino con tre vertici, con $q$ un estremo, e il suo gruppo critico.
2. Su $K_3$ con il pozzo $3$, elenca le configurazioni stabili e quelle ricorrenti.
3. Dimostra che, facendo scattare una volta ogni vertice di $G$, incluso il vertice $q$, ogni configurazione resta la stessa.
:::
