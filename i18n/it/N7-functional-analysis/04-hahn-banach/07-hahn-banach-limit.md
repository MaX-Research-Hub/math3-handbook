---
title: Limiti di Banach
source: content/N7-functional-analysis/04-hahn-banach/07-hahn-banach-limit.md
source_hash: "3e302729"
translator: agent
reviewed_by: ""
---

La Sezione 4.1 chiedeva un'estensione del limite da $c$ a $\ell^\infty$ con norma $1$. Il @thm:hahn-norming ce ne dà subito una. Banach chiese di più: un funzionale che assegni un limite a ogni successione limitata e che conservi le proprietà del limite che hanno senso per tutte le successioni limitate [@banach1932].

## La definizione

Sia $S^*$ lo shift a sinistra su $\ell^\infty$, quindi $S^* (x_1, x_2, \ldots) = (x_2, x_3, \ldots)$, come nel Capitolo 3. Scrivi $x \ge 0$ quando $x_k \ge 0$ per ogni $k$, e sia $\mathbf{1} = (1, 1, \ldots)$.

::: definition def:hahn-banach-limit (Limite di Banach)
Un **limite di Banach** è un funzionale lineare $L$ su $\ell^\infty$ con queste tre proprietà:

1. $L(S^* x) = L(x)$ per ogni $x \in \ell^\infty$;
2. $L(x) \ge 0$ per ogni $x \ge 0$;
3. $L(\mathbf{1}) = 1$.
:::

::: lean def:hahn-banach-limit
:::

Il limite ordinario ha le tre proprietà su $c$. La proprietà 1 dice che il primo termine non conta. La proprietà 2 dà $L(x) \le L(y)$ quando $x_k \le y_k$ per ogni $k$.

## Esistenza

::: theorem thm:hahn-banach-limit-exists (Esistono limiti di Banach)
Esiste un limite di Banach. Ogni limite di Banach $L$ soddisfa
$$ \liminf_k x_k \le L(x) \le \limsup_k x_k \qquad \text{per ogni } x \in \ell^\infty . $$
Quindi $L(x) = \lim_k x_k$ per ogni $x \in c$, $L$ è limitato e $\lVert L \rVert = 1$.
:::

::: proof
Per $x \in \ell^\infty$ sia $A_n x = (x_1 + \dots + x_n)/n$ la media dei primi $n$ termini, e sia
$$ p(x) = \limsup_n A_n x . $$
Ogni $|A_n x| \le \lVert x \rVert_\infty$, quindi $p(x)$ è un numero reale. Ogni $A_n$ è lineare, quindi $p$ è sublineare, per le osservazioni dopo la @def:hahn-sublinear. Applica il @thm:hahn-dominated con $M = \{0\}$ e $f = 0$. Il teorema dà un $L$ lineare su $\ell^\infty$ con $L \le p$, e quindi $-p(-x) \le L(x) \le p(x)$.

Verifichiamo le tre proprietà. Per ogni $x$,
$$ A_n (S^* x - x) = \frac{(x_2 + \dots + x_{n+1}) - (x_1 + \dots + x_n)}{n} = \frac{x_{n+1} - x_1}{n} , $$
che tende a $0$. Quindi $p(S^* x - x) = 0$ e $p(x - S^* x) = 0$, e le due disuguaglianze danno $L(S^* x - x) = 0$. Se $x \ge 0$, allora $A_n(-x) \le 0$, quindi $L(-x) \le p(-x) \le 0$ e $L(x) \ge 0$. Infine $A_n \mathbf{1} = 1$ per ogni $n$, quindi $p(\mathbf{1}) = 1 = -p(-\mathbf{1})$ e $L(\mathbf{1}) = 1$.

Ora sia $L$ un qualsiasi limite di Banach, sia $x \in \ell^\infty$ e sia $s > \limsup_k x_k$. Allora $x_k \le s$ per ogni $k > N$, per un $N$. La successione $(S^*)^N x$ ha per termini $x_{N+1}, x_{N+2}, \ldots$, quindi $s \mathbf{1} - (S^*)^N x \ge 0$. Per le proprietà 1, 2 e 3, $L(x) = L((S^*)^N x) \le s$. Dunque $L(x) \le \limsup_k x_k$. La stessa maggiorazione applicata a $-x$ dà $L(x) \ge \liminf_k x_k$. Per $x \in c$ le due maggiorazioni coincidono con $\lim_k x_k$. Danno anche $|L(x)| \le \lVert x \rVert_\infty$ e $L(\mathbf{1}) = 1$, quindi $\lVert L \rVert = 1$.
:::

::: lean thm:hahn-banach-limit-exists
:::

Il limite di Banach della dimostrazione soddisfa la stima più forte $\liminf_n A_n x \le L(x) \le \limsup_n A_n x$, poiché $L \le p$. Quindi assegna il valore medio $\lim_n A_n x$ a ogni successione le cui medie convergono. Per esempio, le medie di $x = (1, 0, 1, 0, \ldots)$ tendono a $\frac12$, come mostra la @fig:hahn-banach-limit, quindi $L(x) = \frac12$. Infatti ogni limite di Banach ha valore $\frac12$ in questo $x$ (@exr:hahn-banach-limit-alternating).

