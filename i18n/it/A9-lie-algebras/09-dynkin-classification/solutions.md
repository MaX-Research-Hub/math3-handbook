---
title: Soluzioni
source: content/A9-lie-algebras/09-dynkin-classification/solutions.md
source_hash: "72008e18"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dynk-opening
1. Le righe sono $(2, -1, 0)$, $(-1, 2, -2)$ e $(0, -1, 2)$. La freccia va da $2$ a $3$, quindi $\alpha_3$ è corta.
2. $B_6$ e $C_6$ hanno $6 \cdot 13 = 78$, e anche $E_6$ ha dimensione $78$. L'equazione $n(n + 2) = 78$ non ha soluzione intera, e nemmeno $n(2n - 1) = 78$.
3. $A_1$ con $2$ radici, $A_3$ con $12$, e $B_3$ e $C_3$ con $18$ ciascuna. $A_5$ ha $30$ radici, $D_5$ ne ha $40$, $B_5$ e $C_5$ ne hanno $50$, ed $E_7$ ne ha $126$.
:::

::: answer chk:dynk-cartan-matrix
1. Le righe sono $(2, -1, 0)$, $(-1, 2, -1)$ e $(0, -2, 2)$. Il determinante è $2 \cdot (4 - 2) - (-1)(-2 - 0) = 4 - 2 = 2$.
2. Altezza $2$: $r = 0$ e $\langle\alpha_1, \alpha_2\rangle = -2$, quindi $\alpha_1 + \alpha_2$ è una radice. La stringa di $\alpha_1$ lungo $\alpha_2$ ha $q = 2$, quindi $\alpha_1 + 2\alpha_2$ è una radice di altezza $3$, mentre $\alpha_1 + 3\alpha_2$ non lo è. La stringa di $\alpha_2$ lungo $\alpha_1$ ha $q = 1$, quindi $2\alpha_1 + \alpha_2$ non è una radice. Per $\beta = \alpha_1 + 2\alpha_2$ e $\alpha_1$ si ha $\langle\beta, \alpha_1\rangle = 2 - 2 = 0$ e $r = 0$, poiché $2\alpha_2$ non è una radice. Quindi $q = 0$. Le radici positive sono $\alpha_1$, $\alpha_2$, $\alpha_1 + \alpha_2$ e $\alpha_1 + 2\alpha_2$.
3. No. La somma delle tre colonne è $0$, quindi il determinante è $0$. Il grafo di Coxeter sarebbe un triangolo.
:::

::: answer chk:dynk-diagrams
1. Per $B_2$ ci sono due linee con la freccia da $1$ a $2$, poiché $\varepsilon_2$ è corta. Per $C_2$ la freccia va da $2$ a $1$, poiché $2\varepsilon_2$ è lunga. Lo scambio dei due vertici è un isomorfismo, quindi i diagrammi sono uguali.
2. Per l'@exr:rsys-dual le coradici $\alpha_i^\vee$ formano una base di $\Phi^\vee$. Gli accoppiamenti duali sono $\langle\alpha^\vee, \beta^\vee\rangle = \langle\beta, \alpha\rangle$. Quindi la matrice è trasposta, gli archi restano e ogni freccia è invertita.
3. Il diagramma è connesso per la @prop:dynk-connected. Si parte da un vertice e si aggiungono gli altri uno alla volta, ciascuno unito a uno già presente. Ognuno degli $n - 1$ passi produce almeno una nuova coppia di vertici uniti.
:::

::: answer chk:dynk-admissible
1. Due. Per la regola 4 nessun altro arco incontra $u$ o $v$, e il grafo è connesso.
2. Supponiamo che il grafo sia formato da $m$ componenti con $n_1, \dots, n_m$ elementi. Per le regole 1 e 2 la componente $k$ ha al più $n_k - 1$ coppie unite. Quindi ci sono al più $n - m$ coppie unite. Se ce ne sono $n - 1$, allora $m = 1$.
3. Scegliamo un arco doppio e un punto di ramificazione per cui il cammino tra loro sia il più breve possibile. I suoi archi sono semplici. Riduciamo il cammino a un solo vertice. In questo vertice ci sono i due archi dell'arco doppio e almeno altri due provenienti dal punto di ramificazione. Quindi ci sono almeno quattro archi, in contraddizione con la regola 4. Se l'arco doppio è nel punto di ramificazione stesso, ci sono almeno quattro archi fin dall'inizio.
:::

::: answer chk:dynk-classification-diagrams
1. $p + q + r = 9$ e $r = 2$ danno $(5, 2, 2)$ e $(4, 3, 2)$. Questi sono $D_7$ ed $E_7$.
2. Qui $p = 2$ e $q = 3$, quindi $(p - 1)(q - 1) = 2$. Nel passo 3 della dimostrazione del @thm:dynk-diagrams questo numero deve essere minore di $2$.
3. La matrice è determinata dal numero del vertice centrale, perché tutti gli archi sono semplici. Quindi ci sono $4$ matrici. Questo è $4!/6$, dove $6$ è il numero di simmetrie del diagramma.
:::

::: answer chk:dynk-construction
1. $24$ radici positive, e la dimensione è $4 + 48 = 52$.
2. La radice massima è $\varepsilon_1 + \varepsilon_2$. Le radici ortogonali ad essa sono $\pm(\varepsilon_1 - \varepsilon_2)$ e $\pm\varepsilon_3$. Formano $A_1 \times A_1$.
3. L'altezza di $\beta$ è $(\gamma, \beta)$. Per le radici corte il valore massimo è $8$, in $\varepsilon_1$, perché i vettori semi-interi danno al più $\tfrac12(8 + 3 + 2 + 1) = 7$. Quindi la radice è $\varepsilon_1 = \alpha_1 + 2\alpha_2 + 3\alpha_3 + 2\alpha_4$.
:::

::: answer chk:dynk-isomorphism
1. Qui $c_{12} = -1$ e $c_{21} = -3$. Quindi $(\operatorname{ad} e_1)^4(e_2) = 0$ e $(\operatorname{ad} e_2)^2(e_1) = 0$, e lo stesso vale per $f_1$ e $f_2$.
2. L'applicazione $\varphi(\beta) = -\beta$ è un isomorfismo da $\Phi$ a $\Phi$. Applichiamo il @thm:dynk-isomorphism con $L' = L$, $H' = H$ e questa $\varphi$.
3. Per $i = 1$ e $j = 2$ l'esponente errato è $1 - c_{12} = 2$. Darebbe $[e_1, [e_1, e_2]] = 0$, ma questo elemento è $2E_{13}$. La relazione per gli $f_i$ con $i = 1$ e $j = 2$ non vale per lo stesso motivo.
:::

