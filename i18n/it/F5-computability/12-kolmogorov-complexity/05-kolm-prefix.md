---
title: Complessità prefissa
source: content/F5-computability/12-kolmogorov-complexity/05-kolm-prefix.md
source_hash: "b26b6e14"
translator: agent
reviewed_by: ""
---

Un programma $p$ di $U$ e la sua estensione $p0$ possono entrambi terminare, quindi i programmi di $U$ non possono essere letti come esiti di lanci di moneta. Le macchine senza prefissi rimediano a questo problema.

## Macchine senza prefissi e la disuguaglianza di Kraft

Un insieme $S$ di stringhe è *senza prefissi* se nessun elemento di $S$ è un prefisso proprio di un altro elemento. I codici $\hat{s}$ della @sec:kolm-descriptions formano un insieme senza prefissi.

::: definition def:kolm-prefix-free (Macchina senza prefissi)
Una **macchina senza prefissi** è una macchina il cui dominio è senza prefissi. Per una tale macchina $M$ sia $K_M(x) = \min \{ |p| : M(p) = x \}$.
:::

::: lean def:kolm-prefix-free
:::

Un insieme senza prefissi diverso da $\{ \varepsilon \}$ è un codice prefisso nel senso di D12, e lì la disuguaglianza di Kraft (@prop:grd-kraft) limita le sue parti finite. Si estende agli insiemi infiniti.

::: proposition prop:kolm-kraft (Disuguaglianza di Kraft) {lean="none: the proof is long and is left to a later pass"}
Se $S$ è un insieme senza prefissi di stringhe, allora $\sum_{p \in S} 2^{-|p|} \le 1$.
:::

::: proof
Sia $F \subseteq S$ finito e $\ell = \max_{p \in F} |p|$. Ciascun $p \in F$ è un prefisso di esattamente $2^{\ell - |p|}$ stringhe di lunghezza $\ell$, e questi insiemi sono disgiunti per $p$ diversi, poiché $F$ è senza prefissi. Ci sono $2^\ell$ stringhe di lunghezza $\ell$, quindi $\sum_{p \in F} 2^{\ell - |p|} \le 2^\ell$. La somma su $S$ è l'estremo superiore delle somme sui suoi sottoinsiemi finiti.
:::

La @fig:kolm-kraft disegna i codici $\hat{e}$ per $e = 0, \dots, 6$ come foglie dell'albero binario. Una foglia di profondità $\ell$ possiede l'intervallo di misura $2^{-\ell}$ sottostante, e le foglie di un insieme senza prefissi possiedono intervalli disgiunti. Tutti i codici $\hat{e}$ insieme hanno misura $\sum_{k \ge 0} 2^k \cdot 2^{-(2k + 1)} = 1$.

::: figure fig:kolm-kraft {fig=f5-kolm-kraft width=0.9}
I codici $\hat{e}$ di $e = 0, \dots, 6$ come foglie dell'albero binario: $0$, $100$, $101$, $11000$, $11001$, $11010$, $11011$. Sotto ogni foglia, il suo intervallo di $[0, 1)$, di misura $2^{-|\hat{e}|}$. Le sette misure hanno somma $7/8$, e i codici di $e \ge 7$ riempiono l'intervallo di $111$.
:::

## La complessità prefissa

