---
title: Superfici
source: content/G9-differential-topology/07-handle-decompositions/07-hndl-surfaces.md
source_hash: "e6323ac1"
translator: agent
reviewed_by: ""
---

G5 classifica le superfici chiuse con parole di poligoni (@thm:cw-classification). Questa sezione ottiene lo stesso elenco con strisce che scorrono su un disco. La dimostrazione è più breve e dà un diffeomorfismo e non soltanto un omeomorfismo.

## Strisce su un disco

Sia $\Sigma$ una superficie chiusa connessa. Per la @prop:hndl-one-zero-handle essa ammette una decomposizione con un disco $D$, alcune strisce e un coperchio. L'unione $A$ del disco e delle strisce ha un solo bordo, poiché il coperchio lo chiude.

Una striscia ha due *piedi* sulla circonferenza $\partial D$. Percorri una volta la circonferenza e scrivi una lettera per ogni piede. Il risultato è una parola ciclica in cui ogni lettera compare due volte, per esempio $a\,a$ oppure $a\,b\,a\,b$. Per ogni lettera annotiamo inoltre se la striscia è *diritta*, cioè se il disco con questa striscia è orientabile, oppure *attorta*. Per la @prop:hndl-isotopy la parola e i tipi determinano $A$ a meno di diffeomorfismo. La posizione di un piede si può spostare lungo la circonferenza con un'isotopia, purché non incontri un altro piede, e per ogni piede conta solo la direzione.

Due strisce $a$ e $b$ sono *intrecciate* se i loro piedi si alternano lungo la circonferenza, $a\,b\,a\,b$. Una lettera con due piedi vicini, $a\,a$, sta accanto al resto della superficie. Così per due parole $w_1$ e $w_2$ la superficie di $w_1w_2$ è la somma connessa sul bordo delle superfici di $w_1$ e $w_2$.

*Lo scorrimento.* Sia un piede di $a$ posto proprio accanto a un piede di $b$. Può scorrere lungo il bordo di $b$ fino all'altro piede di $b$. La @fig:hndl-surface-edges mostra il punto d'arrivo.

::: figure fig:hndl-surface-edges {fig=g9-hndl-surface-edges width=0.9}
I bordi di una striscia $b$ su un disco. Il bordo del disco è disegnato come una linea, e il disco sta sotto di essa. (a) Se $b$ è diritta, ogni bordo unisce il lato sinistro di un piede al lato destro dell'altro. (b) Se $b$ è attorta, un bordo unisce i due lati sinistri e l'altro i due lati destri.
:::

- Se $b$ è diritta, un piede a sinistra di un piede di $b$ arriva a destra dell'altro piede di $b$, e viceversa. Il tipo di $a$ resta invariato.
- Se $b$ è attorta, un piede a sinistra di un piede di $b$ arriva a sinistra dell'altro piede, e lo stesso vale per il lato destro. Il tipo di $a$ cambia, poiché ora $a$ percorre anche il mezzo giro di $b$.

::: lemma lem:hndl-three-bands (Una striscia attorta ne cambia due diritte) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
Un disco con una striscia attorta $c$ e due strisce diritte intrecciate $a$, $b$, con la parola $c\,c\,a\,b\,a\,b$, diventa con sei scorrimenti un disco con tre strisce attorte e la parola $c\,c\,b\,b\,a\,a$.
:::

::: proof
Nella tabella il piede che si muove è segnato da un cappello, e le strisce attorte sono elencate.

| Passo | Scorrimento | Parola dopo lo scorrimento | Attorte |
| --- | --- | --- | --- |
| iniziale | | $c\,c\,a\,b\,a\,b$ | $c$ |
| 1 | $a$ sopra $c$ | $c\,\hat{a}\,c\,b\,a\,b$ | $a, c$ |
| 2 | $b$ sopra $a$ | $c\,\hat{b}\,a\,c\,a\,b$ | $a, b, c$ |
| 3 | $c$ sopra $a$ | $c\,b\,\hat{c}\,a\,a\,b$ | $a, b$ |
| 4 | $b$ sopra $a$ | $c\,b\,c\,a\,\hat{b}\,a$ | $a$ |
| 5 | $b$ sopra $a$ | $c\,b\,c\,\hat{b}\,a\,a$ | $a, b$ |
| 6 | $c$ sopra $b$ | $c\,\hat{c}\,b\,b\,a\,a$ | $a, b, c$ |

