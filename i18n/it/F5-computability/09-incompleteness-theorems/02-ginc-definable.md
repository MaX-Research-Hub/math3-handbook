---
title: Gli insiemi ricorsivamente enumerabili sono sigma-uno
source: content/F5-computability/09-incompleteness-theorems/02-ginc-definable.md
source_hash: "92d075e2"
translator: agent
reviewed_by: ""
---

Una formula $\Sigma_1$ $\exists y \, \varphi(x, y)$ è una ricerca: prova $y = 0, 1, 2, \dots$ e decide $\varphi$ a ogni passo. Quindi ogni insieme $\Sigma_1$ è ricorsivamente enumerabile. Questa sezione dimostra il viceversa. Scrive l'esecuzione di un programma a registri come una formula $\Sigma_1$, usando la funzione $\beta$ di Gödel per quantificare sull'intera esecuzione.

## Il grafo di un programma

Ricordiamo che $\beta(c, d, i)$ è il resto della divisione di $c$ per $1 + (i + 1) d$ (@def:inc-beta). Per il @thm:inc-beta, ogni sequenza finita è $\beta(c, d, 0), \beta(c, d, 1), \dots$ per opportuni $c$ e $d$. F2 ha scritto una formula limitata $B(c, d, i, w)$ che dice $w = \beta(c, d, i)$ (@sec:inc-beta). Poiché $\beta(c, d, i) \leq c$, un quantificatore $\exists u$ sugli elementi può essere limitato da $S(c)$.

Sia $P$ un programma a registri con $n$ istruzioni e registri $0, \dots, m$, eseguito sugli ingressi $x_1, \dots, x_k$ con $k \leq m$. Una configurazione è formata da $m + 2$ numeri: il numero $\ell$ dell'istruzione successiva, poi i registri. Poniamo $b = m + 2$. L'esecuzione $c_0, c_1, \dots, c_t$ è un'unica sequenza di lunghezza $b(t + 1)$, in cui la configurazione $c_s$ occupa le posizioni $bs, \dots, bs + m + 1$. La @fig:ginc-beta lo mostra per il programma di addizione della @prop:rgm-add.

::: figure fig:ginc-beta {fig=f5-ginc-beta width=1.0}
L'esecuzione del programma di addizione su $(2, 1)$ come un'unica sequenza. Ciascuna delle $12$ configurazioni $c_0, \dots, c_{11}$ fornisce $5$ elementi: l'istruzione successiva $\ell$ e i registri da $R_0$ a $R_3$. La configurazione $c_s$ inizia alla posizione $5s$. I $60$ elementi sono $\beta(c, d, i)$ per $d = 59!$ e un numero $c$ di $4891$ cifre.
:::

::: algorithm alg:ginc-sigma-one (Tradurre un programma in una formula $\Sigma_1$)
Ingresso: un programma a registri $P$ e il numero $k$ di ingressi. Uscita: una formula $\Sigma_1$ $\mathrm{Graph}_P(x_1, \dots, x_k, y)$. Scriviamo $B(i, u)$ per $B(c, d, i, u)$ e $\ell(s)$, $R_r(s)$ per i termini $\bar{b} \cdot s$ e $\bar{b} \cdot s + \overline{r + 1}$.

