---
title: Una circonferenza per ogni anello
source: content/G13-schemes/12-functor-of-points/01-fop-opening.md
source_hash: "a94440d0"
translator: agent
reviewed_by: ""
---

## Soluzioni in un anello

Per un anello $A$ sia
$$ C(A) = \{ (x, y) \in A^2 : x^2 + y^2 = 1 \} . $$ {#eq:fop-circle}
L'insieme $C(\mathbb{R})$ è la circonferenza unitaria, e $C(\mathbb{Z})$ ha solo i quattro elementi $(\pm 1, 0)$ e $(0, \pm 1)$. Gli insiemi $C(\mathbb{F}_{13})$ e $C(\mathbb{Z}/8)$ della @fig:fop-opening sono finiti. Un omomorfismo $\varphi : A \to B$ induce un'applicazione $C(A) \to C(B)$, $(x, y) \mapsto (\varphi(x), \varphi(y))$, perché $\varphi$ rispetta somme e prodotti. Quindi gli insiemi $C(A)$ non sono isolati. Per esempio, la riduzione $\mathbb{Z} \to \mathbb{F}_{13}$ manda i quattro punti interi in quattro dei dodici punti.

Sulla circonferenza reale possiamo sommare gli angoli. Le formule di addizione per coseno e seno dicono che il punto $(x, y)$ di angolo $s$ e il punto $(u, v)$ di angolo $t$ hanno somma
$$ (x, y) \cdot (u, v) = (xu - yv,\ xv + yu) . $$ {#eq:fop-circle-law}
Questa formula non ha bisogno di angoli. In ogni anello vale l'identità
$$ (xu - yv)^2 + (xv + yu)^2 = (x^2 + y^2)(u^2 + v^2) , $$ {#eq:fop-two-squares}
come si vede moltiplicando. Quindi l'@eq:fop-circle-law è un'operazione su $C(A)$ per ogni $A$. È la moltiplicazione degli elementi $x + yt$ e $u + vt$ nell'anello $A[t]/(t^2 + 1)$. Perciò è associativa e commutativa. L'elemento neutro è $(1, 0)$, e per l'@eq:fop-circle-law
$$ (x, y) \cdot (x, -y) = (x^2 + y^2,\ 0) = (1, 0) . $$
Quindi ogni $C(A)$ è un gruppo abeliano, e ogni applicazione $C(A) \to C(B)$ è un omomorfismo di gruppi.

::: example ex:fop-circle-13 (La circonferenza su due anelli finiti)
1. In $\mathbb{F}_{13}$ si ha $5^2 = -1$. Quindi $x^2 + y^2 = (x + 5y)(x - 5y)$, e $u = x + 5y$ è un'unità per ogni punto della circonferenza, con inversa $x - 5y$. Si recupera $x = (u + u^{-1})/2$ e $y = (u - u^{-1})/10$. L'applicazione $(x, y) \mapsto x + 5y$ rispetta i prodotti, poiché $5$ gioca il ruolo di $t$. Perciò è un isomorfismo di gruppi
$$ C(\mathbb{F}_{13}) \to \mathbb{F}_{13}^\times , $$
e $C(\mathbb{F}_{13})$ è ciclico con $12$ elementi. Il numero $2$ genera $\mathbb{F}_{13}^\times$. Corrisponde al punto $(11, 6)$, e le potenze di questo punto percorrono tutti e dodici.
2. In $\mathbb{Z}/8$ i quadrati sono $0, 1, 4$. Le uniche somme di due quadrati uguali a $1$ sono $1 + 0$ e $0 + 1$. Un numero dispari ha quadrato $1$, e $0$ e $4$ hanno quadrato $0$. Quindi $C(\mathbb{Z}/8)$ consta di $4 \cdot 2 + 2 \cdot 4 = 16$ punti. La riduzione a $C(\mathbb{Z}/2) = \{ (1, 0), (0, 1) \}$ manda otto punti in ciascuno dei due.
:::

## La soluzione da cui derivano tutte le altre

Per l'@ex:schm-solutions i punti di $C(A)$ sono i punti con valori in $A$ dello schema $X = \operatorname{Spec} B$ con
$$ B = \mathbb{Z}[x, y]/(x^2 + y^2 - 1) . $$
La coppia $(x, y)$ delle due variabili è se stessa una soluzione: è un elemento di $C(B)$. È la più generale. Per ogni anello $A$ e ogni soluzione $(a, b) \in C(A)$ esiste esattamente un omomorfismo $B \to A$ che manda $(x, y)$ in $(a, b)$. Nel linguaggio di F6 è un [[universal-element|elemento universale]] del funtore $C$.

Questo spiega perché una sola formula funziona in tutti gli anelli. La legge @eq:fop-circle-law è una regola per le due soluzioni universali $(x, y)$ e $(u, v)$ nell'anello
$$ B \otimes_{\mathbb{Z}} B = \mathbb{Z}[x, y, u, v]/(x^2 + y^2 - 1,\ u^2 + v^2 - 1) , $$
e ogni coppia di soluzioni in ogni anello è immagine di questa coppia. Un'identità tra polinomi va verificata una sola volta, in quest'anello.

Lo schema $X$ è uno spazio con infiniti punti, con curve e punti chiusi sopra ogni numero primo. Il funtore $C$ è una regola dagli anelli agli insiemi. Il primo obiettivo di questo capitolo è vedere che entrambi contengono la stessa informazione. Il secondo obiettivo è partire da una regola. Per esempio, sia $P(A)$ l'insieme dei sottomoduli di $A^4$ che sono piani in un senso opportuno. Esiste uno schema i cui punti con valori in $A$ siano $P(A)$? Non è data nessun'equazione, quindi serve un metodo.

::: check chk:fop-opening
1. Elenca $C(\mathbb{F}_3)$ e dimostra che è un gruppo ciclico. Quale elemento lo genera?
2. Quanti elementi ha $C(\mathbb{F}_5)$?
3. Quali elementi di $C(\mathbb{Z}/8)$ vanno in $(1, 0)$ in $C(\mathbb{Z}/4)$? Verifica che formano un sottogruppo.
4. La formula $(x, y) \mapsto (x^2 - y^2, 2xy)$ è un'applicazione $C(A) \to C(A)$ per ogni anello $A$. Quale applicazione è sugli angoli?
:::
