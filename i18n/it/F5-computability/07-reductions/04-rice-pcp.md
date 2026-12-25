---
title: Il problema di corrispondenza di Post
source: content/F5-computability/07-reductions/04-rice-pcp.md
source_hash: "60e27a45"
translator: agent
reviewed_by: ""
---

I problemi finora riguardavano programmi. Post trovò nel 1946 un problema indecidibile che non menziona affatto una macchina, un rompicapo con tessere del domino. Divenne il punto di partenza abituale per dimostrare che problemi su parole e grammatiche sono indecidibili.

::: definition def:rice-pcp (Problema di corrispondenza di Post)
Sia $\Sigma$ un alfabeto finito.

1. Un'*istanza* è una lista finita di tessere $\frac{t_1}{b_1}, \dots, \frac{t_k}{b_k}$, ciascuna una coppia di parole su $\Sigma$, una parola superiore $t_i$ e una parola inferiore $b_i$.
2. Una *corrispondenza* è una sequenza non vuota $i_1, \dots, i_n$ di numeri in $\{ 1, \dots, k \}$, con ripetizioni ammesse, tale che $t_{i_1} t_{i_2} \cdots t_{i_n} = b_{i_1} b_{i_2} \cdots b_{i_n}$.
3. Il **problema di corrispondenza di Post** chiede, data un'istanza, se essa ammetta una corrispondenza. Il *problema modificato* chiede se ammetta una corrispondenza con $i_1 = 1$.
:::

::: lean def:rice-pcp
:::

La @fig:rice-pcp mostra un'istanza con quattro tessere e la sua corrispondenza $1, 2, 3, 1, 4$. Senza la quarta tessera non c'è alcuna corrispondenza. Supponiamo che una corrispondenza usi $n_i$ volte la tessera $i$. Contando le lettere $b$ sopra e sotto si ottiene $n_2 = n_1$, contando le $c$ si ottiene $n_3 = n_2$, e contando le $a$ si ottiene $n_1 + n_3 = n_1 + n_2 + n_3$. Quindi $n_2 = 0$, allora $n_1 = n_3 = 0$, e la corrispondenza è vuota, il che non è ammesso.

::: figure fig:rice-pcp {fig=f5-rice-pcp width=1.0}
In alto, un'istanza con quattro tessere. In basso, la sua corrispondenza $1, 2, 3, 1, 4$: le parole superiori e le parole inferiori scrivono entrambe $abcaaabc$. Le linee tratteggiate uniscono le lettere nella stessa posizione nelle due parole.
:::

Una ricerca di una corrispondenza mantiene un solo stato: la parte della parola più lunga che la più corta non ha ancora raggiunto. Una tessera si può aggiungere quando le sue parole coincidono con quella parte.

::: algorithm alg:rice-pcp-search (Ricerca di una corrispondenza)
1. ingressi: tessere $\frac{t_1}{b_1}, \dots, \frac{t_k}{b_k}$ e limiti $N$ sul numero di tessere e $L$ sulla lunghezza di uno stato
2. uno stato è una parola $r$ e un lato, superiore o inferiore, che è in anticipo di $r$; si parte dallo stato vuoto
3. per $n = 1, \dots, N$: per ogni stato del turno precedente e ogni tessera $i$, aggiungere $t_i$ e $b_i$, confrontare le due parole e scartare il risultato se differiscono dove entrambe hanno lettere
4. se il risultato è lo stato vuoto, restituire la corrispondenza che vi porta; altrimenti conservarlo se la sua lunghezza è al massimo $L$ ed è nuovo
5. restituire «nessuna corrispondenza trovata entro i limiti»
:::

La funzione Go `Search` realizza l'@alg:rice-pcp-search. Senza i limiti, restituisce una corrispondenza esattamente quando ce n'è una, e può girare all'infinito altrimenti. Quindi l'insieme delle istanze con una corrispondenza è elencabile, nel senso del Capitolo 8, e il teorema seguente mostra che nessun limite calcolato dall'istanza può sostituire la ricerca. In un caso speciale il problema è facile.

