---
title: Conteggio dei primi
source: content/A5-galois-theory/10-computing-galois-groups/05-cgal-chebotarev.md
source_hash: "e8030d64"
translator: agent
reviewed_by: ""
---

Il teorema di Dedekind dice quali tipi di ciclo possono comparire come schemi. Il teorema successivo, il **teorema di densità di Chebotarev**, dice con quale frequenza ciascuno di essi compare. La *densità* di un insieme $S$ di primi è il limite, se esiste, della quota dei primi $p \leq X$ che appartengono a $S$, per $X \to \infty$.

::: theorem thm:cgal-chebotarev (Teorema di densità di Chebotarev) {lean="none: Chebotarev's density theorem is not in Mathlib, and its proof is beyond this volume"}
Sia $f \in \mathbb{Z}[x]$ monico e separabile con gruppo $G$ su $\mathbb{Q}$, e sia $C$ una classe di coniugio di $G$. Allora i primi $p \nmid \Delta(f)$ la cui classe di Frobenius è $C$ hanno densità $\lvert C\rvert / \lvert G\rvert$.
:::

Non diamo la dimostrazione del teorema. Usa l'analisi complessa, attraverso le funzioni zeta e le funzioni $L$ dei campi di numeri, e va oltre questo volume. Le note del capitolo danno le fonti.

Uno schema vede solo il tipo di ciclo della classe di Frobenius, e un tipo di ciclo può contenere diverse classi di $G$. Sommando su queste classi si ottiene una forma più debole, che segue già dal teorema che Frobenius dimostrò nel 1896 [@frobenius1896].

::: corollary cor:cgal-frobenius-density (La densità di uno schema) {lean="none: the statement rests on Chebotarev's density theorem, which is not in Mathlib"}
Nel contesto del @thm:cgal-chebotarev, sia $\lambda$ un tipo di ciclo. I primi $p \nmid \Delta(f)$ con schema $\lambda$ hanno densità pari alla quota degli elementi di $G$ con tipo di ciclo $\lambda$. In particolare, ogni tipo di ciclo che compare in $G$ compare come schema per infiniti primi, e $f$ si spezza in fattori lineari modulo un insieme di primi di densità $1/\lvert G\rvert$.
:::

::: proof
I primi con schema $\lambda$ sono i primi la cui classe di Frobenius è una delle classi $C$ di $G$ formate da elementi di tipo $\lambda$, per il @thm:cgal-dedekind. La loro densità è la somma delle quote $\lvert C\rvert / \lvert G\rvert$. Un insieme di densità positiva è infinito. Lo schema $1, 1, \dots, 1$ appartiene solo all'identità.
:::

## Il polinomio di terzo grado x³ − 2

Per $x^3 - 2$ il gruppo è $S_3$, con un elemento identità, tre trasposizioni e due 3-cicli. Quindi il corollario prevede gli schemi $1\,1\,1$, $1\,2$ e $3$ con le densità $1/6$, $1/2$ e $1/3$. I primi 2 e 3 dividono $\Delta = -108$, e tra i 9998 primi successivi i conteggi sono 1634, 5010 e 3354. La @fig:cgal-chebotarev segue le tre quote man mano che si aggiungono altri primi.

::: figure fig:cgal-chebotarev {fig=a5-cgal-chebotarev width=0.95}
Le quote dei tre schemi di $x^3 - 2$ tra i primi $n$ esclusi 2 e 3, per $n$ fino a 9998 su scala logaritmica. Le linee tratteggiate sono le densità $1/6$, $1/2$ e $1/3$ del @cor:cgal-frobenius-density.
:::

In questo caso il teorema si può in parte verificare a mano. Se $p \equiv 2 \pmod 3$, allora 3 non divide $p - 1$, quindi $a \mapsto a^3$ è una biiezione di $\mathbb{F}_p^\times$. Allora 2 ha esattamente una radice cubica, e lo schema è $1\,2$. Questi primi hanno densità $1/2$, per il teorema di Dirichlet sui primi in progressioni aritmetiche. Se $p \equiv 1 \pmod 3$, le radici cubiche di 2 in $\mathbb{F}_p$ sono 3 oppure 0. Il teorema assegna a questi due casi le densità $1/6$ e $1/3$, poiché $S_3$ ha un elemento identità e due 3-cicli. Il primo 31 ha tre radici, mentre 7 e 13 non ne hanno nessuna.

