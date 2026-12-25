---
title: Il programma universale
source: content/F5-computability/06-halting-problem/02-halt-universal.md
source_hash: "17eede60"
translator: agent
reviewed_by: ""
---

Un computer esegue programmi che legge dalla sua memoria, come dati. Turing lo vide nel 1936 [@turing1937]: una macchina può svolgere il lavoro di ogni macchina, se le si dà la tabella di quella macchina. Questa sezione costruisce un tale programma per le macchine a registri, prima dalla forma normale del Capitolo 4 e poi come interprete.

::: definition def:halt-universal (Funzione universale, programma universale)
Per $k \ge 1$ la **funzione universale** di $k$ argomenti è la funzione parziale
$$ \Phi_k(e, x_1, \dots, x_k) \simeq \varphi^{(k)}_e(x_1, \dots, x_k). $$
Un programma che calcola $\Phi_k$ è un *programma universale*. Scriviamo $\Phi$ per $\Phi_1$.
:::

::: lean def:halt-universal
:::

::: theorem thm:halt-universal (La funzione universale è calcolabile)
Per ogni $k \ge 1$ la funzione universale $\Phi_k$ è calcolabile. Esiste quindi un unico programma $U_k$ che, dati $e$ e $x \in \mathbb{N}^k$, si ferma esattamente quando $P_e$ si ferma su $x$, e allora con la stessa uscita.
:::

::: proof
Per il @thm:murec-normal-form, $\Phi_k(e, x) \simeq U(\mu s \, [\, T_k(e, x, s) \,])$, con $T_k$ e $U$ ricorsive primitive; questa funzione di uscita $U$ non è il programma $U_k$. Il membro di destra è costruito per composizione e una minimizzazione a partire da funzioni ricorsive primitive di $(e, x)$, quindi è una funzione ricorsiva parziale di $k + 1$ argomenti (@def:murec-partial-recursive). Per il @thm:murec-recursive-computable essa è calcolabile.
:::

::: lean thm:halt-universal
:::

Un programma universale può anche eseguire un'istruzione dopo l'altra, come fa un computer.

## Un interprete

