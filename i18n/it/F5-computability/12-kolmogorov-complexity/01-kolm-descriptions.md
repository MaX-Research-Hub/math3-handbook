---
title: Descrizioni brevi
source: content/F5-computability/12-kolmogorov-complexity/01-kolm-descriptions.md
source_hash: "0163c297"
translator: agent
reviewed_by: ""
---

Un programma che stampa una stringa ne è una descrizione. Questa sezione fissa le stringhe, le macchine e la lunghezza di una descrizione minima, e mostra che la scelta della macchina conta solo a meno di una costante.

## Stringhe e macchine

Una stringa è una parola finita su $\{ 0, 1 \}$, e $|x|$ è la sua lunghezza. Elenchiamo le stringhe per lunghezza e poi secondo l'ordine dei numeri binari: $\varepsilon, 0, 1, 00, 01, \dots$. La stringa numero $n$ è $\mathrm{str}(n)$, le cifre binarie di $n + 1$ senza l'$1$ iniziale. Quindi $\mathrm{str}(4) = 01$, poiché $5$ è $101$ in binario. L'inversa è $\mathrm{num}(x)$, il numero binario $1x$ meno $1$. Ci sono $2^k$ stringhe di lunghezza $k$, e $|\mathrm{str}(n)| = \lfloor \log_2(n + 1) \rfloor$.

Un programma letto da un nastro deve sapere dove terminano le sue parti. Per una stringa $s$ sia $\hat{s} = 1^{|s|} \, 0 \, s$, di lunghezza $2|s| + 1$. Un lettore conta gli $1$ fino al primo $0$ e poi legge tanti bit. Quindi nessun $\hat{s}$ è prefisso proprio di un altro $\hat{t}$, e $\hat{s} \, p$ si scompone in $s$ e $p$ in un solo modo. Per un numero $e$ scriviamo $\hat{e}$ per il codice di $\mathrm{str}(e)$.

::: definition def:kolm-complexity (Macchina, complessità)
Una *macchina* è una funzione calcolabile parziale $M$ da stringhe a stringhe, cioè $M(p) = \mathrm{str}(f(\mathrm{num}(p)))$ per una funzione calcolabile $f \colon \mathbb{N} \rightharpoonup \mathbb{N}$. Quando $M(p) = x$, la stringa $p$ è una *$M$-descrizione* di $x$. La complessità di $x$ rispetto a $M$ è
$$ C_M(x) = \min \{ |p| : M(p) = x \}, $$
oppure $\infty$ quando $x$ non ha una $M$-descrizione. Sia $M_e(p) = \mathrm{str}(\varphi_e(\mathrm{num}(p)))$, e sia $U(\hat{e} \, p) = M_e(p)$, con $U$ non definita sulle stringhe non di questa forma. La **complessità di Kolmogorov** di $x$ è $C(x) = C_U(x)$.
:::

::: lean def:kolm-complexity
:::

Ogni macchina è $M_e$ per un certo $e$, quindi $U$ esegue ogni macchina. $U$ è una macchina, perché la funzione universale è calcolabile (@thm:halt-universal): sull'ingresso $q$, legge $\hat{e}$ dall'inizio di $q$, poi esegue il programma $e$ sul resto. Ogni stringa ha una $U$-descrizione, quindi $C(x)$ è un numero.

## Un piccolo linguaggio di descrizione

La macchina $D$ ha due tipi di programmi. Il programma $1u$ stampa $u$. Il programma $0 \, \hat{s} \, u$ stampa $u$ ripetuto $\mathrm{num}(s)$ volte. Gli altri programmi non hanno uscita. In Go, `RunD` è la macchina, e `DescribeD` trova una $D$-descrizione minima: il letterale $1x$, oppure $u$ ripetuto, per ogni blocco $u$ con $x = u^k$.

::: algorithm alg:kolm-upper (Limiti superiori per $C$)
Ingresso: una stringa $x$ di lunghezza $n$.

