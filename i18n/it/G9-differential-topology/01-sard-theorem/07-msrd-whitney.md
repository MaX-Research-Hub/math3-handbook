---
title: Ogni varietà è un insieme chiuso in uno spazio euclideo
source: content/G9-differential-topology/01-sard-theorem/07-msrd-whitney.md
source_hash: "85e15b11"
translator: agent
reviewed_by: ""
---

G4 trova per ogni $n$-varietà compatta un embedding in $\mathbb{R}^{2n+1}$ (@thm:pou-whitney). Una varietà non compatta può tornare vicino a se stessa.

::: example ex:msrd-closed-curves (Tre curve)
1. L'applicazione $t \mapsto (t, \sin t)$ è un embedding di $\mathbb{R}$ nel piano, e l'immagine è chiusa.
2. La spirale $t \mapsto (e^t\cos t, e^t\sin t)$ è un'immersione iniettiva. Per $t \to -\infty$ tende all'origine, quindi l'immagine non è chiusa. L'applicazione non è propria: la controimmagine del disco unitario chiuso è $(-\infty, 0]$.
3. Con una coordinata in più la spirale diventa $t \mapsto (e^t\cos t, e^t\sin t, t)$. Questa applicazione è propria e la sua immagine è chiusa in $\mathbb{R}^3$.
:::

Un'immersione iniettiva propria è un embedding con immagine chiusa (@thm:sie-proper-embedding). La chiamiamo **embedding chiuso di Whitney** se il codominio è uno spazio euclideo. La terza curva mostra come rendere propria un'applicazione: si aggiunge una [[exhaustion-function|funzione di esaurimento]] come coordinata. Poi si abbassa la dimensione con proiezioni.

## Proiezioni

Per un versore $a \in S^{N-1}$ sia $\pi_a(x) = x - (x \cdot a)a$ la proiezione di $\mathbb{R}^N$ sull'iperpiano $a^\perp \cong \mathbb{R}^{N-1}$. «Quasi ogni direzione» significa per ogni $a$ esterno a un insieme di misura nulla in $S^{N-1}$.

::: lemma lem:msrd-projection (Proiezioni lungo quasi ogni direzione) {lean="none: Mathlib has the embedding of a compact manifold in some Euclidean space, and no projection to a lower dimension"}
Sia $M$ una $n$-varietà liscia e $F \colon M \to \mathbb{R}^N$ un'immersione.

1. Se $N \geq 2n + 1$, allora per quasi ogni direzione $a$ l'applicazione $\pi_a \circ F$ è un'immersione.
2. Se $N \geq 2n + 2$ e $F$ è iniettiva, allora per quasi ogni direzione $a$ l'applicazione $\pi_a \circ F$ è un'immersione iniettiva.
3. Sia $F$ propria e supponi che tutti i punti di $F(M)$ abbiano distanza al più $R$ da una retta $\mathbb{R}e$ con $|e| = 1$. Se $a \neq \pm e$, allora $\pi_a \circ F$ è propria e i punti della sua immagine hanno distanza al più $R$ dalla retta generata da $\pi_a(e)$.
:::