1. $\mathrm{Init}$ è la congiunzione di $B(\ell(0), \bar{1})$, di $B(R_r(0), x_r)$ per $1 \leq r \leq k$, e di $B(R_r(0), 0)$ per gli altri $r$.
2. Per un'istruzione $j$ che non è un arresto, $\mathrm{Step}_j(s)$ è la congiunzione di $B(\ell(s), \bar{j})$, dell'effetto di $j$ sul suo registro $r$ e su $\ell(S(s))$, e di $\exists u < S(c) \, (B(R_q(s), u) \wedge B(R_q(S(s)), u))$ per ogni registro $q \neq r$.
3. L'effetto di $\mathrm{inc}(r)$ è $B(\ell(S(s)), \overline{j + 1}) \wedge \exists u < S(c) \, (B(R_r(s), u) \wedge B(R_r(S(s)), S(u)))$.
4. L'effetto di $\mathrm{dec}(r, k')$ è $\exists u < S(c) \, \bigl(B(R_r(s), u) \wedge (Z \vee D)\bigr)$, dove $Z$ è $u = 0 \wedge B(R_r(S(s)), 0) \wedge B(\ell(S(s)), \bar{k}')$, e $D$ è $\exists v < u \, (B(R_r(S(s)), v) \wedge S(v) = u \wedge B(\ell(S(s)), \overline{j + 1}))$.
5. $\mathrm{Fin}$ è la disgiunzione di $B(\ell(t), \bar{h})$ sui numeri di arresto $h$, insieme a $B(R_0(t), y)$. I numeri di arresto sono quelli delle istruzioni $\mathrm{halt}$, $n + 1$ e le destinazioni dei salti che non sono istruzioni.
6. Restituire $\exists c \, \exists d \, \exists t \, \bigl(\mathrm{Init} \wedge \forall s < t \, \bigvee_j \mathrm{Step}_j(s) \wedge \mathrm{Fin}\bigr)$.
:::

La funzione `Formula` di `examples/F5/arith` applica l'algoritmo agli alberi delle formule di F2, e `Expand` sostituisce ogni atomo $B$ con la sua definizione limitata. Per il programma di addizione la formula ha $76$ atomi $B$. La @fig:ginc-formula mostra dove si trovano.

::: figure fig:ginc-formula {fig=f5-ginc-formula width=1.0}
Le parti di $\mathrm{Graph}_P$ per il programma di addizione, con il numero di atomi $B$ in ciascuna. $\mathrm{Init}$ ne ha $5$, ogni passo di $\mathrm{inc}$ ne ha $10$ e ogni passo di $\mathrm{dec}$ ne ha $12$, e $\mathrm{Fin}$ ne ha $3$, per un totale di $76$.
:::

::: proposition prop:ginc-graph (I grafi sono $\Sigma_1$) {lean="none: the proof needs the beta function inside the language of arithmetic, and it is long"}
Per ogni programma a registri $P$ e ogni $k$, la formula $\mathrm{Graph}_P$ dell'@alg:ginc-sigma-one è $\Sigma_1$. Vale in $\mathfrak{N}$ per $n_1, \dots, n_k, m$ esattamente quando $P$ si ferma su $(n_1, \dots, n_k)$ con uscita $m$. L'applicazione $P \mapsto \mathrm{Graph}_P$ è calcolabile.
:::

::: proof
I limiti nei passi da 2 a 4 sono termini in cui la variabile quantificata non compare, così la formula dopo $\exists c \, \exists d \, \exists t$ è limitata. Supponiamo che $P$ si fermi dopo $t$ passi con uscita $m$. Per il @thm:inc-beta, certi $c$ e $d$ codificano l'esecuzione. Init vale, ogni $s < t$ soddisfa il passo dell'istruzione $\ell(s)$, e Fin vale. Viceversa, siano $c$, $d$, $t$ numeri che soddisfano la formula, e sia $c'_s$ la configurazione letta dalle posizioni $bs, \dots, bs + m + 1$. Init dice che $c'_0$ è la configurazione iniziale. Per $s < t$, la disgiunzione che vale nomina un'istruzione che non è un arresto, e impone che $c'_{s+1}$ sia la configurazione successiva. Per induzione, $c'_s$ è la configurazione dell'esecuzione dopo $s$ passi. Fin dice che l'esecuzione si ferma a $t$ con $m$ nel registro $0$.
:::

## Testimoni

Un'istanza vera di $\mathrm{Graph}_P$ ha un testimone, e un testimone è verificabile.

::: algorithm alg:ginc-witness (Costruire e verificare un testimone)
Ingresso: un programma $P$ e ingressi $n_1, \dots, n_k$. Uscita: $c$, $d$, $t$ e $m$ che soddisfano $\mathrm{Graph}_P$, oppure nulla quando $P$ non si ferma.

1. Esegui $P$. Se si ferma dopo $t$ passi con uscita $m$, scrivi l'esecuzione come un'unica sequenza di lunghezza $b(t + 1)$.
2. Trova $c$ e $d$ per la sequenza con l'@alg:inc-beta.
3. Verifica la parte limitata. Un atomo $B(i, u)$ è un resto. Un quantificatore $\exists u < S(c)$ il cui primo congiunto è $B(i, u)$ ha un solo candidato, $u = \beta(c, d, i)$. Il quantificatore $\forall s < t$ percorre $t$ valori.
:::

Il passo 3 è l'unico modo rapido. Il limite $S(c)$ ha migliaia di cifre, e la ricerca su tutti i valori sotto di esso, come nell'@alg:pa-delta-zero non terminerebbe mai. La risposta è la stessa, poiché $B(i, u)$ vale per un solo $u$. Questo listato di `examples/F5/arith` costruisce l'effetto dei passi 3 e 4.

```go file=examples/F5/arith/sigma.go region=effect
if in.Op == regm.Inc {
    return fol.Conj(Beta(l, Num(j+1)),
        Ex("u", fol.F("S", fol.V("c")), fol.Conj(Beta(a, u), Beta(b, fol.F("S", u)))))
}
zero := conj([]*fol.Formula{fol.Equals(u, Num(0)), Beta(b, Num(0)), Beta(l, Num(in.K))})
down := Ex("v", u, conj([]*fol.Formula{Beta(b, v), fol.Equals(fol.F("S", v), u), Beta(l, Num(j+1))}))
return Ex("u", fol.F("S", fol.V("c")), fol.Conj(Beta(a, u), fol.Disj(zero, down)))
```

Per il programma di addizione su $(2, 1)$ l'esecuzione richiede $11$ passi. Il testimone ha $d = 59!$, e $c$ ha $4891$ cifre. I test verificano i testimoni dei programmi di addizione, moltiplicazione e sottrazione troncata su ingressi piccoli, e verificano che un'uscita sbagliata fallisca.

## Insiemi $\Sigma_1$

::: theorem thm:ginc-ce-sigma-one (Gli insiemi r.e. sono $\Sigma_1$) {lean="none: the proof needs that the graphs of partial recursive functions are Sigma one, which this library has not stated yet"}
Un insieme $A \subseteq \mathbb{N}^k$ è ricorsivamente enumerabile esattamente quando è $\Sigma_1$. È decidibile esattamente quando $A$ e il suo complementare sono entrambi $\Sigma_1$.
:::

::: proof
Supponiamo che $\exists y_1 \cdots \exists y_n \, \varphi$ definisca $A$. Per l'@alg:pa-delta-zero, $\varphi$ definisce una relazione decidibile, e $A$ è la sua proiezione. Quindi $A$ è ricorsivamente enumerabile per la @prop:cenum-projection, usata tramite la funzione coppia (@alg:rgm-pair). Viceversa, sia $A$ il dominio della funzione di un programma $P$ (@def:cenum-ce). Allora $A$ è definito da $\exists y \, \mathrm{Graph}_P(x_1, \dots, x_k, y)$, che è $\Sigma_1$ dopo aver portato $\exists y$ nel blocco. La seconda affermazione segue dal @thm:cenum-complement, di nuovo tramite la funzione coppia.
:::

In particolare l'insieme di arresto $K$ (@def:halt-halting-set) è $\Sigma_1$. Sia $U$ il programma universale dell'@alg:halt-universal, e poniamo $\kappa(x) = \exists y \, \mathrm{Graph}_U(x, x, y)$. Allora $e \in K$ esattamente quando $\mathfrak{N} \models \kappa(\bar{e})$. Il Capitolo 10 prosegue il conto dei quantificatori: gli insiemi di questa sezione sono il primo livello di una gerarchia.

::: check chk:ginc-definable
1. Quanti atomi $B$ ha $\mathrm{Init}$ per un programma con registri da $0$ a $3$?
2. Perché i passi di $\mathrm{Graph}_P$ devono escludere le istruzioni di arresto?
3. Il complementare di $K$ è un insieme $\Sigma_1$?
:::
