---
title: Catene di Markov
source: content/A1-linear-algebra/09-markov-graphs-odes/01-markov-chains.md
source_hash: "2b20c473"
translator: agent
reviewed_by: ""
---

Una regione ha una città e i suoi sobborghi. Ogni anno il 10% degli abitanti della città si sposta nei sobborghi, e il 20% degli abitanti dei sobborghi si sposta in città. Gli altri restano. Se $c_k$ e $s_k$ sono le quote della popolazione in città e nei sobborghi nell'anno $k$, allora
$$ \begin{bmatrix} c_{k+1} \\ s_{k+1} \end{bmatrix} = \begin{bmatrix} 0.9 & 0.2 \\ 0.1 & 0.8 \end{bmatrix} \begin{bmatrix} c_k \\ s_k \end{bmatrix} . $$ {#eq:mk-city}
La colonna 1 della matrice dice dove vanno gli abitanti della città: 0.9 restano e 0.1 se ne vanno. La colonna 2 dice lo stesso per i sobborghi. Si parte con tutti in città, $(c_0, s_0) = (1, 0)$. Allora le quote sono $(0.9, 0.1)$, $(0.83, 0.17)$, $(0.781, 0.219)$ e tendono a $(\tfrac23, \tfrac13)$. Perché questi numeri, e ci si arriva da qualsiasi condizione iniziale? Questa sezione risponde con gli autovalori della matrice.

## Matrici stocastiche

Gli elementi di ogni colonna della matrice nell'@eq:mk-city sono almeno 0 e hanno somma 1, perché ogni persona va da qualche parte. Un vettore di quote ha le stesse due proprietà.

::: definition def:stochastic-matrix (Matrice stocastica)
Un [vettore di probabilità]{.idx} è un vettore in $\mathbb{R}^n$ i cui elementi sono almeno 0 e hanno somma 1. Una **matrice stocastica**, o matrice di Markov, è una matrice $P$ di dimensioni $n \times n$ le cui colonne sono vettori di probabilità: $p_{ij} \ge 0$ per ogni $i, j$, e $p_{1j} + \dots + p_{nj} = 1$ per ogni $j$.
:::

Pensa a $n$ stati, numerati $1, \dots, n$: luoghi, tipi di tempo, pagine del web. L'elemento $p_{ij}$ è la probabilità di un passo dallo stato $j$ allo stato $i$ in un passo. Una **catena di Markov** è la successione di vettori di probabilità $\mathbf{x}_0, \mathbf{x}_1, \mathbf{x}_2, \dots$ con
$$ \mathbf{x}_{k+1} = P\mathbf{x}_k , \qquad \text{così che} \qquad \mathbf{x}_k = P^k\mathbf{x}_0 . $$ {#eq:mk-chain}
L'elemento $i$ di $\mathbf{x}_k$ è la probabilità che il processo si trovi nello stato $i$ dopo $k$ passi. È anche la quota di una popolazione grande che si trova nello stato $i$, quando ogni membro si muove in modo indipendente dagli altri, con le probabilità di $P$.

Sia $\mathbf{1} = (1, 1, \dots, 1)$. Gli elementi di $\mathbf{x}$ hanno somma $\mathbf{1} \cdot \mathbf{x}$, e le colonne di $P$ hanno somma 1 esattamente quando $\mathbf{1}^{\mathsf T}P = \mathbf{1}^{\mathsf T}$. Molti libri di probabilità usano la trasposta: mettono le probabilità dei passi dallo stato $i$ nella riga $i$ e moltiplicano i vettori riga a destra. Entrambe le forme descrivono le stesse catene. Questo libro usa le colonne, così che $P$ agisca a sinistra, come ogni matrice di questo volume.

::: proposition prop:mk-probability (Una catena resta un vettore di probabilità)
Se $P$ è una matrice stocastica e $\mathbf{x}$ è un vettore di probabilità, allora $P\mathbf{x}$ è un vettore di probabilità. Il prodotto di due matrici stocastiche è stocastica, così ogni potenza $P^k$ è stocastica.
:::

::: proof
Gli elementi di $P\mathbf{x}$ sono somme di prodotti di numeri maggiori o uguali a 0, quindi lo sono anch'essi. La loro somma è $\mathbf{1}^{\mathsf T}P\mathbf{x} = \mathbf{1}^{\mathsf T}\mathbf{x} = 1$. Per due matrici stocastiche $P$ e $Q$, ogni colonna di $PQ$ è $P$ per una colonna di $Q$, cioè un vettore di probabilità, per la prima parte. L'induzione su $k$ dà la tesi per $P^k$.
:::

::: lean prop:mk-probability
:::

::: example ex:mk-city (Città e sobborghi)
La matrice $P$ dell'@eq:mk-city ha traccia 1.7 e determinante $0.72 - 0.02 = 0.7$. Il suo polinomio caratteristico è $\lambda^2 - 1.7\lambda + 0.7 = (\lambda - 1)(\lambda - 0.7)$. Per $\lambda = 1$ lo spazio nullo di $P - I = \begin{bmatrix} -0.1 & 0.2 \\ 0.1 & -0.2 \end{bmatrix}$ è generato da $(2, 1)$, e per $\lambda = 0.7$ lo spazio nullo di $P - 0.7I$ è generato da $(1, -1)$. La condizione iniziale è
$$ \begin{bmatrix} 1 \\ 0 \end{bmatrix} = \frac13 \begin{bmatrix} 2 \\ 1 \end{bmatrix} + \frac13 \begin{bmatrix} 1 \\ -1 \end{bmatrix}, \qquad \text{quindi} \qquad \mathbf{x}_k = \begin{bmatrix} 2/3 \\ 1/3 \end{bmatrix} + \frac{0.7^k}{3} \begin{bmatrix} 1 \\ -1 \end{bmatrix} $$
per l'@eq:eig-recurrence. Il secondo termine si moltiplica per 0.7 ogni anno. Dopo 10 anni è $0.028 \cdot (1, -1)/3$, e la città ha il 67.6% della popolazione. Il limite $(\tfrac23, \tfrac13)$ non dipende dalla condizione iniziale: ogni vettore di probabilità è $\tfrac13(2, 1)$ più un multiplo di $(1, -1)$, perché gli elementi di $(1, -1)$ hanno somma 0.
:::

## L'autovalore 1

Nell'@ex:mk-city un autovalore è 1 e l'altro è più piccolo in modulo. È la regola per ogni matrice stocastica.

::: theorem thm:stochastic-eigenvalue (Gli autovalori di una matrice stocastica)
Sia $P$ una matrice stocastica $n \times n$. Allora 1 è un autovalore di $P$, e ogni autovalore $\lambda$ di $P$, reale o complesso, soddisfa $|\lambda| \le 1$.
:::

::: proof
La somma delle righe di $P - I$ è la riga nulla, perché $\mathbf{1}^{\mathsf T}(P - I) = \mathbf{1}^{\mathsf T} - \mathbf{1}^{\mathsf T}$. Quindi le righe di $P - I$ sono dipendenti, $P - I$ è singolare, e 1 è un autovalore per il @thm:eigenvalue-root.

Sia $P\mathbf{v} = \lambda\mathbf{v}$ con $\mathbf{v} \ne \mathbf{0}$, con elementi complessi se $\lambda$ non è reale. Per ogni $i$, la disuguaglianza triangolare per i numeri complessi dà
$$ |\lambda|\,|v_i| = \Bigl| \sum_j p_{ij}v_j \Bigr| \le \sum_j p_{ij}|v_j| . $$
Sommiamo queste disuguaglianze su $i$. Le somme di colonna $\sum_i p_{ij}$ valgono 1, quindi la somma dei membri di destra è $\sum_j |v_j|$, e $|\lambda| \sum_i |v_i| \le \sum_j |v_j|$. La somma $\sum_j |v_j|$ è positiva, quindi $|\lambda| \le 1$.
:::

La dimostrazione della prima parte trova l'autovalore 1 senza il suo autovettore. L'autovettore di $P^{\mathsf T}$ è facile: $P^{\mathsf T}\mathbf{1} = \mathbf{1}$. L'autovettore di $P$ è quello interessante.

::: definition def:steady-state (Stato stazionario)
Uno **stato stazionario** di una matrice stocastica $P$ è un vettore di probabilità $\mathbf{q}$ con $P\mathbf{q} = \mathbf{q}$.
:::

Uno stato stazionario è un autovettore per l'autovalore 1, riscalato in modo che la somma dei suoi elementi sia 1. Se la catena parte da $\mathbf{q}$, ci resta. Per trovare $\mathbf{q}$, risolvi $(P - I)\mathbf{q} = \mathbf{0}$ e dividi la soluzione per la somma dei suoi elementi. Questo funziona quando la soluzione ha elementi di un solo segno, e il teorema di Perron qui sotto dice quando succede. Ogni matrice stocastica ha almeno uno stato stazionario, ma la dimostrazione richiede più di quanto c'è in questo capitolo: la dà il volume A2.

::: example ex:mk-weather (Sole, nuvole e pioggia)
Un modello semplice del tempo ha tre stati: sereno, nuvoloso e piovoso. Dopo una giornata serena il giorno seguente è sereno, nuvoloso o piovoso con probabilità 0.7, 0.2 e 0.1. Dopo una giornata nuvolosa le probabilità sono 0.3, 0.6 e 0.1, e dopo una giornata piovosa 0.3, 0.2 e 0.5. Queste sono le colonne di
$$ P = \begin{bmatrix} 0.7 & 0.3 & 0.3 \\ 0.2 & 0.6 & 0.2 \\ 0.1 & 0.1 & 0.5 \end{bmatrix} . $$
La @fig:markov-weather disegna la catena. La riduzione per righe di $P - I$ dà lo spazio nullo generato da $(3, 2, 1)$, quindi lo stato stazionario è $\mathbf{q} = (\tfrac12, \tfrac13, \tfrac16)$. A lungo andare, metà dei giorni è serena e un giorno su sei è piovoso. Qui $P - 0.4I$ ha tre colonne uguali $(0.3, 0.2, 0.1) = 0.6\mathbf{q}$, quindi $P = 0.4I + 0.6\,\mathbf{q}\mathbf{1}^{\mathsf T}$. Per un vettore di probabilità $\mathbf{x}$ questo dà $P\mathbf{x} = 0.4\mathbf{x} + 0.6\mathbf{q}$, e quindi $P\mathbf{x} - \mathbf{q} = 0.4(\mathbf{x} - \mathbf{q})$. Ogni giorno la distanza dallo stato stazionario si moltiplica per 0.4, che è un autovalore doppio di $P$. La @fig:markov-convergence mostra gli stati.
:::

::: figure fig:markov-weather {fig=a1-markov-weather width=0.6}
La catena del tempo dell'@ex:mk-weather. Ogni freccia dallo stato $j$ allo stato $i$ porta la probabilità $p_{ij}$, e ogni cappio la probabilità dello stesso tempo il giorno seguente. Le probabilità sulle frecce che escono da uno stato hanno somma 1.
:::

::: figure fig:markov-convergence {fig=a1-markov-convergence width=0.6}
I vettori di probabilità di $\mathbb{R}^3$ riempiono un triangolo con vertici $(1, 0, 0)$, $(0, 1, 0)$ e $(0, 0, 1)$, disegnato qui nel piano. Da ogni vertice, gli stati $\mathbf{x}_k = P^k\mathbf{x}_0$ della catena del tempo si muovono lungo una retta verso lo stato stazionario $\mathbf{q} = (\tfrac12, \tfrac13, \tfrac16)$, e ogni passo copre il 60% del tratto rimanente.
:::

## Convergenza

La catena dell'@ex:mk-weather converge a $\mathbf{q}$ da qualsiasi condizione iniziale, e lo fa anche la catena dell'@ex:mk-city. Non tutte le catene lo fanno.

::: example ex:mk-non-convergent (Due catene che non si stabilizzano)
La matrice $P = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ scambia i due stati. È stocastica, con autovalori 1 e $-1$. Da $(1, 0)$ la catena salta a $(0, 1)$, poi di nuovo a $(1, 0)$, e non converge mai, benché $(\tfrac12, \tfrac12)$ sia uno stato stazionario. L'identità $I$ è anch'essa stocastica. Ogni vettore di probabilità è uno stato stazionario di $I$, quindi lo stato stazionario non è unico. Nella prima catena un autovalore diverso da 1 ha modulo 1. Nella seconda, l'autovalore 1 ha un autospazio di dimensione 2.
:::

Entrambe le catene hanno zeri che non spariscono mai: nessuna potenza di nessuna delle due matrici ha tutti gli elementi positivi. Con elementi positivi nessuno dei due guai è possibile.

::: definition def:regular-chain (Catena regolare)
Una matrice stocastica $P$ è regolare se qualche potenza $P^m$ ha tutti gli elementi positivi. La sua catena di Markov è allora una **catena regolare**.
:::

In una catena regolare, da ogni stato si può raggiungere ogni stato in esattamente $m$ passi con probabilità positiva. La catena del tempo è regolare con $m = 1$. La catena di $\begin{bmatrix} 0.5 & 1 \\ 0.5 & 0 \end{bmatrix}$ è regolare con $m = 2$, perché il suo quadrato $\begin{bmatrix} 0.75 & 0.5 \\ 0.25 & 0.5 \end{bmatrix}$ è positivo.

::: theorem thm:perron-positive (Teorema di Perron per matrici stocastiche)
Sia $P$ una matrice stocastica i cui elementi sono tutti positivi. Allora:

1. $P$ ha esattamente uno stato stazionario $\mathbf{q}$ e tutti gli elementi di $\mathbf{q}$ sono positivi;
2. ogni autovalore $\lambda \ne 1$ di $P$ soddisfa $|\lambda| < 1$ e l'autovalore 1 ha molteplicità algebrica 1;
3. per ogni vettore di probabilità $\mathbf{x}$, i vettori $P^k\mathbf{x}$ convergono a $\mathbf{q}$ per $k \to \infty$.
:::

Oskar Perron dimostrò un teorema più forte per ogni matrice con elementi positivi [@perron1907]. Qui enunciamo il teorema e lo usiamo; il volume A2 lo dimostra, nel capitolo sulle matrici non negative. Vale anche per una catena regolare: basta applicarlo a $P^m$, che ha elementi positivi. Possiamo dimostrare il punto 3 per una $P$ diagonalizzabile dal punto 2, come nell'@ex:mk-city. Scriviamo $\mathbf{x} = c_1\mathbf{q} + c_2\mathbf{v}_2 + \dots + c_n\mathbf{v}_n$ in una base di autovettori. Allora
$$ P^k\mathbf{x} = c_1\mathbf{q} + c_2\lambda_2^k\mathbf{v}_2 + \dots + c_n\lambda_n^k\mathbf{v}_n , $$ {#eq:mk-expansion}
e ogni $\lambda_i^k \to 0$ per $i \ge 2$, perché $|\lambda_i| < 1$. Il limite $c_1\mathbf{q}$ è un vettore di probabilità, perché ogni $P^k\mathbf{x}$ lo è, quindi $c_1 = 1$. L'@eq:mk-expansion mostra di più: l'errore si riduce come $|\lambda_2|^k$, dove $\lambda_2$ è il secondo autovalore in ordine di modulo.

::: example ex:mk-two-state (Ogni catena $2 \times 2$)
Ogni matrice stocastica $2 \times 2$ è $P = \begin{bmatrix} 1 - a & b \\ a & 1 - b \end{bmatrix}$ con $0 \le a, b \le 1$. La sua traccia è $2 - a - b$ e il suo determinante è $1 - a - b$, quindi i suoi autovalori sono 1 e $1 - a - b$. Se $a + b > 0$, lo stato stazionario è $\mathbf{q} = (b, a)/(a + b)$, e $\mathbf{x}_k - \mathbf{q} = (1 - a - b)^k(\mathbf{x}_0 - \mathbf{q})$. La catena converge da qualsiasi condizione iniziale esattamente quando $|1 - a - b| < 1$, cioè sempre, tranne per $a = b = 0$ (l'identità) o $a = b = 1$ (lo scambio dell'@ex:mk-non-convergent).
:::

## Calcolo dello stato stazionario

Per una matrice piccola risolviamo $(P - I)\mathbf{q} = \mathbf{0}$ con l'eliminazione. Per una grande iteriamo la catena stessa. È il metodo delle potenze della @sec:power-method, senza riscalamento, perché ogni $\mathbf{x}_k$ è già un vettore di probabilità.

::: algorithm alg:markov-iterate (Iterazione di una catena di Markov)
1. parti da un vettore di probabilità $\mathbf{x}$, per esempio $\mathbf{x} = \mathbf{1}/n$
2. ripeti:
3. $\quad \mathbf{y} \gets P\mathbf{x}$
4. $\quad$ se $\sum_i |y_i - x_i| \le \varepsilon$, restituisci $\mathbf{y}$
5. $\quad \mathbf{x} \gets \mathbf{y}$
:::

```go file=examples/A1/markov/markov.go region=iterate
for k := 1; k <= max; k++ {
    y := Step(p, x) // the state of the next step
    if Distance(x, y) <= tol {
        return y, k
    }
    x = y
}
return x, max
```

Per una catena regolare, @eq:mk-expansion mostra che l'errore si moltiplica circa per $|\lambda_2|$ a ogni passo. Il metodo richiede circa $\log \varepsilon / \log |\lambda_2|$ passi. Per la catena del tempo, con $\varepsilon = 10^{-10}$ e $|\lambda_2| = 0.4$, sono 26 passi. Ogni passo costa un prodotto per $P$, e per una $P$ sparsa costa poco.

::: pitfall pit:mk-rows (Righe o colonne)
In questo libro le colonne di $P$ hanno somma 1 e $P$ agisce su vettori colonna. Se una tabella dà nelle sue righe le probabilità dei passi in uscita da ogni stato, prendine la trasposta prima di usare le formule di questa sezione. Una matrice in cui sia le righe sia le colonne hanno somma 1, come $\begin{bmatrix} 0.5 & 0.5 \\ 0.5 & 0.5 \end{bmatrix}$, nasconde la differenza.
:::

::: pitfall pit:mk-scale (Riscalare l'autovettore)
Un programma restituisce un autovettore per l'autovalore 1 di lunghezza 1, o con segno negativo. Nessuno dei due è uno stato stazionario. Dividi per la somma degli elementi.
:::

::: check chk:mk-chains
1. $\begin{bmatrix} 0.5 & 0.4 \\ 0.5 & 0.4 \end{bmatrix}$ è stocastica? E $\begin{bmatrix} 0.6 & 0.3 \\ 0.4 & 0.7 \end{bmatrix}$? Trova lo stato stazionario di quella stocastica.
2. Una matrice stocastica $3 \times 3$ ha autovalori 1, 0.5 e $-0.9$. Circa quanti passi servono alla catena per arrivare a meno di $10^{-6}$ dal suo stato stazionario?
3. Perché una matrice stocastica non può avere l'autovalore 2?
:::
