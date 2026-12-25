---
title: Applicazioni
source: content/F5-computability/12-kolmogorov-complexity/06-kolm-uses.md
source_hash: "49fcee69"
translator: agent
reviewed_by: ""
---

Una dimostrazione può scegliere una stringa incomprimibile e mostrare che un oggetto costruito a partire da essa ne fornirebbe una descrizione breve. Questo è il *metodo dell'incomprimibilità* [@li2019].

## Infiniti primi

::: proposition prop:kolm-primes (Infiniti primi)
Esistono infiniti numeri primi.
:::

::: proof
Supponiamo che $p_1, \dots, p_k$ siano tutti i primi. Ogni $n \ge 1$ è della forma $p_1^{e_1} \cdots p_k^{e_k}$ con $e_i \le \log_2 n$, poiché $p_i \ge 2$. Sia $M$ la macchina che conosce $k$ e i $p_i$, legge $\hat{e}_1 \cdots \hat{e}_k$ e stampa $\mathrm{str}(p_1^{e_1} \cdots p_k^{e_k})$. Ciascun $\hat{e}_i$ ha lunghezza al massimo $2 \log_2(\log_2 n + 1) + 1$. Ora sia $x$ incomprimibile di lunghezza $m \ge 1$ e sia $n = \mathrm{num}(x)$, quindi $1 \le n < 2^{m + 1}$. Per il @thm:kolm-invariance, $m \le C(x) \le k(2 \log_2(m + 2) + 1) + c_M$, il che è falso per $m$ abbastanza grande.
:::

::: lean prop:kolm-primes
:::

## Palindromi su un nastro

La macchina Pal del Capitolo 2 compie $\frac{(n + 1)(n + 2)}{2} + 1$ passi su un palindromo di lunghezza $n$ (@prop:turm-palindromes). Una macchina con due nastri ha bisogno soltanto di $O(n)$ passi. Hennie dimostrò che un singolo nastro richiede dell'ordine di $n^2$ passi [@hennie1965], e seguiamo la dimostrazione di [@li2019], che usa una stringa incomprimibile.

Numera le celle con gli interi, con l'ingresso nelle celle $0, \dots, m - 1$. Il confine $b$ si trova tra le celle $b - 1$ e $b$. La *sequenza di attraversamento* di un'esecuzione al confine $b$ è l'elenco degli stati in cui entra la macchina man mano che la sua testina attraversa $b$, in ordine. Ogni passo sposta la testina, quindi ogni passo attraversa un confine, e il numero di passi è la somma delle lunghezze di tutte le sequenze di attraversamento. `Crossings` le calcola.

Supponiamo che due esecuzioni abbiano la stessa sequenza di attraversamento in $b$. Sulla parte sinistra del primo ingresso seguita dalla parte destra del secondo, la macchina si comporta come nella prima esecuzione a sinistra di $b$ e come nella seconda a destra di $b$. Questo è il passo di *taglio e incollo*.

::: theorem thm:kolm-palindromes (I palindromi richiedono tempo quadratico su un nastro) {lean="none: the proof uses crossing sequences of one tape machines, and it is long"}
Sia $M$ una macchina di Turing a un nastro (@def:turm-machine) con insieme degli stati $Q$ che, come Pal, si ferma su ogni parola su $\{ 0, 1 \}$ con $1$ sotto la testina se è un palindromo e $0$ altrimenti. Sia $k \ge 1$ con $2^k \ge |Q|$. Esiste una costante $c$ tale che per ogni $n \ge 1$ qualche palindromo di lunghezza $4n$ richiede a $M$ almeno
$$ \frac{(2n + 1) \bigl( n - 2 \log_2(n + 1) - 2 \log_2(3n + 1) - c \bigr)}{k} $$
passi.
:::

::: proof
Per una stringa $x$ di lunghezza $n$ sia $w_x = x \, 0^{2n} \, x^R$, dove $x^R$ è $x$ invertita, e sia $S_b(x)$ la sequenza di attraversamento di $M$ su $w_x$ in $b$. Se $n \le b \le 3n$ e $y \ne x$, allora $S_b(y) \ne S_b(x)$. Altrimenti il taglio e incollo in $b$ darebbe un'esecuzione su $x \, 0^{2n} \, y^R$ che termina come una delle due esecuzioni, con $1$ sotto la testina. Ma questa parola non è un palindromo.

Quindi $x$ è l'unica stringa di lunghezza $n$ con $S_b(x) = S$, per $S = S_b(x)$. Una macchina $M_1$ che conosce $M$ può leggere $\hat{n}$, $\hat{b}$ e i codici a $k$ bit degli stati di $S$. Esegue $M$ su $w_y$ per ogni $y$ di lunghezza $n$ e stampa il $y$ con $S_b(y) = S$. Con $c_1$ la costante del @thm:kolm-invariance per $M_1$,
$$ C(x) \le 2 \log_2(n + 1) + 2 \log_2(3n + 1) + 2 + k |S_b(x)| + c_1 . $$
Ora prendiamo $x$ incomprimibile, e $b$ in $n, \dots, 3n$ con $S_b(x)$ più corta. L'esecuzione su $w_x$ attraversa ciascuno di questi $2n + 1$ confini almeno $|S_b(x)|$ volte. Con $C(x) \ge n$ e $c = c_1 + 2$ ciò dà il limite.
:::

Il limite è dell'ordine di $n^2$, come il tempo di esecuzione di Pal, quindi Pal è ottimale su un nastro a meno di un fattore costante. La @fig:kolm-crossing mostra le sequenze di attraversamento di Pal su $w_{011}$.

::: figure fig:kolm-crossing {fig=f5-kolm-crossing width=1.0}
A sinistra: l'esecuzione di Pal su $w_{011} = 011000000110$, una riga per ciascuno dei suoi $92$ passi, con il percorso della testina. A destra: la lunghezza della sequenza di attraversamento a ciascun confine $0, \dots, 12$, da `Crossings`. Il confine centrale $6$ è attraversato $15$ volte, e la sequenza più corta nella zona da $3$ a $9$ ha $7$ stati.
:::

## Compressione nella pratica

Se un decompressore trasforma i byte $z$ in $x$, allora $C(x) \le 8 |z| + c$, dove $c$ dipende dal decompressore e da $U$. Per stringhe di lunghezza $8192$, `compress/flate` produce $14$ byte per lo schema, e $1034$ byte sia per le cifre di $\pi$ sia per i risultati di testa e croce. Per la maggior parte delle stringhe questo è vicino a $C$, per il @thm:kolm-incompressible. Per $\pi$ è lontano: la macchina $p \mapsto \mathrm{PiBits}(\mathrm{num}(p))$ dà $C \le \log_2(n + 1) + c$ per i primi $n$ bit. Un compressore trova soltanto gli schemi per cui è stato costruito.

Il Capitolo 13 trasforma il problema dell'arresto in una questione su equazioni polinomiali. Il Capitolo 14 misura i calcoli secondo il loro tempo, e il limite per i palindromi mostra lì che un nastro può costare un quadrato. La teoria delle successioni casuali che parte da $K$ e $\Omega$ è l'oggetto di F21.

::: check chk:kolm-uses
1. Nella dimostrazione della @prop:kolm-primes, perché basta che gli esponenti $e_i$ siano corti?
2. Nella dimostrazione del @thm:kolm-palindromes, perché $b$ deve trovarsi tra $n$ e $3n$?
3. Può un compressore dimostrare un limite inferiore su $C(x)$?
:::
