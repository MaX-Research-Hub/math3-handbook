---
title: Rette perpendicolari
source: content/S14-linear-functions/05-parallel-perpendicular/02-ppl-perpendicular.md
source_hash: "37e6dcc6"
translator: agent
reviewed_by: ""
---

Un muratore appoggia una piastrella quadrata su un disegno a griglia. Un lato della piastrella segue la retta $y = 2x$, che sale di 2 per ogni passo verso destra. Il lato successivo deve partire dal vertice ad angolo retto. Quale pendenza ha? Molti pensano che sia $-2$, perché il lato deve «andare nel verso opposto». Un disegno mostra che $-2$ è sbagliato: le rette $y = 2x$ e $y = -2x$ si incontrano con un angolo ben diverso da un angolo retto. In questa sezione troviamo la pendenza corretta ruotando un triangolo di pendenza.

## Rotazione attorno a un punto

Ricorda da S12 che una rotazione attorno a un punto $P$ conserva lunghezze e angoli. Una rotazione di un quarto di giro è una rotazione di un angolo retto. Ruotiamo sempre in senso antiorario, nel verso opposto alle lancette di un orologio. Una rotazione di un quarto di giro cambia le quattro direzioni della griglia: verso destra diventa verso l'alto, verso l'alto diventa verso sinistra, verso sinistra diventa verso il basso, e verso il basso diventa verso destra.

::: proposition prop:ppl-turn (Un quarto di giro sulla griglia)
Sia $P = (p, q)$ un punto e siano $u$ e $v$ dei numeri. Il quarto di giro attorno a $P$ porta il punto $A = (p + u, q + v)$ nel punto $A' = (p - v, q + u)$.
:::

::: proof
Sia $E = (p + u, q)$. Per andare da $P$ ad $A$ possiamo andare da $P$ a $E$, uno spostamento orizzontale di $u$, e poi da $E$ ad $A$, uno spostamento verticale di $v$. La rotazione trasforma il percorso $P, E, A$ in un percorso $P, E', A'$ con le stesse lunghezze e lo stesso angolo nel vertice.

Lo spostamento orizzontale da $P$ a $E$ è $u$ verso destra quando $u > 0$ e $-u$ verso sinistra quando $u < 0$. La rotazione trasforma «verso destra» in «verso l'alto» e «verso sinistra» in «verso il basso». Quindi $P E'$ è uno spostamento verticale di $u$: in entrambi i casi $E' = (p, q + u)$.

Lo spostamento verticale da $E$ ad $A$ è $v$ verso l'alto quando $v > 0$ e $-v$ verso il basso quando $v < 0$. La rotazione trasforma «verso l'alto» in «verso sinistra» e «verso il basso» in «verso destra». Quindi $E' A'$ è uno spostamento orizzontale di $-v$: in entrambi i casi $A' = (p - v, q + u)$. Quando $u$ o $v$ vale 0, uno spostamento è nullo, ma la formula resta la stessa.
:::

La @fig:ppl-turn mostra la proposizione per $P = (2, 1)$, $u = 2$ e $v = 4$. Il triangolo di pendenza $PEA$ si trasforma nel triangolo congruente $PE'A'$, e $A = (4, 5)$ va in $A' = (-2, 3)$.

::: figure fig:ppl-turn {fig=s14-ppl-turn width=0.6}
Un quarto di giro attorno a $P = (2, 1)$. Il triangolo di pendenza con la variazione orizzontale 2 e la variazione verticale 4 si trasforma in un triangolo congruente con un lato verticale di 2 e un lato orizzontale di 4 verso sinistra. Il punto $(4, 5)$ va in $(-2, 3)$, e l'angolo in $P$ tra i due lati lunghi è un angolo retto.
:::

La retta $PA$ ha pendenza $\frac{4}{2} = 2$. La retta ruotata $PA'$ ha pendenza $\frac{3 - 1}{-2 - 2} = \frac{2}{-4} = -\tfrac{1}{2}$. La nuova pendenza non è $-2$. È $-\tfrac{1}{2}$: la frazione si capovolge e il segno cambia.