::: answer chk:dynk-classification
1. $\mathfrak{so}_9$ e $\mathfrak{sp}_8$, poiché $4 \cdot 9 = 36$. Le altre algebre di rango $4$ hanno dimensioni $24$, $28$ e $52$. Troviamo il sistema di radici e contiamo le radici corte: ce ne sono $8$ in $B_4$ e $24$ in $C_4$.
2. Il primo passaggio. Su $\mathbb{R}$ un elemento di una sottoalgebra torale ha un $\operatorname{ad}$ diagonalizzabile su $\mathbb{C}$, ma i suoi autovalori possono non essere reali. Quindi potrebbe non esistere una decomposizione in spazi delle radici su $\mathbb{R}$. Per esempio, $\mathfrak{so}_3(\mathbb{R})$ non contiene nessun elemento non nullo il cui $\operatorname{ad}$ sia diagonalizzabile su $\mathbb{R}$. Non è isomorfa a $\mathfrak{sl}_2(\mathbb{R})$, ma su $\mathbb{C}$ entrambe diventano $\mathfrak{sl}_2$.
3. Le algebre semplici di dimensione al più $11$ hanno dimensioni $3$, $8$ e $10$. L'unica somma uguale a $11$ è $8 + 3$. Quindi l'unica algebra è $\mathfrak{sl}_3 \oplus \mathfrak{sl}_2$.
:::

::: answer chk:dynk-ade
1. $12$, il numero delle radici positive di $D_4$.
2. $q(d) = 4 + 4 - 8 = 0$. Questo è minore di $1$, quindi esistono infinite classi di rappresentazioni con questo vettore delle dimensioni. Il grafo è il vertice con quattro archi, che non compare nell'elenco.
3. Siano $\beta_1 = \tfrac12(\alpha_1 + \alpha_3)$ e $\beta_2 = \alpha_2$. Allora $(\beta_1, \beta_1) = 1$, $(\beta_2, \beta_2) = 2$ e $(\beta_1, \beta_2) = -1$. La matrice ha righe $(2, -1)$ e $(-2, 2)$, ed è proprio $C_2$.
:::

## Esercizi

::: solution exr:dynk-b3-c3
Le basi sono $\varepsilon_1 - \varepsilon_2, \varepsilon_2 - \varepsilon_3$ e poi $\varepsilon_3$ per $B_3$, $2\varepsilon_3$ per $C_3$. Le matrici sono
$$ B_3: \begin{pmatrix} 2 & -1 & 0 \\ -1 & 2 & -2 \\ 0 & -1 & 2 \end{pmatrix}, \qquad C_3: \begin{pmatrix} 2 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -2 & 2 \end{pmatrix} . $$
Ciascuna è la trasposta dell'altra. La radice duale di $\varepsilon_i \pm \varepsilon_j$ è essa stessa, e la radice duale di $\varepsilon_3$ è $2\varepsilon_3$. Quindi le radici duali della base di $B_3$ formano la base di $C_3$. Da $\langle\alpha^\vee, \beta^\vee\rangle = \langle\beta, \alpha\rangle$ si ottiene la matrice trasposta.
:::

::: solution exr:dynk-det-an
Per $n = 1$ il determinante è $2$, e per $n = 2$ è $4 - 1 = 3$. Per $n$ più grande usiamo operazioni per righe che non cambiano il determinante. Aggiungiamo $\tfrac12$ della riga $1$ alla riga $2$. L'elemento diagonale $2$ della riga $2$ diventa $2 - \tfrac12 = \tfrac32$, e l'elemento che lo precede diventa $0$. Aggiungiamo $\tfrac23$ della nuova riga $2$ alla riga $3$. Il suo elemento diagonale diventa $2 - \tfrac23 = \tfrac43$. Aggiungiamo $\tfrac34$ della nuova riga $3$ alla riga $4$, e otteniamo $2 - \tfrac34 = \tfrac54$. La matrice è ora triangolare superiore. Quindi i determinanti sono $2$, poi $2 \cdot \tfrac32 = 3$, poi $3 \cdot \tfrac43 = 4$, e $4 \cdot \tfrac54 = 5$. Sono $n + 1$ in ogni caso.
:::

::: solution exr:dynk-rank-two-dim
Il sistema di radici di un'algebra semplice è irriducibile. Per il @thm:rsys-rank-two i sistemi di radici irriducibili di rango $2$ sono $A_2$, $B_2$ e $G_2$ con $6$, $8$ e $12$ radici. La dimensione è $2$ più il numero di radici, quindi è $8$, $10$ o $14$. Tutte e tre si realizzano, rispettivamente per $\mathfrak{sl}_3$, $\mathfrak{so}_5$ e $\mathfrak{g}_2$. L'algebra semisemplice ma non semplice ha sistema di radici $A_1 \times A_1$ con $4$ radici. È $\mathfrak{sl}_2 \oplus \mathfrak{sl}_2$ con dimensione $6$.
:::

::: solution exr:dynk-delete
Il diagramma è la catena $1, 3, 4, 5, 6, 7, 8$ con il vertice $2$ unito a $4$.

| Vertice eliminato | Componenti | Tipo |
| --- | --- | --- |
| $1$ | $\{2, \dots, 8\}$ | $D_7$ |
| $2$ | $\{1, 3, 4, 5, 6, 7, 8\}$ | $A_7$ |
| $3$ | $\{1\}$, $\{2, 4, 5, 6, 7, 8\}$ | $A_1$, $A_6$ |
| $4$ | $\{1, 3\}$, $\{2\}$, $\{5, 6, 7, 8\}$ | $A_2$, $A_1$, $A_4$ |
| $5$ | $\{1, 2, 3, 4\}$, $\{6, 7, 8\}$ | $A_4$, $A_3$ |
| $6$ | $\{1, 2, 3, 4, 5\}$, $\{7, 8\}$ | $D_5$, $A_2$ |
| $7$ | $\{1, \dots, 6\}$, $\{8\}$ | $E_6$, $A_1$ |
| $8$ | $\{1, \dots, 7\}$ | $E_7$ |
:::

::: solution exr:dynk-connected
1. Il diagramma è connesso. Quindi possiamo ordinare le radici semplici come $\beta_1, \dots, \beta_n$ in modo che ogni $\beta_k$ con $k \geq 2$ sia unita a una precedente. Dimostriamo per induzione che $\sigma_k = \beta_1 + \dots + \beta_k$ è una radice. Questo vale per $k = 1$. Se $\sigma_k$ è una radice, allora $(\sigma_k, \beta_{k+1})$ è una somma di numeri $\leq 0$, e almeno uno di essi è negativo. Inoltre $\beta_{k+1} \neq \pm\sigma_k$, perché le radici semplici sono indipendenti. Quindi $\sigma_{k+1} = \sigma_k + \beta_{k+1}$ è una radice per il @cor:rsys-difference. Per $k = n$ questo è l'enunciato.