## Il polinomio di quinto grado x⁵ − 4x + 2

L'@ex:cgal-quintic-s5 ha mostrato che $x^5 - 4x + 2$ ha gruppo $S_5$. I tipi di ciclo di $S_5$ hanno le dimensioni di classe della @prop:alt-class-size. Solo $p = 2$ e $p = 13259$ dividono $\Delta$, quindi si contano 9998 dei primi 10000.

| schema | $1^5$ | $1^3\,2$ | $1\,2^2$ | $1^2\,3$ | $2\,3$ | $1\,4$ | $5$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| elementi di $S_5$ | 1 | 10 | 15 | 20 | 20 | 30 | 24 |
| previsto, $9998 \cdot k / 120$ | 83 | 833 | 1250 | 1666 | 1666 | 2500 | 2000 |
| contato | 69 | 820 | 1261 | 1667 | 1692 | 2555 | 1934 |

La figura iniziale del capitolo (@fig:cgal-opening) mostra lo stesso confronto per i primi 200 numeri primi. L'accordo è meno preciso, ma l'ordine delle sette quote è già corretto.

I conteggi suggeriscono una congettura su $G$ quando non si ha una dimostrazione a portata di mano. Gli schemi dei tipi dispari, $1^3\,2$, $2\,3$ e $1\,4$, occupano $5067$ dei $9998$ primi, quasi la metà. Per un gruppo contenuto in $A_5$ non potrebbero mai comparire. In grado 4 i cinque gruppi transitivi hanno quote diverse di tipi di ciclo, quindi conteggi lunghi indicano uno di essi. La funzione `Shares` del pacchetto restituisce le quote, e l'@exr:cgal-guess-from-shares confronta le congetture con la funzione `Group`.

Una congettura non è una dimostrazione. Gruppi diversi di grado maggiore possono avere le stesse quote per ogni tipo di ciclo. Per esempio, esistono due gruppi di ordine 27 in cui ogni elemento diverso da $e$ ha ordine 3. Se agiscono su sé stessi per moltiplicazione a sinistra, sono entrambi gruppi transitivi di grado 27 con le stesse quote. Ma il teorema di Dedekind trasforma ogni schema osservato in una dimostrazione che $G$ contiene quel tipo. Con abbastanza tipi, un lemma come quello dell'@ex:cgal-quintic-s5 dimostra che $G$ è tutto $S_n$.

## Il teorema di Dirichlet come caso particolare

Prendiamo $f = \Phi_n$, con gruppo $(\mathbb{Z}/n\mathbb{Z})^\times$ (@thm:cycl-galois-group). Questo gruppo è abeliano, quindi ogni classe ha un solo elemento. Un'analisi più attenta della dimostrazione del @thm:cgal-dedekind, con le radici di $\bar\Phi_n$ numerate come le riduzioni delle potenze di $\zeta$, mostra che la classe di Frobenius di un primo $q \nmid n$ è l'automorfismo $\zeta \mapsto \zeta^q$. Corrisponde alla classe di $q$ modulo $n$. Quindi il teorema di Chebotarev assegna a ogni classe di resti $a$ coprima con $n$ la densità $1/\varphi(n)$ tra i primi. È il teorema di Dirichlet sui primi in progressioni aritmetiche, nella forma forte. La @prop:cycl-primes-1-mod-n dimostra il caso $a = 1$ senza la densità.

::: check chk:cgal-chebotarev
1. Qual è la densità dei primi $p$ modulo i quali $x^4 + 1$ si spezza in fattori lineari? Quali sono questi primi?
2. Per un polinomio irriducibile di terzo grado con gruppo $A_3$, quali schemi compaiono, e con quali densità?
3. Tra gli schemi di un polinomio irriducibile $f$ di quarto grado su 1000 primi ci sono $1\,3$ e $4$. Che cosa può essere $G$?
:::