I registri $R_0, R_1, \dots$ di $P_e$ contengono un numero finito di numeri diversi da $0$, quindi l'interprete li tiene tutti in un unico numero,
$$ G = 2^{R_0} \, 3^{R_1} \, 5^{R_2} \cdots = \prod_{r \ge 0} p_{r + 1}^{R_r}, $$ {#eq:halt-registers}
con i primi contati da $p_1 = 2$ come nell'@exr:rgm-nth-prime, una posizione dopo rispetto al Capitolo 3. Per la scomposizione unica, $G$ determina i registri. L'istruzione $\mathrm{inc}(r)$ moltiplica $G$ per $p_{r + 1}$, e $R_r > 0$ esattamente quando $p_{r + 1}$ divide $G$, nel qual caso $\mathrm{dec}(r, j)$ divide $G$ per $p_{r + 1}$.

::: algorithm alg:halt-universal (Il programma universale)
1. ingressi: $e$ e $x_1, \dots, x_k$; $G \leftarrow p_2^{x_1} \cdots p_{k + 1}^{x_k}$; $\ell \leftarrow 1$
2. lettura: $c \leftarrow \operatorname{entry}(e, \ell)$; se $c = 0$, restituisci l'esponente di $2$ in $G$
3. se $c$ è dispari: $r \leftarrow (c - 1)/2$; $G \leftarrow G \cdot p_{r + 1}$; $\ell \leftarrow \ell + 1$; vai al punto 2
4. altrimenti $(r, j) \leftarrow (\pi_1(\tfrac{c - 2}{2}), \pi_2(\tfrac{c - 2}{2}))$; se $p_{r + 1}$ divide $G$, allora $G \leftarrow G / p_{r + 1}$ e $\ell \leftarrow \ell + 1$, altrimenti $\ell \leftarrow j$; vai al punto 2
:::

Il passo 2 usa che $\operatorname{entry}(e, \ell) = 0$ quando $\ell = 0$ oppure $\ell$ è maggiore della lunghezza di $e$ (@thm:rgm-sequence-coding). Quindi un solo test copre i tre modi in cui un'esecuzione si ferma: a un $\mathrm{halt}$, il cui numero è $0$, e a un numero di istruzione inferiore a $1$ o oltre la fine. La @fig:halt-universal disegna il ciclo. Ogni giro del ciclo esegue un passo di $P_e$, quindi l'interprete fa un giro per ogni passo dell'esecuzione, e un giro in più in cui legge $0$.

::: figure fig:halt-universal {fig=f5-halt-universal width=1.0}
Il programma universale come ciclo. Il ciclo legge il numero $c$ dell'istruzione $\ell$ da $e$, decodifica l'istruzione e modifica $G$ e $\ell$ come l'istruzione modificherebbe i registri e il numero di istruzione. La lettura di $0$ termina il ciclo, e l'uscita $R_0$ si legge come l'esponente di $2$ in $G$.
:::

::: proof (del @thm:halt-universal, tramite l'interprete)
Ogni riga dell'@alg:halt-universal è una macro del Capitolo 1. I programmi della @sec:rgm-coding e della @sec:rgm-computable calcolano $\operatorname{entry}$, $\pi_1$, $\pi_2$, prodotti e quozienti, e l'@exr:rgm-nth-prime calcola l'$n$-esimo primo. Ogni test è una chiamata di Rem seguita da un $\mathrm{dec}$. Per la @prop:rgm-macro il programma con macro si espande in un programma a registri semplice. Per induzione su $t$, dopo il giro $t$ la coppia $(\ell, G)$ è il numero di istruzione e il codice @eq:halt-registers della configurazione $c_t$ dell'esecuzione di $P_e$ su $x$. Quindi il ciclo termina esattamente quando l'esecuzione si ferma, con $R_0 = \varphi^{(k)}_e(x)$ come esponente di $2$.
:::

La funzione Go `UniversalTrace` esegue l'@alg:halt-universal su interi grandi, e la @fig:halt-universal-trace la esegue su Add con ingressi $1, 1$. I test del pacchetto la confrontano con esecuzioni dirette di $P_e$ per ogni $e < 3000$ e $x \le 3$. La funzione `UniversalMacro` scrive l'interprete come programma con macro, la cui espansione $U_1$ ha $1234$ istruzioni e $137$ registri. È lento: su $P_{24}$, che calcola il segno di $x$ in al massimo $2$ passi, $U_1$ richiede $6460$ passi per $x = 3$.

::: figure fig:halt-universal-trace {fig=f5-halt-universal-trace width=1.0}
L'interprete che esegue Add su $1, 1$. Ogni riga è un giro: il numero di istruzione $\ell$, il numero $c$ letto in $e$, l'istruzione che esso codifica, e $G$ prima dell'istruzione, con i registri $R_0, R_1, R_2$ che $G$ codifica. L'esecuzione di Add richiede $8$ passi; il nono giro legge $c = 0$ e restituisce $2$, l'esponente di $2$ in $G = 4$.
:::

## Una macchina di Turing universale

Una **macchina di Turing universale** è una macchina di Turing che calcola la funzione universale: sull'ingresso $1^e \sqcup 1^x$ si ferma esattamente quando $\varphi_e(x) \downarrow$, e allora con uscita $\varphi_e(x)$. Per il @thm:turm-equivalence, $U_1$ ne fornisce una. Turing costruì la sua macchina universale direttamente, con la tabella da eseguire scritta sul nastro [@turing1937].

Mathlib enuncia il @thm:halt-universal come `Nat.Partrec.Code.eval_part : Partrec₂ Nat.Partrec.Code.eval`: la valutazione dei codici, una funzione del codice e dell'ingresso, è essa stessa ricorsiva parziale.

::: check chk:halt-universal
1. Quanto vale $G$ per i registri $R_0 = 2$, $R_1 = 0$, $R_2 = 1$? Quali registri codifica $G = 90$?
2. L'interprete legge $c = 24$. Quale istruzione è, e cosa fa l'interprete quando $G = 10$?
3. Quanti giri fa l'interprete su un programma che esegue $t$ passi e si ferma?
:::