2. Supponiamo che $\Phi$ sia l'unione di due insiemi non vuoti $\Phi_1$ e $\Phi_2$ ortogonali tra loro. Ogni radice semplice appartiene a uno di essi. Entrambi contengono radici semplici: se $\Phi_2$ non ne contenesse alcuna, i suoi elementi sarebbero ortogonali a una base di $E$. Scriviamo la radice $\sigma = \alpha_1 + \dots + \alpha_n$ come $\sigma_1 + \sigma_2$, dove $\sigma_k$ è la somma delle radici semplici in $\Phi_k$. Entrambe sono non nulle per (B1). Possiamo assumere $\sigma \in \Phi_1$. Allora $\sigma$ è ortogonale a $\Phi_2$, quindi $0 = (\sigma, \sigma_2) = (\sigma_2, \sigma_2) > 0$, una contraddizione.

3. Sia $\Delta = \Delta_1 \cup \Delta_2$ l'unione delle due parti. Sono ortogonali. Affermiamo che ogni radice positiva è una combinazione di $\Delta_1$ oppure una combinazione di $\Delta_2$. Altrimenti prendiamo le somme parziali del punto 2 della @prop:rsys-add-simple per una radice che non lo è. La prima somma parziale è una radice semplice. Quindi a un certo passo si passa da una radice $\beta$ che è una combinazione di una parte, diciamo $\Delta_1$, a una radice $\beta + \alpha$ con $\alpha \in \Delta_2$. Nella stringa di $\beta$ lungo $\alpha$ si ha $r = 0$, poiché $\beta - \alpha$ ha coefficienti di entrambi i segni. Inoltre $\langle\beta, \alpha\rangle = 0$. Quindi $q = r - 0 = 0$ per la @prop:rsys-strings, e $\beta + \alpha$ non è una radice. Questa è una contraddizione. Quindi $\Phi$ è l'unione delle radici nel sottospazio generato da $\Delta_1$ e delle radici nel sottospazio generato da $\Delta_2$. I due insiemi sono non vuoti e ortogonali, e $\Phi$ è riducibile.
:::

::: solution exr:dynk-rules
1. Sia $k$ il numero di vertici del ciclo. Ha almeno $k$ coppie di vertici adiacenti, e per ciascuna di esse $2(u, u') \leq -1$. Quindi $(x, x) \leq k - k = 0$. Ma $x \neq 0$ poiché $U$ è linearmente indipendente. Dunque non esiste un ciclo.

2. Due vertici $v_i$ e $v_j$ con $j > i + 1$ non sono uniti, poiché non esiste un ciclo. Quindi $v = \sum v_i$ ha $(v, v) = k - (k - 1) = 1$. Per il punto 1 anche ogni $u_j$ è unito a un solo vertice della catena, quindi $(v, u_j) = -\sqrt{m_j}/2$. Otteniamo
$$ (x, x) = 4(v, v) + 4\sum_j \sqrt{m_j}\,(v, u_j) + \Bigl(\sum_j \sqrt{m_j}\,u_j, \sum_j \sqrt{m_j}\,u_j\Bigr) . $$
Il primo termine è $4$ e il secondo è $-2\sum m_j$. Due $u_j$ diversi uniti alla catena non sono uniti tra loro, poiché questo chiuderebbe un ciclo. Quindi l'ultimo termine è $\sum m_j$. Insieme $(x, x) = 4 - \sum m_j$. Poiché $x \neq 0$, questo è positivo, e $\sum m_j \leq 3$.

3. Per $k = 1$ la catena è un solo vertice, e $\sum m_j$ è il numero degli archi incidenti. Questa è la regola 4. Nel passo 2 della dimostrazione del @thm:dynk-diagrams abbiamo due posti speciali e una catena di archi semplici tra loro. Da ciascun estremo della catena escono almeno due archi, oppure dall'unico vertice escono almeno quattro archi. Quindi $\sum m_j \geq 4$, e il punto 2 dà la contraddizione senza un nuovo insieme ammissibile.
:::

::: solution exr:dynk-highest-g2
Abbiamo $\langle\alpha_1, \alpha_2\rangle = -1$ e $\langle\alpha_2, \alpha_1\rangle = -3$. La stringa di $\alpha_2$ lungo $\alpha_1$ ha $r = 0$ e $q = 3$. Quindi $\alpha_1 + \alpha_2$, $2\alpha_1 + \alpha_2$ e $3\alpha_1 + \alpha_2$ sono radici. Sia $\beta = 3\alpha_1 + \alpha_2$. Allora $\langle\beta, \alpha_2\rangle = -3 + 2 = -1$ e $\beta - \alpha_2 = 3\alpha_1$ non è una radice. Quindi $q = 1$ e $\theta = 3\alpha_1 + 2\alpha_2$ è una radice.

Ora verifichiamo $\theta$. Abbiamo $\langle\theta, \alpha_1\rangle = 6 - 6 = 0$ e $\theta - \alpha_1 = 2(\alpha_1 + \alpha_2)$ non è una radice. Quindi $r = q = 0$ e $\theta + \alpha_1$ non è una radice. Abbiamo $\langle\theta, \alpha_2\rangle = -3 + 4 = 1$. Qui $\theta - \alpha_2$ è una radice e $\theta - 2\alpha_2$ non lo è, quindi $r = 1$ e $q = 0$. Perciò $\theta + \alpha_2$ non è una radice. Per la @prop:dynk-highest, $\theta$ è la radice massima.

Ci sono $12$ radici, quindi le radici positive sono $\alpha_1$, $\alpha_2$, $\alpha_1 + \alpha_2$, $2\alpha_1 + \alpha_2$, $3\alpha_1 + \alpha_2$ e $\theta$. Poniamo $(\alpha_1, \alpha_1) = 2$, $(\alpha_2, \alpha_2) = 6$ e $(\alpha_1, \alpha_2) = -3$. Allora $a\alpha_1 + b\alpha_2$ ha quadrato della lunghezza $2a^2 - 6ab + 6b^2$. Questa vale $2$ per $\alpha_1$, $\alpha_1 + \alpha_2$ e $2\alpha_1 + \alpha_2$, e vale $6$ per le altre tre. Quindi $2\alpha_1 + \alpha_2$ è la radice corta più alta.
:::

::: solution exr:dynk-so6
1. $\Lambda^4V$ è generato da $e_1 \wedge e_2 \wedge e_3 \wedge e_4$, quindi $B$ è ben definita ed è bilineare. Abbiamo $(v \wedge w) \wedge (v' \wedge w') = (v' \wedge w') \wedge (v \wedge w)$, perché due vettori passano davanti ad altri due e gli scambi sono quattro. Dunque $B$ è simmetrica. Nella base $e_i \wedge e_j$ con $i < j$, ogni vettore ha $B = \pm1$ con il vettore degli altri due indici e $B = 0$ con tutti gli altri. Quindi $B$ non è degenere.

2. La matrice $x$ agisce su $\Lambda^4V$ mediante la somma sui quattro fattori, e questo è la moltiplicazione per $\operatorname{tr}(x) = 0$. L'azione segue la regola del prodotto, quindi $x\omega \wedge \omega' + \omega \wedge x\omega' = x(\omega \wedge \omega') = 0$.