Nel passo 1 il piede di $a$ sta a destra del secondo piede di $c$, e $c$ è attorta, così arriva a destra del primo piede. Nel passo 2 il primo piede di $b$ sta a sinistra del secondo piede di $a$. Nel passo 3 il secondo piede di $c$ sta a sinistra di quel piede di $a$. Nel passo 4 il secondo piede di $b$ sta a destra di quel piede, e nel passo 5 sta a sinistra. Nel passo 6 il secondo piede di $c$ sta a sinistra del secondo piede di $b$. Ognuno di questi sei scorrimenti avviene sopra una striscia attorta, così ognuno cambia il tipo della striscia che si muove.
:::

Un disco con una striscia attorta contiene un nastro di Möbius, quindi non è orientabile. Un insieme di strisce orientabile può avere solo strisce diritte.

## La classificazione

Sia $T_1$ la superficie di $a\,b\,a\,b$ con strisce diritte, e sia $M_1$ il nastro di Möbius, la superficie di $c\,c$ con una striscia attorta. Tutte e due hanno una sola circonferenza di bordo. Un coperchio trasforma $T_1$ in un toro e $M_1$ in $\mathbb{R}P^2$. Infatti per l'@ex:hndl-spheres il toro è un disco con due strisce e un coperchio. Le strisce sono diritte poiché il toro è orientabile, e sono intrecciate poiché altrimenti $A$ avrebbe tre circonferenze di bordo.

::: theorem thm:hndl-surfaces (Superfici chiuse a meno di diffeomorfismo) {lean="none: Mathlib has no classification of surfaces"}
Ogni superficie chiusa connessa è diffeomorfa a esattamente una delle superfici
$$ S^2 , \qquad \#^g \, T^2 \ (g \geq 1) , \qquad \#^h \, \mathbb{R}P^2 \ (h \geq 1) . $$ {#eq:hndl-surface-list}
I primi due tipi sono orientabili, con $\chi = 2$ e $\chi = 2 - 2g$. L'ultimo tipo non è orientabile, con $\chi = 2 - h$.
:::

::: proof
*Passo 1, blocchi.* Sia $A$ un disco con $k \geq 1$ strisce e con una sola circonferenza di bordo. Mostriamo che con scorrimenti si ottiene una parola composta da blocchi $c\,c$ con $c$ attorta e blocchi $a\,b\,a\,b$ con $a$, $b$ diritte.

Supponi che ci sia una striscia attorta $c$. Il disco con $c$ è un nastro di Möbius, e il suo bordo è una circonferenza. Tutte le altre strisce hanno i piedi su questa circonferenza. Con un'isotopia della circonferenza portiamo tutti questi piedi in un piccolo arco di essa contenuto in $\partial D$. Lungo il percorso essi scorrono sopra $c$. Ora la parola è $c\,c\,w$.

Supponi che tutte le strisce siano diritte. Prendine una, $a$. Il disco con $a$ è un anello. Se ogni altra striscia avesse tutti e due i piedi su una delle due circonferenze di bordo, allora $\partial A$ avrebbe almeno una componente per ognuna di queste due circonferenze. Quindi esiste una striscia $b$ con un piede su ogni circonferenza. Allora $a$ e $b$ sono intrecciate. Seguiamo il bordo del disco con $a$ e $b$. Parti dal lato sinistro del primo piede. Il suo bordo porta al lato destro del terzo piede, e poi $\partial D$ porta al lato sinistro del quarto piede. In ogni passo di questo tipo si passa dal lato sinistro di un piede al lato destro dell'altro piede della sua striscia, e lungo $\partial D$ al lato sinistro del piede successivo. Dopo quattro passi sono stati usati tutti e quattro i bordi, quindi si tratta di una circonferenza. Porta i piedi di tutte le altre strisce su questa circonferenza in un piccolo arco di $\partial D$. La parola è $a\,b\,a\,b\,w$.

In tutti e due i casi $A$ è la somma connessa sul bordo di un blocco e della superficie $A'$ di $w$. La somma connessa sul bordo di superfici con rispettivamente $r$ e $s$ circonferenze di bordo ha $r + s - 1$ circonferenze di bordo. Quindi $\partial A'$ è una circonferenza, e $A'$ ha meno strisce. Proseguiamo con $A'$. Gli scorrimenti dei piedi di $w$ non toccano i blocchi già pronti.

