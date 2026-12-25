---
title: Autospazi
source: content/A1-linear-algebra/08-eigenvalues/03-eigenspaces.md
source_hash: "9c208e39"
translator: agent
reviewed_by: ""
---

Prendiamo la matrice
$$ B = \begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix} . $$
Ogni riga ha somma 4, quindi $B(1, 1, 1) = (4, 4, 4)$ e $(1, 1, 1)$ è un autovettore con autovalore 4. Ora prendiamo un qualsiasi $\mathbf{x} = (x, y, z)$ con $x + y + z = 0$. La riga 1 di $B\mathbf{x}$ è $2x + y + z = x + (x + y + z) = x$ e nello stesso modo le righe 2 e 3 danno $y$ e $z$. Quindi $B\mathbf{x} = \mathbf{x}$ per ogni vettore nel piano $x + y + z = 0$. L'autovalore 1 ha un intero piano di autovettori e l'autovalore 4 ha una retta. Questa sezione dà un nome a questi insiemi e mostra come si collegano tra loro.

## La definizione

Per un autovalore $\lambda$ fissato, gli autovettori sono le soluzioni non nulle di $(A - \lambda I)\mathbf{v} = \mathbf{0}$. Le soluzioni di un sistema omogeneo formano lo [[null-space|spazio nullo]], che è un [[subspace|sottospazio]]. Il vettore nullo vi appartiene, anche se non è un autovettore.