1. Sia $p = 1x$.
2. Per ogni divisore $d$ di $n$ con $x = u^{n/d}$ per i primi $d$ bit $u$ di $x$: se $q = 0 \, \widehat{n/d} \, u$ è più corta di $p$, poni $p \leftarrow q$.
3. Restituisci $p$, una $D$-descrizione minima di $x$. Un secondo limite è $8$ volte il numero di byte che `compress/flate` produce da $x$ (@sec:kolm-uses).
:::

Per lo schema $(01)^{32}$ della @fig:kolm-opening il conteggio è $k = 32$, $\mathrm{str}(32) = 00001$ e $\widehat{32} = 11111000001$, quindi il programma $0 \, \widehat{32} \, 01$ ha $1 + 11 + 2 = 14$ bit. Le cifre di $\pi$ e i risultati dei lanci non sono della forma $u^k$ con $k \ge 2$, quindi le loro $D$-descrizioni minime sono i letterali, di $65$ bit. $C_D$ è calcolabile tramite l'@alg:kolm-upper, ma vede solo un tipo di schema.

## Il teorema di invarianza

Una macchina migliore trova più schemi. La macchina $U$ vale quanto ogni altra, a meno di una costante.

::: theorem thm:kolm-invariance (Teorema di invarianza)
Per ogni macchina $M$ esiste una costante $c_M$ tale che $C(x) \le C_M(x) + c_M$ per ogni stringa $x$. Se $e$ è un indice di $M$, si può prendere $c_M = |\hat{e}| = 2 \lfloor \log_2(e + 1) \rfloor + 1$.
:::

::: proof
Sia $M = M_e$. Se $M(p) = x$, allora $U(\hat{e} \, p) = M_e(p) = x$, e $|\hat{e} \, p| = |\hat{e}| + |p|$. Prendiamo $p$ di lunghezza $C_M(x)$.
:::

::: lean thm:kolm-invariance
:::

Questo è il **teorema di invarianza**. La costante dipende da $M$ e da $U$, non da $x$. Una macchina $U'$ costruita allo stesso modo a partire da un'altra numerazione soddisfa anch'essa il teorema, quindi $|C_U(x) - C_{U'}(x)| \le c$ per una costante $c$ e per ogni $x$. Gli enunciati su $C$ «a meno di una costante additiva» non dipendono dalla scelta. La @fig:kolm-invariance mostra la dimostrazione.

::: figure fig:kolm-invariance {fig=f5-kolm-invariance width=0.9}
La dimostrazione del teorema di invarianza. Una descrizione $p$ di $x$ per la macchina $M_e$ diventa la descrizione $\hat{e} \, p$ di $x$ per $U$. Il costo è $|\hat{e}|$ bit, lo stesso per ogni $x$.
:::

::: proposition prop:kolm-upper (Limiti superiori)
1. Esiste una costante $c$ con $C(x) \le |x| + c$ per ogni $x$.
2. Per ogni funzione calcolabile totale $f$ da stringhe a stringhe esiste una costante $c_f$ con $C(f(x)) \le C(x) + c_f$ per ogni $x$.
:::

::: proof
1. Applichiamo il @thm:kolm-invariance alla macchina $M(p) = p$, per cui $C_M(x) = |x|$.
2. Sia $M(p) = f(U(p))$. Allora $M$ è una macchina, e una $U$-descrizione $p$ di $x$ è una $M$-descrizione di $f(x)$. Quindi $C_M(f(x)) \le C(x)$, e il @thm:kolm-invariance dà la tesi.
:::

::: lean prop:kolm-upper
:::

Per la parte 1 e il @thm:kolm-invariance per $D$, $C(x) \le \min(|x|, C_D(x)) + c$. Per $x = (01)^k$ questo dà $C(x) \le 2 \log_2(k + 1) + c'$, ben al di sotto di $|x| = 2k$.

::: check chk:kolm-descriptions
1. Calcola $\mathrm{str}(10)$, $\mathrm{num}(110)$ e il codice $\hat{s}$ di $s = 110$.
2. Che cosa stampa $D$ su $0 \, 100 \, 1$ e su $0 \, 10$?
3. Perché il teorema di invarianza non dà $C(x) \le C_M(x)$, senza costante?
:::
