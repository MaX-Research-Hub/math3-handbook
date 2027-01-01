---
title: L'algoritmo
source: content/C5-data-analysis/09-spectral-clustering/05-spc-algorithm.md
source_hash: "c3df5600"
translator: agent
reviewed_by: ""
---

La @sec:spc-cuts ha rilassato il taglio normalizzato in $k$ autovettori di $L_{\mathrm{sym}}$ e ha lasciato aperto un passaggio di arrotondamento. Ng, Jordan e Weiss arrotondano con il k-means sulle righe degli autovettori, dopo aver normalizzato ogni riga a lunghezza 1 [@ngjordanweiss2002]. Questa sezione espone il loro metodo, dimostra che trova i gruppi quando nessun arco li unisce e lo applica agli anelli e alle cifre.

## Le righe come nuovi punti

::: definition def:spc-embedding (Immersione spettrale)
Sia $W$ un grafo di similarità con tutti i gradi positivi, e sia $\lambda_k < \lambda_{k + 1}$ per $L_{\mathrm{sym}}$. Sia $U$ una matrice $n \times k$ a colonne ortonormali che sono autovettori di $L_{\mathrm{sym}}$ relativi a $\lambda_1, \dots, \lambda_k$, e sia $u_i^{\mathsf T}$ la riga $i$ di $U$. L'**immersione spettrale** manda il vertice $i$ in $t_i = u_i / \lVert u_i \rVert$, oppure in $t_i = 0$ quando $u_i = 0$.
:::

::: lean def:spc-embedding
:::

La matrice $U$ non è unica. Le sue colonne generano la somma degli autospazi relativi a $\lambda_1, \dots, \lambda_k$, che è unica perché $\lambda_k < \lambda_{k + 1}$. Ogni altra scelta è $U Q$ con $Q$ ortogonale, e manda il vertice $i$ in $Q^{\mathsf T} t_i$. Una mappa ortogonale conserva tutte le distanze, quindi il k-means dà gli stessi cluster in entrambi i casi. Il metodo non dipende dagli autovettori che un risolutore restituisce per caso.

Il **clustering spettrale** raggruppa i vertici di un grafo di similarità con il k-means su un'immersione spettrale. L'@alg:spc-njw lo espone nella forma di Ng, Jordan e Weiss.

::: algorithm alg:spc-njw (Clustering spettrale di Ng, Jordan e Weiss)
1. costruisci un grafo di similarità $W$ sui dati (@alg:spc-graph)
2. $U \leftarrow$ autovettori ortonormali di $L_{\mathrm{sym}}$ relativi ali suoi $k$ autovalori più piccoli, come colonne di una matrice $n \times k$
3. per $i = 1, \dots, n$: $t_i \leftarrow u_i / \lVert u_i \rVert$
4. raggruppa $t_1, \dots, t_n$ con il k-means, con inizializzazione k-means++ e più esecuzioni (@alg:kmc-plusplus, @alg:kmc-lloyd)
5. restituisci le etichette dei punti
:::

La funzione `NJW` del pacchetto `spectral` svolge le righe da 2 a 5. Prende gli autovettori dal chiamante, oppure da un risolutore denso quando il grafo è piccolo.

```go file=examples/C5/spectral/njw.go region=spc-njw
if U == nil {
    _, U = Smallest(SymLaplacian(g)) // eigenvectors of L_sym, smallest eigenvalue first
}
T := Embed(U, k)                                 // the first k entries of each row, scaled to length 1
lab, _, _ := cluster.KMeans(r, T, k, runs, true) // k-means++ seeding, best of the runs
```

Altre versioni arrotondano altri autovettori. Shi e Malik usano gli autovettori di $L_{\mathrm{rw}}$, le cui righe sono $D^{-1/2} u_i$, senza la normalizzazione a lunghezza 1 [@shimalik2000]. La versione non normalizzata prende gli autovettori di $L$ e rilassa il taglio rapportato. Von Luxburg preferisce le versioni normalizzate, poiché solo esse bilanciano il taglio secondo il volume e il loro rilassamento converge all'aumentare del campione [@vonluxburg2007].

## Il caso ideale

::: theorem thm:spc-ideal (Clustering spettrale nel caso ideale)
Supponi che il grafo di similarità abbia le componenti connesse $A_1, \dots, A_k$ e tutti i gradi positivi. Sia $U$ una matrice $n \times k$ le cui colonne ortonormali generano il nucleo di $L_{\mathrm{sym}}$, e sia $Z$ la matrice dalle colonne $z_j = D^{1/2} \mathbf{1}_{A_j} / \sqrt{\operatorname{vol} A_j}$.

1. $U = Z Q$ per una matrice ortogonale $Q$ di tipo $k \times k$.
2. Sia $q_j^{\mathsf T}$ la riga $j$ di $Q$. Per $i \in A_j$ vale $u_i = \sqrt{d_i / \operatorname{vol} A_j} \, q_j$ e $t_i = q_j$. Quindi l'immersione manda ogni componente in un singolo punto, e i $k$ punti sono ortonormali.
3. Ogni esecuzione di k-means con inizializzazione k-means++ su $t_1, \dots, t_n$ restituisce le componenti come cluster.
:::

