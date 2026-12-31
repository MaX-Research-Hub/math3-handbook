---
title: Costruire spazi con le celle
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/01-cw-examples.md
source_hash: "895aded4"
translator: agent
reviewed_by: ""
---

Il Capitolo 3 ha costruito il toro a partire da un punto, due circonferenze e un disco, e ne ha ricavato il gruppo da questi pezzi. Questa sezione rende generale il metodo. Incolliamo dischi di ogni dimensione lungo le loro sfere di bordo, una dimensione dopo l'altra.

## Il toro dalle sue celle

Parti da un punto $v$. Aggiungi due copie dell'intervallo $I$ e incolla tutti e due gli estremi di ogni copia a $v$. Il risultato è la figura a otto, con i due lacci $a$ e $b$. Poi incolla un quadrato lungo il laccio della parola $a b a^{-1} b^{-1}$. Per l'@ex:svk-torus-cell il risultato è il toro $T^2$. La @fig:cw-opening mostra i tre stadi.

Così il toro ha un pezzo di dimensione $0$, due pezzi di dimensione $1$ e un pezzo di dimensione $2$. Ogni pezzo, a eccezione del punto, è un disco aperto: un intervallo aperto o l'interno del quadrato. Il suo bordo è incollato ai pezzi di dimensione inferiore. I conteggi $1$, $2$ e $1$ danno $1 - 2 + 1 = 0$. Nelle sezioni successive vedremo che questa somma alternata dipende solo dalla superficie.

## Attaccare le celle

Scrivi $D^n$ per la palla unitaria chiusa di $\mathbb{R}^n$, $S^{n-1}$ per la sua sfera di bordo e $\operatorname{int} D^n = D^n \setminus S^{n-1}$ per la palla aperta. La palla $D^0$ è un punto e $S^{-1}$ è vuota. Una *cella aperta $n$-dimensionale* è uno spazio omeomorfo a $\operatorname{int} D^n$, quindi una cella aperta $0$-dimensionale è un punto.

Sia $X$ uno spazio, sia $J$ un insieme e sia $\varphi_\alpha \colon S^{n-1} \to X$ un'applicazione per ogni $\alpha \in J$. Prendi una copia $D^n_\alpha$ della palla per ogni $\alpha$ e sia $\varphi$ l'applicazione dall'unione disgiunta dei bordi $S^{n-1}_\alpha$ a $X$ che è $\varphi_\alpha$ sulla copia $\alpha$. L'unione dei bordi è chiusa nell'unione delle palle, quindi lo spazio quoziente della @def:spq-adjunction
$$ Y = X \cup_\varphi \bigsqcup_{\alpha \in J} D^n_\alpha $$
è definito. Diciamo che $Y$ si ottiene da $X$ attaccando le celle $n$-dimensionali $D^n_\alpha$ lungo le applicazioni $\varphi_\alpha$. Attaccare celle $0$-dimensionali aggiunge un insieme di punti, poiché $S^{-1}$ è vuoto. Attaccare una cella $1$-dimensionale incolla i due estremi di un intervallo a due punti di $X$, che possono essere uguali. Attaccare una cella $2$-dimensionale è [[cell-attachment|attaccare una cella]] nel senso della @sec:svk-cells.

::: lemma lem:cw-attach (Lo spazio dopo aver attaccato le celle) {lean="none: Mathlib has no space made by attaching cells"}
Supponi che $Y$ si ottenga da $X$ attaccando le celle $n$-dimensionali $D^n_\alpha$ e sia $q$ l'applicazione quoziente da $X \sqcup \bigsqcup_\alpha D^n_\alpha$ su $Y$.

1. La restrizione di $q$ a $X$ è un omeomorfismo su un sottoinsieme chiuso di $Y$.
2. Per ogni $\alpha$, l'applicazione $q$ manda $\operatorname{int} D^n_\alpha$ omeomorficamente su un sottoinsieme aperto $e_\alpha$ di $Y$. Gli insiemi $e_\alpha$ sono disgiunti e la loro unione è $Y \setminus q(X)$.
3. Un insieme $F \subseteq Y$ è chiuso esattamente quando $q^{-1}(F) \cap X$ è chiuso in $X$ e $q^{-1}(F) \cap D^n_\alpha$ è chiuso in $D^n_\alpha$ per ogni $\alpha$.
:::