3. Per il punto 2 l'azione fornisce un omomorfismo da $\mathfrak{sl}_4$ all'algebra $\mathfrak{so}(\Lambda^2V, B)$ delle applicazioni lineari che soddisfano l'equazione del punto 2. Il suo nucleo è un ideale. Non è tutto $\mathfrak{sl}_4$, poiché $E_{12}(e_2 \wedge e_3) = e_1 \wedge e_3 \neq 0$. Poiché $\mathfrak{sl}_4$ è semplice, il nucleo è $0$. Lo spazio $\Lambda^2V$ ha dimensione $6$. Su $\mathbb{C}$ due forme simmetriche non degeneri su di esso differiscono per un cambio di base, quindi $\mathfrak{so}(\Lambda^2V, B) \cong \mathfrak{so}_6$. Entrambe le algebre hanno dimensione $15$, quindi l'applicazione iniettiva è un isomorfismo.
:::

::: solution exr:dynk-serre-sl3
Abbiamo $h_1 = E_{11} - E_{22}$ e $h_2 = E_{22} - E_{33}$. Sono diagonali, quindi (S1) è verificata. Per (S2) calcoliamo $[E_{12}, E_{32}] = 0$ e $[E_{23}, E_{21}] = 0$. Per (S3) usiamo $[h, E_{ij}] = (h_{ii} - h_{jj})E_{ij}$ per una matrice diagonale $h$. Quindi $[h_1, e_1] = 2e_1$, $[h_1, e_2] = -e_2$, $[h_2, e_1] = -e_1$ e $[h_2, e_2] = 2e_2$. Gli $f_i$ hanno i segni opposti. Per (S4) l'esponente è $2$. Abbiamo $[e_1, e_2] = E_{13}$. Allora $[E_{12}, E_{13}] = 0$ e $[E_{23}, E_{13}] = 0$. La trasposta dà le relazioni per gli $f_i$.

Gli elementi generano $\mathfrak{sl}_3$: si ottiene $E_{13} = [e_1, e_2]$ e $E_{31} = [f_2, f_1]$. Con $e_1, e_2, f_1, f_2, h_1, h_2$ si hanno $8$ elementi linearmente indipendenti.
:::

::: solution exr:dynk-serre-so5
Le radici di $B_2$ sono $\pm\varepsilon_1 \pm \varepsilon_2$, $\pm\varepsilon_1$ e $\pm\varepsilon_2$. Usiamo il punto 3 della @prop:rtsp-string: la parentesi di due spazi delle radici è tutto lo spazio della radice della somma se la somma è una radice. È $0$ se la somma non è né una radice né $0$.

- $\alpha_1 + \alpha_2 = \varepsilon_1$ è una radice, ma $2\alpha_1 + \alpha_2 = 2\varepsilon_1 - \varepsilon_2$ non lo è. Quindi $[e_1, [e_1, e_2]] = 0$.
- $\alpha_1 + 2\alpha_2 = \varepsilon_1 + \varepsilon_2$ è una radice. Quindi $[e_2, [e_2, e_1]] \neq 0$.
- $\alpha_1 + 3\alpha_2 = \varepsilon_1 + 2\varepsilon_2$ non è una radice. Quindi $[e_2, [e_2, [e_2, e_1]]] = 0$.

L'elemento $h_1$ agisce su $e_2$ tramite $\langle\alpha_2, \alpha_1\rangle = c_{21} = -1$, e $h_2$ agisce su $e_1$ tramite $\langle\alpha_1, \alpha_2\rangle = c_{12} = -2$. Nell'@ex:dynk-serre-sp4 i due numeri sono $-2$ e $-1$. Le algebre sono isomorfe, ma l'isomorfismo scambia i numeri $1$ e $2$ delle radici semplici.
:::

::: solution exr:dynk-diagrams
1. Per la regola 3 non ci sono cicli. Supponiamo che ci siano due dei seguenti casi: archi multipli, oppure vertici con tre vicini. Come nella soluzione del punto 3 dell'@exr:dynk-rules, la catena tra due di questi posti, scelti il più vicini possibile, ha almeno quattro archi verso altri vertici, in contraddizione con il punto 2 di quell'esercizio. Quindi esiste al più un posto di questo tipo. Nessun vertice ha quattro vicini, per la regola 4. Se c'è un arco triplo, nessun altro arco lo incontra per la regola 4, e il grafo è una coppia. Se c'è un arco doppio, il grafo è una catena. Se c'è un vertice con tre vicini, il grafo è $T_{p,q,r}$. Se non c'è nessun posto di questo tipo, si tratta di una catena di archi semplici.