::: proof
Per la parte 4 del @thm:spc-laplacians, il nucleo di $L_{\mathrm{sym}}$ ha dimensione $k$ ed è generato dai $D^{1/2} \mathbf{1}_{A_j}$. Questi vettori hanno supporti disgiunti e $\lVert D^{1/2} \mathbf{1}_{A_j} \rVert^2 = \sum_{i \in A_j} d_i = \operatorname{vol} A_j$, quindi i $z_j$ formano una base ortonormale del nucleo. Le colonne di $U$ ne formano un'altra. Quindi $U = Z Q$ con $Q = Z^{\mathsf T} U$, e $Q^{\mathsf T} Q = U^{\mathsf T} Z Z^{\mathsf T} U = U^{\mathsf T} U = I_k$, poiché $Z Z^{\mathsf T}$ è la proiezione ortogonale sullo spazio delle colonne di $U$. Questo dimostra la parte 1.

La riga $i$ di $Z$ ha un solo elemento non nullo, $\sqrt{d_i / \operatorname{vol} A_j}$, in colonna $j$, per $i \in A_j$. Quindi la riga $i$ di $U = Z Q$ è questo numero moltiplicato per la riga $j$ di $Q$. Le righe di una matrice ortogonale sono ortonormali, quindi $\lVert u_i \rVert = \sqrt{d_i / \operatorname{vol} A_j} > 0$ e $t_i = q_j$. Questo dimostra la parte 2.

Per la parte 3, i dati immersi contengono $k$ punti distinti $q_1, \dots, q_k$, alla distanza $\sqrt 2$ l'uno dall'altro. Il k-means++ sceglie il primo centro tra i dati. Ogni centro successivo viene scelto con probabilità proporzionale al quadrato della distanza dal centro più vicino finora (@alg:kmc-plusplus). Un punto uguale a un centro ha probabilità 0, quindi ogni scelta dà un nuovo $q_j$, e i $k$ centri sono $q_1, \dots, q_k$. Il primo passaggio di assegnazione colloca ogni $t_i = q_j$ con il centro a distanza 0, quindi i cluster sono le componenti. Le medie sono gli stessi centri, e il passaggio successivo non cambia nessuna etichetta. L'obiettivo vale 0, il suo valore minimo, quindi la migliore tra le esecuzioni dà di nuovo le componenti.
:::

::: lean thm:spc-ideal
:::

La normalizzazione a lunghezza 1 è importante. Senza di essa le righe di una componente stanno sulla semiretta passante per $q_j$, alle distanze $\sqrt{d_i / \operatorname{vol} A_j}$ dall'origine. Un vertice di grado piccolo si trova così vicino all'origine, vicino alle semirette di tutte le componenti. Quando pochi archi uniscono le componenti, un tale vertice è facile da collocare nel posto sbagliato.

La @fig:spc-rings torna agli anelli del Capitolo 7. Con $k = 2$, il k-means (20 esecuzioni, seme 2) divide il piano in due metà, con indice di Rand aggiustato $-0.0012$ (@def:kmc-ari). Il grafo dei 10 primi vicini della @sec:spc-graphs ha gli anelli come componenti, e il @thm:spc-ideal si applica: il clustering spettrale trova gli anelli.

::: figure fig:spc-rings {fig=c5-spc-rings width=0.95}
I due anelli simulati del Capitolo 7, 150 punti ciascuno sui raggi 1 e 3 (seme 20261223). Nel primo riquadro: k-means con $k = 2$ divide il piano in due metà, con indice di Rand aggiustato $-0.0012$ e 143 punti collocati nel posto sbagliato. Nel secondo riquadro: L'@alg:spc-njw sul grafo dei 10 primi vicini trova i due anelli, con indice di Rand aggiustato 1.
:::

Il grafo gaussiano degli anelli è connesso, quindi non è il caso ideale. Con $\sigma = 0.5$ i suoi autovalori sono $0$, $0.0013$ e poi $0.0131$, e l'immersione è vicino a quello ideale (@fig:spc-embedding). La @sec:spc-perturbation spiega il perché.

::: figure fig:spc-embedding {fig=c5-spc-embedding width=0.95}
Le righe di $U$ (primo riquadro) e i punti immersi $t_i$ (secondo riquadro) per il grafo gaussiano con $\sigma = 0.5$ sui due anelli, con il colore dell'anello. Le righe di ogni anello stanno vicino a una semiretta, a distanze che variano con il grado. Dopo la normalizzazione i 150 punti di ogni anello stanno entro un arco di $0.61$ gradi, e i due archi distano almeno $89.17$ gradi. Il clustering spettrale trova gli anelli, con indice di Rand aggiustato 1.
:::