## L'opposto del reciproco

::: definition def:ppl-neg-recip (Opposto del reciproco) {lean="none: the school name for the number minus one over a, for a number a that is not zero"}
Sia $a$ un numero con $a \neq 0$. L'**opposto del reciproco** di $a$ è il numero $-\tfrac{1}{a}$.
:::

Per trovarlo, si capovolge il numero, come per il reciproco, e se ne cambia il segno. Alcuni esempi:

1. L'opposto del reciproco di 2 è $-\tfrac{1}{2}$.
2. L'opposto del reciproco di $-\tfrac{3}{4}$ è $\tfrac{4}{3}$.
3. L'opposto del reciproco di 1 è $-1$, e l'opposto del reciproco di $-1$ è 1.
4. Il numero 0 non ha opposto del reciproco, perché $\tfrac{1}{0}$ non è un numero.

Un numero moltiplicato per il suo opposto del reciproco dà sempre $-1$, perché $a \times (-\tfrac{1}{a}) = -1$. Inoltre l'opposto del reciproco di $-\tfrac{1}{a}$ è di nuovo $a$: si capovolge di nuovo la frazione e si cambia di nuovo il segno.

## Il teorema

::: theorem thm:ppl-perp (Rette perpendicolari e pendenze)
Sia $L_1$ una retta di pendenza $m_1$ e sia $L_2$ una retta di pendenza $m_2$. Allora $L_1$ e $L_2$ sono perpendicolari esattamente quando
$$m_1 \times m_2 = -1.$$
In altre parole, quando $m_1 \neq 0$, le rette sono perpendicolari esattamente quando $m_2$ è l'opposto del reciproco di $m_1$.
:::

::: proof
Mostriamo prima che le due rette si incontrano in entrambi i casi. Due rette perpendicolari si intersecano, per definizione. Se $m_1 \times m_2 = -1$, allora $m_1 \neq m_2$, perché $m_1 \times m_1$ non è mai negativo. Quindi le rette si intersecano per il @thm:ppl-parallel. Sia $P = (p, q)$ il punto in cui si intersecano.

Il punto $A = (p + 1, q + m_1)$ appartiene a $L_1$, perché la pendenza da $P$ ad $A$ è $\frac{m_1}{1} = m_1$. Per la @prop:ppl-turn, il quarto di giro attorno a $P$ porta $A$ in $A' = (p - m_1, q + 1)$. La rotazione trasforma la semiretta da $P$ per $A$ nella semiretta da $P$ per $A'$, quindi l'angolo $APA'$ è un angolo retto. Sia $K$ la retta per $P$ e $A'$. Allora $K$ è perpendicolare a $L_1$ in $P$. Per S12, per $P$ passa esattamente una retta perpendicolare a $L_1$. Quindi $L_2$ è perpendicolare a $L_1$ esattamente quando $L_2 = K$.

Caso $m_1 = 0$. Allora $A' = (p, q + 1)$ e $K$ è la retta verticale per $P$. La retta $L_2$ ha una pendenza, quindi non è verticale, e $L_2 \neq K$. Quindi $L_2$ non è perpendicolare a $L_1$. Inoltre $m_1 \times m_2 = 0 \neq -1$. Entrambi i membri dell'enunciato del teorema sono falsi.

Caso $m_1 \neq 0$. La pendenza di $K$ da $P$ ad $A'$ è $\frac{(q + 1) - q}{(p - m_1) - p} = \frac{1}{-m_1} = -\tfrac{1}{m_1}$. Le rette $L_2$ e $K$ passano entrambe per $P$. Per il Capitolo 4, sono la stessa retta esattamente quando hanno la stessa pendenza, cioè quando $m_2 = -\tfrac{1}{m_1}$. Moltiplicando per $m_1$, questa condizione diventa $m_1 \times m_2 = -1$. Quindi $L_2$ è perpendicolare a $L_1$ esattamente quando $m_1 \times m_2 = -1$.
:::