2. Sia $x = \sum c_u u$, con soli archi semplici. Allora $2(x, u) = 2c_u - \sum c_{u'}$, dove la somma è estesa ai vertici vicini $u'$ di $u$. Se tutti questi numeri sono $0$, allora $(x, x) = \sum c_u(x, u) = 0$. Dunque servono coefficienti per cui il coefficiente di ogni vertice sia la metà della somma di quelli dei suoi vicini. Si fanno partire i rami accanto al centro e si portano fino all'estremità.

| Albero | Centro | Primo ramo | Secondo ramo | Terzo ramo |
| --- | --- | --- | --- | --- |
| $T_{3,3,3}$ | $3$ | $2, 1$ | $2, 1$ | $2, 1$ |
| $T_{4,4,2}$ | $4$ | $3, 2, 1$ | $3, 2, 1$ | $2$ |
| $T_{6,3,2}$ | $6$ | $5, 4, 3, 2, 1$ | $4, 2$ | $3$ |

Ai centri verifichiamo $6 = 2 + 2 + 2$, $8 = 3 + 3 + 2$ e $12 = 5 + 4 + 3$. Lungo i rami la condizione è chiara.

3. Sia la catena $u_1, u_2, u_3, v_2, v_1$ con l'arco doppio tra $u_3$ e $v_2$. Poniamo $x = u_1 + 2u_2 + 3u_3 + 2\sqrt2\,v_2 + \sqrt2\,v_1$. Allora $(x, u_1) = 1 - 1 = 0$ e $(x, u_2) = 2 - \tfrac12 - \tfrac32 = 0$. Sul arco doppio
$$ (x, u_3) = 3 - \tfrac12 \cdot 2 - \tfrac{\sqrt2}{2} \cdot 2\sqrt2 = 0, \qquad (x, v_2) = 2\sqrt2 - \tfrac{\sqrt2}{2} \cdot 3 - \tfrac12\sqrt2 = 0 . $$
Inoltre $(x, v_1) = \sqrt2 - \tfrac12 \cdot 2\sqrt2 = 0$. Quindi $(x, x) = 0$.

4. Un insieme ammissibile è indipendente, quindi non contiene alcun vettore $x \neq 0$ di lunghezza $0$ nel sottospazio che genera. Per la regola 1 il grafo non contiene nessuno dei quattro grafi dei punti 2 e 3. Consideriamo $T_{p,q,r}$ con $p \geq q \geq r \geq 2$. Non contiene $T_{3,3,3}$, quindi $r = 2$. Non contiene $T_{4,4,2}$, quindi $q \leq 3$. Se $q = 3$, non contiene $T_{6,3,2}$, quindi $p \leq 5$. Abbiamo dunque $T_{p,2,2}$, $T_{3,3,2}$, $T_{4,3,2}$ e $T_{5,3,2}$, che sono $D_n$, $E_6$, $E_7$ ed $E_8$. Consideriamo ora una catena con un arco doppio, con $p$ vertici da un lato e $q \leq p$ dall'altro. Non contiene la catena del punto 3, quindi $q = 1$ oppure $p = q = 2$. Una catena con archi semplici è $A_n$.

Un arco semplice non ha freccia. La coppia con un arco triplo e la coppia con un arco doppio hanno ciascuna un solo diagramma, poiché lo scambio dei vertici inverte la freccia. Si tratta di $G_2$ e $B_2$. Per una catena con $n \geq 3$ vertici e l'arco doppio a un estremo ci sono due frecce. La freccia verso l'estremo della catena dà $B_n$, mentre quella che punta lontano da esso dà $C_n$. L'unico isomorfismo del grafo è l'identità, quindi i due sono diversi. Per $p = q = 2$ l'inversione della catena scambia le due frecce, quindi c'è un solo diagramma $F_4$.
:::

::: solution exr:dynk-cartan-determines
Sia $C$ la matrice di Cartan comune. Allora $s_i(\alpha_j) = \alpha_j - c_{ji}\alpha_i$ e $s'_i(\alpha'_j) = \alpha'_j - c_{ji}\alpha'_i$. Quindi $f(s_i(\alpha_j)) = s'_i(f(\alpha_j))$ per ogni $j$. Gli $\alpha_j$ formano una base, quindi $f \circ s_i = s'_i \circ f$.

