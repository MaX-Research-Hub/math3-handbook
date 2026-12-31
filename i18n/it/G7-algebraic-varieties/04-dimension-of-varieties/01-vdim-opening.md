---
title: Due equazioni nello spazio
source: content/G7-algebraic-varieties/04-dimension-of-varieties/01-vdim-opening.md
source_hash: "2f2a9d90"
translator: agent
reviewed_by: ""
---

## Di quante equazioni ha bisogno una curva?

Un polinomio non costante in $x, y, z$ ha come insieme degli zeri una superficie. Una curva ne richiede di più. L'asse $z$ è l'insieme degli zeri di $x$ e $y$, quindi due equazioni bastano per una retta. Due equazioni bastano sempre per una curva, e due equazioni danno sempre una curva?

Alla seconda domanda la risposta è no, per un motivo che possiamo vedere.

::: example ex:vdim-plane-line (Un piano che sopravvive a due equazioni)
Sia $X = V(xz, yz) \subseteq \mathbb{A}^3$. Per l'@ex:avar-plane-line le sue componenti sono il piano $z = 0$ e la retta $x = y = 0$. I polinomi $xz$ e $yz$ hanno il fattore comune $z$, e questo fattore dà il piano. Gli altri fattori $x$ e $y$ non hanno un fattore comune e danno la retta.

Ora taglia in due passi. La superficie $V(xz)$ è composta dai piani $x = 0$ e $z = 0$. Sul piano $x = 0$ la funzione $yz$ non è $0$, e taglia questo piano nelle due rette $y = 0$ e $z = 0$. Sul piano $z = 0$ la funzione $yz$ è $0$ ovunque, quindi non taglia via niente.
:::

L'esempio mostra la regola che dimostreremo. Un'equazione su una varietà *irriducibile* ha due possibilità. O vale su tutta la varietà, oppure ogni componente del suo insieme degli zeri ha una dimensione in meno. Nel secondo caso l'insieme degli zeri può anche essere vuoto. Su una varietà riducibile ogni componente decide per sé. Quindi le dimensioni vanno contate sulle componenti.

Questo limita anche il numero di equazioni dal basso. Supponi che una curva in $\mathbb{A}^3$ sia l'insieme degli zeri di $m$ polinomi. Ogni passo abbassa la dimensione di una componente al più di uno, quindi $m \ge 2$. La domanda successiva è se $m = 2$ basta.

## Una curva con tre quadriche

Il Capitolo 2 ha studiato la cubica sghemba in $\mathbb{P}^3$ (@def:pvar-twisted-cubic), l'insieme dei punti $[s^3 : s^2t : st^2 : t^3]$. Nelle coordinate $x, y, z, w$ è l'insieme degli zeri comuni di tre quadriche (@prop:pvar-twisted-cubic):
$$ xz - y^2 , \qquad xw - yz , \qquad yw - z^2 . $$ {#eq:vdim-three-quadrics}
Due qualsiasi di esse hanno una retta comune che non sta sulla curva (@prop:pvar-two-quadrics). Quindi se prendiamo le equazioni da questo elenco, ce ne vogliono tutte e tre.

Ma nessuno ci obbliga a prendere le quadriche da questo elenco. Nella @sec:vdim-computing sostituiamo due delle quadriche con una cubica, e allora due equazioni definiscono la curva. Quindi «di quante equazioni ha bisogno la curva» e «quanti polinomi generano il suo ideale» sono due domande, con risposte $2$ e $3$.

## Che cosa deve fare una dimensione?

Prima di definire la dimensione di una varietà, raccogliamo quello che vogliamo da essa.

- Un punto ha dimensione $0$, e $\mathbb{A}^n$ e $\mathbb{P}^n$ hanno dimensione $n$.
- Per un sottospazio lineare è la dimensione dell'algebra lineare.
- Una parte aperta non vuota di una varietà irriducibile ha la stessa dimensione di tutta la varietà.
- La dimensione di un prodotto è la somma delle dimensioni.
- Un'applicazione con fibre finite non alza la dimensione.

La prima richiesta esclude il numero dei punti: su un campo infinito una retta e un piano hanno lo stesso numero di punti. L'ultima richiesta mostra che gli insiemi non bastano. Esiste una biiezione tra una retta e un piano come applicazione di insiemi, ma non è un morfismo. Una dimensione deve usare le funzioni o la topologia della varietà. Cominciamo dalla topologia.

::: check chk:vdim-opening
1. Trova le componenti di $V(xz, yz, z^2 - z) \subseteq \mathbb{A}^3$. Quali dimensioni ti aspetti?
2. Trova due polinomi in $k[x, y, z]$ il cui insieme degli zeri comuni sia vuoto, e due senza fattore comune il cui insieme degli zeri comuni contenga tre rette distinte.
3. Quali punti della retta $x = y = 0$ in $\mathbb{P}^3$ stanno sulla cubica sghemba, e quali delle tre quadriche si annullano su questa retta?
:::