::: proof
La parte 3 è la definizione di topologia quoziente, poiché un insieme è chiuso in un'unione disgiunta esattamente quando incontra ogni pezzo in un insieme chiuso. Per la parte 1, sia $C \subseteq X$ chiuso. I punti dell'unione che $q$ manda in $q(C)$ formano l'insieme $C \sqcup \bigsqcup_\alpha \varphi_\alpha^{-1}(C)$. È chiuso, poiché ogni $\varphi_\alpha$ è continua. Quindi $q(C)$ è chiuso per la parte 3. Quindi $q$ ristretta a $X$ è continua, iniettiva e chiusa, e quindi è un omeomorfismo sull'insieme chiuso $q(X)$. Per la parte 2, l'applicazione $q$ non incolla alcun punto di $\operatorname{int} D^n_\alpha$ a un altro punto. Quindi per un insieme aperto $U \subseteq \operatorname{int} D^n_\alpha$ la controimmagine di $q(U)$ è $U$, che è aperto. Così $q(U)$ è aperto e $q$ ristretta a $\operatorname{int} D^n_\alpha$ è continua, iniettiva e aperta. Un punto di $Y$ fuori da $q(X)$ è l'immagine di un punto interno a una delle palle.
:::

D'ora in poi identifichiamo $X$ con la sua immagine $q(X)$, in modo che $X$ sia un sottospazio chiuso di $Y$. Il lemma successivo riconosce uno spazio quoziente all'interno di uno spazio noto.

::: lemma lem:cw-recognize (Riconoscimento di uno spazio quoziente) {lean="none: Mathlib has no space made by attaching cells"}
Sia $X$ compatto, sia $J$ finito e sia $Z$ uno spazio di Hausdorff. Sia $g \colon X \sqcup \bigsqcup_{\alpha \in J} D^n_\alpha \to Z$ continua e suriettiva e supponi che $g(x) = g(y)$ esattamente quando $x$ e $y$ vengono incollati in $Y = X \cup_\varphi \bigsqcup_\alpha D^n_\alpha$. Allora $g$ induce un omeomorfismo da $Y$ su $Z$.
:::

::: proof
L'applicazione $g$ è costante sulle classi dell'incollaggio, quindi induce un'applicazione continua $\bar{g} \colon Y \to Z$ con $\bar{g} q = g$ (per il @thm:spq-quotient-universal). Per l'ipotesi $\bar{g}$ è una biiezione. Lo spazio $Y$ è l'immagine di uno spazio compatto, quindi è compatto (per il @thm:tcpt-image). Una biiezione continua da uno spazio compatto su uno spazio di Hausdorff è un omeomorfismo (per il @thm:tcpt-homeomorphism).
:::

## Sfere

::: example ex:cw-sphere-one-cell (Una sfera da un punto e una cella)
Sia $n \ge 1$. Attacca una cella $n$-dimensionale a un punto $v$, con l'applicazione costante $S^{n-1} \to \{ v \}$. Il risultato è il quoziente $D^n / S^{n-1}$, come nota G1 per uno spazio quoziente con un singolo punto come secondo spazio. Definisci $h \colon D^n \to S^n \subseteq \mathbb{R}^n \times \mathbb{R}$ con
$$ h(x) = \Bigl( \frac{\sin(\pi |x|)}{|x|} \, x , \ \cos(\pi |x|) \Bigr) \quad (x \neq 0) , \qquad h(0) = (0, 1) . $$
La prima parte ha lunghezza $\sin(\pi |x|)$, che tende a $0$ per $x \to 0$, quindi $h$ è continua. Le due parti danno $\sin^2 + \cos^2 = 1$, quindi $h$ ha valori in $S^n$.

L'applicazione manda la sfera $|x| = r$ nei punti di $S^n$ con ultima coordinata $\cos(\pi r)$. Per $0 < r < 1$ manda biiettivamente quella sfera su questi punti, e manda tutta $S^{n-1}$ nel polo sud $(0, -1)$. Quindi $h$, insieme all'applicazione che manda $v$ in $(0, -1)$, soddisfa il @lem:cw-recognize. Quindi $S^n \cong D^n / S^{n-1}$: la sfera ha una struttura con una cella $0$-dimensionale e una cella $n$-dimensionale.
:::