Per il punto 3 della @prop:rsys-add-simple una radice positiva è $\beta = w(\alpha_j)$ per un prodotto $w = s_{i_1} \cdots s_{i_p}$. Sia $w' = s'_{i_1} \cdots s'_{i_p}$. Allora $f(\beta) = w'(\alpha'_j)$ è una radice di $\Phi'$ per (R3). Includendo anche le opposte si ottiene $f(\Phi) \subseteq \Phi'$. Lo stesso ragionamento applicato a $f^{-1}$ dà $f(\Phi) = \Phi'$.

L'applicazione $s_\beta$ è $w s_j w^{-1}$, poiché $w$ conserva il prodotto scalare. Allo stesso modo $s'_{f(\beta)} = w' s'_j w'^{-1}$. Da $f \circ w = w' \circ f$ si ricava $f \circ s_\beta = s'_{f(\beta)} \circ f$. Per una radice $\gamma$ applichiamo entrambi i membri a $\gamma$ e otteniamo
$$ f(\gamma) - \langle\gamma, \beta\rangle f(\beta) = f(\gamma) - \langle f(\gamma), f(\beta)\rangle f(\beta) . $$
Quindi $\langle\gamma, \beta\rangle = \langle f(\gamma), f(\beta)\rangle$. Per $\beta$ negativa entrambi i membri cambiano segno. Dunque $f$ è un isomorfismo di sistemi di radici.
:::

::: solution exr:dynk-f4
1. Abbiamo $|T(x)|^2 = \tfrac14\bigl((x_1 + x_2)^2 + (x_1 - x_2)^2 + (x_3 + x_4)^2 + (x_3 - x_4)^2\bigr) = \tfrac12|x|^2$. Le immagini dei vettori lunghi sono $T(\varepsilon_1 + \varepsilon_2) = \varepsilon_1$, $T(\varepsilon_1 - \varepsilon_2) = \varepsilon_2$, $T(\varepsilon_3 + \varepsilon_4) = \varepsilon_3$ e $T(\varepsilon_3 - \varepsilon_4) = \varepsilon_4$. Per $i \in \{1, 2\}$ e $j \in \{3, 4\}$ tutte le coordinate di $T(\pm\varepsilon_i \pm \varepsilon_j)$ sono $\pm\tfrac12$. L'applicazione $T$ è iniettiva, quindi questi $16$ vettori hanno $16$ immagini diverse. Dunque $T(\Phi_l) = \Phi_s$. Un calcolo dà $T(T(x)) = \tfrac12x$. Quindi $2T(\Phi_s) = 2T(T(\Phi_l)) = \Phi_l$.

2. Sia $\Phi = \Phi_l \cup \Phi_s$. L'assioma (R1) è verificato. Le lunghezze sono $1$ e $\sqrt2$, e tutte le coordinate sono razionali. Quindi se $v$ e $cv$ appartengono a $\Phi$, allora $c = \pm1$, e (R2) è verificato.

Sia $\alpha$ lungo. La riflessione di $\varepsilon_i - \varepsilon_j$ scambia due coordinate. Quella di $\varepsilon_i + \varepsilon_j$ le scambia e cambia entrambi i segni. Quindi $s_\alpha$ manda $\Phi_l$ e $\Phi_s$ in sé. L'accoppiamento $\langle\beta, \alpha\rangle = (\beta, \alpha)$ è una somma o una differenza di due coordinate di $\beta$, quindi è un intero per $\beta \in \Phi$.

Sia $\alpha$ corto, quindi $\alpha = T(\alpha')$ con $\alpha'$ lungo. L'applicazione $T$ moltiplica tutti i prodotti scalari per $\tfrac12$. Dunque $s_\alpha = T s_{\alpha'} T^{-1}$ e $\langle\beta, \alpha\rangle = \langle T^{-1}(\beta), \alpha'\rangle$. Per il punto 1, $T^{-1}(\Phi_s) = \Phi_l$ e $T^{-1}(\Phi_l) = 2\Phi_s$. Il primo caso si applica ad $\alpha'$. Quindi gli accoppiamenti sono interi, $s_\alpha(\Phi_s) = T s_{\alpha'}(\Phi_l) = T(\Phi_l) = \Phi_s$ e $s_\alpha(\Phi_l) = T s_{\alpha'}(2\Phi_s) = 2T(\Phi_s) = \Phi_l$. Dunque (R3) e (R4) valgono.

3. $\Phi_l$ è il sistema di radici $D_4$. È irriducibile e genera $\mathbb{R}^4$. Se $\Phi$ fosse l'unione di due parti non vuote ortogonali, $\Phi_l$ sarebbe contenuto in una di esse. Allora l'altra parte sarebbe ortogonale a $\mathbb{R}^4$, il che è impossibile. Quindi $\Phi$ è irriducibile, di rango $4$ con $48$ radici. Gli altri tipi di rango $4$ hanno $20$, $32$, $32$ e $24$ radici. Quindi il tipo è $F_4$.
:::

::: solution exr:dynk-e8
1. Ci sono $9 \cdot 8 = 72$ vettori $\varepsilon_i - \varepsilon_j$ e $2 \cdot \binom93 = 168$ altri, quindi in totale ce ne sono $240$. Sia $M$ l'insieme dei vettori $ch + a$ in $E$ con $c \in \mathbb{Z}$ e $a \in \mathbb{Z}^9$. È chiuso rispetto a somme e differenze. Un vettore di $M$ ha somma delle coordinate $0$, quindi $\sum a_i = -3c$, e $(h, a) = -c$. Inoltre $(h, h) = 1$. Per $x = ch + a$ e $y = dh + b$ in $M$ si ottiene
$$ (x, y) = cd + c(h, b) + d(h, a) + (a, b) = cd - cd - cd + (a, b) = (a, b) - cd \in \mathbb{Z} . $$

Ora sia $(x, x) = 2$. Poiché $3h$ ha coordinate intere, possiamo prendere $c \in \{0, 1, -1\}$. Se $c = 0$, allora $x$ ha coordinate intere con somma $0$ e quadrato della lunghezza $2$, quindi $x = \varepsilon_i - \varepsilon_j$. Se $c = 1$, allora $\sum a_i^2 = 3$ e $\sum a_i = -3$. Dunque $\sum(a_i^2 + a_i) = 0$. Ogni termine è un intero $\geq 0$, quindi $a_i \in \{0, -1\}$ ed esattamente tre di essi valgono $-1$. Così $x = h - \varepsilon_i - \varepsilon_j - \varepsilon_k$. Per $c = -1$ si ottengono gli opposti di questi. Quindi $\Psi$ è l'insieme di tutti gli $x \in M$ con $(x, x) = 2$.

Gli assiomi seguono come per $E_8$ nel testo. $\Psi$ è finita, genera $E$ e non contiene $0$. Tutti i vettori hanno la stessa lunghezza, quindi (R2) è verificato. Abbiamo $\langle\beta, \alpha\rangle = (\beta, \alpha) \in \mathbb{Z}$. Il vettore $s_\alpha(\beta) = \beta - (\beta, \alpha)\alpha$ appartiene a $M$ e ha lunghezza $\sqrt2$, quindi appartiene a $\Psi$.

2. Sia $\gamma \in E$ con coordinate $\gamma_i = \tfrac53 - i$ per $i \leq 8$ e $\gamma_9 = \tfrac{68}{3}$. La somma è $\tfrac{40}{3} - 36 + \tfrac{68}{3} = 0$, quindi $(\gamma, h) = 0$. Calcoliamo i prodotti con $\Psi$ a meno di segno.

- Per $i < j \leq 8$: $(\gamma, \varepsilon_i - \varepsilon_j) = j - i$.
- Per $i \leq 8$: $(\gamma, \varepsilon_9 - \varepsilon_i) = 21 + i$.
- Per $i < j < k \leq 8$: $(\gamma, h - \varepsilon_i - \varepsilon_j - \varepsilon_k) = i + j + k - 5 \geq 1$.
- Per $i < j \leq 8$: $(\gamma, h - \varepsilon_i - \varepsilon_j - \varepsilon_9) = i + j - 26 \leq -11$.

Tutti sono interi e diversi da $0$. I sette vettori $\varepsilon_i - \varepsilon_{i+1}$ hanno valore $1$, così come $h - \varepsilon_1 - \varepsilon_2 - \varepsilon_3$. Per il @lem:dynk-base-test queste $8$ radici formano una base. Le prime sette formano una catena di archi semplici. L'ultima radice ha prodotto $-1$ con $\varepsilon_3 - \varepsilon_4$ e $0$ con le altre sei. Quindi il diagramma è $T_{5,3,2}$ con il terzo vertice della catena come vertice comune, e questo è $E_8$.

3. Il sistema del punto 2 della @prop:dynk-exceptional-roots ha una base con lo stesso diagramma. Per il @thm:dynk-cartan-determines i due sistemi sono isomorfi.
:::

::: solution exr:dynk-octonions
Usiamo le regole $x \times (y \times z) = (x \cdot z)y - (x \cdot y)z$ e $u \cdot (x \times u') = -x \cdot (u \times u')$. Per ogni matrice $A$ di tipo $3 \times 3$ usiamo inoltre
$$ A^\mathsf{T}(v \times v') + Av \times v' + v \times Av' = \operatorname{tr}(A)\,(v \times v') . $$
La chiamiamo regola della traccia. Il prodotto del primo membro con un vettore $v''$ è $\det(v, v', Av'') + \det(Av, v', v'') + \det(v, Av', v'')$, e questo è $\operatorname{tr}(A)\det(v, v', v'')$.

*Punto 1.* Siano $X = (a, b, u, w)$, $X' = (a', b', u', w')$ e $XX' = (P, Q, U, W)$.

Per $D_A$: le prime due componenti di $D_A(X)X' + XD_A(X')$ sono $Au \cdot w' - u \cdot A^\mathsf{T}w' = 0$ e $-A^\mathsf{T}w \cdot u' + w \cdot Au' = 0$. La terza è $A(au' + b'u) + A^\mathsf{T}w \times w' + w \times A^\mathsf{T}w'$. Per la regola della traccia applicata a $A^\mathsf{T}$ e $\operatorname{tr}(A) = 0$ essa vale $AU$. La quarta è $-A^\mathsf{T}W$ nello stesso modo.