::: proposition prop:rice-pcp-unary (Una sola lettera)
Supponiamo che ogni tessera sia formata da parole su $\{ a \}$, $\frac{a^{p_i}}{a^{q_i}}$. L'istanza ammette una corrispondenza esattamente quando $p_i = q_i$ per un certo $i$, oppure $p_i > q_i$ e $p_j < q_j$ per certi $i$ e $j$. Quindi il problema con una sola lettera è decidibile.
:::

::: proof
Una tessera con $p_i = q_i$ è da sola una corrispondenza. Se $p_i > q_i$ e $p_j < q_j$, prendiamo $q_j - p_j$ volte la tessera $i$ e $p_i - q_i$ volte la tessera $j$, in qualsiasi ordine. La parola superiore è più lunga di quella inferiore di $(q_j - p_j)(p_i - q_i) + (p_i - q_i)(p_j - q_j) = 0$ lettere, e due parole su una sola lettera della stessa lunghezza sono uguali. Se nessuna delle due condizioni vale, allora $p_i > q_i$ per ogni $i$ oppure $p_i < q_i$ per ogni $i$, quindi la parola superiore di ogni sequenza è più lunga di quella inferiore, oppure più corta.
:::

::: lean prop:rice-pcp-unary
:::

## L'istanza di una macchina

Sia $M$ una macchina di Turing, con uno stato $h$ che non ha righe, e sia $w$ un ingresso. Gli stati di $M$, i simboli del suo nastro e la lettera $\#$ devono essere lettere distinte. Una configurazione $u\,q\,v$ è una parola, e l'esecuzione di $M$ su $w$ è la parola $\# C_0 \# C_1 \# C_2 \# \cdots$ delle sue configurazioni. L'istanza $D_{M, w}$ fa sì che le due parole di una corrispondenza scrivano questa esecuzione, con la parola superiore indietro di una configurazione rispetto a quella inferiore. Le sue tessere sono:

1. la prima tessera $\frac{\#}{\# q_0 w \#}$, con $w = \sqcup$ se $w$ è vuota;
2. $\frac{a}{a}$ per ogni simbolo del nastro $a$, e $\frac{\#}{\#}$ e $\frac{\#}{\sqcup \#}$, che copiano una configurazione e possono aggiungere un simbolo vuoto alla sua destra;
3. per ogni riga $q, a \mapsto b, \mathrm{R}, p$, la tessera $\frac{q a}{b p}$;
4. per ogni riga $q, a \mapsto b, \mathrm{L}, p$, le tessere $\frac{c q a}{p c b}$ per ogni simbolo del nastro $c$, e $\frac{\# q a}{\# p \sqcup b}$;
5. $\frac{a h}{h}$ e $\frac{h a}{h}$ per ogni simbolo del nastro $a$, e l'ultima tessera $\frac{h \# \#}{\#}$.

Le tessere delle voci 3 e 4 eseguono un passo nel punto in cui si trova la testina, e quelle della voce 2 copiano il resto. Quando la parola inferiore raggiunge $h$, le tessere della voce 5 permettono a quella superiore di raggiungerla: mangiano il nastro una lettera alla volta, e l'ultima tessera chiude la corrispondenza. La funzione Go `FromTM` costruisce l'istanza; ecco la parte per le voci da 3 a 5.

```go file=examples/F5/reduce/pcp.go region=fromtm
for _, k := range keys {
    q, a, act := letter(k.State), k.Sym, m.Delta[k]
    p, b := letter(act.Next), act.Write
    if act.Move == tm.R {
        inst = append(inst, Domino{s(q, a), s(b, p)})
        continue
    }
    for _, c := range g {
        inst = append(inst, Domino{s(c, q, a), s(p, c, b)})
    }
    inst = append(inst, Domino{s('#', q, a), s('#', p, tm.Blank, b)})
}
for _, a := range g {
    inst = append(inst, Domino{s(a, h), s(h)}, Domino{s(h, a), s(h)})
}
inst = append(inst, Domino{s(h, '#', '#'), "#"})
```

::: lemma lem:rice-pcp-run (Le corrispondenze scrivono esecuzioni) {lean="none: the proof needs the coding of machine runs by dominoes, and it is long"}
$D_{M, w}$ ha una corrispondenza che inizia con la sua prima tessera esattamente quando l'esecuzione di $M$ su $w$ entra in $h$.
:::

::: proof
Supponiamo che l'esecuzione entri in $h$ dopo $t$ passi, attraverso le configurazioni $C_0, \dots, C_t$. Inizia con la prima tessera. Per ogni $k < t$, aggiungi le tessere le cui parole superiori copiano $C_k$ e la $\#$ dopo di essa. Sono $\frac{a}{a}$ per ogni lettera lontana dalla testina e, dove sta la testina, la tessera della riga usata. Alla fine viene $\frac{\#}{\#}$, oppure $\frac{\#}{\sqcup \#}$ quando la testina si muove oltre la fine della parola. Una tessera $\frac{\# q a}{\# p \sqcup b}$ prende anche la $\#$ davanti a $C_k$, al posto della copia $\frac{\#}{\#}$ del turno precedente. Le parole inferiori scrivono $C_{k + 1} \#$. Ora la parola inferiore è in anticipo di $C_t \#$ su quella superiore. Copia ancora $C_t \#$, con una tessera della voce 5 al posto di una copia. Questo elimina una lettera accanto a $h$, e la parola inferiore è in anticipo di $C_t \#$ accorciata. Ripeti finché la parola inferiore è in anticipo di $h \#$, e aggiungi $\frac{h \# \#}{\#}$.

Viceversa, prendiamo una corrispondenza che inizia con la prima tessera, e sia $x$ la parola che la sua parte superiore e la sua parte inferiore scrivono entrambe. Ogni tessera delle voci da 1 a 4 ha una parola inferiore lunga almeno quanto quella superiore, e nella prima tessera la parola inferiore è più lunga. Quindi la corrispondenza usa una tessera della voce 5, che ha $h$ sopra, e $x$ contiene $h$. Taglia $x$ nelle lettere $\#$ in blocchi; la parte superiore è indietro di un blocco rispetto a quella inferiore. Prendiamo un blocco senza $h$ e con un solo stato $q$. Nessuna tessera copia $q$. Quindi le tessere le cui parole superiori scrivono il blocco sono copie, una tessera della voce 3 o 4 in $q$, determinata dalle lettere accanto a $q$, e alla fine $\frac{\#}{\#}$, $\frac{\#}{\sqcup \#}$ o la prima tessera. Le loro parole inferiori scrivono la configurazione dopo il blocco, forse con un simbolo vuoto aggiunto alla destra, e poi il blocco $q_0 w$ se è stata usata la prima tessera. Per induzione, ogni blocco di $x$ fino al primo con $h$ è una configurazione dell'esecuzione di $M$ su $w$. Quindi l'esecuzione entra in $h$.
:::

La @fig:rice-pcp-from-tm disegna l'istanza per l'alacre castoro $\mathrm{BB}_2$, con le righe $A, \sqcup \mapsto 1, \mathrm{R}, B$, $A, 1 \mapsto 1, \mathrm{L}, B$, $B, \sqcup \mapsto 1, \mathrm{L}, A$ e $B, 1 \mapsto 1, \mathrm{R}, H$. Ha $18$ tessere. `Search` trova la sua corrispondenza più breve, con $35$ tessere e una parola di $50$ lettere.

::: figure fig:rice-pcp-from-tm {fig=f5-rice-pcp-from-tm width=1.0}
L'istanza $D_{M, w}$ per l'alacre castoro con due stati, $A$ e $B$, e lo stato di arresto $H$, sul nastro vuoto. In alto, le sue $18$ tessere. In basso, la parola della sua corrispondenza, tagliata in blocchi alle lettere $\#$: le configurazioni dell'esecuzione, $A \sqcup$, $1 B \sqcup$, $A 1 1$ e così via, poi il nastro $11H11$ mangiato una lettera alla volta.
:::

## Indecidibilità

Per passare dal problema modificato al problema, aggiungi una lettera $\star$ tra le lettere. Per una parola $x = x_1 \cdots x_n$ scrivi ${\star}x = \star x_1 \star x_2 \cdots \star x_n$ e $x{\star} = x_1 \star x_2 \star \cdots x_n \star$.

::: algorithm alg:rice-tm-to-pcp (Dal problema modificato al problema)
1. ingressi: un'istanza $\frac{t_1}{b_1}, \dots, \frac{t_k}{b_k}$ del problema modificato con parole non vuote, su un alfabeto senza $\star$ e $\$$
2. restituire le tessere $\frac{{\star}t_1}{\star b_1{\star}}$, poi $\frac{{\star}t_i}{b_i{\star}}$ per $i = 1, \dots, k$, poi $\frac{\star \$}{\$}$
:::

Poiché nessuna parola è vuota, la prima nuova tessera è l'unica le cui due parole iniziano con la stessa lettera, quindi ogni corrispondenza inizia con essa. L'ultima è l'unica le cui due parole terminano con la stessa lettera. Una corrispondenza della vecchia istanza dalla tessera $1$ dà una corrispondenza della nuova, che inizia con la prima nuova tessera e finisce con l'ultima. Viceversa, taglia una corrispondenza della nuova istanza dopo la sua prima $\$$ e cancella le lettere $\star$ e $\$$. Ciò che resta è una corrispondenza della vecchia istanza che inizia con la tessera $1$. La funzione Go `ToPCP` costruisce la nuova istanza. Le parole di $D_{M, w}$ sono non vuote. Per $\mathrm{BB}_2$ la nuova istanza ha $20$ tessere, e `Search` trova una corrispondenza di $36$ tessere e $102$ lettere dopo $14\,133$ stati.

::: theorem thm:rice-pcp (Post) {lean="none: the proof needs the coding of machine runs by dominoes, which this library has not stated yet"}
$K \le_m \mathrm{PCP}$, dove $\mathrm{PCP}$ è l'insieme dei codici delle istanze che hanno una corrispondenza. Quindi il problema di corrispondenza di Post non è decidibile, e nemmeno il problema modificato lo è.
:::

::: proof
La funzione $\psi(e) \simeq \Phi(e, e)$ è una funzione calcolabile parziale, con dominio $K$. Per il @thm:turm-simulates-regm, qualche macchina di Turing $M_K$ la calcola, quindi $M_K$ si ferma su $1^e$ esattamente quando $e \in K$. Modifica $M_K$ in modo che si fermi solo in uno stato $h$ senza righe, una forma più semplice della modifica nella dimostrazione del @thm:halt-busy-beaver: ogni riga mancante $q, a$ diventa $q, a \mapsto a, \mathrm{R}, h$. L'applicazione $e \mapsto D_{M_K, 1^e}$ è calcolabile, poiché scrive una lista fissa di tessere e la parola $1^e$. Per il @lem:rice-pcp-run, essa riduce $K$ al problema modificato. Composta con l'@alg:rice-tm-to-pcp riduce $K$ a $\mathrm{PCP}$.
:::

::: check chk:rice-pcp
1. Trova una corrispondenza di $\frac{ab}{a}, \frac{b}{bb}$, oppure dimostra che non ce n'è. Fai lo stesso per $\frac{a}{ab}, \frac{bb}{b}$.
2. Quali tessere dell'istanza dell'alacre castoro usa la corrispondenza per il passo $A 1 1 \to B \sqcup 1 1$?
3. Perché la tessera $\frac{\#}{\sqcup \#}$ non cambia l'esecuzione che una corrispondenza scrive?
:::