::: proof
1. Per $n = 0$ ogni applicazione è un'immersione. Sia $n \geq 1$. La funzione liscia $|dF(v)|^2$ sul fibrato tangente $TM$ ha $1$ come valore regolare, poiché la sua derivata lungo la semiretta per $v$ vale $2$ in quel punto. Quindi i vettori con $|dF(v)| = 1$ formano una varietà $T^1$ di dimensione $2n - 1$ (@thm:tgt-tangent-bundle, @thm:sie-regular-level-set). Il nucleo di $\pi_a$ è $\mathbb{R}a$. Quindi $\pi_a \circ F$ è un'immersione se $a$ non sta nell'immagine dell'applicazione $T^1 \to S^{N-1}$, $v \mapsto dF(v)$. Poiché $2n - 1 < N - 1$, questa immagine ha misura nulla (@prop:pou-mini-sard).
2. L'applicazione $\pi_a \circ F$ è iniettiva se $a$ non sta nell'immagine di
$$ \{ (p, q) \in M \times M : p \neq q \} \to S^{N-1} , \qquad (p, q) \mapsto \frac{F(p) - F(q)}{|F(p) - F(q)|} . $$ {#eq:msrd-secants}
Il dominio ha dimensione $2n < N - 1$. Quindi l'immagine ha misura nulla.
3. Scrivi $F(p) = s(p)e + w(p)$ con $w(p) \perp e$ e $|w(p)| \leq R$. Allora $\pi_a(F(p)) = s(p)\pi_a(e) + \pi_a(w(p))$, e una proiezione non aumenta le lunghezze. Questo dà l'affermazione sulla distanza. Dà anche $|\pi_a(F(p))| \geq |s(p)| \, |\pi_a(e)| - R$, dove $|\pi_a(e)| > 0$ poiché $a \neq \pm e$. Quindi la controimmagine di un insieme compatto con $\pi_a \circ F$ è chiusa, e $s$ è limitata su di essa. Allora anche $F$ è limitata su di essa. Poiché $F$ è propria, la controimmagine è compatta.
:::

La @fig:msrd-projection mostra le direzioni per un nodo in $\mathbb{R}^3$. Qui $n = 1$ e $N = 3$, quindi vale la parte 1 e non vale la parte 2. Le secanti riempiono una regione della sfera.

::: figure fig:msrd-projection {fig=g9-msrd-projection width=0.95}
(a) Un nodo nello spazio. (b) La metà anteriore della sfera delle direzioni. Le curve sono le direzioni delle rette tangenti, e i punti sono le direzioni delle secanti. Le proiezioni lungo le prime non sono immersioni, e le proiezioni lungo le seconde hanno punti doppi.
:::

## Il teorema

::: theorem thm:msrd-whitney (Teorema di embedding di Whitney) {lean="none: Mathlib has the embedding of a compact manifold in some Euclidean space only (exists_embedding_euclidean_of_compact)"}
Sia $M$ una $n$-varietà liscia, compatta o meno. Esiste allora un embedding liscio di $M$ in $\mathbb{R}^{2n+1}$ con immagine chiusa, e un'immersione di $M$ in $\mathbb{R}^{2n}$.
:::

::: proof
Tagliamo $M$ in strati compatti e troviamo un embedding di ogni strato. Gli strati pari e quelli dispari ricevono coordinate separate, e una funzione di esaurimento è una coordinata in più. Alla fine si proietta.

Sia $M \neq \varnothing$ e sia $\rho \colon M \to [1, \infty)$ una funzione di esaurimento liscia (@prop:pou-exhaustion). Per $j = 1, 2, \dots$ lo strato $L_j = \rho^{-1}([j, j+1])$ è compatto, e gli strati coprono $M$. Sia $W_j$ l'insieme aperto dei punti con $j - \frac13 < \rho < j + \frac43$.

*Un strato.* Prendi un numero finito di carte $(U_i, \varphi_i)$ e insiemi aperti $O_i$ con $\bar{O}_i \subseteq U_i$ tali che gli insiemi $O_i$ coprano $L_j$. Sia $\beta_i$ una funzione a gobba che vale $1$ su $\bar{O}_i$ e ha supporto in $U_i$. Come nell'@eq:pou-compact-embedding sia $F_j \colon M \to \mathbb{R}^{N_j}$ l'applicazione con componenti $\beta_i\varphi_i$ e $\beta_i$ per ogni $i$. Sia $V_j \supseteq L_j$ l'unione degli insiemi $O_i$. Allora $F_j$ è un'immersione iniettiva su $V_j$. Infatti siano $p, q \in V_j$ con $F_j(p) = F_j(q)$ e $p \in O_i$. Allora $\beta_i(q) = \beta_i(p) = 1$, quindi $q \in U_i$ e $\varphi_i(q) = \varphi_i(p)$. Quindi $q = p$. Intorno a $p$ la componente $\beta_i\varphi_i$ è $\varphi_i$, quindi $dF_j$ è iniettiva in $p$.

Se $N_j \geq 2n + 2$, applichiamo la parte 2 del @lem:msrd-projection alla varietà $V_j$. Ripetiamo questa operazione finché il codominio non è $\mathbb{R}^{2n+1}$. Se $N_j < 2n + 1$, aggiungiamo coordinate $0$. In tutti e due i casi otteniamo un'applicazione liscia $G_j \colon M \to \mathbb{R}^{2n+1}$ che è un'immersione iniettiva su $V_j$.

*Tutti gli strati.* Sia $\chi_j$ una funzione a gobba che vale $1$ su $\rho^{-1}([j - \frac16, j + \frac76])$ e ha supporto in $W_j$ (@prop:pou-cutoff). Il supporto è compatto. Quindi si può moltiplicare $G_j$ per una costante positiva tale che $|\chi_j G_j| \leq 1$. Due insiemi $W_i$ e $W_j$ sono disgiunti se $|i - j| \geq 2$. Quindi le somme
$$ F = \Bigl( \sum_{j \text{ pari}} \chi_j G_j , \ \sum_{j \text{ dispari}} \chi_j G_j , \ \rho \Bigr) \colon M \to \mathbb{R}^{2n+1} \times \mathbb{R}^{2n+1} \times \mathbb{R} $$ {#eq:msrd-layers}
hanno al più un termine non nullo in ogni punto. Intorno a ogni punto $\rho$ è limitata, quindi lì contano solo un numero finito di termini, e $F$ è liscia.

*$F$ è un'immersione iniettiva.* Sia $F(p) = F(q)$. Allora $\rho(p) = \rho(q)$ sta in un certo $[j, j+1]$, quindi $p, q \in L_j$. Su $L_j$ si ha $\chi_j = 1$. Gli altri termini con la stessa parità sono nulli su $W_j \supseteq L_j$. Quindi una delle due somme è $G_j$ su $L_j$. Quindi $G_j(p) = G_j(q)$ e $p = q$. La funzione $\chi_j$ vale $1$ anche intorno a $L_j$. Quindi la stessa somma è $G_j$ intorno a $p$, e $dF_p$ è iniettiva.

*$F$ è propria.* Un insieme compatto del codominio è contenuto nell'insieme dei punti in cui l'ultima coordinata è al più un certo $R$. La sua controimmagine è un sottoinsieme chiuso del compatto $\rho \leq R$.

*Fino a $2n + 1$.* Le prime due parti di $F$ hanno norma al più $1$. Quindi $F(M)$ resta a distanza $2$ dall'asse dell'ultima coordinata. Finché il codominio ha dimensione $N \geq 2n + 2$, quasi ogni direzione $a$ soddisfa tutte e tre le proprietà del @lem:msrd-projection, poiché i due punti $\pm e$ hanno misura nulla in $S^{N-1}$. La nuova applicazione è di nuovo un'immersione iniettiva propria, e la sua immagine resta vicino a una retta. Ci si ferma in $\mathbb{R}^{2n+1}$. Per il @thm:sie-proper-embedding l'ultima applicazione è un embedding con immagine chiusa. Un'ulteriore proiezione, per la parte 1, dà un'immersione in $\mathbb{R}^{2n}$.
:::

La dimostrazione include il caso $n = 0$ e varietà con un numero infinito di componenti. Senza la condizione $a \neq \pm e$ la terza proprietà si perde: la proiezione della terza curva dell'@ex:msrd-closed-curves lungo l'ultimo asse è la spirale.

Il Capitolo 2 usa il teorema per sostituire applicazioni continue con applicazioni lisce. Il numero $2n + 1$ non è quello ottimale. Whitney dimostrò che ogni $n$-varietà liscia con $n \geq 1$ ha un embedding in $\mathbb{R}^{2n}$ [@whitney1944]. Per farlo toglie i punti doppi di un'immersione, e la Sezione 9.4 dimostra il trucco che sta alla base di questo passo.

::: check chk:msrd-whitney
1. Dimostra che l'immagine di un embedding liscio $F \colon M \to \mathbb{R}^N$ è chiusa esattamente quando $F$ è propria.
2. Quale embedding chiuso del disco unitario aperto in $\mathbb{R}^3$ viene dall'inclusione in $\mathbb{R}^2$ e da una funzione di esaurimento?
3. Perché sono sufficienti due famiglie di strati? Che cosa accadrebbe con una sola famiglia?
4. Dove nella dimostrazione del @thm:msrd-whitney si usa che $M$ è a base numerabile?
:::