Per $D_x$ calcoliamo $D_x(X)X' + XD_x(X')$.

- Prima componente: $-(x \cdot w)a' + (a - b)x \cdot w' - a(x \cdot w') + u \cdot (x \times u')$. Questa è $-x \cdot (a'w + bw' + u \times u') = -x \cdot W$. La seconda componente è $x \cdot W$ con un calcolo analogo.
- Terza componente: $-(x \cdot w)u' + (a - b)b'x - (x \times u) \times w' + a(a' - b')x + (x \cdot w')u - w \times (x \times u')$. Qui $(x \times u) \times w' = (x \cdot w')u - (u \cdot w')x$ e $w \times (x \times u') = (w \cdot u')x - (w \cdot x)u'$. Ciò che resta è $(aa' - bb' + u \cdot w' - w \cdot u')x = (P - Q)x$.
- Quarta componente: $a'(x \times u) + (x \cdot w)w' + (a - b)(x \times u') - (x \cdot w')w + b(x \times u') + (a' - b')(u \times x)$. Questa è $x \times (au' + b'u) - \bigl((x \cdot w')w - (x \cdot w)w'\bigr) = x \times U$.

Quindi $D_x$ è una derivazione. L'applicazione $\tau(a, b, u, w) = (b, a, -w, -u)$ è un automorfismo di $\mathbb{O}$ con $\tau^2 = 1$, come si vede guardando la formula del prodotto. Abbiamo $\tau D_y \tau = D^y$. Quindi anche $D^y$ è una derivazione.

*Punto 2.* Sia $D$ una derivazione. Da $1 \cdot 1 = 1$ si ricava $D(1) = 0$. Sia $D(p) = (\alpha, \beta, x, y)$. Da $p^2 = p$ si ricava $D(p) = D(p)p + pD(p) = (\alpha, 0, 0, y) + (\alpha, 0, x, 0)$. Quindi $\alpha = \beta = 0$. Poiché $D_x(p) = (0, 0, x, 0)$ e $D^y(p) = (0, 0, 0, y)$, la derivazione $D' = D - D_x - D^y$ soddisfa $D'(p) = 0$, e inoltre $D'(m) = D'(1) - D'(p) = 0$.

I vettori $(0, 0, u, 0)$ sono gli $X$ tali che $pX = X$ e $Xp = 0$. Quindi $D'$ manda questo spazio in sé e $D'(0, 0, u, 0) = (0, 0, Au, 0)$ per una matrice $A$. Allo stesso modo $D'(0, 0, 0, w) = (0, 0, 0, Bw)$. Il prodotto di $(0, 0, u, 0)$ e $(0, 0, 0, w')$ è $(u \cdot w')p$. Quindi $Au \cdot w' + u \cdot Bw' = 0$ per ogni $u, w'$, e $B = -A^\mathsf{T}$. Il prodotto di $(0, 0, u, 0)$ e $(0, 0, u', 0)$ è $(0, 0, 0, u \times u')$. Quindi $-A^\mathsf{T}(u \times u') = Au \times u' + u \times Au'$. Per la regola della traccia, $\operatorname{tr}(A) = 0$. Quindi $D' = D_A$. Se $D_A + D_x + D^y = 0$, applicandola a $p$ si ottiene $x = y = 0$, e allora $A = 0$. Quindi la dimensione è $8 + 3 + 3 = 14$.

*Punto 3.* Sia $\mathfrak{g} = \operatorname{Der}(\mathbb{O})$. Per il punto 2 una derivazione è determinata dal suo valore in $p$ e dalla sua azione sui vettori $(0, 0, u, 0)$. Usiamo questo per trovare le parentesi.

- $[D_A, D_{A'}] = D_{[A, A']}$. Quindi i $D_A$ formano una copia di $\mathfrak{sl}_3$.
- $[D_A, D_x] = D_{Ax}$. Entrambi i membri mandano $p$ in $(0, 0, Ax, 0)$. Su $(0, 0, u, 0)$ il primo membro dà $-A^\mathsf{T}(x \times u) - x \times Au$ nella quarta componente, e questa è $Ax \times u$ per la regola della traccia. Con $\tau$ si ottiene $[D_A, D^y] = D^{-A^\mathsf{T}y}$, poiché $\tau D_A \tau = D_{-A^\mathsf{T}}$.
- $[D_x, D_{x'}]$ manda $p$ in $(0, 0, 0, 2x \times x')$. Quindi è $D^{2x \times x'} + D_B$ per una qualche matrice $B$.
- $[D_x, D^y] = D_B$ con $B = (x \cdot y)I - 3xy^\mathsf{T}$. Manda $p$ in $0$. Su $(0, 0, u, 0)$ dà $-2(y \cdot u)x - y \times (x \times u) = (x \cdot y)u - 3(y \cdot u)x$ nella terza componente.

Sia $H$ l'insieme delle $D_A$ con $A$ matrice diagonale di traccia $0$, e siano $a_1, a_2, a_3$ i suoi elementi. Allora $H$ è abeliana di dimensione $2$. Agisce su $D_{E_{ij}}$ tramite $a_i - a_j$, su $D_{e_i}$ tramite $a_i$ e su $D^{e_i}$ tramite $-a_i$. Queste $6 + 3 + 3 = 12$ funzioni su $H$ non sono $0$ e sono diverse tra loro. Quindi solo gli elementi di $H$ commutano con $H$. Dunque $H$ è una sottoalgebra torale massimale, e $\mathfrak{g}$ è la somma di $H$ e di $12$ rette con funzioni diverse.

Sia $I \neq 0$ un ideale. È una somma di spazi di peso di $H$. Se contenesse solo elementi di $H$, allora per $h \neq 0$ in $I$ qualche funzione avrebbe un valore $\lambda(h) \neq 0$, e la sua retta sarebbe in $I$. Quindi $I$ contiene una delle $12$ rette. Se contiene $D_{E_{ij}}$, contiene $[D_{E_{ij}}, D_{e_j}] = D_{e_i}$. Se contiene qualche $D_{e_i}$, contiene tutti i $D_x$ per azione di $\mathfrak{sl}_3$. Allora contiene $[D_x, D^y]$ per tutti $x$ e $y$. Per $x = e_i$, $y = e_j$ con $i \neq j$ questo è $-3D_{E_{ij}}$, e per $i = j$ è $D_B$ con $B = I_3 - 3E_{ii}$, dove $I_3$ è la matrice identità. Questi generano la copia di $\mathfrak{sl}_3$. Infine $[D_A, D^y] = D^{-A^\mathsf{T}y}$ dà tutti i $D^y$. Quindi $I = \mathfrak{g}$. Se $I$ contiene qualche $D^{e_i}$, lo stesso ragionamento vale dopo $\tau$. Quindi $\mathfrak{g}$ è semplice. Ha rango $2$ e $12$ radici, quindi il suo tipo è $G_2$. Per il @thm:dynk-classification è isomorfo a $\mathfrak{g}_2$.
:::

::: solution exr:dynk-gabriel
1. Siano $K_1 = \ker f$ e $K_2 = \ker(g \circ f)$. Allora $K_1 \subseteq K_2$. Scegliamo $A$ e $B$ tali che $K_2 = K_1 \oplus A$ e $V_1 = K_2 \oplus B$. L'applicazione $f$ è iniettiva su $A \oplus B$ e $f(A) \subseteq \ker g$. Se $b \in B$ e $g(f(b)) = 0$, allora $b \in K_2$ e $b = 0$. Quindi $g$ è iniettiva su $f(B)$ e $f(B) \cap \ker g = 0$. Scegliamo $C$ tale che $\ker g = f(A) \oplus C$ e $D$ tale che $V_2 = \ker g \oplus f(B) \oplus D$. Allora $g$ è iniettiva su $f(B) \oplus D$. Scegliamo $F$ tale che $V_3 = g(f(B)) \oplus g(D) \oplus F$. Così la rappresentazione è la somma diretta delle sei rappresentazioni
$$ \begin{gathered} K_1 \to 0 \to 0, \quad A \to f(A) \to 0, \quad B \to f(B) \to g(f(B)), \\ 0 \to C \to 0, \quad 0 \to D \to g(D), \quad 0 \to 0 \to F . \end{gathered} $$
Tutte le applicazioni in esse che non sono necessariamente $0$ sono isomorfismi. Una base di $K_1$, $A$, $B$, $C$, $D$ o $F$ scompone ciascuna di esse in copie di una rappresentazione della tabella.

2. In ciascuna delle sei rappresentazioni gli spazi hanno dimensione $0$ o $1$. Supponiamo che una di esse sia una somma diretta di due. Allora ogni vertice con lo spazio $k$ appartiene a uno dei due addendi. Se due di questi vertici sono uniti, l'applicazione tra loro non è $0$, quindi appartengono allo stesso addendo. I vertici con lo spazio $k$ si susseguono senza buchi. Quindi appartengono tutti a un solo addendo, e l'altro è $0$. Le radici positive di $A_3$ sono $\varepsilon_i - \varepsilon_j = \alpha_i + \dots + \alpha_{j-1}$ per $i < j \leq 4$. I loro coefficienti sono i sei vettori delle dimensioni.

3. Ora siano $f \colon V_1 \to V_2$ e $g \colon V_3 \to V_2$. Poniamo $P = f(V_1)$, $Q = g(V_3)$ e $J = P \cap Q$. Scegliamo $P'$, $Q'$ e $R$ tali che $P = J \oplus P'$, $Q = J \oplus Q'$ e $V_2 = J \oplus P' \oplus Q' \oplus R$. Scegliamo in $V_1$ un complemento di $\ker f$. L'applicazione $f$ lo manda isomorficamente su $J \oplus P'$, quindi il complemento è $A_1 \oplus A_2$ con $f(A_1) = J$ e $f(A_2) = P'$. Allo stesso modo $V_3 = \ker g \oplus B_1 \oplus B_2$ con $g(B_1) = J$ e $g(B_2) = Q'$. Dunque la rappresentazione è la somma di
$$ \begin{gathered} \ker f \to 0 \leftarrow 0, \quad 0 \to 0 \leftarrow \ker g, \quad 0 \to R \leftarrow 0, \\ A_2 \to P' \leftarrow 0, \quad 0 \to Q' \leftarrow B_2, \quad A_1 \to J \leftarrow B_1 . \end{gathered} $$
Tutte le applicazioni sono isomorfismi dove entrambi gli spazi non sono $0$. Nell'ultima prendiamo una base di $J$ e le sue controimmagini in $A_1$ e $B_1$. Si ottengono copie di sei rappresentazioni con i vettori delle dimensioni della tabella. Sono indecomponibili con il ragionamento del punto 2.
:::

::: solution exr:dynk-compute
La funzione `FiniteType` del pacchetto Go di questo capitolo esegue la ricerca. Mantiene una matrice quando i nuovi minori principali sono positivi. `Connected` verifica se il grafo è connesso e `Canonical` trova una forma comune per tutti i riordinamenti di una matrice. I conteggi sono $1, 5, 15, 88$ e $1, 3, 3, 5$.

Un riordinamento produce la stessa matrice esattamente quando è una simmetria del diagramma. Quindi le matrici di un tipo sono $n!$ diviso il numero di simmetrie.

| Rango | Matrici per ogni tipo | Somma |
| --- | --- | --- |
| $2$ | $A_2$: $2/2$, $B_2$: $2$, $G_2$: $2$ | $5$ |
| $3$ | $A_3$: $6/2$, $B_3$: $6$, $C_3$: $6$ | $15$ |
| $4$ | $A_4$: $24/2$, $B_4$: $24$, $C_4$: $24$, $D_4$: $24/6$, $F_4$: $24$ | $88$ |
:::

::: solution exr:dynk-lean
```lean
import Mathlib

example (ι R M N : Type*) [CommRing R] [CharZero R] [IsDomain R] [Finite ι]
    [AddCommGroup M] [Module R M] [AddCommGroup N] [Module R N]
    (P : RootPairing ι R M N) [P.EmbeddedG2] [P.IsIrreducible] :
    Nat.card ι = 12 :=
  RootPairing.EmbeddedG2.card_index_eq_twelve P
```

Le radici sono numerate dal tipo finito `ι`, quindi `Nat.card ι` è il numero delle radici. L'enunciato dice che un sistema di radici irriducibile con un accoppiamento $-3$ ha $12$ radici. Per la classificazione è $G_2$. Nella nostra dimostrazione questo è il passo 1 del @thm:dynk-diagrams: nessun altro arco incontra un arco triplo.
:::