La sfera ha anche una struttura con due celle in ogni dimensione. Parti da $S^0 = \{ -1, 1 \}$, due punti. La sfera $S^k \subseteq \mathbb{R}^{k+1}$ contiene $S^{k-1}$ come insieme dei punti con ultima coordinata uguale a $0$. L'emisfero superiore chiuso, dove l'ultima coordinata è almeno $0$, è omeomorfo a $D^k$ con la proiezione che dimentica l'ultima coordinata. La sua inversa è $x \mapsto (x, \sqrt{1 - |x|^2})$ e il bordo dell'emisfero è $S^{k-1}$. Lo stesso vale per l'emisfero inferiore, con $-\sqrt{1 - |x|^2}$. Manda $S^{k-1} \sqcup D^k_+ \sqcup D^k_-$ su $S^k$ con l'inclusione su $S^{k-1}$ e con le due inverse sulle due palle. Questa applicazione è continua e suriettiva, e incolla esattamente i punti che si incollano attaccando le palle lungo l'identità di $S^{k-1}$. Per il @lem:cw-recognize,
$$ S^k \cong S^{k-1} \cup_{\mathrm{id}} (D^k_+ \sqcup D^k_-) . $$
Quindi $S^n$ è costruito con due celle $0$-dimensionali, due celle $1$-dimensionali, e così via fino a due celle $n$-dimensionali. La @fig:cw-sphere-cells mostra tutte e due le strutture su $S^2$.

::: figure fig:cw-sphere-cells {fig=g5-cw-sphere-cells width=0.95}
Due strutture cellulari della sfera $S^2$. (a) Il disco $D^2$, la cui circonferenza di bordo viene raccolta in un solo punto $v$. (b) La sfera con una cella $0$-dimensionale $v$ al polo sud e una cella $2$-dimensionale, tutto il resto. (c) La sfera con due celle $0$-dimensionali e due celle $1$-dimensionali sull'equatore, e i due emisferi come celle $2$-dimensionali.
:::

I conteggi alternati sono d'accordo. Un punto e una cella $2$-dimensionale danno $1 + 1 = 2$. Due celle in ognuna delle dimensioni $0$, $1$ e $2$ danno $2 - 2 + 2 = 2$. Il toro ha dato $0$. Questi numeri sono le caratteristiche di Eulero della sfera e del toro, definite nella @sec:cw-surfaces.

## I grafi e l'ordine delle celle

Un grafo topologico (per la @def:svk-graph) è un insieme di vertici con celle $1$-dimensionali attaccate. L'intervallo $D^1 = [-1, 1]$ è una copia di $I$ e il suo bordo $S^0 = \{ -1, 1 \}$ va all'inizio e alla fine del lato. Quindi i grafi del Capitolo 3 sono esattamente gli spazi costruiti con celle $0$-dimensionali e $1$-dimensionali.

Nel toro, la cella $2$-dimensionale è attaccata lungo un laccio che attraversa le celle $1$-dimensionali, che sono state attaccate per prime. Questo ordine è la regola in generale. Le celle di dimensione $n$ vengono attaccate allo spazio formato dalle celle di dimensione inferiore a $n$. Un disco non potrebbe essere incollato lungo il suo bordo a un disco successivo, poiché quel disco non è ancora lì. La regola rende possibile dimostrare fatti una dimensione alla volta, per induzione.

I prodotti danno altri esempi. La circonferenza ha una cella $0$-dimensionale e una cella $1$-dimensionale, e il prodotto di due circonferenze ha i quattro prodotti di queste celle. Sono un punto, due intervalli aperti e un quadrato aperto: la struttura del toro qui sopra. L'@exr:cw-product-cells conta le celle di altre strutture prodotto su $S^1 \times S^1$.

::: check chk:cw-examples
1. Descrivi una struttura sulla circonferenza $S^1$ con tre celle $0$-dimensionali. Quante celle $1$-dimensionali servono e qual è il conteggio alternato?
2. Nell'@ex:cw-sphere-one-cell con $n = 1$, quale punto di $S^1$ è $h(\frac12)$? Quali punti di $D^1$ vanno al polo nord e al polo sud?
3. Attacca una cella $1$-dimensionale a uno spazio con due punti, con i suoi estremi nei due punti. Che spazio ottieni? E se tutti e due gli estremi vanno nello stesso punto?
:::
