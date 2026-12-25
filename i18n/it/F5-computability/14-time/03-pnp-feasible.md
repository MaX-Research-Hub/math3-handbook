---
title: Decidibile ma non trattabile
source: content/F5-computability/14-time/03-pnp-feasible.md
source_hash: "7adb8ead"
translator: agent
reviewed_by: ""
---

Nessuna funzione calcolabile limita il tempo delle esecuzioni che si fermano (@prop:halt-time-bound). Con un limite nell'ingresso, l'arresto diventa decidibile, ma è trattabile solo se il limite è in unario.

Codifichiamo una macchina di Turing $M$ mediante una parola $\langle M \rangle$ su $\{ 0, 1 \}$ che elenca le sue righe. Le righe di stati mai raggiunti non cambiano nulla, quindi ogni macchina ha codici arbitrariamente lunghi. Le parole su $\{ 0, 1, \# \}$ sono codificate con due bit per simbolo, il che cambia i tempi solo di un fattore costante. $\mathrm{bin}(t)$ è $t$ in binario.

::: definition def:pnp-bounded-halting (Arresto limitato) {lean="none: the definition uses a coding of machines as words, which this library has not stated yet"}
Il **problema dell'arresto limitato** è l'insieme
$$ \mathrm{BH} = \{ \langle M \rangle \# w \# 1^t : M \text{ si ferma su } w \text{ entro } t \text{ passi} \} . $$
$\mathrm{BH}_2$ è lo stesso insieme con $\mathrm{bin}(t)$ al posto di $1^t$.
:::

::: proposition prop:pnp-bounded-halting-decidable (Arresto limitato) {lean="none: the proof needs bounded halting, which this library has not stated yet"}
Sia $m$ la lunghezza dell'ingresso.

1. Una macchina a tre nastri decide $\mathrm{BH}$ in $O(m^2)$ passi, quindi $\mathrm{BH} \in \mathrm{P}$.
2. $\mathrm{BH}_2$ è decidibile, ma $\mathrm{BH}_2 \notin \mathrm{P}$.
:::

::: proof
1. La macchina copia $w$ sul nastro $2$, che rappresenta il nastro di $M$, conserva lo stato di $M$ sul nastro $3$ e fa scorrere un puntatore su $1^t$ sul nastro $1$. Per ogni passo di $M$ trova la riga corrispondente in $\langle M \rangle$ in $O(m)$ passi, la esegue sui nastri $2$ e $3$ e fa avanzare il puntatore. Risponde $1$ se $M$ si ferma prima che il puntatore esca dal blocco, e $0$ altrimenti. I passi da simulare sono al massimo $t \le m$.
2. Un contatore binario al posto del puntatore decide $\mathrm{BH}_2$. Supponiamo che una macchina $D$ decida $\mathrm{BH}_2$ in tempo $q(m)$ per un polinomio $q$. Sia $z(u) = u \# u \# 1 0^{|u|}$, che chiede se la macchina codificata da $u$ si ferma su $u$ entro $2^{|u|}$ passi. Sia $N$ una macchina che su $u$ scrive $z(u)$, di lunghezza $3|u| + 3$, ed esegue $D$ su questa parola. $N$ gira all'infinito se $D$ risponde $1$ e si ferma se risponde $0$, quindi, quando si ferma, impiega al massimo $p(|u|)$ passi per un polinomio $p$. Prendiamo un codice $u$ di $N$ con $p(|u|) < 2^{|u|}$. Se $D$ risponde $1$ su $z(u)$, allora $z(u) \in \mathrm{BH}_2$ e $N$ si ferma su $u$, ma $N$ gira all'infinito. Se $D$ risponde $0$, allora $N$ si ferma su $u$ entro $p(|u|) < 2^{|u|}$ passi, quindi $z(u) \in \mathrm{BH}_2$. Entrambi i casi sono impossibili.
:::

La dimostrazione è il ragionamento diagonale del @thm:halt-halting con un orologio (@fig:pnp-hierarchy). Con macchine che contano i propri passi, Hartmanis e Stearns ne ricavarono il teorema della gerarchia del tempo di D14 [@hartmanis1965].

::: figure fig:pnp-hierarchy {fig=f5-pnp-hierarchy width=1.0}
La macchina $N$ della dimostrazione che $\mathrm{BH}_2 \notin \mathrm{P}$, disegnata come la @fig:halt-diagonal. Entrambe le risposte di $D$ su $z(u)$ sono sbagliate per il codice $u$ di $N$.
:::

Un insieme fuori da P non deve per forza sembrare artificiale. L'aritmetica di Presburger è decidibile (@thm:pa-presburger-complete), ma ogni procedura di decisione per essa è lenta.

::: theorem thm:pnp-fischer-rabin (Fischer e Rabin, enunciato) {lean="none: the book states this result without a proof"}
Esiste un $c > 0$ tale che ogni macchina di Turing che decide $\mathfrak{N}_+ \models \sigma$ per gli enunciati $\sigma$ di $\mathcal{L}_+$ (@def:pa-presburger) impiega più di $2^{2^{c n}}$ passi su qualche enunciato di lunghezza $n$, per ogni $n$ abbastanza grande [@fischer1974].
:::

## Indovinare

Un insieme r.e. chiede che esista un $y$ in una relazione decidibile (@thm:cenum-equivalent-forms, forma 4). NP chiede un $y$ breve e una verifica rapida.

::: definition def:pnp-np (NP)
Un *verificatore* per $A \subseteq \{ 0, 1 \}^*$ è una macchina $V$ con un polinomio $p$. La macchina decide un insieme di parole $x \# y$ in tempo polinomiale, e $x \in A$ esattamente quando $V$ risponde $1$ su $x \# y$ per un certo $y \in \{ 0, 1 \}^*$ con $|y| \le p(|x|)$. NP è la classe degli insiemi con un verificatore, e coNP è la classe dei loro complementari. $A \le_p B$ se esiste una funzione $f$ calcolabile in tempo polinomiale tale che $f(x) \in B$ esattamente quando $x \in A$. Un insieme $B \in \mathrm{NP}$ è *NP-completo* se $A \le_p B$ per ogni $A \in \mathrm{NP}$, e gli insiemi coNP-completi sono definiti nello stesso modo.
:::

::: lean def:pnp-np
:::

::: proposition prop:pnp-np-sigma-one (NP è $\Sigma_1$ limitato) {lean="none: the proof is long and is left to a later pass"}
Per $A \subseteq \{ 0, 1 \}^*$ le seguenti condizioni sono equivalenti.

1. $A \in \mathrm{NP}$.
2. Esistono una macchina a un nastro $M$ e un polinomio $p$ tali che $x \in A$ esattamente quando $M$ si ferma su $x \# y$ entro $p(|x|)$ passi per un certo $y$ con $|y| = p(|x|)$.
:::

::: proof
(1 ⇒ 2) Sia $V$, con il polinomio $p_0$, un verificatore per $A$. Codifichiamo un certificato $y = b_1 \cdots b_k$ mediante la parola $y'$ che inizia con $1 b_1 \cdots 1 b_k\,0 0$ e continua con degli $0$, fino a una lunghezza fissa $p(|x|) \ge 2 p_0(|x|) + 2$. $M$ su $x \# y'$ legge al massimo $p_0(|x|) + 1$ coppie di $y'$. Se contengono il codice di qualche $y$, esegue $V$ su $x \# y$ e si ferma se $V$ risponde $1$. Altrimenti, o se $V$ risponde $0$, gira per sempre. $M$ non legge mai oltre la cella $2 p_0(|x|) + 2$ di $y'$, quindi per il @thm:pnp-multitape un polinomio $p$ abbastanza grande limita i suoi passi su un nastro.

(2 ⇒ 1) Su $x \# y$ la macchina $V$ risponde $0$ se $|y| \ne p(|x|)$. Altrimenti esegue $M$ su $x \# y$ con un contatore per $p(|x|)$ passi e risponde $1$ se $M$ si è fermata.
:::

::: check chk:pnp-feasible
1. Perché la funzione $1^t \mapsto \mathrm{bin}(t)$ è calcolabile in tempo polinomiale, mentre la funzione inversa no?
2. Nella dimostrazione che $\mathrm{BH}_2 \notin \mathrm{P}$, dove vengono usati i codici arbitrariamente lunghi?
3. La dimostrazione della parte 2 mostra che il problema dell'arresto è indecidibile?
:::
