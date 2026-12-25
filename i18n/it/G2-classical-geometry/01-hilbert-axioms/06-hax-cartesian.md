---
title: Il modello cartesiano
source: content/G2-classical-geometry/01-hilbert-axioms/06-hax-cartesian.md
source_hash: "691959ac"
translator: agent
reviewed_by: ""
---

Finora gli assiomi hanno avuto modelli piccoli e nessuno grande. Questa sezione verifica che $\mathbb{R}^2$ sia un piano di Hilbert, il che dimostra la coerenza degli assiomi se lo sono i numeri reali. Poi cambia una relazione per mostrare che il criterio LAL non segue dagli altri assiomi.

::: theorem thm:hax-cartesian-model (Il piano cartesiano) {lean="none: the proof needs a check of each axiom of a Hilbert plane in coordinates, and it is long"}
Siano i punti gli elementi di $\mathbb{R}^2$ e siano le rette gli insiemi $\{ (x, y) : ax + by = c \}$ con $(a, b) \ne (0, 0)$. Sia $B$ compreso tra $A$ e $C$ quando $B = A + t(C - A)$ per un certo $t$ con $0 < t < 1$. Siano congruenti i segmenti che hanno la stessa lunghezza $\lVert B - A \rVert$, e congruenti gli angoli che hanno la stessa misura, dove l'angolo $\angle BAC$ ha misura $\arccos \frac{(B - A) \cdot (C - A)}{\lVert B - A \rVert \, \lVert C - A \rVert}$ in gradi. Questo è un piano di Hilbert, con una misura in gradi, in cui valgono l'assioma di Playfair e l'assioma di Archimede.
:::

::: proof
Incidenza. Due punti distinti appartengono a esattamente una retta: i coefficienti $(a, b, c)$ soddisfano due equazioni lineari, e le soluzioni formano una retta per l'origine di $\mathbb{R}^3$, che dà un solo insieme. Una retta contiene infiniti punti, e $(0, 0)$, $(1, 0)$, $(0, 1)$ non sono allineati.

Ordine. Una retta è l'immagine di $s \mapsto P + s\mathbf{v}$ per un punto $P$ su di essa e un vettore $\mathbf{v} \ne \mathbf{0}$. Un punto è compreso tra altri due esattamente quando il suo valore di $s$ è compreso tra i loro valori. Quindi B1, B2 e B3 sono fatti sull'ordine di $\mathbb{R}$. Per l'assioma di Pasch, sia $\ell$ la retta $f(x, y) = 0$ con $f(x, y) = ax + by - c$. Allora
$$f(A + t(C - A)) = (1 - t) f(A) + t f(C),$$
Quindi per $A$ e $C$ fuori da $\ell$, il segmento $AC$ incontra $\ell$ esattamente quando $f(A)$ e $f(C)$ hanno segni opposti. Se $\ell$ incontra $AB$, allora $f(A)$ e $f(B)$ hanno segni opposti, e $f(C) \ne 0$ ha il segno di uno dei due e il segno opposto dell'altro. Quindi $\ell$ incontra $AC$ oppure $BC$.

Congruenza. Per C1, sia data la semiretta con origine $C$ e direzione il versore $\mathbf{u}$. I suoi punti sono $C + s\mathbf{u}$ con $s \ge 0$, alla distanza $s$ da $C$, quindi $s = \lVert B - A \rVert$ dà l'unico punto. C2 e C5 valgono perché la congruenza significa uguaglianza di numeri. Per C3, se $B = A + t(C - A)$, allora $\lVert B - A \rVert = t \lVert C - A \rVert$ e $\lVert C - B \rVert = (1 - t)\lVert C - A \rVert$, quindi le lunghezze si sommano lungo un segmento. Per C4, ruotiamo la direzione della semiretta degli angoli $+\theta$ e $-\theta$; per $0 < \theta < 180$ esattamente una delle due nuove semrette sta dal lato dato. Per C6, il prodotto scalare dà il teorema del coseno
$$\lVert C - B \rVert^2 = \lVert B - A \rVert^2 + \lVert C - A \rVert^2 - 2 \lVert B - A \rVert \, \lVert C - A \rVert \cos \angle BAC.$$
Quindi due lati e l'angolo compreso fissano il terzo lato. I tre lati fissano poi i coseni degli altri due angoli, per lo stesso teorema.

La misura nell'enunciato ha le quattro proprietà di una misura in gradi. Le parallele a $ax + by = c$ sono le rette $ax + by = c'$ con $c' \ne c$, ed esattamente una di esse passa per un punto dato fuori dalla retta, quindi l'assioma di Playfair vale. L'assioma di Archimede vale perché i numeri reali hanno la stessa proprietà.
:::

La dimostrazione ha un secondo uso. Mostra come ogni assioma dipenda dai numeri reali. In C1 ci serve la lunghezza $\lVert B - A \rVert$ come coordinata sulla semiretta, e questo richiede radici quadrate.