::: definition def:eigenspace (Autospazio)
Sia $\lambda$ un autovalore della matrice $A$ di dimensioni $n \times n$. L'**autospazio** di $A$ relativo a $\lambda$ è
$$ E_\lambda(A) = N(A - \lambda I) = \{ \mathbf{v} \in \mathbb{R}^n : A\mathbf{v} = \lambda\mathbf{v} \} . $$ {#eq:eig-eigenspace}
È l'insieme degli autovettori relativi a $\lambda$ insieme a $\mathbf{0}$. Quando la matrice è chiara, scriviamo $E_\lambda$.
:::

Poiché $E_\lambda$ è uno spazio nullo, è un sottospazio di $\mathbb{R}^n$ e i metodi del Capitolo 5 permettono di trovare una base. Si riduce $A - \lambda I$ alla forma a scala ridotta e si ricava una soluzione speciale per ogni variabile libera. La sua dimensione è il numero delle variabili libere, cioè $n - \operatorname{rank}(A - \lambda I)$ per il @thm:rank-nullity. Poiché $\lambda$ è un autovalore, la dimensione è almeno 1.

::: example ex:eig-eigenspaces-b (Gli autospazi di $B$)
Per la matrice $B$ qui sopra, la @prop:eig-charpoly-coefficients dà $\operatorname{tr} B = 6$, i minori principali di ordine 2 uguali a $3, 3, 3$ con somma 9 e $\det B = 4$. Quindi $p_B(\lambda) = \lambda^3 - 6\lambda^2 + 9\lambda - 4 = (\lambda - 1)^2(\lambda - 4)$ e gli autovalori sono 1 e 4.

Per $\lambda = 1$, la matrice $B - I$ ha tre righe $(1, 1, 1)$. La sua forma a scala ridotta ha un pivot e la riga $(1, 1, 1)$, quindi $y$ e $z$ sono libere. Le soluzioni speciali sono $(-1, 1, 0)$ e $(-1, 0, 1)$ e
$$ E_1 = \operatorname{span}\{(-1, 1, 0), (-1, 0, 1)\} , $$
il piano $x + y + z = 0$, di dimensione 2.

Per $\lambda = 4$,
$$ B - 4I = \begin{bmatrix} -2 & 1 & 1 \\ 1 & -2 & 1 \\ 1 & 1 & -2 \end{bmatrix} \longrightarrow \begin{bmatrix} 1 & 0 & -1 \\ 0 & 1 & -1 \\ 0 & 0 & 0 \end{bmatrix} . $$
Qui $z$ è libera, la soluzione speciale è $(1, 1, 1)$ e $E_4$ è la retta per $(1, 1, 1)$. La retta è perpendicolare al piano, come mostra la @fig:eigenspace-plane. Ogni vettore del piano resta dov'è e ogni vettore della retta si dilata del fattore 4.
:::

::: figure fig:eigenspace-plane {fig=a1-eigenspace-plane width=0.65}
I due autospazi di $B$. Il piano in ombra $x + y + z = 0$ è $E_1$, dove $B$ lascia fisso ogni vettore. La retta per $(1, 1, 1)$ è $E_4$, dove $B$ dilata del fattore 4. Le frecce mostrano un vettore $\mathbf{u}$ del piano, che resta, e il vettore $\mathbf{w} = (1, 1, 1)/2$ con la sua immagine $B\mathbf{w} = 4\mathbf{w}$.
:::

::: example ex:eig-eigenspaces-shear (Un autospazio piccolo)
Per lo scorrimento $S = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ l'unico autovalore è 1, radice doppia di $p_S(\lambda) = (\lambda - 1)^2$. Ma $S - I = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ ha rango 1, quindi $E_1$ ha dimensione $2 - 1 = 1$. È l'asse $x$. Una radice doppia non promette un piano di autovettori. La @sec:multiplicities studia questo divario.
:::

::: example ex:eig-not-eigenspace (Un controesempio)
L'insieme di tutti gli autovettori di $B$, con $\mathbf{0}$ aggiunto, non è un sottospazio. È l'unione del piano $E_1$ e della retta $E_4$. I vettori $(-1, 1, 0)$ e $(1, 1, 1)$ vi appartengono, ma la loro somma $(0, 2, 1)$ no, poiché $B(0, 2, 1) = (3, 5, 4)$ non è un multiplo di $(0, 2, 1)$. Ogni autospazio è un sottospazio. La loro unione non lo è.
:::

## Autovettori relativi a autovalori diversi

Il piano $E_1$ e la retta $E_4$ di $B$ si incontrano solo in $\mathbf{0}$. Questo vale in generale: un vettore non nullo $\mathbf{v}$ non può stare in $E_\lambda$ e in $E_\mu$ con $\lambda \neq \mu$, perché allora $\lambda\mathbf{v} = A\mathbf{v} = \mu\mathbf{v}$ e $(\lambda - \mu)\mathbf{v} = \mathbf{0}$. Il teorema seguente dice molto di più. Gli autovettori relativi a autovalori diversi puntano in direzioni indipendenti.

::: theorem thm:eigenvectors-independent (Autovalori distinti danno autovettori indipendenti)
Siano $\mathbf{v}_1, \dots, \mathbf{v}_k$ autovettori di $A$ relativi agli autovalori $\lambda_1, \dots, \lambda_k$, distinti tra loro. Allora $\mathbf{v}_1, \dots, \mathbf{v}_k$ sono linearmente indipendenti.
:::

::: proof
Usiamo l'induzione su $k$. Per $k = 1$, la lista $\mathbf{v}_1$ è indipendente perché $\mathbf{v}_1 \neq \mathbf{0}$.

Sia $k \ge 2$ e supponiamo l'enunciato valido per $k - 1$ autovettori. Supponiamo che
$$ c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \dots + c_k\mathbf{v}_k = \mathbf{0} . $$ {#eq:eig-indep-1}
Moltiplichiamo per $A$. Poiché $A\mathbf{v}_i = \lambda_i\mathbf{v}_i$,
$$ c_1\lambda_1\mathbf{v}_1 + c_2\lambda_2\mathbf{v}_2 + \dots + c_k\lambda_k\mathbf{v}_k = \mathbf{0} . $$
Sottraiamo $\lambda_k$ volte l'@eq:eig-indep-1. L'ultimo termine si annulla:
$$ c_1(\lambda_1 - \lambda_k)\mathbf{v}_1 + \dots + c_{k-1}(\lambda_{k-1} - \lambda_k)\mathbf{v}_{k-1} = \mathbf{0} . $$
Per l'ipotesi induttiva, $\mathbf{v}_1, \dots, \mathbf{v}_{k-1}$ sono indipendenti, quindi ogni coefficiente $c_i(\lambda_i - \lambda_k)$ è 0. Gli autovalori sono distinti, quindi $\lambda_i - \lambda_k \neq 0$ e $c_i = 0$ per $i < k$. Allora l'@eq:eig-indep-1 diventa $c_k\mathbf{v}_k = \mathbf{0}$ e $c_k = 0$ perché $\mathbf{v}_k \neq \mathbf{0}$. Tutti i coefficienti sono 0.
:::

::: lean thm:eigenvectors-independent
:::

Il teorema parla di un autovettore per ogni autovalore. Quando un autospazio ha dimensione 2 o più, vogliamo usarne un'intera base. La proposizione seguente lo consente.

::: proposition prop:eig-union-independent (Le basi degli autospazi si combinano)
Siano $\lambda_1, \dots, \lambda_k$ autovalori distinti di $A$ e, per ogni $i$, sia $\mathcal{B}_i$ una base di $E_{\lambda_i}$. Allora la lista di tutti i vettori di $\mathcal{B}_1, \dots, \mathcal{B}_k$ è linearmente indipendente. Quindi $\dim E_{\lambda_1} + \dots + \dim E_{\lambda_k} \le n$.
:::

::: proof
Prendiamo una combinazione lineare di tutti i vettori che vale $\mathbf{0}$. Raggruppiamo i termini per autospazio: sia $\mathbf{w}_i$ la parte della combinazione che usa i vettori di $\mathcal{B}_i$. Allora $\mathbf{w}_i$ sta in $E_{\lambda_i}$ e
$$ \mathbf{w}_1 + \mathbf{w}_2 + \dots + \mathbf{w}_k = \mathbf{0} . $$
Supponiamo che alcuni $\mathbf{w}_i$ non siano nulli. Ciascuno di essi è un autovettore relativo a $\lambda_i$ e la loro somma è $\mathbf{0}$. Questa è una dipendenza tra autovettori relativi a autovalori distinti, con tutti i coefficienti uguali a 1, che il @thm:eigenvectors-independent vieta. Quindi ogni $\mathbf{w}_i = \mathbf{0}$. Ora $\mathbf{w}_i$ è una combinazione della base $\mathcal{B}_i$ che vale $\mathbf{0}$, quindi i suoi coefficienti sono 0. Tutti i coefficienti sono 0.

Una lista indipendente in $\mathbb{R}^n$ ha al massimo $n$ vettori, da cui la disuguaglianza.
:::

Per la matrice $B$ le basi $\{(-1, 1, 0), (-1, 0, 1)\}$ e $\{(1, 1, 1)\}$ si combinano in tre vettori indipendenti, una base di $\mathbb{R}^3$. Nel linguaggio del Capitolo 5, la somma $E_{\lambda_1} + \dots + E_{\lambda_k}$ è una [[direct-sum|somma diretta]]. Quando la somma delle dimensioni è $n$, come per $B$, la matrice ammette una base di autovettori, e la @sec:diagonalization mostra a che cosa serve questa base.

## Metodo

Per trovare tutti gli autovalori e gli autospazi di una piccola matrice $A$:

1. Calcola $p_A(\lambda)$, per esempio con l'@eq:eig-charpoly-small, e trova le sue radici. Sono gli autovalori.
2. Per ogni autovalore $\lambda$, riduci $A - \lambda I$ alla forma a scala ridotta. Deve avere almeno una variabile libera. Se non ne ha nessuna, la radice è sbagliata.
3. Leggi una soluzione speciale per ogni variabile libera. Formano una base di $E_\lambda$.
4. Controlla un vettore di ogni base: $A\mathbf{v}$ deve valere $\lambda\mathbf{v}$.

::: example ex:eig-method (Il metodo su una matrice $3 \times 3$)
Sia $C = \begin{bmatrix} 3 & 0 & 0 \\ 1 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}$. È triangolare inferiore, quindi per la @prop:eig-triangular gli autovalori sono 3, 2 e 2, e $p_C(\lambda) = (\lambda - 3)(\lambda - 2)^2$.

Per $\lambda = 3$: $C - 3I = \begin{bmatrix} 0 & 0 & 0 \\ 1 & -1 & 0 \\ 0 & 0 & -1 \end{bmatrix}$. Le righe danno $x = y$ e $z = 0$, quindi $E_3$ è la retta per $(1, 1, 0)$. Verifica: $C(1, 1, 0) = (3, 3, 0)$.

Per $\lambda = 2$: $C - 2I = \begin{bmatrix} 1 & 0 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}$ ha rango 1. Dà $x = 0$, con $y$ e $z$ libere, quindi $E_2$ è il piano generato da $(0, 1, 0)$ e $(0, 0, 1)$. Verifica: $C(0, 1, 0) = (0, 2, 0)$.