::: figure fig:hahn-banach-limit {fig=n7-hahn-banach-limit width=0.95}
A sinistra: la successione $x = (1, 0, 1, 0, \ldots)$, per $k \le 20$. A destra: la media $A_n x$ dei primi $n$ termini, per $n \le 40$. È $\frac12$ per $n$ pari e $(n + 1)/(2n)$ per $n$ dispari, quindi tende a $\frac12$.
:::

Tutti i limiti di Banach danno lo stesso valore a una successione le cui medie su finestre lunghe sono uniformemente vicine a un numero. L'esempio seguente lo mostra.

::: example ex:hahn-squares (I quadrati)
Sia $x_k = 1$ se $k$ è un quadrato e $x_k = 0$ altrimenti. Fissa $n$, e sia $y_k = (x_k + x_{k+1} + \dots + x_{k+n-1})/n$ la media sulla finestra di $n$ termini che inizia in $k$. Allora $y = \frac1n \sum_{j < n} (S^*)^j x$, quindi ogni limite di Banach ha $L(y) = L(x)$. Le radici quadrate dei quadrati nella finestra appartengono a $[\sqrt{k}, \sqrt{k + n - 1}]$, un intervallo di lunghezza minore di $\sqrt{n}$. Quindi la finestra contiene al più $1 + \sqrt{n}$ quadrati, e $0 \le y_k \le (1 + \sqrt{n})/n$. Per il @thm:hahn-banach-limit-exists, $0 \le L(x) = L(y) \le (1 + \sqrt{n})/n$. Fai tendere $n$ a $\infty$ e ottieni $L(x) = 0$ per ogni limite di Banach $L$.
:::

## Il duale di $\ell^\infty$

Il Capitolo 3 ha trovato che il duale di $\ell^\infty$ contiene $\ell^1$ tramite $b \mapsto \varphi_b$, e prometteva che il duale è più grande.

::: corollary cor:hahn-ellinfty-dual (Il duale di $\ell^\infty$ è più grande di $\ell^1$)
Nessun limite di Banach è della forma $\varphi_b(x) = \sum_k b_k x_k$ con $b \in \ell^1$. Quindi l'applicazione $b \mapsto \varphi_b$ da $\ell^1$ in $(\ell^\infty)^*$ non è suriettiva.
:::

::: proof
Sia $L$ un limite di Banach. Ogni $e_k$ appartiene a $c$ con limite $0$, quindi $L(e_k) = 0$ per il @thm:hahn-banach-limit-exists. Se $L = \varphi_b$, allora $b_k = \varphi_b(e_k) = 0$ per ogni $k$, quindi $L = 0$. Questo è falso, poiché $L(\mathbf{1}) = 1$.
:::

::: lean cor:hahn-ellinfty-dual
:::

La stessa dimostrazione si applica a ogni estensione del limite da $c$ a $\ell^\infty$, come nella Sezione 4.1. Non c'è una formula per un limite di Banach, e la nostra dimostrazione usa il lemma di Zorn, poiché $\ell^\infty$ non è separabile.

## Una densità finitamente additiva

Un limite di Banach assegna una dimensione a ogni sottoinsieme degli interi positivi. Per $A \subseteq \{1, 2, 3, \ldots\}$ sia $1_A$ la successione con $1$ negli elementi di $A$ e $0$ altrove, e sia $\mu(A) = L(1_A)$. Allora:

- $0 \le \mu(A) \le 1$, e $\mu$ dell'insieme di tutti gli interi positivi è $1$;
- $\mu(A \cup B) = \mu(A) + \mu(B)$ per $A$ e $B$ disgiunti, poiché $1_{A \cup B} = 1_A + 1_B$;
- $\mu(A + 1) = \mu(A)$, poiché $S^* 1_{A + 1} = 1_A$, dove $A + 1 = \{ a + 1 : a \in A \}$;
- $\mu(A) = 0$ per ogni $A$ finito, poiché allora $1_A \in c_0$;
- $\mu$ dell'insieme dei quadrati è $0$, per l'@ex:hahn-squares.

Per il limite di Banach della dimostrazione del @thm:hahn-banach-limit-exists, $\mu(A)$ è la densità naturale $\lim_n |A \cap \{1, \dots, n\}|/n$ quando questo limite esiste. Ma $\mu$ non è una misura nel senso di N6. Gli interi positivi sono l'unione, numerabile, degli insiemi $\{ k \}$, ciascuno con $\mu(\{ k \}) = 0$, mentre $\mu$ dell'unione è $1$. Quindi $\mu$ è additiva per unioni finite, ma non per unioni numerabili.

::: check chk:hahn-banach-limit
1. Sia $x_k = 1$ se $k$ è una potenza di $2$ e $x_k = 0$ altrimenti. Dimostra che $L(x) = 0$ per ogni limite di Banach $L$.
2. L'applicazione $x \mapsto \limsup_k x_k$ è lineare su $\ell^\infty$? Usa la successione dell'@ex:hahn-squares per decidere.
3. Sia $L$ un limite di Banach e $x \in \ell^\infty$. Dimostra che $L(x) = L(y)$ quando $x_k = y_k$ per ogni $k \ge 100$.
:::
