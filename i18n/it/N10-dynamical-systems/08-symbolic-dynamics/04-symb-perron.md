---
title: La crescita e il teorema di Perron e Frobenius
source: content/N10-dynamical-systems/08-symbolic-dynamics/04-symb-perron.md
source_hash: "c24359b3"
translator: agent
reviewed_by: ""
---

Lo shift completo su $N$ simboli ha $N^n$ parole di lunghezza $n$. Un sottoshift di tipo finito ne ha meno, e i conteggi della @sec:symb-sft mostrano quanti: il sottoshift della sezione aurea ha $F_{n+2}$ parole, che crescono come $\varphi^n$. Questa sezione trova il tasso di crescita per ogni matrice irriducibile, cioè la radice di Perron (@thm:man-perron-frobenius), e legge dalla matrice se lo shift mescola i suoi punti.

## Il tasso di crescita

::: theorem thm:symb-growth (Crescita delle parole)
Sia $A$ una matrice irriducibile di $0$ e $1$, e sia $\lambda$ la sua radice di Perron, l'autovalore $r$ del @thm:man-perron-frobenius. Esistono costanti $0 < c \le C$ tali che
$$ c\, \lambda^n \le W_n \le C\, \lambda^n $$ {#eq:symb-growth}
per ogni $n \ge 1$, dove $W_n$ è il numero di parole ammesse di lunghezza $n$ in $\Sigma_A$. In particolare $\frac1n \log W_n \to \log \lambda$. Se $A$ è primitiva, allora anche $\operatorname{tr} A^n / \lambda^n \to 1$.
:::

::: proof
Per il @thm:man-perron-frobenius esiste un vettore $x > 0$ tale che $Ax = \lambda x$. Siano $m$ e $M$ il minimo e il massimo dei suoi elementi, e sia $\mathbf 1$ il vettore con tutti gli elementi uguali a $1$. Allora $m \mathbf 1 \le x \le M \mathbf 1$ elemento per elemento. La matrice $A^{n-1}$ ha elementi non negativi, quindi conserva queste disuguaglianze, e $A^{n-1} x = \lambda^{n-1} x$. La somma degli elementi dà
$$ m\, W_n \le \mathbf 1^{\mathsf T} A^{n-1} x = \lambda^{n-1}\, \mathbf 1^{\mathsf T} x \le M\, W_n , $$
dato che $W_n = \mathbf 1^{\mathsf T} A^{n-1} \mathbf 1$. Quindi l'@eq:symb-growth vale con $c = \mathbf 1^{\mathsf T} x / (M \lambda)$ e $C = \mathbf 1^{\mathsf T} x / (m \lambda)$. Prendi i logaritmi e dividi per $n$: segue il limite.

Se $A$ è primitiva, l'autovalore $\lambda$ è semplice e gli altri autovalori $\lambda_2, \ldots, \lambda_N$ soddisfano $|\lambda_k| < \lambda$, per il @thm:man-perron-frobenius. La traccia è la somma degli autovalori con le loro molteplicità, quindi $\operatorname{tr} A^n = \lambda^n + \sum_{k \ge 2} \lambda_k^n$, e la somma divisa per $\lambda^n$ tende a $0$.
:::

Il numero $\log \lambda$ misura la rapidità con cui si moltiplicano le scelte: dopo $n$ simboli ci sono circa $\lambda^n$ continuazioni possibili. Il Capitolo 10 lo chiama entropia topologica dello shift di $\Sigma_A$. Per il sottoshift della sezione aurea, $\lambda = \varphi$ e $W_n = F_{n+2}$, vicino a $\varphi^{n+2}/\sqrt5$. Per la matrice $B$ dell'@eq:symb-matrix-b, $\lambda = 1.4656$, la radice reale di $t^3 - t^2 - 1$. La @fig:symb-growth confronta i tre tassi.

::: figure fig:symb-growth {fig=n10-symb-growth panels=1 width=0.8}
I numeri $W_n$ di parole ammesse di lunghezza $n$, per $n = 1, \ldots, 16$, su scala logaritmica. I tre casi sono lo shift completo su due simboli ($W_n = 2^n$), il sottoshift della sezione aurea ($W_n = F_{n+2}$, con $W_{16} = 2584$) e lo shift della matrice $B$ ($W_{16} = 872$). Le linee tratteggiate hanno pendenze $\log \lambda$ per $\lambda = 2$, $\varphi = 1.6180$ e $1.4656$, le radici di Perron. I conteggi vengono dall'@alg:symb-count e coincidono con una ricerca esaustiva di tutte le parole per $n \le 10$.
:::

Il tasso di crescita non cambia per coniugazione. Se $h$ è una coniugazione dallo shift di $\Sigma_A$ allo shift di $\Sigma_{A'}$, allora $h$ manda biiettivamente i punti con $\sigma^n(s) = s$ in quelli di $\Sigma_{A'}$. Quindi $\operatorname{tr} A^n = \operatorname{tr} A'^n$ per ogni $n$, e per matrici primitive le radici di Perron coincidono. Perciò lo shift completo su due simboli, il sottoshift della sezione aurea e lo shift di $B$ sono tre sistemi diversi.

## Shift transitivi e mescolanti

Quanto bene lo shift mescola i punti di $\Sigma_A$? Due proprietà lo misurano, per un'applicazione continua $f$ di uno spazio metrico $X$.

::: definition def:symb-transitive (Applicazioni transitive e mescolanti)
L'applicazione $f$ è **topologicamente transitiva** se per ogni coppia di aperti non vuoti $U$ e $V$ di $X$ esiste $n \ge 1$ tale che $f^n(U) \cap V \ne \emptyset$. È **topologicamente mescolante** se per ogni coppia di aperti non vuoti $U$ e $V$ esiste $n_0$ tale che $f^n(U) \cap V \ne \emptyset$ per ogni $n \ge n_0$.
:::

Un'applicazione mescolante è transitiva. Un'applicazione con un'orbita densa, su uno spazio privo di punti isolati, è transitiva. Un'orbita densa visita ogni aperto $V$ infinite volte, poiché $V$ privato dei primi $k$ punti dell'orbita è ancora aperto e non vuoto. Quindi se l'orbita di $x$ incontra $U$ al tempo $k$, la stessa orbita incontra $V$ a un tempo successivo $m > k$, e $f^{m-k}(U) \cap V$ contiene $f^m(x)$. Quindi lo shift completo è transitivo per la @prop:symb-dense-orbit. È anche mescolante: se $U \supseteq [u]$ e $V \supseteq [v]$, allora la successione $u\, w\, v\, 000\ldots$ appartiene a $U$ e viene mandata in $V$ da $\sigma^{|u| + |w|}$ per ogni parola $w$, quindi ogni $n \ge |u|$ va bene.

::: theorem thm:symb-transitive (Sottoshift transitivi e mescolanti)
Sia $A$ una matrice di $0$ e $1$ con un $1$ in ogni riga e in ogni colonna.

1. Lo shift di $\Sigma_A$ è topologicamente transitivo se e solo se $A$ è irriducibile.
2. Lo shift di $\Sigma_A$ è topologicamente mescolante se e solo se $A$ è primitiva.
:::

::: proof
Dimostriamo che la condizione sulla matrice è sufficiente; le implicazioni inverse sono nell'@exr:symb-transitive-proof. Siano $U$ e $V$ aperti non vuoti di $\Sigma_A$. Per la @prop:symb-cylinders contengono insiemi $[u] \cap \Sigma_A$ e $[v] \cap \Sigma_A$, non vuoti, con parole ammesse $u = u_0 \ldots u_{k-1}$ e $v$. Scegli un punto $t \in [v] \cap \Sigma_A$.

Sia $A$ irriducibile. Esiste un cammino di una lunghezza $\ell \ge 1$ da $u_{k-1}$ a $v_0$, diciamo $u_{k-1}, p_1, \ldots, p_{\ell - 1}, v_0$. La successione $s = u_0 \ldots u_{k-1} p_1 \ldots p_{\ell - 1} t$ è ammessa, appartiene a $U$, e $\sigma^{k - 1 + \ell}(s) = t \in V$. Quindi lo shift è transitivo.

Sia $A$ primitiva, con $A^m > 0$. Allora $A^n > 0$ per ogni $n \ge m$: l'elemento $(A^{n+1})_{ij} = \sum_q A_{iq} (A^n)_{qj}$ è positivo, poiché la riga $i$ di $A$ contiene un $1$. Quindi esistono cammini di ogni lunghezza $\ell \ge m$ da $u_{k-1}$ a $v_0$, e la costruzione dà $\sigma^n(U) \cap V \ne \emptyset$ per ogni $n \ge k - 1 + m$. Quindi lo shift è mescolante.
:::

I due esempi della @fig:symb-graphs sono mescolanti. La matrice $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ è irriducibile ma non primitiva: $\Sigma_A$ è formato dai due punti $\overline{01}$ e $\overline{10}$, che lo shift scambia, quindi è transitivo ma non mescolante. In generale sia $p$ il massimo comun divisore delle lunghezze dei cammini chiusi in un vertice $i$ di un grafo irriducibile. È lo stesso per ogni vertice. Prendi un cammino di lunghezza $a$ da $i$ a $j$ e uno di lunghezza $b$ da $j$ a $i$. Un cammino chiuso di lunghezza $c$ in $j$ dà cammini chiusi di lunghezza $a + b$ e $a + b + c$ in $i$, quindi $p$ divide $c$. Una matrice irriducibile non primitiva ha $p \ge 2$, e il suo shift ritorna in un cilindro $[i]$ solo ai multipli di $p$.

::: check chk:symb-perron
1. Trova la radice di Perron di $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ e il numero di parole di lunghezza $n$ del suo shift.
2. Lo shift di $\Sigma_A$ con $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ è transitivo? Descrivi $\Sigma_A$.
3. Il sottoshift della sezione aurea ha $W_{20} = F_{22} = 17711$ parole di lunghezza $20$. Stima $W_{21}$ dal @thm:symb-growth.
:::
