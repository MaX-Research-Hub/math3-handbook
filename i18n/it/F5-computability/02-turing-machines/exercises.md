---
title: Esercizi
source: content/F5-computability/02-turing-machines/exercises.md
source_hash: "2bf7e7b3"
translator: agent
reviewed_by: ""
---

::: exercise exr:turm-succ-trace {level=1}
Esegui la macchina Succ dell'@eq:turm-succ su $111$ e su $1000$. Scrivi ogni esecuzione come una lista di configurazioni $u\,q\,v$ e verifica il numero di passi rispetto alla @prop:turm-binary-successor.
:::

::: exercise exr:turm-erase {level=1}
La macchina Erase ha le righe $q_0, 0 \mapsto \sqcup, \mathrm{R}, q_0$, $q_0, 1 \mapsto \sqcup, \mathrm{R}, q_0$ e $q_0, \sqcup \mapsto \sqcup, \mathrm{R}, h$. Quale funzione $\{ 0, 1 \}^* \to \{ 0, 1 \}^*$ calcola nel senso della @def:turm-computable? Quanti passi servono su una parola di lunghezza $n$?
:::

::: exercise exr:turm-add-proof {level=2}
Dimostra che la macchina Add della @fig:turm-trace, sull'ingresso $1^x \sqcup 1^y$, si ferma dopo $2x + 2y + 4$ passi con $1^{x + y}$ a partire dalla testina e ogni altra cella vuota. Tratta anche il caso $x = y = 0$, dove l'ingresso è un unico simbolo vuoto.
:::

::: exercise exr:turm-shift {level=2}
Scrivi una macchina su $\{ 0, 1 \}$ che sposta la parola $w = a_0 \cdots a_{n - 1}$ di una cella a destra. Deve scrivere un simbolo vuoto nella cella $0$ e $a_j$ nella cella $j + 1$, e fermarsi con la testina sulla cella $1$. Conta i suoi passi. Questo è lo spostamento che l'@alg:turm-from-regm usa per $\mathrm{inc}$.
:::

::: exercise exr:turm-copy-count {level=2}
Dimostra che la macchina Copy della @fig:turm-copy, su una parola $w$ di lunghezza $n$, si ferma dopo $2(n + 1)^2$ passi con $w \sqcup w$ sul nastro e la testina sulla cella $0$. Conta un giro del ciclo, che trasporta un simbolo, e poi la camminata finale.
:::

::: exercise exr:turm-unary-binary {level=2}
1. Scrivi una macchina che trasforma $1^x$ nella parola binaria di $x$, con $0$ per $x = 0$. Un modo: tieni un contatore binario a sinistra dell'ingresso e, per ogni $1$ che cancelli, esegui Succ sul contatore.
2. Scrivi una macchina che trasforma la parola binaria di $x$ di nuovo in $1^x$.
3. Concludi che una funzione parziale su $\mathbb{N}$ è calcolabile da una macchina di Turing in unario esattamente quando è calcolabile da una macchina di Turing in binario.
:::

::: exercise exr:turm-anbn {level=2}
Scrivi una macchina che decide l'insieme $\{ a^n b^n : n \ge 0 \}$ su $\{ a, b \}$, con risposta $1$ o $0$ come per Pal. Dimostra che è corretta e mostra che su $a^n b^n$ il suo numero di passi è dell'ordine di $n^2$. La macchina AnBn del pacchetto richiede $2n^2 + 3n + 2$ passi; verifica questo sulla tua macchina o su quella del pacchetto.
:::

::: exercise exr:turm-bounded-space {level=2}
Sia $M$ una macchina e $w$ una parola di lunghezza $n$. Supponiamo che l'esecuzione di $M$ su $w$ non porti mai la testina fuori dalle celle $-c, \dots, n + c$.

1. Mostra che l'esecuzione o si ferma entro $|Q| \cdot (n + 2c + 1) \cdot |\Gamma|^{n + 2c + 1}$ passi, o non si ferma mai.
2. Deduci che si può decidere se un'esecuzione che resta entro celle date si ferma. Perché ciò non decide l'arresto di ogni esecuzione?
:::

::: exercise exr:turm-regm-input {level=2}
Prendi $d = 2$, con la cifra $0$ per $\sqcup$ e $1$ per $1$, come nel @thm:turm-regm-simulates.

1. Calcola $L$ e $R$ per l'avvio di Add sull'ingresso $2, 1$, la parola $11 \sqcup 1$.
2. Esegui i primi tre passi di Add su $L$ e $R$ secondo l'@eq:turm-move-numbers, e verifica ogni coppia sul nastro della @fig:turm-trace.
:::

::: exercise exr:turm-two-tapes-copy {level=2}
Scrivi una macchina con due nastri che trasforma $w$ in $w \sqcup w$ sul nastro $1$ in $O(n)$ passi, dove $n = |w|$. Limita i passi della sua simulazione su un nastro tramite l'@eq:turm-square-bound e confronta con i $2(n + 1)^2$ passi di Copy.
:::

::: exercise exr:turm-beaver-bounds {level=2}
1. Per ogni $n \ge 1$, scrivi una macchina con $n$ stati che si ferma sul nastro vuoto dopo $n$ passi e lascia $n$ uni. Concludi che $\Sigma(n) \ge n$ e $S(n) \ge n$.
2. Mostra che $S(n + 1) \ge S(n) + 1$.
:::