I tre vettori $(1, 1, 0)$, $(0, 1, 0)$ e $(0, 0, 1)$ formano una base di $\mathbb{R}^3$.
:::

::: pitfall pit:eig-eigenspace-basis
Una base di $E_\lambda$ non è unica. Per $E_1$ di $B$, i vettori $(1, -1, 0)$ e $(0, 1, -1)$ formano un'altra base dello stesso piano. Due persone che trovano autovettori diversi possono avere entrambe ragione. Confronta i sottospazi generati, non le liste.
:::

::: pitfall pit:eig-wrong-root
Se $A - \lambda I$ si riduce a $I$, allora $\lambda$ non è un autovalore e $E_\lambda$ non è lo «spazio nullo». C'è un errore di calcolo in $p_A$ o nelle sue radici. Torna al passo 1.
:::

::: check chk:eig-eigenspaces
1. Trova gli autospazi di $\begin{bmatrix} 5 & 0 \\ 0 & 5 \end{bmatrix}$ e di $\begin{bmatrix} 5 & 1 \\ 0 & 5 \end{bmatrix}$.
2. Una matrice $3 \times 3$ può avere tre autospazi di dimensione 2? Spiega perché.
3. I vettori $\mathbf{u}$ e $\mathbf{v}$ sono autovettori di $A$ relativi agli autovalori 2 e 7. $\mathbf{u} + \mathbf{v}$ è un autovettore?
:::