Una macchina universale senza prefissi richiede un passo in più, perché un programma $e$ può avere un dominio che non è senza prefissi. Per ogni $e$ sia $M'_e$ la macchina che su $p$ esegue $M_e$ su tutte le stringhe contemporaneamente, con un'esecuzione intrecciata (@alg:halt-dovetail) finché non si vede che $p$ termina. Se nessuna stringa che si è fermata prima di $p$ è un prefisso di $p$ o ha $p$ come prefisso, $M'_e$ stampa $M_e(p)$; altrimenti gira per sempre. Il dominio di $M'_e$ è senza prefissi, e $M'_e = M_e$ quando $M_e$ è senza prefissi. Sia $V(\hat{e} \, p) = M'_e(p)$. Allora $V$ è una macchina senza prefissi, poiché $\hat{e} \, p$ può essere un prefisso di $\hat{e'} \, p'$ solo se $e = e'$ e $p$ è un prefisso di $p'$.

La **complessità prefissa** di $x$ è $K(x) = K_V(x)$. La lettera $K$ designa anche l'insieme di arresto, ma l'argomento $x$ distingue i due casi. La dimostrazione del @thm:kolm-invariance dà $K(x) \le K_M(x) + |\hat{e}|$ per ogni macchina senza prefissi $M = M_e$. Poiché $V$ è una macchina, $C(x) \le K(x) + c$. Per la disuguaglianza di Kraft $\sum_x 2^{-K(x)} \le 1$, mentre $\sum_x 2^{-C(x)}$ diverge, poiché $C(\mathrm{str}(n)) \le \log_2(n + 1) + c$ per la @prop:kolm-upper.

## La probabilità di arresto

::: definition def:kolm-omega (Probabilità di arresto)
Per una macchina senza prefissi $M$, sia $\Omega_M = \sum_{p \in \mathrm{dom}\, M} 2^{-|p|}$. **L'$\Omega$ di Chaitin** è $\Omega = \Omega_V$.
:::

::: lean def:kolm-omega
:::

Dai a $M$ un programma bit per bit, lanciando una moneta equa, e lascia che chieda un nuovo bit solo quando ne ha bisogno. Poiché il dominio è senza prefissi, le esecuzioni che terminano sono eventi disgiunti, e $\Omega_M$ è la probabilità che $M$ termini. Quindi $\Omega_M$ è la *probabilità di arresto* di $M$, e $0 \le \Omega_M \le 1$ per la @prop:kolm-kraft.

Sia $\Omega_{M, s}$ la somma di $2^{-|p|}$ sui $p$ con $|p| < s$ per cui $M$ si ferma entro $s$ passi. Questi numeri razionali sono calcolabili da $s$, non decrescono e il loro limite è $\Omega_M$. Quindi $\Omega_M$ viene approssimato dal basso, come $C$ dall'alto nella @prop:kolm-from-above. Per $H$ l'algoritmo qui sotto ordina le fasi in un altro modo, con le stesse proprietà. Un numero reale $\alpha$ è *calcolabile* se un programma calcola da $n$ un razionale $q_n$ con $|\alpha - q_n| \le 2^{-n}$. Per $\Omega$ le approssimazioni dal basso non arrivano mai con una stima di questo tipo.

::: theorem thm:kolm-omega-halting ($\Omega$ decide l'arresto) {lean="none: the statement uses a universal prefix-free machine, which this library has not stated yet"}
Sia $M$ una macchina senza prefissi con un dominio indecidibile.

1. Se un razionale $r$ soddisfa $\Omega_M - 2^{-n} \le r < \Omega_M$, allora un programma che conosce $r$ decide per ogni $p$ con $|p| \le n$ se $M$ termina su $p$.
2. $\Omega_M$ non è calcolabile. In particolare è irrazionale.
3. Dai primi $n$ bit dell'espansione binaria di $\Omega_M$ un programma decide per ogni $p$ con $|p| \le n$ se $M$ termina su $p$.
:::

::: proof
1. Calcola $\Omega_{M, s}$ per $s = 0, 1, \dots$ finché $\Omega_{M, s} > r$, il che avviene poiché il limite è superiore a $r$. Sia $|p| \le n$. Allora $M$ termina su $p$ esattamente quando $p$ è contato in $\Omega_{M, s}$. Se $M$ terminasse su un $p$ che non è contato, allora $\Omega_M \ge \Omega_{M, s} + 2^{-|p|} > r + 2^{-n} \ge \Omega_M$.
2. Supponiamo che $q_n$ siano come nella definizione di un numero reale calcolabile. Allora $r = q_{n + 2} - 2^{-n - 1}$ è compreso tra $\Omega_M - 2^{-n}$ e $\Omega_M - 2^{-n - 2}$, e la parte 1 con $n = |p|$ decide se $M$ termina su $p$. Quindi il dominio di $M$ sarebbe decidibile. Ogni razionale è calcolabile, quindi $\Omega_M$ è irrazionale.
3. Sia $a$ la frazione binaria $0.\omega_1 \dots \omega_n$ dei primi $n$ bit. Allora $a \le \Omega_M \le a + 2^{-n}$, ed entrambe le disuguaglianze sono strette, poiché $\Omega_M$ è irrazionale. Applichiamo la parte 1 con $r = a$.
:::

Per il teorema s-m-n (@thm:halt-smn) esiste una funzione calcolabile totale $g$ tale che $M_{g(e)}$ esegue $\varphi_e(e)$ sulla stringa vuota e non ha uscita sulle altre stringhe. Allora $M'_{g(e)} = M_{g(e)}$, quindi $V$ termina su $\widehat{g(e)}$ esattamente quando $e \in K$ (@def:halt-halting-set). Quindi il dominio di $V$ è indecidibile (@thm:halt-halting), e il @thm:kolm-omega-halting si applica a $\Omega$. Chaitin dimostrò che $K(\omega_1 \dots \omega_n) \ge n - c$ per una costante $c$ e per ogni $n$ [@chaitin1975]. Martin-Löf definì le successioni casuali mediante test effettivi [@martinlof1966], e Schnorr e Levin dimostrarono che queste sono esattamente le successioni con questa proprietà [@li2019]. Enunciamo questi risultati senza dimostrazione. Levin trovò indipendentemente la complessità prefissa [@levin1974].

## Osservare $\Omega$ crescere

$\Omega$ stesso è fuori portata, ma una piccola macchina senza prefissi mostra le approssimazioni. Sia $H$ la macchina con $H(\hat{e}) = \mathrm{str}(\varphi_e(0))$, che non termina su nessun altro programma. Il suo dominio è l'insieme senza prefissi dei codici $\hat{e}$ con $\varphi_e(0) \downarrow$, che è indecidibile per il @thm:rice-rice. Ciascun codice $\hat{e}$ ha peso $2^{-(2 |\mathrm{str}(e)| + 1)}$. In Go, `RunH` è $H$ e `OmegaStages` calcola le somme seguenti.

::: algorithm alg:kolm-omega (Approssimazioni inferiori di $\Omega_H$)
Ingresso: l'ultima fase $S$.

1. Per ogni $e < S$, esegui $P_e$ con ingresso $0$ per $S$ passi. Se termina dopo $t$ passi, $\hat{e}$ entra nella fase $\max(e + 1, t)$.
2. Per $s = 0, \dots, S$, sia $\Omega_{H, s}$ la somma esatta di $2^{-(2 |\mathrm{str}(e)| + 1)}$ sugli $e$ che sono entrati entro la fase $s$.
:::

Il programma vuoto $P_0$ termina subito, quindi $\Omega_{H, 1} = 1/2$. Poi $\Omega_{H, 4} = 25/32$, $\Omega_{H, 64} = 8017/8192$ e $\Omega_{H, 1024} = 2078365/2097152 \approx 0.991042$. Nella fase $1024$, $153$ dei programmi $e < 1024$ non sono terminati entro $1024$ passi. La @fig:kolm-omega mostra le fasi. Ciascun $\Omega_{H, s}$ è un limite inferiore, ma nessuna fase dice quanto la somma debba ancora salire.

::: figure fig:kolm-omega {fig=f5-kolm-omega width=1.0}
Le approssimazioni inferiori $\Omega_{H, s}$ da `OmegaStages`, per $s = 1, \dots, 1024$ su scala logaritmica. Esse crescono con salti di $2^{-(2 |\mathrm{str}(e)| + 1)}$ man mano che i programmi $P_e$ terminano, e $\Omega_{H, 1024} \approx 0.991042$.
:::

::: check chk:kolm-prefix
1. L'insieme $\{ 0, 10, 110, 111 \}$ è senza prefissi? Calcola la sua somma nella disuguaglianza di Kraft.
2. Perché il dominio di $U$ non è senza prefissi?
3. Nella parte 3 del @thm:kolm-omega-halting, dove si usa che $\Omega_M$ è irrazionale?
:::
