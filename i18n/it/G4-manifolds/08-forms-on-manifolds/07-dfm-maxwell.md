---
title: Le equazioni di Maxwell
source: content/G4-manifolds/08-forms-on-manifolds/07-dfm-maxwell.md
source_hash: "e48f88f2"
translator: agent
reviewed_by: ""
---

Un campo elettrico $E$ e un campo magnetico $B$ nello spazio sono due campi vettoriali su $\mathbb{R}^3$ che variano nel tempo $t$. Le quattro equazioni di Maxwell li legano tra loro, e con la densità di carica $\rho$ e la densità di corrente $J$. Nel linguaggio delle forme, $E$ e $B$ sono un'unica $2$-forma su $\mathbb{R}^4$, e le quattro equazioni diventano due: $dF = 0$ e $d{\star}F = j$. La @fig:dfm-maxwell mostra la forma come tabella, e la sua derivata.

Usiamo unità in cui la velocità della luce e le costanti del vuoto valgono $1$. Le coordinate di $\mathbb{R}^4$ sono $(t, x, y, z)$ e $E \cdot dx$ sta per $E_x \, dx + E_y \, dy + E_z \, dz$.

::: figure fig:dfm-maxwell {fig=g4-dfm-maxwell width=1.0}
La forma del campo elettromagnetico. (a) Le componenti $F_{\mu\nu} = F(e_\mu, e_\nu)$ di $F$ nell'@eq:dfm-maxwell-form come tabella antisimmetrica $4 \times 4$ nell'ordine $(t, x, y, z)$. La riga e la colonna di $t$ contengono il campo elettrico $E$, e il blocco di $x$, $y$, $z$ contiene il campo magnetico $B$. (b) Le quattro componenti della $3$-forma $dF$. Il coefficiente di $dx \wedge dy \wedge dz$ è $\operatorname{div} B$, e i coefficienti di $dy \wedge dz \wedge dt$, $dz \wedge dx \wedge dt$ e $dx \wedge dy \wedge dt$ sono le componenti di $\operatorname{curl} E + \partial_t B$.
:::

## Il campo come 2-forma

Nella @sec:dfm-exterior-derivative un campo vettoriale $B$ su $\mathbb{R}^3$ dava la forma di flusso $\Phi_B$, e un campo vettoriale $E$ dava la forma di lavoro $\omega_E = E \cdot dx$. Su $\mathbb{R}^4$ le due si combinano in un'unica forma.