::: example ex:hax-rational-not-hilbert (Il piano razionale non è un piano di Hilbert)
Nel piano razionale dell'@ex:hax-rational-plane, con la relazione «stare fra» di $\mathbb{R}^2$, valgono gli assiomi di incidenza e di ordine, con le stesse dimostrazioni. C1 non vale. Sulla semiretta da $(0, 0)$ per $(1, 1)$, il punto alla distanza $1$ da $(0, 0)$ è $(1/\sqrt{2}, 1/\sqrt{2})$, che non è razionale.
:::

Gli assiomi di Hilbert di incidenza, ordine e congruenza non bastano nemmeno a far intersecare le circonferenze. Esistono piani di Hilbert con l'assioma di Playfair in cui una retta per un punto interno a una circonferenza non la incontra, e due circonferenze che dovrebbero incontrarsi non lo fanno [@greenberg2010]. Il quinto gruppo di assiomi di Hilbert colma queste lacune. L'assioma di Archimede è uno di essi, e l'altro è un assioma di completezza. Esso afferma che non si possono aggiungere nuovi punti e nuove rette al piano in modo che il sistema più grande soddisfi ancora gli altri assiomi. Con tutti e cinque i gruppi c'è un solo modello.

::: theorem thm:hax-categorical (Un modello) {lean="none: the statement uses the axiom of completeness, which this library has not defined yet"}
Ogni piano di Hilbert che soddisfa l'assioma di Playfair, l'assioma di Archimede e l'assioma di completezza è isomorfo al piano cartesiano del @thm:hax-cartesian-model.
:::

Non dimostriamo questo. La dimostrazione definisce un prodotto tra segmenti e lo usa per costruire un campo a partire dai segmenti di una retta [@hartshorne2000, Capitolo 4]. L'assioma di Archimede fa di questo campo un sottocampo di $\mathbb{R}$, e l'assioma di completezza lo fa coincidere con tutto $\mathbb{R}$.

## Il piano del taxi

Tieni i punti, le rette, la relazione «stare fra» e la congruenza degli angoli di $\mathbb{R}^2$, e cambia la congruenza dei segmenti: sia $AB \cong CD$ quando $d_T(A, B) = d_T(C, D)$, per la [distanza del taxi]{.idx}
$$d_T(P, Q) = \lvert p_1 - q_1 \rvert + \lvert p_2 - q_2 \rvert.$$
Questa è la distanza che percorre un taxi in una città con isolati quadrati [@krause1975].

::: proposition prop:hax-taxicab-sas (LAL è indipendente) {lean="none: the statement uses the taxicab plane, which this library has not defined yet"}
Il piano del taxi soddisfa gli assiomi di incidenza e di ordine e gli assiomi da C1 a C5, e non soddisfa il criterio LAL.
:::

::: proof
Solo la congruenza dei segmenti è cambiata, quindi solo C1, C2 e C3 richiedono una verifica. Sulla semiretta $C + s\mathbf{u}$, $s \ge 0$, la distanza $d_T(C, C + s\mathbf{u}) = s (\lvert u_1 \rvert + \lvert u_2 \rvert)$ cresce da $0$ in modo proporzionale a $s$, quindi C1 vale. C2 vale perché anche qui la congruenza è uguaglianza di numeri. Per C3, su un segmento la distanza $d_T$ è anch'essa proporzionale al parametro $t$, quindi le lunghezze si sommano.

Per LAL, prendiamo i triangoli della @fig:hax-taxicab. Nel primo, $A = (0, 0)$, $B = (-1, 1)$ e $C = (1, 1)$. Nel secondo, $A' = (0, 0)$, $B' = (0, 2)$ e $C' = (2, 0)$. Entrambi hanno un angolo retto in $A$ e in $A'$, e $d_T(A, B) = d_T(A, C) = d_T(A', B') = d_T(A', C') = 2$. Ma $d_T(B, C) = 2$ e $d_T(B', C') = 4$.
:::

::: figure fig:hax-taxicab {fig=g2-hax-taxicab width=1}
Il criterio LAL non vale per la distanza del taxi. (a) I cateti del triangolo rettangolo in $A$ hanno lunghezza del taxi 2, e anche il terzo lato. (b) I cateti del triangolo rettangolo in $A'$ hanno lunghezza 2 anch'essi, ma il terzo lato ha lunghezza 4.
:::

Quindi il LAL è indipendente dagli altri assiomi di un piano di Hilbert: non vale nel piano del taxi e vale in $\mathbb{R}^2$. Per questo Hilbert lo ha preso come assioma.

::: check chk:hax-cartesian
1. Calcola $d_T((1, 2), (-2, 4))$ e la distanza euclidea degli stessi due punti.
2. La retta $2x - y = 1$ incontra il segmento da $(0, 0)$ a $(2, 1)$? Usa il criterio dei segni della dimostrazione dell'assioma di Pasch.
3. Nel piano del taxi, trova il punto sulla semiretta da $(0, 0)$ per $(1, 2)$ alla distanza del taxi $6$ da $(0, 0)$.
:::
