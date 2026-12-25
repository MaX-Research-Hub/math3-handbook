---
title: "Collegamento: automati finiti"
source: content/F5-computability/02-turing-machines/06-turm-link-d2.md
source_hash: "009213f3"
translator: agent
reviewed_by: ""
---

## Automati come macchine di Turing {#sec:turm-automata-link link=D2}

Questa sezione collega il capitolo agli [[finite-automaton|automi finiti]] di D2 (@def:tfm-automaton), e il resto del volume non ne dipende. Un automa legge una parola una lettera alla volta, da sinistra a destra, e non conserva nulla se non il proprio stato. Una macchina di Turing può fare lo stesso: legge la lettera sotto la testina, si sposta a destra e non torna mai indietro. Quindi un automa è una macchina di Turing la cui testina si muove solo a destra, e la testina che può tornare indietro è ciò che la macchina aggiunge.

::: proposition prop:turm-automaton (Gli automi sono macchine di Turing che si muovono a destra) {lean="none: this library has no link yet between Mathlib's automata and the machines of this chapter"}
1. Sia $A$ un automa finito su $\Sigma$ con gli stati $S$, lo stato iniziale $s_0$ e le transizioni $\delta_A$. La macchina di Turing $M_A$ con gli stati $S$, lo stato iniziale $s_0$ e le righe $s, a \mapsto a, \mathrm{R}, \delta_A(s, a)$ per $s \in S$ e $a \in \Sigma$ funziona così: su ogni parola $w$ si ferma dopo $|w|$ passi, nello stato in cui $A$ termina su $w$.
2. Sia $M$ una macchina di Turing che sposta la propria testina a destra in ogni passo, e sia $H$ un insieme dei suoi stati. Le parole $w \in \Sigma^*$ su cui $M$ si ferma in uno stato di $H$ formano un [[regular-language|linguaggio regolare]].
:::

::: proof
1. Numera le lettere di $w$ come $a_1 \cdots a_n$, come fa D2, in modo che $a_i$ si trovi nella cella $i - 1$. Per induzione su $i$, dopo $i \le |w|$ passi la testina di $M_A$ si trova sulla cella $i$, il nastro contiene ancora $w$, e lo stato è lo stato $s_i$ in cui si trova $A$ dopo aver letto $a_1 \cdots a_i$. Dopo $|w|$ passi la testina è su una cella vuota, e $M_A$ non ha una riga per una cella vuota, quindi si ferma in $s_{|w|}$.
2. Sia $Q$ l'insieme degli stati di $M$. La testina legge ogni cella dell'ingresso una sola volta, la prima volta che ci arriva. Quindi l'esecuzione fino al momento in cui la testina lascia l'ingresso è determinata dalle lettere una alla volta. Costruisci un automa con gli stati $Q$ e una copia $[q]$ di ogni stato, che significa «$M$ si è fermata in $q$». Da $q$ sulla lettera $a$ va a $p$ se $\delta(q, a) = (b, \mathrm{R}, p)$, e a $[q]$ se $\delta(q, a)$ non è definita; da $[q]$ resta in $[q]$. Quando l'ingresso finisce nello stato $q$, la testina si trova su una cella vuota con solo celle vuote alla sua destra, quindi il resto dell'esecuzione non dipende da $w$. Si ferma entro $|Q|$ passi in uno stato $g(q)$, oppure ripete uno stato e non si ferma mai. Gli stati accettanti sono i $[q]$ con $q \in H$ e i $q$ per cui $g(q)$ è definita e appartiene a $H$.
:::

Quindi prendendo lo stato di arresto come risposta, le macchine che si muovono solo a destra accettano esattamente i linguaggi regolari. Una macchina che scrive la risposta sul nastro è altrettanto facile da costruire. Modifica le righe di $M_A$ per cancellare ogni lettera. Sulla cella vuota, aggiungi una riga che scrive $1$ in uno stato accettante e $0$ negli altri, e una riga che torna indietro sulla cella. La nuova macchina decide il linguaggio di $A$ in $|w| + 2$ passi. Quindi ogni linguaggio regolare è decidibile. La @fig:turm-automaton esegue $M_A$ per un automa con due stati.

::: figure fig:turm-automaton {fig=f5-turm-automaton width=1.0}
A sinistra, l'automa con gli stati $e$ e $o$ che accetta le parole su $\{ 0, 1 \}$ con un numero pari di $1$. A destra, l'esecuzione su $1001$ della macchina di Turing $M_A$ costruita a partire da esso. Il nastro non cambia mai e la testina non si gira mai, e l'esecuzione si ferma in $e$ dopo $4$ passi, quindi la parola è accettata.
:::

Il viceversa non vale. I palindromi su $\{ 0, 1 \}$ sono decidibili per la @prop:turm-palindromes, e non sono regolari. Supponiamo che un automa con $m$ stati li accettasse. Tra le $m + 1$ parole $0^i$ per $i = 0, \dots, m$, due parole $0^i$ e $0^j$ con $i < j$ portano lo stesso stato, per il principio dei cassetti. Da quello stato legge $1\,0^i$, quindi termina nello stesso stato su $0^i\,1\,0^i$ e su $0^j\,1\,0^i$. Le accetta entrambe o nessuna delle due. Ma la prima parola è un palindromo e la seconda no.

La dimostrazione mostra ciò che a un automa manca. Deve ricordare la prima metà della parola per confrontarla con la seconda metà, e $m$ stati conservano solo $m$ memorie diverse. Pal ha pure pochi stati, ma non ha bisogno di ricordare la parola: la parola resta sul nastro, e Pal torna indietro per rileggerla. Una macchina che può muoversi in entrambe le direzioni ma non può scrivere accetta comunque solo i linguaggi regolari, come dimostrarono Rabin e Scott, e indipendentemente Shepherdson, nel 1959 [@rabinscott1959; @shepherdson1959]. Ciò che guadagna è l'uso del nastro come memoria, e questo richiede sia la testina che si gira sia la testina che scrive.