::: exercise exr:turm-two-symbols-proof {level=3}
Dimostra che ogni funzione parziale calcolabile da una macchina di Turing $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ è calcolata da una macchina con alfabeto del nastro $\{ \sqcup, 1 \}$. Usa il @thm:turm-equivalence e compila un programma a registri come nell'@alg:turm-from-regm, ma mantieni $R_i$ come il blocco $1^{r_i + 1}$, con un unico simbolo vuoto tra due blocchi e senza $\$$ né $\#$.

1. Come fa la macchina a trovare la fine dei registri, e come esegue $\mathrm{inc}$ e $\mathrm{dec}$?
2. Come prepara i blocchi dall'ingresso $1^{x_1} \sqcup \cdots \sqcup 1^{x_k}$, dove alcuni $x_i$ possono essere $0$, così che due simboli vuoti stiano fianco a fianco?
:::

::: exercise exr:turm-simulates-regm-steps {level=3}
Sia $P$ un programma con i registri $R_0, \dots, R_m$ la cui esecuzione su $x_1, \dots, x_k$ si ferma dopo $t$ passi. Mostra che il nastro di $M_P$ nell'@alg:turm-from-regm non contiene mai più di $x_1 + \cdots + x_k + t + m + 2$ simboli diversi dal vuoto, e che i passi di $M_P$ fino all'arresto sono dell'ordine di $(t + 1)(x_1 + \cdots + x_k + t + m + 1)$.
:::

::: exercise exr:turm-minsky {level=3}
Completa la dimostrazione della @prop:turm-two-counters.

1. Scrivi la macro «moltiplica il registro $A$ per $p$» con un registro di lavoro $B$. Scrivi la macro «se $p$ divide $A$, dividi $A$ per $p$ e continua; altrimenti lascia $A$ invariato e vai alla riga $k$». Mantieni il resto nel numero di riga, non in un registro.
2. Trasforma un programma con i registri $R_0, \dots, R_m$ in un programma con due registri, come nello schema, e dimostra per induzione sui passi che mantiene $N = 2^{r_0} 3^{r_1} \cdots p_m^{r_m}$.
3. Scrivi l'avvio, che trasforma $2^x$ in $3^x$, e la fine, che trasforma $N$ in $2^{r_0}$.
:::

::: exercise exr:turm-turing1937 {level=4 source=turing1937}
Leggi le Sezioni da 1 a 3 dell'articolo di Turing [@turing1937].

1. La prima macchina di Turing stampa $0 \sqcup 1 \sqcup 0 \sqcup 1 \cdots$ su un nastro vuoto e non si ferma mai. Scrivi la sua tabella nella forma della @def:turm-machine e disegna le prime righe del suo diagramma spazio-tempo.
2. Turing scrive simboli solo su una cella ogni due, i «quadrati F», e usa le celle tra essi per i contrassegni. Perché? Quale macchina di questo capitolo usa i contrassegni nello stesso modo?
3. Turing chiama una macchina libera da cerchi se stampa infiniti $0$ e $1$, e un numero reale calcolabile se una macchina libera da cerchi ne stampa le cifre binarie. In questo capitolo una macchina calcola un valore fermandosi. Mostra come trasformare una macchina di questo capitolo che calcola la $n$-esima cifra da $1^n$ in una macchina libera da cerchi nel senso di Turing, e viceversa, usando il fatto che Turing non cancella mai una cifra una volta stampata.
:::

::: exercise exr:turm-minsky1961 {level=4 source=minsky1961}
Leggi l'articolo di Minsky sul problema dei tag di Post [@minsky1961].

1. Trova l'enunciato secondo cui due contatori simulano qualsiasi macchina di Turing e confronta la sua codifica con quella della @prop:turm-two-counters.
2. Minsky usa il risultato per mostrare che il problema dei tag è irrisolvibile. Enuncia il problema dei tag e di' cosa deve fare una riduzione dal problema dell'arresto. Il Capitolo 7 definisce tali riduzioni.
:::

::: exercise exr:turm-compute {level=2 compute=true}
Usa il pacchetto Go `examples/F5/tm`, con `go test ./F5/tm` da `examples`, oppure il tuo simulatore.

1. Verifica i conteggi dei passi di Add, enunciati nella @sec:turm-machine, e di Succ, Copy e Pal, enunciati nella @sec:turm-examples, su tutte le parole di lunghezza al massimo $10$.
2. Esegui `Search(n, 50)` per $n = 1, 2, 3$ e verifica i limiti inferiori della @sec:turm-busy-beaver. Esegui i campioni e disegna i loro diagrammi spazio-tempo con `Diagram`.
3. Compila Mult con `FromRegm`, conta gli stati e i passi su alcuni ingressi e confronta con i passi di Mult nel Capitolo 1.
:::

::: exercise exr:turm-lean {level=2 lean=true}
Mathlib definisce i nastri come `Turing.Tape Γ`, le direzioni come `Turing.Dir` e le mosse come `Turing.Tape.move`. Dimostra in Lean che spostarsi a sinistra e poi a destra restituisce lo stesso nastro, con il lemma `Turing.Tape.move_left_right`, e che spostarsi a destra e poi a sinistra fa lo stesso. Confronta `Turing.Tape` con i nastri della @def:turm-configuration: dove si trova la testina e dove il simbolo vuoto?
:::

::: lean exr:turm-lean
:::