*Passo 2, un solo tipo.* L'ordine dei blocchi non conta. Un'isotopia della circonferenza di bordo sposta un arco con tutti i piedi di un blocco lungo gli altri blocchi, e alla fine il blocco ha la stessa parola, forse letta al contrario. Se c'è un blocco $c\,c$, lo usiamo con il @lem:hndl-three-bands per sostituire ogni blocco $a\,b\,a\,b$ con due blocchi di strisce attorte. Quindi $A$ è diffeomorfa a $\natural^g T_1$ oppure a $\natural^h M_1$, oppure è un disco.

*Passo 3, il coperchio.* Il coperchio è incollato con un diffeomorfismo di una circonferenza. Per l'@exr:tubn-two-discs esso è isotopo all'identità o a una riflessione, e una riflessione si prolunga al coperchio. Quindi per la @prop:hndl-isotopy $\Sigma$ è determinata da $A$. Il disco $A = D$ dà $S^2$.

Confrontiamo con la somma connessa. Nella superficie di $w_1 w_2$ con un coperchio, siano $A_1$ e $A_2$ le due metà di $D$ con le strisce di $w_1$ e di $w_2$, rese un po' più piccole. Il resto è una striscia di $D$ fra loro e il coperchio, che tocca la striscia lungo i suoi due bordi liberi. Quindi il resto è un anello con una circonferenza di bordo su $A_1$ e una su $A_2$. Questo è un collo, e $\Sigma$ è $A_1$ unita a $A_2$ lungo le loro circonferenze di bordo. Le superfici $A_i$ con un coperchio, private del coperchio, danno lo stesso risultato. L'applicazione di incollaggio non conta: una riflessione della parola $a\,b\,a\,b$ o $c\,c$ è un diffeomorfismo di $T_1$ o $M_1$ che inverte la circonferenza di bordo. Quindi $\natural^g T_1$ con un coperchio è $\#^g T^2$, e $\natural^h M_1$ con un coperchio è $\#^h \mathbb{R}P^2$.

*Passo 4, nessuna ripetizione.* Per l'@eq:hndl-euler una superficie con $k$ strisce ha $\chi = 1 - k + 1$, con $k = 2g$ oppure $k = h$. La superficie è orientabile esattamente quando tutte le strisce sono diritte. I numeri $\chi$ e l'orientabilità non cambiano con diffeomorfismi, e insieme determinano la posizione nell'elenco @eq:hndl-surface-list.
:::

Anche la caratteristica di Eulero e l'orientabilità sono invarianti per omeomorfismi (@cor:cw-distinct-surfaces). Quindi due superfici chiuse lisce omeomorfe sono diffeomorfe. In dimensione $4$ e in dimensione $7$ questo è falso, e il Capitolo 10 contiene un esempio in dimensione $7$.

::: example ex:hndl-surface-word (Trova la superficie)
Quattro strisce diritte hanno la parola $a\,b\,c\,d\,a\,b\,c\,d$. Contiamo le circonferenze di bordo. Numera i piedi da $0$ a $7$. Dal lato destro del piede $i$ si va lungo il disco al lato sinistro del piede $i + 1$. La sua striscia è diritta, quindi il suo bordo porta al lato destro del piede $i + 1 + 4$. Così il numero del piede cresce di $5$ modulo $8$ a ogni passo. Poiché $5$ è primo rispetto a $8$, una circonferenza usa tutti e otto i bordi. Un coperchio chiude la superficie, e $\chi = 1 - 4 + 1 = -2$. Tutte le strisce sono diritte, quindi è $T^2 \# T^2$.

Per tre strisce diritte $a\,b\,c\,a\,b\,c$ il passo è $4$ modulo $6$. Ci sono due circonferenze con tre bordi ognuna. Due coperchi danno $\chi = 1 - 3 + 2 = 0$, e la superficie è un toro.
:::

::: check chk:hndl-surfaces
1. Un disco ha due strisce intrecciate, tutte e due attorte, e un coperchio se possibile. Quante circonferenze di bordo ci sono, e che superficie è?
2. Quale superficie dell'elenco è $T^2 \# T^2 \# \mathbb{R}P^2$?
3. Dove il Passo 1 usa che $\partial A$ è connessa?
4. Gli scorrimenti del @lem:hndl-three-bands cambiano il numero delle circonferenze di bordo?
:::
