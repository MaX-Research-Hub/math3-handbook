---
title: Il genere e la classificazione delle superfici
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/05-ggb-genus.md
source_hash: "a288b59f"
translator: agent
reviewed_by: ""
---

Prendi una sfera, taglia due piccoli buchi rotondi e unisci i bordi dei buchi con un tubo. Il risultato somiglia a un toro. Ogni tubo è un manico.

## Incollaggio di regioni

Il teorema di Gauss-Bonnet dà una regola per $\chi$ quando incolliamo due regioni lungo i loro bordi, senza bisogno di una triangolazione comune.

::: lemma lem:ggb-gluing (Incollaggio di regioni)
Siano $R_1$ e $R_2$ regioni regolari di una superficie orientata. Supponi che $R_1 \cap R_2$ sia l'unione di alcune curve di bordo di $R_1$, che queste siano anche curve di bordo di $R_2$ e che siano curve chiuse lisce. Allora $R = R_1 \cup R_2$ è una regione regolare e
$$ \chi(R) = \chi(R_1) + \chi(R_2) . $$ {#eq:ggb-gluing}
:::

::: proof
Vicino a una curva comune $C$, la regione $R_1$ sta da un lato di $C$ e $R_2$ dall'altro. Quindi $C$ sta dentro $R$, e le curve di bordo di $R$ sono le altre curve di bordo di $R_1$ e di $R_2$. Quindi $R$ è una regione regolare. Sommiamo l'@eq:ggb-gauss-bonnet-region per $R_1$ e per $R_2$. Ogni regione sta a sinistra del suo bordo orientato positivamente, quindi le due regioni percorrono $C$ in versi opposti. Quindi gli integrali di $\kappa_g$ lungo $C$ si cancellano, come nella dimostrazione del @thm:ggb-gauss-bonnet-region. Una curva liscia non ha angoli esterni diversi da $0$. Gli integrali di $K$ su $R_1$ e $R_2$ hanno per somma l'integrale su $R$, poiché $C$ ha area $0$. Quello che resta è l'@eq:ggb-gauss-bonnet-region per $R$, con $2\pi(\chi(R_1) + \chi(R_2))$ al secondo membro. Per il @thm:ggb-chi-invariant questo vale $2\pi\chi(R)$.
:::

Per esempio, la sfera unitaria è una fascia tra due paralleli incollata a due calotte. Il lemma dà $2 = \chi(\text{fascia}) + 1 + 1$, quindi una fascia ha $\chi = 0$, come abbiamo trovato nell'@ex:ggb-region-worked. Nello stesso modo, sia $P_k$ la sfera unitaria senza l'interno di $k$ calotte disgiunte. Allora $S^2$ è $P_k$ incollata a $k$ calotte, quindi
$$ \chi(P_k) = 2 - k . $$ {#eq:ggb-holes}

## I manici e il genere

::: definition def:ggb-genus (Manico e genere)
Sia $S$ una superficie compatta e connessa. Un **manico** di $S$ è una regione regolare $H \subseteq S$ con due curve di bordo lisce e con la proprietà seguente. Un diffeomorfismo da un intorno di $H$ a un intorno della fascia $Z = \{ x^2 + y^2 = 1, \ 0 \le z \le 1 \}$ del cilindro manda $H$ su $Z$. La superficie $S$ ha **genere** $g$ se contiene $g$ manici disgiunti $H_1, \dots, H_g$ con la proprietà seguente. Senza gli interni dei manici, $S$ è diffeomorfa, nello stesso senso, alla sfera con $2g$ buchi $P_{2g}$.
:::

La sfera ha genere $0$, senza manici. Il toro di rotazione ha genere $1$: la sua metà interna $\cos v \le 0$ è un manico e la sua metà esterna $\cos v \ge 0$ è una fascia, diffeomorfa a $P_2$. Un cubo attraversato da un foro quadrato, con gli spigoli arrotondati, ha genere $1$.

Per ogni $g \ge 1$ esiste una superficie $\Sigma_g$ di genere $g$ in $\mathbb{R}^3$. Prendi $g$ tori di rotazione con i centri sull'asse $x$, ognuno così vicino al successivo da sovrapporsi, e arrotonda gli spigoli dove si incontrano. La @fig:ggb-genus mostra queste superfici per $g = 0, 1, 2, 3$. La parete interna di ogni buco è un manico e il resto è una sfera con $2g$ buchi.

::: figure fig:ggb-genus {fig=g3-ggb-genus width=1.0}
Superfici chiuse di genere $0$, $1$, $2$ e $3$. La fascia più scura sulla parete interna di ogni buco è un manico. Senza i manici, ogni superficie è una sfera con $2g$ buchi. Sotto ogni superficie c'è la sua caratteristica di Eulero $2 - 2g$ e la sua curvatura totale $4\pi(1 - g)$.
:::

::: proposition prop:ggb-genus-chi (Genere e caratteristica di Eulero)
Una superficie compatta e connessa di genere $g$ ha $\chi(S) = 2 - 2g$. Quindi il suo genere è determinato da $S$ e
$$ \iint_S K\,dA = 4\pi(1 - g) . $$ {#eq:ggb-genus-total}
:::

::: proof
Ogni manico $H_i$ ha $\chi(H_i) = \chi(Z) = 0$, per il @thm:ggb-chi-invariant e la parte 4 dell'@ex:ggb-chi-values. Il resto $P$ di $S$ ha $\chi(P) = \chi(P_{2g}) = 2 - 2g$, per il @thm:ggb-chi-invariant e l'@eq:ggb-holes. Incolliamo i manici a $P$ uno alla volta. Ogni manico incontra il resto lungo le sue due curve di bordo, che sono lisce. Per il @lem:ggb-gluing ogni passo aggiunge $0$, quindi $\chi(S) = 2 - 2g$. Allora $g = (2 - \chi(S))/2$ dipende solo da $S$, e il @thm:ggb-gauss-bonnet dà l'@eq:ggb-genus-total.
:::

::: lean prop:ggb-genus-chi
:::

I conteggi sulle superfici fatte di cubetti nella @sec:ggb-discrete mostrano la stessa legge per le maglie. Un conteggio dei triangoli spiega perché un manico costa $2$. Rimuovi da una superficie triangolata due triangoli che non si toccano e unisci i loro bordi con un tubo fatto di sei triangoli, come le facce laterali di un prisma. Il tubo non aggiunge vertici. Aggiunge $3$ spigoli per il lungo, $3$ diagonali e $6$ triangoli, mentre $2$ triangoli spariscono. Quindi $V - E + F$ cambia di $0 - 6 + 4 = -2$.

## La classificazione

Ogni superficie compatta è una sfera con manici? Sì, e questo enunciato è la **classificazione delle superfici compatte**. La trovarono nell'Ottocento Möbius [@mobius1863] e altri. Qui la enunciamo; la dimostrazione è in G5.

::: theorem thm:ggb-classification (Classificazione delle superfici compatte)
Ogni superficie compatta e connessa in $\mathbb{R}^3$ ha un genere $g \ge 0$. Due superfici compatte e connesse in $\mathbb{R}^3$ sono diffeomorfe se e solo se hanno lo stesso genere, o equivalentemente la stessa caratteristica di Eulero.
:::

Una superficie compatta in $\mathbb{R}^3$ è orientabile [@samelson1969], quindi l'ipotesi di orientazione di questo capitolo non esclude nessuna di queste superfici. Il teorema insieme alla @prop:ggb-genus-chi dice che $\chi(S)$ assume solo i valori $2, 0, -2, -4, \dots$, e che questo unico numero decide la forma di $S$ a meno di diffeomorfismo.

::: proposition prop:ggb-positive-sphere (Con curvatura positiva c'è solo la sfera)
Una superficie compatta e connessa con $K > 0$ in tutti i punti è diffeomorfa alla sfera.
:::

::: proof
La curvatura totale è positiva, quindi $\chi(S) > 0$ per il @thm:ggb-gauss-bonnet. Per il @thm:ggb-classification $S$ ha un genere $g$, e $2 - 2g > 0$ per la @prop:ggb-genus-chi. Quindi $g = 0$, e per la @def:ggb-genus la superficie $S$ è diffeomorfa a $P_0 = S^2$.
:::

## Geodetiche chiuse su una superficie a curvatura positiva

Sul toro di rotazione due meridiani $u = u_1$ e $u = u_2$ sono geodetiche chiuse che non si incontrano. Sulla sfera unitaria due circonferenze massime si incontrano sempre. La proposizione seguente dice che per $K > 0$ succede sempre come sulla sfera.

::: proposition prop:ggb-closed-geodesics-meet (Le geodetiche chiuse si incontrano quando K > 0)
Sia $S$ una superficie compatta e connessa con $K > 0$. Allora due geodetiche chiuse semplici qualsiasi di $S$ si incontrano.
:::

::: proof
Sia prima $\boldsymbol{\gamma}$ una geodetica chiusa semplice. Per la @prop:ggb-positive-sphere esiste un diffeomorfismo $\psi$ da $S$ a $S^2$. Scegliamo un punto $\mathbf{q}$ di $S^2$ che non sta su $\psi(\boldsymbol{\gamma})$. La proiezione stereografica da $\mathbf{q}$ manda $S^2 \setminus \{\mathbf{q}\}$ sul piano (@prop:rsf-stereographic) e manda $\psi(\boldsymbol{\gamma})$ su una curva chiusa semplice. Per il [[jordan-curve-theorem|teorema della curva di Jordan]] (@thm:jordan-curve) il piano privato di questa curva ha due parti connesse, l'interno e l'esterno, e la curva è il bordo di ognuna. Quindi $S$ privata di $\boldsymbol{\gamma}$ ha due parti connesse, una delle quali contiene il punto $\psi^{-1}(\mathbf{q})$, e le loro chiusure $R_1$ e $R_2$ sono regioni regolari con un'unica curva di bordo $\boldsymbol{\gamma}$. Su $\boldsymbol{\gamma}$ vale $\kappa_g = 0$ e non ci sono angoli esterni, quindi il @thm:ggb-gauss-bonnet-region dà $\iint_{R_i} K\,dA = 2\pi\chi(R_i)$. Tutti e due gli integrali sono positivi, quindi $\chi(R_1) \ge 1$ e $\chi(R_2) \ge 1$. La loro somma è $\frac{1}{2\pi}\iint_S K\,dA = \chi(S) = 2$. Quindi
$$ \iint_{R_1} K\,dA = \iint_{R_2} K\,dA = 2\pi . $$ {#eq:ggb-half-curvature}
Ogni geodetica chiusa semplice taglia $S$ in due regioni con curvatura totale $2\pi$.

Ora supponiamo che $\boldsymbol{\gamma}$ e $\boldsymbol{\delta}$ siano geodetiche chiuse semplici che non si incontrano. Siano $Q_1$ e $Q_2$ le due regioni di $\boldsymbol{\delta}$. L'insieme connesso $\boldsymbol{\gamma}$ sta in una delle due parti di $S$ privata di $\boldsymbol{\delta}$. Numeriamole in modo che $\boldsymbol{\gamma}$ non incontri $Q_1$. Allora $Q_1$ è un insieme connesso che non incontra $\boldsymbol{\gamma}$, quindi sta nell'interno di $R_1$ o di $R_2$, diciamo di $R_1$. L'insieme $Q_1$ è compatto e non incontra $\boldsymbol{\gamma}$, quindi qualche intorno di $\boldsymbol{\gamma}$ non incontra $Q_1$. Questo intorno contiene punti dell'interno di $R_1$, poiché $\boldsymbol{\gamma}$ è il bordo dell'interno di $R_1$. Quindi $R_1 \setminus Q_1$ contiene un insieme aperto non vuoto $W$. Poiché $K > 0$,
$$ \iint_{R_1} K\,dA \ge \iint_{Q_1} K\,dA + \iint_{W} K\,dA > \iint_{Q_1} K\,dA . $$
Per l'@eq:ggb-half-curvature tutti e due i membri di questa disuguaglianza valgono $2\pi$: contraddizione. Quindi $\boldsymbol{\gamma}$ e $\boldsymbol{\delta}$ si incontrano.
:::

::: example ex:ggb-genus-worked (Esempio svolto: la curvatura di una superficie di genere 2)
Sia $S$ una superficie di genere $2$, come la terza superficie della @fig:ggb-genus. Allora $\chi(S) = 2 - 4 = -2$, e il @thm:ggb-gauss-bonnet dà $\iint_S K\,dA = -4\pi$, qualunque sia la forma di $S$. La superficie ha punti con $K > 0$ (@thm:gcv-compact-elliptic). Sia $A \ge 0$ l'integrale di $K$ sulla parte dove $K > 0$. Allora l'integrale di $K$ sulla parte dove $K < 0$ è $-4\pi - A$, quindi è al più $-4\pi$. In realtà $A \ge 4\pi$, come spiega l'@exr:ggb-genus-two-total, e allora la parte dove $K < 0$ ha un totale al più $-8\pi$.
:::

::: pitfall pit:ggb-genus-holes
Il genere conta i manici, non i buchi come li intendiamo di solito. La regione $P_k$ ha $k$ buchi, ma non è una superficie compatta, poiché ha curve di bordo, e non ha genere. La superficie di una tazza con un manico ha genere $1$: senza il manico la superficie è una sfera con due buchi, e il manico li chiude.
:::

::: check chk:ggb-genus
1. Una superficie compatta ha $\iint K\,dA = -12\pi$. Qual è il suo genere?
2. Usa il @lem:ggb-gluing per trovare $\chi$ della sfera unitaria privata degli interni di tre calotte disgiunte.
3. Due meridiani del toro non si incontrano. Perché questo non contraddice la @prop:ggb-closed-geodesics-meet?
:::
