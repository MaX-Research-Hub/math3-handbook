---
title: Dilatazione del volume
source: content/A1-linear-algebra/07-determinants/08-volume-scaling.md
source_hash: "5c051f2a"
translator: agent
reviewed_by: ""
---

Abbiamo cominciato con aree e volumi, e con aree e volumi concludiamo. Una matrice reale $n \times n$, $A$, è l'applicazione $\mathbf{x} \mapsto A\mathbf{x}$ di $\mathbb{R}^n$. Trasforma il cubo unitario nel parallelepipedo generato dalle colonne di $A$, e ogni altro insieme $S$ in un insieme $A(S)$, l'insieme dei punti $A\mathbf{x}$ per $\mathbf{x}$ in $S$. Il determinante ci dice come cambia il volume.

::: theorem thm:det-volume (Una matrice moltiplica i volumi per il proprio determinante)
Sia $A$ una matrice reale $n \times n$ e sia $S$ un insieme in $\mathbb{R}^n$ che ha un volume. Allora $A(S)$ ha un volume, e
$$ \operatorname{vol} A(S) = |\det A| \operatorname{vol} S . $$ {#eq:volume-scaling}
In particolare, il parallelepipedo generato dalle colonne di $A$, e quindi anche quello generato dalle sue righe, ha volume $|\det A|$.
:::

Che cosa significhi «un insieme che ha un volume» e che cosa sia il volume di un insieme curvo appartiene alla teoria della misura in un volume successivo. Lì il teorema è dimostrato per tutti quegli insiemi. La versione in Lean, nel riquadro dopo la dimostrazione, usa la teoria della misura di Mathlib e vale per ogni insieme. Qui lo dimostriamo per le scatole, gli insiemi $[p_1, q_1] \times \dots \times [p_n, q_n]$ il cui volume è il prodotto delle lunghezze $q_i - p_i$, e spieghiamo perché il resto segue.

::: proof
Supponiamo prima che $A$ sia singolare. Le sue colonne non generano $\mathbb{R}^n$ (@sec:product-rule), quindi tutti i punti $A\mathbf{x}$ stanno in un sottospazio di dimensione minore, che ha volume 0 in $\mathbb{R}^n$. Entrambi i membri dell'@eq:volume-scaling sono 0.

Ora supponiamo che $A$ sia invertibile. Allora $A = E_1 \cdots E_k$ con matrici elementari, e $A(S) = E_1(E_2(\cdots E_k(S)))$. Per la regola del prodotto vale $|\det A| = |\det E_1| \cdots |\det E_k|$. Quindi basta dimostrare @eq:volume-scaling per una sola matrice elementare $E$ alla volta, e per ogni insieme che ha un volume.

Prendiamo una scatola $S$. Lo scambio $P_{ij}$ scambia le coordinate $i$ e $j$ di ogni punto, quindi $P_{ij}(S)$ è una scatola con gli stessi spigoli in un ordine diverso: il volume resta invariato e $|\det P_{ij}| = 1$. La dilatazione $D_i(c)$ moltiplica la coordinata $i$ per $c$, quindi $D_i(c)(S)$ è una scatola con lo spigolo $i$ moltiplicato per $|c|$: il volume viene moltiplicato per $|c| = |\det D_i(c)|$. Lo scorrimento $E_{ij}(c)$ aggiunge $c x_j$ alla coordinata $i$ e lascia invariate le altre coordinate. Tagliamo la scatola fissando tutte le coordinate diverse da $i$ e $j$. Ogni fetta è un rettangolo nel piano $(x_i, x_j)$, e lo scorrimento lo trasforma in un parallelogramma con la stessa base e la stessa altezza, quindi con la stessa area, come nella @fig:shear-preserves-area. Il volume di $E_{ij}(c)(S)$ è la somma delle aree di queste fette sulle altre coordinate, quindi è uguale al volume di $S$, e $|\det E_{ij}(c)| = 1$.

Per un insieme generale $S$ con un volume, ricopriamo $\mathbb{R}^n$ con una griglia di cubetti. I cubetti interni a $S$ e i cubetti che incontrano $S$ danno due unioni di scatole, una dentro $S$ e una attorno a $S$. I loro volumi si avvicinano a $\operatorname{vol} S$ quanto si vuole, se la griglia è abbastanza fine. L'applicazione $E$ li trasforma in insiemi dentro $E(S)$ e attorno a $E(S)$, e i loro volumi sono $|\det E|$ volte più grandi, perché le immagini di cubetti diversi si sovrappongono solo lungo i loro bordi. Quindi $\operatorname{vol} E(S)$ è $|\det E| \operatorname{vol} S$. Rendere esatto questo ultimo passo è il lavoro della teoria della misura.
:::

::: lean thm:det-volume
:::

Nel piano, la @fig:volume-scaling mostra il teorema per un disco. L'immagine del disco unitario tramite una matrice invertibile è un'ellisse, e la sua area è $|\det A|\,\pi$. I quadratini della griglia spiegano perché: ogni quadrato unitario va in un parallelogramma di area $|\det A|$, e il disco è formato da molti quadratini piccoli.

::: figure fig:volume-scaling {fig=a1-volume-scaling width=0.95}
Una matrice moltiplica tutte le aree per un numero. (a) Il disco unitario sulla griglia di quadrati. (b) La sua immagine tramite $A = \begin{bmatrix} 2 & 1 \\ 0.5 & 1.5 \end{bmatrix}$ è un'ellisse sulla griglia di parallelogrammi. Ogni quadrato di area 1 va in un parallelogramma di area $\det A = 2.5$, e l'ellisse ha area $2.5\pi \approx 7.85$.
:::

## Orientamento

Il valore assoluto dimentica il segno di $\det A$. Il segno dice se l'applicazione conserva l'orientamento dello spazio o lo capovolge. Nel piano, $\det A > 0$ significa che la rotazione da $A\mathbf{e}_1$ ad $A\mathbf{e}_2$ è antioraria, come quella da $\mathbf{e}_1$ a $\mathbf{e}_2$, e $\det A < 0$ significa che l'applicazione agisce come uno specchio, come nella @fig:determinants-opening. In ogni dimensione usiamo il segno per dare i nomi.

::: remark rem:orientation (Orientamento)
Un elenco ordinato di $n$ vettori $\mathbf{v}_1, \dots, \mathbf{v}_n$ in $\mathbb{R}^n$ è [orientato positivamente]{.idx} se la matrice che ha questi vettori come righe ha determinante positivo, e [orientato negativamente]{.idx} se ha determinante negativo. In $\mathbb{R}^3$ un elenco orientato positivamente si dice anche destrorso. Se i vettori si muovono in modo continuo e non diventano mai linearmente dipendenti, il determinante varia in modo continuo e non è mai 0, quindi conserva il proprio segno.
:::

Questa è la forma esatta della regola della mano destra dell'@rem:right-hand. Sia $\mathbf{u} \times \mathbf{v} \neq \mathbf{0}$. Per l'@eq:det-triple e la @prop:triple-product,
$$ \det \begin{bmatrix} \mathbf{u} \\ \mathbf{v} \\ \mathbf{u} \times \mathbf{v} \end{bmatrix} = \mathbf{u} \cdot (\mathbf{v} \times (\mathbf{u} \times \mathbf{v})) = (\mathbf{u} \times \mathbf{v}) \cdot (\mathbf{u} \times \mathbf{v}) = \lVert \mathbf{u} \times \mathbf{v} \rVert^2 > 0 . $$
Quindi $\mathbf{u}$, $\mathbf{v}$, $\mathbf{u} \times \mathbf{v}$ è sempre destrorso, come $\mathbf{e}_1$, $\mathbf{e}_2$, $\mathbf{e}_3$. La regola con le dita della mano destra serve solo a riconoscere l'orientamento di $\mathbf{e}_1$, $\mathbf{e}_2$, $\mathbf{e}_3$ nei nostri disegni.

Il prodotto vettoriale stesso è un determinante. Per ogni $\mathbf{x}$ in $\mathbb{R}^3$, @eq:det-triple dà $\mathbf{x} \cdot (\mathbf{v} \times \mathbf{w}) = \det[\mathbf{x}; \mathbf{v}; \mathbf{w}]$, il determinante che ha per righe $\mathbf{x}$, $\mathbf{v}$, $\mathbf{w}$. Sviluppalo lungo la prima riga: i coefficienti di $x_1$, $x_2$, $x_3$ sono i cofattori $C_{11}$, $C_{12}$, $C_{13}$, quindi sono loro le coordinate di $\mathbf{v} \times \mathbf{w}$. Da qui viene lo schema da ricordare
$$ \mathbf{v} \times \mathbf{w} = \begin{vmatrix} \mathbf{e}_1 & \mathbf{e}_2 & \mathbf{e}_3 \\ v_1 & v_2 & v_3 \\ w_1 & w_2 & w_3 \end{vmatrix} , $$
dove la prima riga contiene vettori, e lo sviluppo lungo quella riga è l'unico significato delle barre verticali.

## Oltre le applicazioni lineari

Un'applicazione che non è lineare dilata in modo diverso in punti diversi. Intorno a un punto, un'applicazione regolare agisce quasi come un'applicazione lineare, la sua derivata, che è una matrice. Il determinante di quella matrice è il fattore locale per i volumi. Questa è la regola del cambio di variabile negli integrali di più variabili, oggetto di un volume successivo. Il fattore $r$ in $dx\,dy = r\,dr\,d\theta$ per le coordinate polari è un determinante di questo tipo.

::: pitfall pit:volume-not-dimension
Il @thm:det-volume riguarda le matrici $n \times n$ e i volumi in $\mathbb{R}^n$. Una matrice $3 \times 2$ manda il piano su un piano nello spazio, e anche lì le aree sono moltiplicate per un fattore, ma quel fattore è $\sqrt{\det(A^{\mathsf T}A)}$, non un determinante di $A$, che non è quadrata. Nel Capitolo 11 incontriamo la matrice $A^{\mathsf T}A$.
:::

::: check chk:volume-scaling
1. Una matrice $A$ ha $\det A = -3$. Qual è l'area dell'immagine di un triangolo di area 2 tramite $A$? $A$ conserva l'orientamento?
2. Trova l'area dell'ellisse $\{(2x, 3y) : x^2 + y^2 \le 1\}$ come immagine del disco unitario.
3. L'elenco $(1, 0, 0)$, $(0, 0, 1)$, $(0, 1, 0)$ è destrorso?
:::
