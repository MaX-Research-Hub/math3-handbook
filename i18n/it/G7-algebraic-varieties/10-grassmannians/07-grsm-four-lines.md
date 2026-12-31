---
title: Quattro rette
source: content/G7-algebraic-varieties/10-grassmannians/07-grsm-four-lines.md
source_hash: "c10ded82"
translator: agent
reviewed_by: ""
---

## Il teorema

Riprendiamo la domanda della @sec:grsm-opening. Siano $L_1, \dots, L_4$ rette in $\mathbb{P}^3$ con coordinate di Plücker $p_1, \dots, p_4 \in k^6$. Una retta $p$ incontra tutte e quattro se e solo se
$$ Q(p) = 0 \quad \text{e} \quad B(p_1, p) = B(p_2, p) = B(p_3, p) = B(p_4, p) = 0 . $$ {#eq:grsm-system}
I numeri $b_{ij} = B(p_i, p_j)$ indicano quali delle quattro rette si incontrano a due a due. Con questi numeri formiamo
$$ x = b_{12}b_{34} , \quad y = b_{13}b_{24} , \quad z = b_{14}b_{23} , \qquad \Delta = x^2 + y^2 + z^2 - 2xy - 2yz - 2zx . $$ {#eq:grsm-delta}
Se moltiplichiamo uno dei vettori $p_i$ per $c \in k^*$, allora $x$, $y$ e $z$ vengono moltiplicati per $c$ e $\Delta$ per $c^2$. Quindi la condizione $\Delta \ne 0$ dipende solo dalle rette.

::: theorem thm:grsm-four-lines (Quattro rette) {lean="none: Mathlib has no Grassmannian G(2, 4) as a variety, so the two lines that meet four general lines have no statement there"}
Sia $k$ un campo algebricamente chiuso di qualsiasi caratteristica.

1. Se $\Delta \ne 0$, allora esattamente due rette in $\mathbb{P}^3$ incontrano tutte e quattro le rette $L_1, \dots, L_4$. La condizione $\Delta \ne 0$ vale su un sottoinsieme aperto non vuoto della varietà irriducibile $\mathrm{Gr}(2, 4)^4$.
2. Siano $L_1, L_2, L_3$ a due a due sghembe, e sia $L_4$ sghemba rispetto a $L_2$. Allora esistono coordinate $(u, v)$ in cui le rette sono $u = 0$, $v = 0$, $u = v$ e $u = Av$ con una matrice $A$ di tipo $2 \times 2$. Le trasversali comuni corrispondono alle rette di autovettori di $A$. Sono due se $A$ ha due autovalori distinti, e una se $A$ ha un solo autovalore e non è una matrice scalare. Se $A$ è una matrice scalare, ce ne sono infinite. Con le coordinate di Plücker dell'@ex:grsm-four-equations, $\Delta = (\operatorname{tr} A)^2 - 4 \det A$.
:::

::: proof
1. *Due trasversali.* Vale $b_{ii} = 2Q(p_i) = 0$. Quindi la matrice simmetrica $(b_{ij})$ ha zeri sulla diagonale, e lo sviluppo del suo determinante dà $\det (b_{ij}) = \Delta$. Supponi $\Delta \ne 0$. Allora $p_1, \dots, p_4$ sono linearmente indipendenti, poiché una relazione tra questi sarebbe una relazione tra le righe di $(b_{ij})$. Sia $M$ lo spazio generato in $k^6$, e sia $M^\perp$ lo spazio di tutti i $p$ tali che $B(p_i, p) = 0$ per ogni $i$. La forma $B$ è [[nondegenerate-form|non degenere]] su $k^6$, quindi $\dim M^\perp = 6 - 4 = 2$. La forma è non degenere su $M$, perché $\Delta \ne 0$, quindi $M \cap M^\perp = 0$ e $k^6 = M \oplus M^\perp$. Quindi $B$ è non degenere anche su $M^\perp$.

   Siano $m, n$ una base di $M^\perp$. Per l'@eq:grsm-system le trasversali sono gli zeri $[s : t] \in \mathbb{P}^1$ di
$$ Q(sm + tn) = Q(m)s^2 + B(m, n)st + Q(n)t^2 . $$ {#eq:grsm-pencil-form}
   La matrice di $B$ nella base $m, n$ ha determinante $4Q(m)Q(n) - B(m, n)^2 \ne 0$. Quindi il discriminante della forma dell'@eq:grsm-pencil-form non è $0$. La forma non è $0$, ed è prodotto di due forme lineari (@prop:pvar-line-hypersurface). Se fossero proporzionali, la forma sarebbe $c(\alpha s + \beta t)^2$ con discriminante $(2c\alpha\beta)^2 - 4c^2\alpha^2\beta^2 = 0$. Quindi ci sono esattamente due zeri. Questo vale anche in caratteristica $2$.

   *Un insieme aperto.* La varietà $\mathrm{Gr}(2, 4)^4$ è irriducibile per la @prop:vdim-product. Su ogni prodotto di quattro carte $\Delta$ è un polinomio nelle coordinate delle carte. Quindi $\Delta \ne 0$ è una condizione aperta. Per la parte 2, che non usa la parte 1, la matrice diagonale $A$ con elementi $0$ e $1$ dà quattro rette con $\Delta = 1$. Quindi l'insieme aperto non è vuoto.
2. *Coordinate.* Sia $L_i = \mathbb{P}(U_i)$ con piani $U_i \subset k^4$. Poiché $U_1 \cap U_2 = 0$, si ha $k^4 = U_2 \oplus U_1$, e scriviamo i vettori come $(u, v)$ con $u \in U_2$ e $v \in U_1$. Quindi $L_1$ è $u = 0$ e $L_2$ è $v = 0$. Il piano $U_3$ incontra $U_1$ e $U_2$ solo in $0$, quindi tutte e due le proiezioni $U_3 \to U_2$ e $U_3 \to U_1$ sono isomorfismi. Quindi $U_3$ è il grafico di un isomorfismo $U_1 \to U_2$. Scegli una base di $U_1$ e prendi la sua immagine come base di $U_2$. Allora $L_3$ è $u = v$. Il piano $U_4$ incontra $U_2$ solo in $0$. Quindi è il grafico di un'applicazione lineare $U_1 \to U_2$, cioè $L_4$ è $u = Av$.

   *Trasversali.* Per l'@ex:grsm-golden, il cui ragionamento vale per ogni matrice $A$, le trasversali sono le rette $T_a$ per gli autovettori $a$ di $A$. Vettori proporzionali danno la stessa retta. Rette di autovettori diverse danno rette diverse, poiché $T_a$ incontra $L_2$ in $[a : 0]$. Una matrice $2 \times 2$ su $k$ ha due rette di autovettori se i suoi autovalori sono distinti. Se l'unico autovalore è $\lambda$, le rette di autovettori sono quelle di $\ker(A - \lambda)$. Questo nucleo ha dimensione $1$, oppure è $k^2$ e $A = \lambda$.

   *Il numero $\Delta$.* Con le coordinate dell'@ex:grsm-four-equations ottieni $b_{12} = b_{13} = b_{23} = b_{24} = 1$, $b_{14} = \det A$ e $b_{34} = 1 - \operatorname{tr} A + \det A$. Quindi $y = 1$, $z = \det A$ e $x = y + z - \operatorname{tr} A$. Poiché $\Delta = (x - y - z)^2 - 4yz$, ottieni $\Delta = (\operatorname{tr} A)^2 - 4\det A$.
:::

Nella parte 2 ci sono esattamente due trasversali se e solo se $\Delta \ne 0$, poiché $\Delta$ è il discriminante del polinomio caratteristico di $A$.

Le trasversali $T_a$ delle prime tre rette ricoprono i punti $[u : v]$ con $u$ e $v$ proporzionali, cioè la quadrica $u_0v_1 = u_1v_0$ (@fig:grsm-ruling). La retta $L_4$ la incontra in due punti, oppure in uno, oppure ci sta dentro.

::: figure fig:grsm-ruling {fig=g7-grsm-ruling width=0.7}
Tre rette sghembe stanno su una superficie quadrica, e le loro trasversali sono le rette dell'altra famiglia. Una quarta retta taglia la superficie in due punti. Per ognuno di questi punti passa una retta che incontra tutte e quattro.
:::

## Come calcolare le trasversali

::: algorithm alg:grsm-transversals (Trasversali comuni di quattro rette)
*Input:* le coordinate di Plücker $p_1, \dots, p_4$ di quattro rette su un campo $K$. *Output:* le rette su $K$ che incontrano tutte e quattro, oppure la risposta «infinite sulla chiusura algebrica di $K$».

1. Trova una base dello spazio di tutti i $p \in K^6$ tali che $B(p_i, p) = 0$ per $i = 1, 2, 3, 4$.
2. Se la dimensione è almeno $3$, rispondi «infinite» e fermati.
3. Siano $m, n$ la base. Calcola la forma dell'@eq:grsm-pencil-form. Se tutti i suoi coefficienti sono $0$, rispondi «infinite» e fermati.
4. Trova gli zeri $[s : t]$ della forma in $\mathbb{P}^1(K)$. Restituisci le rette $sm + tn$.
:::

Nel passo 2 la risposta è corretta: uno spazio di dimensione almeno $3$ dà uno spazio proiettivo di dimensione almeno $2$. La sua intersezione con l'ipersuperficie $Q = 0$ ha dimensione almeno $1$ (@cor:vdim-many-equations). La funzione `Transversals` in `examples/G7/grassmannian` lavora su $\mathbb{F}_p$. Per la matrice del rapporto aureo trova due rette su $\mathbb{F}_{11}$, una retta su $\mathbb{F}_5$ e nessuna retta su $\mathbb{F}_2$ e $\mathbb{F}_3$.

## Regole per posizioni speciali

C'è un modo più antico per trovare il numero due: portare le rette in una posizione speciale in cui si può vedere la risposta.

::: proposition prop:grsm-rules (Condizioni su rette nello spazio) {lean="none: Mathlib has no lines and planes of P^3 with the incidence of lines, so these conditions on lines in space have no statement there"}
Siano $M, M'$ rette, $P, P'$ punti e $H, H'$ piani in $\mathbb{P}^3$.

1. Se $M$ e $M'$ si incontrano in esattamente un punto $P$ e stanno nel piano $H$, allora le rette che incontrano tutte e due sono le rette per $P$ e le rette in $H$.
2. Se $P \notin M$, le rette per $P$ che incontrano $M$ formano il fascio di $P$ nel piano di $P$ e $M$. Se $M \not\subset H$, le rette in $H$ che incontrano $M$ formano il fascio del punto $M \cap H$ in $H$.
3. Se $P \in H$, $P \notin M$ e $M \not\subset H$, allora esattamente una retta del fascio $(P, H)$ incontra $M$.
4. Se $P \ne P'$, esattamente una retta contiene $P$ e $P'$. Se $H \ne H'$, esattamente una retta sta in $H$ e $H'$. Se $P \notin H$, nessuna retta contiene $P$ e sta in $H$.
:::

::: proof
1. Sia $L$ una retta che incontra tutte e due le rette. Se $P \notin L$, allora $L$ incontra $M$ e $M'$ in due punti distinti di $H$, quindi $L \subset H$. Viceversa, una retta per $P$ incontra tutte e due, e anche una retta in $H$, perché due rette in un piano si incontrano.
2. Una retta per $P$ e un punto di $M$ sta nel piano di $P$ e $M$, e ogni retta in questo piano incontra $M$. Una retta in $H$ incontra $M$ in un punto di $M \cap H$, e questo è un solo punto.
3. Il punto comune della retta con $M$ deve essere il punto $M \cap H$. È diverso da $P$, quindi c'è esattamente una retta.
4. Questo è algebra lineare.
:::

Nel XIX secolo queste regole furono scritte come prodotti e somme. Per una bandiera $P \in M \subset H$ sia $\sigma_1$ la condizione «incontra $M$», $\sigma_2$ la condizione «contiene $P$» e $\sigma_{11}$ la condizione «sta in $H$». Sia $\sigma_{21}$ la condizione «contiene $P$ e sta in $H$», e $\sigma_{22}$ la condizione «è $M$». Un prodotto significa che valgono tutte e due le condizioni, ognuna per la propria bandiera. Una somma significa che ne vale una. Allora le regole sono
$$ \sigma_1^2 = \sigma_2 + \sigma_{11} , \quad \sigma_1\sigma_2 = \sigma_1\sigma_{11} = \sigma_{21} , \quad \sigma_1\sigma_{21} = \sigma_2^2 = \sigma_{11}^2 = \sigma_{22} , \quad \sigma_2\sigma_{11} = 0 . $$ {#eq:grsm-rules}
Ora possiamo calcolare come in un anello:
$$ \sigma_1^4 = (\sigma_2 + \sigma_{11})^2 = \sigma_2^2 + 2\sigma_2\sigma_{11} + \sigma_{11}^2 = 2\sigma_{22} . $$ {#eq:grsm-sigma-four}
Questo modo di calcolare con condizioni è il **calcolo di Schubert**. Il risultato dice che due rette incontrano quattro rette date.

::: example ex:grsm-special (Che cosa mostra il calcolo)
Siano $L_1$ e $L_2$ che si incontrano nel punto $P$ e generano il piano $H$. Siano $L_3$ e $L_4$ che si incontrano in $P'$ e generano $H'$, con $P \notin H'$ e $P' \notin H$. Per la regola 1 una trasversale comune contiene $P$ oppure sta in $H$, e contiene $P'$ oppure sta in $H'$. Per la regola 4 ci sono esattamente due rette così: la retta $PP'$ e la retta $H \cap H'$. Sono diverse, poiché $P \notin H'$.

Quindi l'@eq:grsm-sigma-four è un enunciato vero su quattro rette in questa posizione speciale. Dice qualcosa su altre posizioni? Non senza una dimostrazione che il numero resta lo stesso. Per il nostro problema abbiamo una dimostrazione. Qui $b_{12} = b_{34} = 0$, quindi $x = 0$ e $\Delta = (y - z)^2$. Questo non è $0$. Supponi che $\Delta = 0$. Se i quattro punti $p_i$ sono linearmente dipendenti, allora infinite rette incontrano tutte e quattro. Se sono indipendenti, allora $B$ è degenere sullo spazio che generano, quindi è degenere anche sullo spazio ortogonale. Allora la forma dell'@eq:grsm-pencil-form ha discriminante $0$, e non ha esattamente due zeri. Ma qui ci sono esattamente due trasversali. Il numero due del @thm:grsm-four-lines vale per tutte le rette con $\Delta \ne 0$, sia quelle speciali sia quelle generali.
:::

Per altri problemi questo passo è più difficile. Ai tempi di Schubert si supponeva che il numero restasse lo stesso, purché fosse finito. Il quindicesimo problema di Hilbert chiede una dimostrazione [@hilbert1902b]. Il teorema seguente è una forma della risposta. Lo enunciamo senza dimostrazione. Una *bandiera completa* $E$ in $k^n$ è una catena di sottospazi come nell'@eq:grsm-flag, e $X_I(E)$ è la varietà di Schubert per la bandiera $E$ al posto di quella standard. La sua codimensione in $\mathrm{Gr}(r, n)$ è $r(n - r) - d(I)$.

::: theorem thm:grsm-schubert (Calcolo di Schubert, enunciato) {lean="none: Mathlib has no Schubert varieties with their intersections and no cohomology of Grassmannians, so Schubert calculus has no statement there"}
Sia $k$ algebricamente chiuso di caratteristica $0$, e sia $0 < r < n$.

1. Supponi che la somma delle codimensioni di $X_{I_1}, \dots, X_{I_m}$ sia $r(n - r)$. Esiste un insieme aperto non vuoto di elenchi $(E^1, \dots, E^m)$ di bandiere complete per cui $X_{I_1}(E^1) \cap \dots \cap X_{I_m}(E^m)$ è un insieme finito. Il numero $N(I_1, \dots, I_m)$ dei suoi punti è lo stesso per tutti gli elenchi in questo insieme aperto.
2. Esiste un anello commutativo il cui gruppo additivo ha una base di elementi $\sigma_I$, uno per ogni cella di Schubert, tale che $N(I_1, \dots, I_m)$ è il coefficiente della classe di un punto nel prodotto $\sigma_{I_1} \cdots \sigma_{I_m}$.
:::

La parte 1 segue dal teorema di Kleiman sulle traslazioni generali [@kleiman1974]. Per la parte 2 vedi [@kleimanlaksov1972] e i Capitoli 3 e 4 di [@eisenbudharris2016]. Per $\mathrm{Gr}(2, 4)$ l'anello ha sei elementi della base: $1$ e $\sigma_1, \sigma_2, \sigma_{11}, \sigma_{21}, \sigma_{22}$, con i prodotti dell'@eq:grsm-rules. L'@exr:grsm-catalan e l'@exr:grsm-quintic usano il teorema in altre grassmanniane.

::: check chk:grsm-four-lines
1. Le rette $L_1, L_2, L_3$ sono a due a due sghembe e $L_4$ sta sulla quadrica delle loro trasversali, nella famiglia di $L_1$. Quante trasversali comuni esistono? Quanto vale $A$?
2. Calcola $\Delta$ se $L_1$ incontra sia $L_2$ sia $L_3$. Che cosa afferma il teorema in questo caso?
3. Usa l'@eq:grsm-rules per trovare $\sigma_1^3$ e spiega che cosa significa il risultato.
:::
