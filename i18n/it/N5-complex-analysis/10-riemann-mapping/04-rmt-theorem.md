---
title: Il teorema di rappresentazione conforme di Riemann
source: content/N5-complex-analysis/10-riemann-mapping/04-rmt-theorem.md
source_hash: "35b00841"
translator: agent
reviewed_by: ""
---

Riemann enunciò il teorema nella sua tesi del 1851 e lo dimostrò con un ragionamento in cui più tardi si trovò una lacuna. In questa sezione lo enunciamo, dimostriamo la parte di unicità e traiamo le conseguenze. La dimostrazione dell'esistenza occupa la sezione successiva.

## L'enunciato

::: theorem thm:rmt-riemann-mapping (Teorema di rappresentazione conforme di Riemann) {lean="none: rests on prop:rmt-extremal and prop:rmt-onto"}
Sia $U \ne \mathbb{C}$ una regione semplicemente connessa e sia $a \in U$. Esiste un'unica applicazione conforme $f$ di $U$ su $\mathbb{D}$ tale che $f(a) = 0$ e $f'(a) > 0$.
:::

Chiamiamo il @thm:rmt-riemann-mapping **teorema di rappresentazione conforme di Riemann** e $f$ l'*applicazione di Riemann* di $U$ con punto base $a$. Le condizioni $f(a) = 0$ e $f'(a) > 0$ normalizzano l'applicazione. Senza di esse ci sarebbero altre applicazioni: se $f$ va bene, va bene anche $T \circ f$ per ogni automorfismo $T$ del disco. Il numero $f'(a)$ misura quanto è grande $U$ visto da $a$. Il suo inverso $1/f'(a)$ è il *raggio conforme* di $U$ in $a$: per il disco $D(a, R)$ l'applicazione è $(z - a)/R$ e il raggio conforme è $R$.

L'ipotesi $U \ne \mathbb{C}$ è necessaria. Un'applicazione conforme $f \colon \mathbb{C} \to \mathbb{D}$ sarebbe una funzione intera limitata, quindi costante per il teorema di Liouville (@thm:cif-liouville), e una costante non è iniettiva.

## Unicità

::: theorem thm:rmt-uniqueness (Unicità dell'applicazione normalizzata)
Siano $f_1$ e $f_2$ applicazioni conformi di una regione $U$ su $\mathbb{D}$ tali che $f_1(a) = f_2(a) = 0$ e $f_1'(a) > 0$, $f_2'(a) > 0$. Allora $f_1 = f_2$.
:::

::: proof
L'applicazione $T = f_2 \circ f_1^{-1}$ è un'applicazione conforme di $\mathbb{D}$ su $\mathbb{D}$ con $T(0) = 0$. Per il @thm:conf-disc-automorphisms è una rotazione, $T(w) = e^{i\theta} w$. Per la regola della catena e per la @prop:conf-inverse,
$$ e^{i\theta} = T'(0) = \frac{f_2'(a)}{f_1'(a)} > 0 , $$
quindi $e^{i\theta} = 1$ e $f_2 = T \circ f_1 = f_1$.
:::

::: lean thm:rmt-uniqueness
:::

## Conseguenze

Il teorema classifica le regioni semplicemente connesse. L'equivalenza conforme è una relazione di equivalenza (@def:conf-equivalent, @prop:conf-inverse) e il teorema colloca ogni regione semplicemente connessa diversa da $\mathbb{C}$ nella classe di $\mathbb{D}$.

::: corollary cor:rmt-two-classes (Due classi) {lean="none: rests on thm:rmt-riemann-mapping"}
Due regioni semplicemente connesse qualsiasi, diverse da $\mathbb{C}$, sono conformemente equivalenti. A meno di equivalenza conforme esistono esattamente due regioni semplicemente connesse, $\mathbb{C}$ e $\mathbb{D}$.
:::

::: proof
Se $U$ e $V$ sono semplicemente connesse e diverse da $\mathbb{C}$, siano $f$ e $g$ applicazioni conformi di $U$ e di $V$ su $\mathbb{D}$. Allora $g^{-1} \circ f$ è un'applicazione conforme di $U$ su $V$. La regione $\mathbb{C}$ non è equivalente a $\mathbb{D}$ per il teorema di Liouville, come sopra.
:::

La topologia non vede la differenza tra le due classi: l'applicazione $z \mapsto \frac{z}{1 + |z|}$ è un omeomorfismo di $\mathbb{C}$ su $\mathbb{D}$. La differenza è analitica. Gli automorfismi di una regione semplicemente connessa $U \ne \mathbb{C}$ sono le applicazioni $f^{-1} \circ T \circ f$ con $T$ automorfismo del disco, quindi formano gruppi con la stessa struttura per tutte queste regioni (@exr:rmt-automorphisms).

Per molte regioni l'applicazione si può scrivere esplicitamente. Il Capitolo 9 contiene la trasformazione di Cayley per il semipiano superiore, l'esponenziale per le strisce e le potenze per i settori. Si compongono con le applicazioni $\varphi_a(z) = \frac{z - a}{1 - \bar a z}$ (@prop:conf-phi) e danno applicazioni normalizzate.

::: example ex:rmt-slit-disc (Il disco tagliato)
Sia $U = \mathbb{D} \setminus (-1, 0]$, come nella @fig:rmt-opening. La radice principale manda $U$ sul semidisco destro e $u = i \sqrt z$ lo trasforma nel semidisco superiore $\{ |u| < 1 , \ \operatorname{Im} u > 0 \}$. La trasformazione di Möbius $u \mapsto \frac{1 + u}{1 - u}$ manda il segmento $(-1, 1)$ sull'asse reale positivo e la semicirconferenza superiore sull'asse immaginario positivo, quindi manda il semidisco superiore sul primo quadrante. Il quadrato manda il quadrante sul semipiano superiore $\mathbb{H}$ e la trasformazione di Cayley manda $\mathbb{H}$ su $\mathbb{D}$. La composizione
$$ g(z) = \frac{v - i}{v + i} , \qquad v = \Big( \frac{1 + i\sqrt z}{1 - i\sqrt z} \Big)^2 , $$ {#eq:rmt-slit-disc}
è un'applicazione conforme di $U$ su $\mathbb{D}$. Per normalizzare in $a = 1/2$, poni $f = e^{i\theta} \varphi_{g(a)} \circ g$, con $\theta$ scelto in modo che $f'(a) > 0$.
:::

Il teorema vale anche per regioni per cui non è nota alcuna formula, per esempio l'interno di un poligono con molti lati o di una curva con vertici in un insieme denso di punti. In quei casi l'applicazione va calcolata, e la @sec:rmt-computing mostra come.

::: check chk:rmt-theorem
Trova l'applicazione di Riemann del semipiano superiore $\mathbb{H}$ con punto base $i$ e il suo raggio conforme in $i$.
:::