Le lune della @sec:spc-graphs mostrano il ruolo del grafo. Prendi 100 punti simulati su ciascuna luna, con lo stesso rumore 0.08 (seme 20261901). Il k-means con $k = 2$ ha indice di Rand aggiustato 0.2564 e colloca nel posto sbagliato 49 punti. Il clustering spettrale sul grafo gaussiano con $\sigma = 0.1$ trova le lune, con indice 1. Con $\sigma = 0.15$ ne colloca 3 nel posto sbagliato, e sul grafo dei 5 primi vicini ne colloca 21, con indice 0.6223. Il grafo decide ciò che il metodo può vedere.

## Calcolo degli autovettori

I risolutori densi di C3 costano $O(n^3)$ operazioni. I grafi del clustering spettrale sono sparsi, e ci servono solo pochi autovettori. Il metodo di Lanczos (@alg:arn-lanczos) richiede solo il prodotto $v \mapsto L_{\mathrm{sym}} v = v - D^{-1/2} W D^{-1/2} v$. Per un grafo dei $k$ primi vicini questo prodotto costa $O(nk)$ operazioni. Gli autovalori più piccoli di $L_{\mathrm{sym}}$ stanno in fondo allo spettro, quindi i valori di Ritz convergono prima a essi (@thm:arn-kaniel-paige).

In virgola mobile i vettori di Lanczos perdono l'ortogonalità man mano che i valori di Ritz convergono, e compaiono copie degli autovalori già trovati (@thm:arn-paige). La funzione `Lanczos` del pacchetto `spectral` ortogonalizza ogni nuovo vettore rispetto a tutti quelli precedenti, due volte. Questo costa $O(nm^2)$ operazioni per $m$ passi, cioè poche, se $m$ è dell'ordine delle centinaia. Il residuo $\lVert L_{\mathrm{sym}} y - \theta y \rVert$ di ogni coppia di Ritz si calcola dalla matrice tridiagonale (@eq:arn-residual).

Sul club di karate, partendo da un vettore iniziale generico con seme 1, l'errore su $\lambda_2(L_{\mathrm{sym}})$ è $1.1 \cdot 10^{-8}$ dopo 15 passi e $1.8 \cdot 10^{-12}$ dopo 18 passi. Dopo 25 passi lo spazio di Krylov è invariante e il metodo si ferma. Il motivo è che $L_{\mathrm{sym}}$ del club ha 25 autovalori distinti, uno dei quali è l'autovalore 1 con molteplicità 10.

## Le cifre

Il grafo delle cifre della @sec:spc-graphs ha 1797 vertici. Duecento passi di Lanczos danno i dieci autovalori più piccoli di $L_{\mathrm{sym}}$ con residui inferiori a $10^{-12}$. Sono 0, $0.0028$, $0.0061$, $0.0080$, $0.0092$, $0.0121$, $0.0127$, $0.0184$, $0.0208$ e $0.0337$, e l'undicesimo è $0.0373$ (@fig:spc-digits, primo riquadro). Il salto dopo il decimo è $0.0035$, minore del salto $0.0130$ che lo precede. Quindi la regola dell'salto spettrale non suggerisce 10 gruppi, e noi prendiamo $k = 10$ dalle dieci cifre.

::: figure fig:spc-digits {fig=c5-spc-digits width=0.95}
Nel primo riquadro: i dodici autovalori più piccoli di $L_{\mathrm{sym}}$ per il grafo dei 10 primi vicini delle 1797 cifre [@alpaydin1998], senza un salto netto dopo il decimo. Il salto maggiore tra essi è dopo l'undicesimo, a $0.0548$. Nel secondo riquadro: le presenze di ciascuna cifra (colonne) in ciascuno dei dieci cluster dell'@alg:spc-njw (righe). L'indice di Rand aggiustato è 0.8192 e 202 immagini sono collocate nel posto sbagliato. Gli 1 finiscono in tre cluster, in numero di 98, 57 e 27, insieme a degli 8, dei 9 e dei 3.
:::

Il clustering spettrale con 20 esecuzioni di k-means (seme 1) colloca nel posto sbagliato 202 delle 1797 immagini, con indice di Rand aggiustato 0.8192. Il k-means semplice sui livelli di grigio grezzi, con lo stesso seme e lo stesso numero di esecuzioni, ne colloca 367 con indice 0.6717. Sette cluster sono quasi puri. Gli 1 sono i più difficili: le loro immagini cambiano inclinazione e spessore, e il grafo ne unisce molte a degli 8, dei 9 e dei 3.

::: check chk:spc-algorithm
1. Perché una base ortonormale diversa degli stessi autospazi dà gli stessi cluster?
2. Nel @thm:spc-ideal, quali sono le righe di $U$ prima della normalizzazione, e perché un vertice di grado piccolo sta vicino all'origine?
3. Perché il metodo di Lanczos è più adatto di un risolutore denso a un grafo dei $k$ primi vicini?
:::
