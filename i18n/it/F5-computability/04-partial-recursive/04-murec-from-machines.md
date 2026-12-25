---
title: "Le macchine sono ricorsive"
source: content/F5-computability/04-partial-recursive/04-murec-from-machines.md
source_hash: "7388f879"
translator: agent
reviewed_by: ""
---

Il viceversa del @thm:murec-recursive-computable ha bisogno di un modo di parlare dell'esecuzione di un programma a registri con le funzioni ricorsive. Il modo è quello di F2, dove Gödel numerò le formule e le dimostrazioni: assegna un numero a ogni configurazione e un numero a ogni esecuzione. Allora «$s$ è il numero di un'esecuzione terminante di $P_e$ su $x$» è un predicato ricorsivo primitivo di $e$, $x$ e $s$. Il valore dell'esecuzione è una funzione ricorsiva primitiva di $s$. Una singola ricerca su $s$ trova l'esecuzione.

## Configurazioni come numeri

Sia $e$ il numero di un programma $P_e$ (@prop:rgm-numbering) e $k \ge 1$ il numero degli ingressi. Sia $m(e, k)$ il maggiore fra $k$ e il più grande registro che $P_e$ nomina. Una configurazione $(\ell; r_0, \dots, r_m)$ della @def:rgm-configuration, con $m = m(e, k)$, riceve il codice
$$ \ulcorner (\ell; r_0, \dots, r_m) \urcorner = \operatorname{code}(\ell, r_0, r_1, \dots, r_m) $$ {#eq:murec-config-code}
delle sequenze del Capitolo 1. Quindi $\ell$ è l'elemento $1$ del codice e $r_j$ è l'elemento $j + 2$. La @fig:murec-coding calcola un codice.

::: figure fig:murec-coding {fig=f5-murec-coding width=1.0}
La prima configurazione $(1; 0, 1, 0, 0)$ del programma Add del Capitolo 1 sull'ingresso $1, 0$, e il suo codice. Il codice si costruisce da destra: $\operatorname{code}(0) = 1$, $\operatorname{code}(0, 0) = 1 + \pi(0, 1) = 3$, $\operatorname{code}(1, 0, 0) = 1 + \pi(1, 3) = 14$, $\operatorname{code}(0, 1, 0, 0) = 1 + \pi(0, 14) = 120$ e $\operatorname{code}(1, 0, 1, 0, 0) = 1 + \pi(1, 120) = 7\,502$.
:::

Un passo cambia un elemento o due: il numero $\ell$ dell'istruzione successiva e forse un registro. Cambiare un elemento di una sequenza codificata è una funzione ricorsiva primitiva. Sia $\operatorname{set}(z, i, a)$ il codice della sequenza $z$ con il suo $i$-esimo elemento sostituito da $a$, per $1 \le i \le \operatorname{lh}(z)$.

::: lemma lem:murec-set (Cambiare un elemento) {lean="none: the proof needs the prime power coding of configurations, which this library has not stated yet"}
La funzione $\operatorname{set}$ è ricorsiva primitiva.
:::

::: proof
Il codice $\operatorname{code}(a_1, \dots, a_n) = 1 + \pi(a_1, \operatorname{code}(a_2, \dots, a_n))$ è crescente in ogni elemento, per induzione su $n$, poiché $\pi$ è crescente in ogni argomento. Ogni elemento di $z$ è al massimo $z$, poiché $\pi(a, w) \ge a$. Quindi ogni elemento di $\operatorname{set}(z, i, a)$ è al massimo $v = \max(z, a)$, e $\operatorname{set}(z, i, a)$ è al massimo il codice $\operatorname{rep}(v, n)$ di $n = \operatorname{lh}(z)$ copie di $v$. La funzione $\operatorname{rep}$ è la ricorsione primitiva $\operatorname{rep}(v, 0) = 0$, $\operatorname{rep}(v, n + 1) = \operatorname{cons}(v, \operatorname{rep}(v, n))$. Allora
$$ \operatorname{set}(z, i, a) = \mu w \le \operatorname{rep}(v, n) \, [\, \operatorname{lh}(w) = n \wedge \operatorname{entry}(w, i) = a \wedge \forall j \le n \, (j \ne i \rightarrow \operatorname{entry}(w, j) = \operatorname{entry}(z, j)) \,], $$
una minimizzazione limitata di un predicato ricorsivo primitivo (@thm:prec-closure, @prop:prec-coding). La ricerca trova il codice, poiché esattamente una sequenza ha questi elementi e il suo codice è sotto il limite.
:::

::: theorem thm:murec-step-primitive (Un passo è ricorsivo primitivo) {lean="none: the proof needs the prime power coding of configurations, which this library has not stated yet"}
Per ogni $k \ge 1$ esistono funzioni ricorsive primitive $\operatorname{init}_k(e, x)$ e $\operatorname{step}(e, c)$ e un predicato ricorsivo primitivo $\operatorname{Halt}(e, c)$ tali che, per ogni programma $P_e$ e ingressi $x \in \mathbb{N}^k$:

1. $\operatorname{init}_k(e, x)$ è il codice della prima configurazione $(1; 0, x_1, \dots, x_k, 0, \dots, 0)$ dell'esecuzione di $P_e$ su $x$;
2. se $c$ è il codice di una configurazione, $\operatorname{Halt}(e, c)$ vale esattamente quando quella configurazione è terminale, e altrimenti $\operatorname{step}(e, c)$ è il codice della configurazione successiva.
:::

::: proof
Le istruzioni sono numerate come nella @prop:rgm-numbering: $\mathrm{halt}$ è $0$, $\mathrm{inc}(r)$ è $2r + 1$ e $\mathrm{dec}(r, j)$ è $2\pi(r, j) + 2$, ed $e$ è il codice della lista dei numeri delle istruzioni. Quindi il numero dell'$\ell$-esima istruzione è $a = \operatorname{entry}(e, \ell)$, il suo registro è $\operatorname{reg}(a) = \operatorname{quot}(a \mathbin{\dot -} 1, 2)$ per $a$ dispari e $\pi_1(\operatorname{quot}(a \mathbin{\dot -} 2, 2))$ per $a$ pari $\ge 2$, con $\operatorname{reg}(0) = 0$, e la destinazione di un $\mathrm{dec}$ è $\pi_2(\operatorname{quot}(a \mathbin{\dot -} 2, 2))$. Sono definizioni per casi a partire da funzioni ricorsive primitive.

1. Il più grande registro che $P_e$ nomina è il massimo limitato di $\operatorname{reg}(\operatorname{entry}(e, i))$ per $1 \le i \le \operatorname{lh}(e)$, che è una ricorsione primitiva sul limite. Quindi $m(e, k)$ è ricorsiva primitiva, e
$$ \operatorname{init}_k(e, x) = \operatorname{cons}(1, \operatorname{cons}(0, \operatorname{cons}(x_1, \dots \operatorname{cons}(x_k, \operatorname{rep}(0, m(e, k) \mathbin{\dot -} k)) \dots))) $$
con $\operatorname{rep}$ dalla dimostrazione del @lem:murec-set.
2. Sia $\ell = \operatorname{entry}(c, 1)$ e $a = \operatorname{entry}(e, \ell)$. La configurazione è terminale quando $\ell = 0$, oppure $\ell > \operatorname{lh}(e)$, oppure $a = 0$; cioè $\operatorname{Halt}(e, c)$. Sia $r = \operatorname{reg}(a)$ e $v = \operatorname{entry}(c, r + 2)$, il contenuto di $R_r$. Definiamo $\operatorname{step}(e, c)$ per casi:
   - se $\operatorname{Halt}(e, c)$: $c$;
   - se $a$ è dispari: $\operatorname{set}(\operatorname{set}(c, r + 2, v + 1), 1, \ell + 1)$;
   - se $a$ è pari e $v > 0$: $\operatorname{set}(\operatorname{set}(c, r + 2, v \mathbin{\dot -} 1), 1, \ell + 1)$;
   - se $a$ è pari e $v = 0$: $\operatorname{set}(c, 1, \pi_2(\operatorname{quot}(a \mathbin{\dot -} 2, 2)))$.

   Questi sono i tre casi della @def:rgm-program. Il registro $r$ è nominato da $P_e$, così $r \le m(e, k)$ e $r + 2 \le \operatorname{lh}(c)$. Le funzioni sono composizioni di funzioni ricorsive primitive e definizioni per casi, quindi sono ricorsive primitive per il @thm:prec-closure e il @lem:murec-set.
:::

## Il predicato di Kleene

Un'esecuzione terminante $c_0, c_1, \dots, c_t$ è una sequenza finita di configurazioni, quindi ha anche un codice: il codice della sequenza dei codici delle sue configurazioni.

::: definition def:murec-t-predicate (Il predicato T di Kleene) {lean="none: the definition uses the coding of runs of register machines, which this library has not stated yet"}
Per $k \ge 1$, il **predicato T di Kleene** $T_k(e, x, s)$, per $e, s \in \mathbb{N}$ e $x \in \mathbb{N}^k$, vale quando
$$ s = \operatorname{code}(\ulcorner c_0 \urcorner, \ulcorner c_1 \urcorner, \dots, \ulcorner c_t \urcorner), $$
dove $c_0, c_1, \dots, c_t$ è l'esecuzione di $P_e$ su $x$ e $c_t$ è la sua prima configurazione terminale. La *funzione di uscita* è $U(s) = \operatorname{entry}(\operatorname{entry}(s, \operatorname{lh}(s)), 2)$, il contenuto di $R_0$ nell'ultima configurazione codificata in $s$.
:::

Così $T_k(e, x, s)$ dice «$s$ è la computazione di $P_e$ su $x$, e termina». Per ogni $e$ e $x$ esiste al massimo un tale $s$, poiché un'esecuzione è determinata dal programma e dall'ingresso. Esiste esattamente quando l'esecuzione termina. Scriviamo $T$ per $T_1$.

::: algorithm alg:murec-t-predicate (Verificare una computazione)
Ingressi: $e$, $x \in \mathbb{N}^k$ e $s$. Uscita: se vale $T_k(e, x, s)$.

1. decodifica $s$ in $z_1, \dots, z_n$; se $n = 0$, restituisci falso
2. se $z_1 \ne \operatorname{init}_k(e, x)$, restituisci falso
3. per $i = 1, \dots, n$: se $\operatorname{Halt}(e, z_i)$, restituisci se $i = n$; se $i < n$ e $z_{i + 1} \ne \operatorname{step}(e, z_i)$, restituisci falso
4. restituisci falso
:::

La funzione `T` del pacchetto fa questo su interi grandi, decodificando le configurazioni per calcolare un passo:

```go file=examples/F5/mu/kleene.go region=kleene
// History returns the code s of the computation of the program P_e on x:
// the code of the sequence of the codes of c_0, c_1, ..., c_t, where c_t is
// the first halting configuration. It returns false when the run does not
// halt within limit steps.
func History(e *big.Int, limit int, x ...int) (*big.Int, bool) {
    p := ProgramOf(e)
    tr := regm.Trace(p, limit, x...)
    if !p.Halted(tr[len(tr)-1]) {
        return nil, false
    }
    codes := make([]*big.Int, len(tr))
    for i, c := range tr {
        codes[i] = ConfigCode(c)
    }
    return SeqCode(codes...), true
}

// T is Kleene's predicate: s is the code of a halting computation of P_e
// on the input x. It checks the first configuration, each step, and that
// the last configuration halts and is the only one that does.
func T(e *big.Int, x []int, s *big.Int) bool {
    p := ProgramOf(e)
    cs := SeqDecode(s)
    if len(cs) == 0 {
        return false
    }
    want := ConfigCode(regm.Start(p, x...))
    for i, z := range cs {
        if z.Cmp(want) != 0 {
            return false
        }
        c, _ := ConfigOf(z)
        if p.Halted(c) {
            return i == len(cs)-1
        }
        p.Step(&c)
        want = ConfigCode(c)
    }
    return false
}

// U is the output of a computation: R0 in its last configuration.
func U(s *big.Int) int {
    cs := SeqDecode(s)
    c, _ := ConfigOf(cs[len(cs)-1])
    return c.Reg(0)
}
```

La @fig:murec-t-predicate mostra l'esecuzione di Add su $1, 0$ e il suo codice. I codici delle configurazioni hanno quattro cifre, e il codice $s$ dell'esecuzione ne ha $210$. Ogni accoppiamento eleva all'incirca al quadrato la grandezza di un numero, così il codice di un'esecuzione di $t$ passi ha circa $2^t$ volte più cifre del codice di una configurazione. Il test `TestKleene` verifica $T$ sulle esecuzioni di Add con $x + y \le 2$, che hanno al massimo nove configurazioni, e verifica che $T$ fallisca in $s \pm 1$, $s \pm 2$ e $s \pm 3$.

::: figure fig:murec-t-predicate {fig=f5-murec-t-predicate width=1.0}
L'esecuzione di Add sull'ingresso $1, 0$: sei configurazioni, da $(1; 0, 1, 0, 0)$ alla terminale $(7; 1, 0, 0, 0)$, con i codici $7\,502$, $2\,413$, $3\,318$, $3\,159$, $3\,399$ e $3\,648$. Il codice $s$ dell'esecuzione è il codice di questi sei numeri, un numero con $210$ cifre. $T_2(e, (1, 0), s)$ controlla il primo codice rispetto a $\operatorname{init}_2$, ogni freccia rispetto a $\operatorname{step}$, e che solo l'ultima configurazione sia terminale. $U(s) = 1$ legge $R_0$ nell'ultimo codice.
:::

::: theorem thm:murec-normal-form (Forma normale di Kleene) {lean="none: the proof needs Kleene's T predicate, which this library has not stated yet"}
Per ogni $k \ge 1$, il predicato $T_k$ e la funzione $U$ sono ricorsivi primitivi, e per ogni $e$ e ogni $x \in \mathbb{N}^k$
$$ \varphi^{(k)}_e(x) \simeq U(\mu s \, [\, T_k(e, x, s) \,]). $$ {#eq:murec-normal-form}
In particolare ogni funzione calcolabile è ricorsiva parziale.
:::

::: proof
$T_k(e, x, s)$ è equivalente a
$$ \operatorname{lh}(s) \ge 1 \wedge \operatorname{entry}(s, 1) = \operatorname{init}_k(e, x) \wedge \operatorname{Halt}(e, \operatorname{entry}(s, \operatorname{lh}(s))) \wedge \forall i < \operatorname{lh}(s) \, \bigl( i \ge 1 \rightarrow \neg \operatorname{Halt}(e, \operatorname{entry}(s, i)) \wedge \operatorname{entry}(s, i + 1) = \operatorname{step}(e, \operatorname{entry}(s, i)) \bigr). $$
Infatti, le condizioni dicono che gli elementi di $s$ sono i codici di $c_0, c_1, \dots$ fino alla prima configurazione terminale, per induzione su $i$ con il @thm:murec-step-primitive. Il quantificatore è limitato da $\operatorname{lh}(s)$, così $T_k$ è ricorsivo primitivo per il @thm:prec-closure e la @prop:prec-coding, e $U$ è una composizione di $\operatorname{entry}$ e $\operatorname{lh}$.

La funzione dentro la ricerca, $\overline{\operatorname{sg}}(\chi_{T_k}(e, x, s))$, è totale. Se l'esecuzione di $P_e$ su $x$ termina, esattamente un $s$ soddisfa $T_k(e, x, s)$, la ricerca lo trova, e $U(s)$ è il contenuto di $R_0$ alla fine dell'esecuzione, che è $\varphi^{(k)}_e(x)$. Se l'esecuzione non termina, nessun $s$ soddisfa $T_k$, la ricerca non si ferma mai, ed entrambi i membri dell'@eq:murec-normal-form sono indefiniti.

Una funzione calcolabile $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ è $\varphi^{(k)}_e$ per un certo $e$. Fissa quel $e$. Allora il membro di destra dell'@eq:murec-normal-form è una composizione di funzioni ricorsive primitive con una minimizzazione, così $f$ è ricorsiva parziale.
:::

Il membro di destra dell'@eq:murec-normal-form è la **forma normale di Kleene** di $\varphi^{(k)}_e$. La ricerca è tutta la differenza fra le funzioni ricorsive primitive e quelle ricorsive parziali. La @fig:murec-normal-form disegna la struttura. La ricerca è inutile come metodo di calcolo: per trovare l'esecuzione di Add su $1, 0$ dovrebbe provare ogni numero sotto un numero con $210$ cifre. Il teorema riguarda ciò che si può definire, non la velocità.

::: figure fig:murec-normal-form {fig=f5-murec-normal-form width=1.0}
La forma normale $U(\mu s \, [\, T_k(e, x, s) \,])$ come catena di montaggio. La ricerca presenta $s = 0, 1, 2, \dots$ con $e$ e $x$ fissati al test ricorsivo primitivo $T_k$. Si ferma al primo $s$ che supera il test, e lo consegna alla funzione ricorsiva primitiva $U$, che legge il valore. Tutto tranne il ciclo attorno a $T_k$ è ricorsivo primitivo.
:::

::: proposition prop:murec-one-mu (Basta una ricerca)
Ogni funzione ricorsiva parziale $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ è denotata da un termine con esattamente un $\operatorname{Mu}$: esistono $g$ e $u$ ricorsivi primitivi con $f(x) \simeq u(\mu s \, [\, g(x, s) = 0 \,])$. Se $f$ è totale, la ricerca si ferma per ogni $x$.
:::

::: proof
Per il @thm:murec-recursive-computable, $f = \varphi^{(k)}_e$ per un certo $e$. Per il @thm:murec-normal-form, $f(x) \simeq U(\mu s \, [\, T_k(e, x, s) \,])$. Prendiamo $g(x, s) = \overline{\operatorname{sg}}(\chi_{T_k}(e, x, s))$ e $u = U$; entrambi sono ricorsivi primitivi, e i termini per essi non hanno $\operatorname{Mu}$. Se $f$ è totale, l'esecuzione termina su ogni $x$ e la ricerca si ferma.
:::

::: lean prop:murec-one-mu
:::

Un termine può usare molte ricerche, annidate l'una nell'altra e dentro le ricorsioni. La @prop:murec-one-mu dice che si possono tutte sostituire con una sola ricerca all'esterno, al prezzo di compilare il termine in un programma e cercare l'esecuzione.

La funzione universale è un'altra conseguenza. La funzione $(e, x) \mapsto \varphi^{(k)}_e(x)$ è $U(\mu s \, [\, T_k(e, x, s) \,])$ dove ora $e$ è una variabile, ed è una funzione ricorsiva parziale di $k + 1$ argomenti. Quindi è calcolata da un programma. Il Capitolo 6 scrive esplicitamente questo programma, come programma universale.

::: check chk:murec-from-machines
1. Calcola il codice della configurazione $(2; 0, 0, 0, 0)$ e confrontalo con la @fig:murec-t-predicate.
2. Quale istruzione di Add esegue il passo dalla terza alla quarta configurazione della @fig:murec-t-predicate, e quale caso della dimostrazione del @thm:murec-step-primitive è?
3. Perché la ricerca dell'@eq:murec-normal-form non incontra mai un valore indefinito?
:::