Il teorema riguarda le rette che hanno una pendenza. Una retta orizzontale $y = k$ e una retta verticale $x = h$ sono comunque perpendicolari, come i due assi. Il teorema non può dirlo, perché la retta verticale non ha pendenza.

## Usare il teorema

::: example ex:ppl-perp (Le rette sono perpendicolari?)
Decidi se $y = 2x - 1$ e $x + 2y = 8$ sono perpendicolari. La @fig:ppl-perp mostra le due rette.

Passo 1. La prima retta ha pendenza 2.

Passo 2. Risolvi la seconda equazione rispetto a $y$: $2y = -x + 8$, quindi $y = -\tfrac{1}{2}x + 4$. La sua pendenza è $-\tfrac{1}{2}$.

Passo 3. Moltiplica le pendenze: $2 \times (-\tfrac{1}{2}) = -1$.

Passo 4. Per il @thm:ppl-perp le rette sono perpendicolari. Si intersecano dove $2x - 1 = -\tfrac{1}{2}x + 4$, cioè $\tfrac{5}{2}x = 5$, quindi $x = 2$ e $y = 3$.
:::

::: figure fig:ppl-perp {fig=s14-ppl-perp width=0.55}
Le rette $y = 2x - 1$ e $y = -\tfrac{1}{2}x + 4$ si intersecano in $(2, 3)$ con un angolo retto. Le loro pendenze, 2 e $-\tfrac{1}{2}$, hanno prodotto $-1$.
:::

Possiamo verificare l'angolo retto anche con l'inverso del teorema di Pitagora di S12. Prendi il punto d'intersezione $P = (2, 3)$, il punto $A = (3, 5)$ sulla prima retta e il punto $B = (4, 2)$ sulla seconda retta. Con la distanza nel piano cartesiano di S12, $PA^{2} = 1^{2} + 2^{2} = 5$, $PB^{2} = 2^{2} + 1^{2} = 5$ e $AB^{2} = 1^{2} + 3^{2} = 10$. Poiché $5 + 5 = 10$, l'angolo in $P$ è un angolo retto. Due dimostrazioni diverse danno la stessa risposta.

::: example ex:ppl-not-perp (Un controesempio)
Le rette $y = 2x$ e $y = \tfrac{1}{2}x$ passano entrambe per l'origine. Le loro pendenze sono reciproche, ma hanno lo stesso segno, e il loro prodotto è $2 \times \tfrac{1}{2} = 1$, non $-1$. Quindi le rette non sono perpendicolari. Entrambe salgono verso destra, quindi l'angolo tra loro è minore di un angolo retto. Anche le rette $y = 2x$ e $y = -2x$ non sono perpendicolari: il prodotto delle loro pendenze è $-4$.
:::

::: pitfall pit:ppl-half-rule (Metà della regola)
Per una retta perpendicolare a una retta con pendenza 3, Mai scrive la pendenza $-3$, e Nam scrive la pendenza $\tfrac{1}{3}$. Hanno fatto metà del lavoro ciascuno. Mai ha cambiato il segno ma non ha capovolto il numero, e Nam ha capovolto il numero ma non ha cambiato il segno. La pendenza corretta è $-\tfrac{1}{3}$. Verifica con il prodotto: $3 \times (-3) = -9$ e $3 \times \tfrac{1}{3} = 1$, mentre $3 \times (-\tfrac{1}{3}) = -1$.
:::

::: check chk:ppl-perp
1. Scrivi l'opposto del reciproco di 5, $-\tfrac{2}{7}$, $\tfrac{1}{4}$ e $-1$.
2. Dove porta il quarto di giro attorno a $(1, 2)$ il punto $(4, 3)$?
3. Quali di queste rette sono perpendicolari a $y = \tfrac{2}{3}x + 1$: $y = -\tfrac{2}{3}x$, $y = -\tfrac{3}{2}x + 5$, $y = \tfrac{3}{2}x - 1$, $3x + 2y = 4$?
4. Perché la regola «il prodotto delle pendenze è $-1$» non si applica alle rette $y = 4$ e $x = -1$? Queste rette sono perpendicolari?
:::