La **forma del campo elettromagnetico** dei campi $E$ e $B$ è la $2$-forma su $\mathbb{R}^4$
$$ F = B_x \, dy \wedge dz + B_y \, dz \wedge dx + B_z \, dx \wedge dy + (E \cdot dx) \wedge dt . $$ {#eq:dfm-maxwell-form}
Le sue sei componenti sono le tre di $B$ e le tre di $E$, come nel riquadro (a) della @fig:dfm-maxwell. Lo spazio $\Lambda^2((\mathbb{R}^4)^*)$ ha dimensione $\binom{4}{2} = 6$ per la @prop:dfm-wedge-basis, quindi ogni $2$-forma su $\mathbb{R}^4$ è la forma del campo di esattamente una coppia $(E, B)$.

::: proposition prop:dfm-maxwell (Le equazioni omogenee di Maxwell) {lean="none: this library has not stated it yet"}
Siano $E$ e $B$ campi lisci su un insieme aperto di $\mathbb{R}^4$ e sia $F$ la loro forma di campo. Allora
$$ dF = (\operatorname{div} B) \, dx \wedge dy \wedge dz + \sum_{\mathrm{cyc}} (\operatorname{curl} E + \partial_t B)_x \, dy \wedge dz \wedge dt , $$ {#eq:dfm-maxwell-df}
dove la somma è estesa agli ordini ciclici $(x, y, z)$, $(y, z, x)$ e $(z, x, y)$. Quindi $dF = 0$ se e solo se
$$ \operatorname{div} B = 0 , \qquad \operatorname{curl} E + \partial_t B = 0 . $$
:::

::: proof
In $d(B_x \, dy \wedge dz)$ sopravvivono solo $\partial_x B_x \, dx$ e $\partial_t B_x \, dt$ di $dB_x$. Il primo dà $\partial_x B_x \, dx \wedge dy \wedge dz$. Il secondo dà $\partial_t B_x \, dt \wedge dy \wedge dz = \partial_t B_x \, dy \wedge dz \wedge dt$, poiché spostare $dt$ oltre due fattori non produce segno. In $d(E_x \, dx \wedge dt)$ sopravvivono solo $\partial_y E_x$ e $\partial_z E_x$. Danno $-\partial_y E_x \, dx \wedge dy \wedge dt$ e $\partial_z E_x \, dz \wedge dx \wedge dt$. Lo stesso vale negli ordini ciclici. Raccogliendo il coefficiente di $dy \wedge dz \wedge dt$ ottieni $\partial_y E_z - \partial_z E_y + \partial_t B_x$, la componente $x$ di $\operatorname{curl} E + \partial_t B$. Gli altri coefficienti si ottengono nello stesso modo. Le quattro $3$-forme di base sono indipendenti, e questo dimostra l'ultima affermazione.
:::

La prima equazione dice che non esistono cariche magnetiche. La seconda è la legge di Faraday: un campo magnetico che varia nel tempo genera un campo elettrico attorno a un laccio. La dimostrazione è l'@eq:dfm-grad-curl-div in quattro dimensioni.

## La stella di Hodge e le sorgenti

Le altre due equazioni richiedono la metrica dello spazio e del tempo. La metrica di Minkowski $-dt^2 + dx^2 + dy^2 + dz^2$ ha la sua stella di Hodge, definita da $\alpha \wedge \star\beta = \langle \alpha, \beta \rangle \, \mathrm{vol}$ con $\mathrm{vol} = dt \wedge dx \wedge dy \wedge dz$ e $\langle dt, dt \rangle = -1$. La metrica non è definita positiva, quindi questa estende la @def:wedge-hodge-star di A2 a un prodotto scalare non definito positivo. Sulle $2$-forme di $\mathbb{R}^4$ è l'applicazione lineare definita da
$$ {\star}(dy \wedge dz) = -\, dx \wedge dt , \qquad {\star}(dx \wedge dt) = dy \wedge dz , $$ {#eq:dfm-minkowski-star}
e vale lo stesso negli ordini ciclici. Quindi ${\star}F$ è $F$ con $E$ sostituito da $-B$ e $B$ sostituito da $E$, e ${\star}{\star}F = -F$. La carica e la corrente si combinano nella $3$-forma
$$ j = \rho \, dx \wedge dy \wedge dz - (J_x \, dy \wedge dz + J_y \, dz \wedge dx + J_z \, dx \wedge dy) \wedge dt . $$
Per l'@eq:dfm-maxwell-df con $E$ e $B$ sostituiti, $d{\star}F$ ha coefficiente $\operatorname{div} E$ in $dx \wedge dy \wedge dz$ e le componenti di $\partial_t E - \operatorname{curl} B$ nelle altre tre. Quindi $d{\star}F = j$ è la coppia
$$ \operatorname{div} E = \rho , \qquad \operatorname{curl} B - \partial_t E = J . $$
Queste sono la legge di Gauss e la legge di Ampère con la correzione di Maxwell. Poiché $d^2 = 0$, l'equazione $d{\star}F = j$ impone $dj = 0$. Un breve calcolo dà
$$ dj = -(\partial_t \rho + \operatorname{div} J) \, dx \wedge dy \wedge dz \wedge dt , $$ {#eq:dfm-charge}
quindi $dj = 0$ è la conservazione della carica, $\partial_t \rho + \operatorname{div} J = 0$. Il termine $\partial_t E$, la corrente di spostamento di Maxwell, rende le equazioni coerenti con questa legge.

Una carica puntiforme statica $q$ nell'origine ha campo $E = q \, p / (4\pi r^3)$ e $B = 0$. A un tempo fissato, la parte spaziale di ${\star}F$ è la forma di flusso di $E$, che è $q \sigma / 4\pi$ con $\sigma$ la forma chiusa della @prop:dfm-area-form-closed. Il suo integrale su ogni sfera centrata nell'origine vale $q$, per l'area $4\pi$ di $S^2$.

## Potenziali {#sec:dfm-maxwell-link-n2 link=N2}

Su tutto $\mathbb{R}^4$, che è stellato, la forma chiusa $F$ è esatta per il @thm:poincare-lemma-forms. Quindi $F = dA$ per una $1$-forma $A$, il potenziale. Scrivi $A = -\phi \, dt + A_x \, dx + A_y \, dy + A_z \, dz$, con una funzione $\phi$ e un campo $\vec{A} = (A_x, A_y, A_z)$. Allora
$$ dA = \Phi_{\operatorname{curl} \vec{A}} + \big( (-\nabla\phi - \partial_t \vec{A}) \cdot dx \big) \wedge dt , $$
quindi $B = \operatorname{curl} \vec{A}$ ed $E = -\nabla\phi - \partial_t \vec{A}$. Questi sono il potenziale scalare e il [[vector-potential|potenziale vettoriale]] di N2. Il potenziale non è unico. Per ogni funzione $f$ su $\mathbb{R}^4$, il potenziale $A + df$ dà lo stesso campo, poiché $d(df) = 0$. Questo cambio di $A$ è una trasformazione di gauge. Il pacchetto verifica sia $dF = 0$ per $F = dA$ sia la libertà di gauge nelle sue $20$ prove.

Su un insieme aperto che non è stellato, una $F$ chiusa può non avere un potenziale. Un monopolo magnetico di intensità $g$ nell'origine avrebbe $B = g \, p / r^3$ ed $E = 0$. Allora $F = g \sigma$ su $(\mathbb{R}^3 \setminus \{0\}) \times \mathbb{R}$, che è chiusa e non esatta, per la @sec:dfm-closed-exact.

::: check chk:dfm-maxwell
1. Scrivi la forma del campo $F$ dei campi costanti $E = (0, 0, 1)$ e $B = (0, 0, 2)$. Si ha $dF = 0$?
2. Trova un potenziale $A$ per $F = 2 \, dx \wedge dy$, il campo magnetico costante $B = (0, 0, 2)$.
3. Calcola ${\star}{\star}(dx \wedge dt)$ usando l'@eq:dfm-minkowski-star.
:::
