---
title: Grafi di Paley
source: content/D3-graph-theory/11-strongly-regular/04-srg-paley.md
source_hash: "d8c22a67"
translator: agent
reviewed_by: ""
---

I grafi di conferenza della @def:srg-conference-graph hanno autovalori irrazionali, quindi la condizione di integralità non li esclude. La teoria dei numeri ne dà uno per ogni primo $p$ con $p \equiv 1 \pmod 4$. Lavoriamo con i resti $0, 1, \dots, p - 1$ modulo $p$ (@def:congruence). Un resto non nullo $x$ è un [quadrato modulo $p$]{.idx} se $x \equiv y^2 \pmod p$ per un certo $y$.

::: proposition prop:srg-squares-mod-p (Quadrati modulo un primo)
Sia $p$ un primo dispari. Allora:

1. esattamente $(p - 1)/2$ dei $p - 1$ resti non nulli sono quadrati;
2. il prodotto di due quadrati è un quadrato, il prodotto di un quadrato e un non-quadrato è un non-quadrato, e il prodotto di due non-quadrati è un quadrato;
3. se $p \equiv 1 \pmod 4$, allora $-1$ è un quadrato.
:::

::: proof
1. Se $x^2 \equiv y^2$, allora $p$ divide $(x - y)(x + y)$, quindi $x \equiv y$ oppure $x \equiv -y$ per il @thm:euclid-lemma. Poiché $p$ è dispari, $y \not\equiv -y$ per $y \not\equiv 0$. Quindi ogni quadrato ha esattamente due radici quadrate tra i resti non nulli, e ci sono $(p - 1)/2$ quadrati.
2. Un prodotto di quadrati è il quadrato del prodotto delle radici. Sia $q = y^2$ un quadrato non nullo, con $y'$ l'inverso di $y$ (@prop:inverse-mod-n). Se $qt$ è un quadrato $z^2$, allora $t = (y'z)^2$ è un quadrato. Quindi un quadrato per un non-quadrato dà un non-quadrato. Fissa un non-quadrato $t$. L'applicazione $x \mapsto tx$ è iniettiva, quindi manda i $(p - 1)/2$ quadrati sui $(p - 1)/2$ non-quadrati. Quindi ogni non-quadrato ha la forma $tq$ con $q$ un quadrato, e $(tq)(tq') = t^2qq'$ è un quadrato.
3. Metti in coppia ogni $x$ in $1, \dots, p - 1$ con $-x$. Allora $(p - 1)! \equiv (-1)^{(p - 1)/2}\, m^2$ con $m = ((p - 1)/2)!$. L'esponente $(p - 1)/2$ è pari. Il teorema di Wilson (@exr:pc-wilson) dà $(p - 1)! \equiv -1$, quindi $-1 \equiv m^2$.
:::

::: lean prop:srg-squares-mod-p
:::

Per $p = 13$ i quadrati sono $1, 4, 9, 3, 12, 10$, i quadrati di $1, \dots, 6$. Per $p \equiv 3 \pmod 4$, $-1$ non è un quadrato (@exr:srg-minus-one).

::: definition def:srg-paley-graph (Grafo di Paley)
Sia $p$ un primo con $p \equiv 1 \pmod 4$. Il **grafo di Paley** $P(p)$ ha come vertici i resti modulo $p$, e $x$ e $y$ sono adiacenti quando $x - y$ è un quadrato non nullo.
:::

::: lean def:srg-paley-graph
:::

Poiché $-1$ è un quadrato, $y - x = (-1)(x - y)$ è un quadrato esattamente quando lo è $x - y$, e la regola è simmetrica. Ogni vertice ha $(p - 1)/2$ vicini. Il grafo $P(5)$ è $C_5$, poiché i quadrati modulo 5 sono $1$ e $4$. La @fig:srg-paley mostra $P(13)$.

::: figure fig:srg-paley {fig=d3-srg-paley width=0.85}
Il grafo di Paley $P(13)$. Ogni vertice $x$ è adiacente a $x \pm 1$, $x \pm 3$ e $x \pm 4$. (a) I vertici adiacenti 0 e 1 hanno gli $a = 2$ vicini comuni 4 e 10. (b) I vertici non adiacenti 0 e 2 hanno i $c = 3$ vicini comuni 1, 3 e 12.
:::

::: proposition prop:srg-paley-self-complementary (I grafi di Paley sono autocomplementari)
Sia $t$ un non-quadrato modulo $p$. L'applicazione $x \mapsto tx$ è un isomorfismo da $P(p)$ al suo complemento.
:::

::: proof
L'applicazione è iniettiva, poiché $t$ ha un inverso. Per $x \ne y$, $tx - ty = t(x - y)$ è un non-quadrato esattamente quando $x - y$ è un quadrato, per la @prop:srg-squares-mod-p. Quindi i vertici adiacenti vanno in vertici non adiacenti, e i non adiacenti in adiacenti.
:::

::: lean prop:srg-paley-self-complementary
:::

::: theorem thm:srg-paley (I grafi di Paley sono fortemente regolari) {lean="none: needs quadratic character sums over ZMod p; the proof is long"}
Sia $p$ un primo con $p \equiv 1 \pmod 4$. Il grafo di Paley $P(p)$ è un grafo di conferenza, con parametri
$$ \Big(p, \ \frac{p - 1}{2}, \ \frac{p - 5}{4}, \ \frac{p - 1}{4}\Big) . $$
:::

::: proof
Due tipi di applicazioni sono automorfismi di $P(p)$: le traslazioni $x \mapsto x + b$, che conservano tutte le differenze, e le applicazioni $x \mapsto qx$ con $q$ quadrato non nullo, che moltiplicano ogni differenza per un quadrato. Sia $\{x, y\}$ un arco. La traslazione di $-x$ lo porta in $\{0, y - x\}$, e la moltiplicazione per l'inverso del quadrato $y - x$, che è di nuovo un quadrato, porta questo in $\{0, 1\}$. Un automorfismo conserva il numero di vicini comuni, quindi tutte le coppie adiacenti hanno tanti vicini comuni quanto $\{0, 1\}$. Fissa un non-quadrato $t$. Allo stesso modo ogni coppia non adiacente va in $\{0, t\}$, poiché il quoziente di due non-quadrati è un quadrato. Quindi $P(p)$ è fortemente regolare, con $k = (p - 1)/2$ e opportuni $a$ e $c$.

Poiché $p - 2k = 1$, la @prop:srg-complement dà al complemento i parametri $(p, k, c - 1, a + 1)$. Per la @prop:srg-paley-self-complementary il complemento ha gli stessi parametri di $P(p)$, quindi $c = a + 1$. L'@eq:srg-relation dà $k(k - a - 1) = kc$, quindi $c = k - a - 1$. Allora $a + 1 = k - a - 1$, da cui $a = (k - 2)/2 = (p - 5)/4$ e $c = (p - 1)/4$.
:::

Per $p = 13$ ottieni $(13, 6, 2, 3)$, come mostra la @fig:srg-paley. La definizione funziona su qualsiasi campo finito con $q \equiv 1 \pmod 4$ elementi. Per $q = 9$ dà il grafo di Paley $P(9)$ con parametri $(9, 4, 1, 2)$, che è il grafo delle torri della scacchiera $3 \times 3$. Nella dimostrazione non abbiamo contato nemmeno un triangolo. La simmetria rende costanti i conteggi, e l'isomorfismo con il complemento ne fissa i valori. Per $p \equiv 3 \pmod 4$ la stessa regola dà un torneo, con un arco da $x$ a $y$ quando $y - x$ è un quadrato (@exr:srg-paley-tournament).

::: check chk:srg-paley
1. Elenca i quadrati modulo 17 e determina i parametri di $P(17)$.
2. Trova un non-quadrato $t$ modulo 13 e verifica che $x \mapsto tx$ manda l'arco $\{0, 1\}$ di $P(13)$ in una coppia non adiacente.
3. Quale numero $m$ con $m^2 \equiv -1 \pmod{13}$ dà la dimostrazione della @prop:srg-squares-mod-p?
:::
