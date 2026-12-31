---
title: Il fascio strutturale
source: content/G13-schemes/02-spectrum-of-a-ring/03-aff-structure-sheaf.md
source_hash: "6b75ba0c"
translator: agent
reviewed_by: ""
---

## Le funzioni su un aperto principale

Su $D(f)$ l'elemento $f$ non ha zeri, quindi un buon anello di funzioni su $D(f)$ contiene $1/f$. Il candidato più piccolo è $A_f$, l'anello delle frazioni $a/f^n$ (@def:lclz-away). Ma un aperto può essere $D(f)$ per molti $f$.

::: example ex:aff-half-quarter (Due nomi per un anello)
In $\operatorname{Spec}\mathbb{Z}$ abbiamo $D(2) = D(4)$, l'insieme di tutti i punti tranne $(2)$. Per $f = 2$ le funzioni sono le frazioni $a/2^n$, e per $f = 4$ sono le frazioni $a/4^n$. La funzione $1/2$ del primo tipo è $2/4$ nel secondo tipo, e in generale $a/2^n = 2^n a/4^n$. Quindi entrambi gli anelli sono lo stesso sottoanello $\mathbb{Z}[1/2]$ di $\mathbb{Q}$, e la funzione $1/2 = 2/4$ su $D(2)$ ha valore $1/2 = 2 \in \mathbb{F}_3$ in $(3)$.
:::

Per un anello generale non esiste un campo che contenga tutte le frazioni, quindi dobbiamo confrontare $A_f$ e $A_g$ con un omomorfismo.

::: lemma lem:aff-basic-inclusion (Inclusioni di aperti principali)
Siano $f, g \in A$. Sono equivalenti.

1. $D(f) \subseteq D(g)$.
2. $f^n = bg$ per un qualche $n \ge 1$ e $b \in A$.
3. L'immagine di $g$ in $A_f$ è invertibile.
:::

::: proof
L'equivalenza tra 1 e 2 è l'@exr:prsp-basic-open. Se $f^n = bg$, allora $g \cdot b/f^n = 1$ in $A_f$. Viceversa, sia $g \cdot b/f^m = 1$ in $A_f$. Allora $f^r(gb - f^m) = 0$ in $A$ per un qualche $r \ge 0$, quindi $f^{r + m} = f^r b \cdot g$. Moltiplica per $f$ se $r + m = 0$. Questa è la condizione 2.
:::

::: lean lem:aff-basic-inclusion
:::

Quindi una funzione ha un reciproco su $D(f)$ esattamente quando lì non ha zeri. Questo suggerisce una definizione che non usa affatto la lettera $f$. Per un aperto principale $U$ sia
$$ S(U) = \{ g \in A : U \subseteq D(g) \} $$
l'insieme degli elementi privi di zeri su $U$. Contiene $1$ ed è chiuso per prodotti, perché $D(gh) = D(g) \cap D(h)$. Per $U' \subseteq U$ si ha $S(U) \subseteq S(U')$. Per un $A$-modulo $M$ poni
$$ \mathcal{O}(U) = S(U)^{-1}A , \qquad M(U) = S(U)^{-1}M . $$ {#eq:aff-values}
Per $U' \subseteq U$ una frazione $m/g$ con $g \in S(U)$ è anche una frazione con $g \in S(U')$. Questo dà applicazioni di restrizione, e le restrizioni si compongono. Questa definizione non richiede alcuna scelta.

::: lemma lem:aff-canonical (I valori sono anelli di frazioni) {lean="none: the proof is long and is left to a later pass"}
Sia $U = D(f)$. Allora $a/f^n \mapsto a/f^n$ è un isomorfismo di anelli $A_f \to \mathcal{O}(U)$, e $m/f^n \mapsto m/f^n$ è un isomorfismo di gruppi $M_f \to M(U)$ per ogni $A$-modulo $M$. Quindi se $D(f) = D(g)$, esiste un isomorfismo $A_f \to A_g$. È l'unico che rispetta gli omomorfismi da $A$.
:::

::: proof
Le potenze di $f$ stanno in $S(U)$, quindi l'applicazione $M_f \to M(U)$ è definita, e per $M = A$ è un omomorfismo di anelli. Sia $g \in S(U)$. Per il @lem:aff-basic-inclusion esistono $n$ e $b$ con $f^n = bg$. Se $m/f^r = 0$ in $M(U)$, allora $gm = 0$ per un qualche $g \in S(U)$. Quindi $f^n m = bgm = 0$, e $m/f^r = 0$ in $M_f$. Quindi l'applicazione è iniettiva. Una frazione $m/g$ in $M(U)$ è uguale a $bm/bg = bm/f^n$, quindi l'applicazione è suriettiva.

Se $D(f) = D(g) = U$, sia $A_f$ che $A_g$ sono isomorfi a $\mathcal{O}(U)$. In $A_g$ l'immagine di $f$ è invertibile, quindi per il @thm:lclz-universal esiste un solo omomorfismo $A_f \to A_g$ che rispetta gli omomorfismi da $A$.
:::

D'ora in poi scriviamo $A_f$ per $\mathcal{O}(D(f))$. Se $f$ è nilpotente, allora $D(f) = \varnothing$ e $A_f = 0$, come richiede un fascio. Per $D(1) = \operatorname{Spec} A$ ottieni $A$ stesso.

::: example ex:aff-circle (Una funzione con due formule)
Sia $k$ un campo e $A = k[x, y]/(x^2 + y^2 - 1)$, l'anello della circonferenza. In $A$ vale
$$ x^2 = (1 - y)(1 + y) . $$ {#eq:aff-circle}
Dove è zero $1 - y$? Un primo che contiene $1 - y$ contiene $x^2$, quindi contiene $x$. Poiché $A/(x, 1 - y) = k$, esiste un solo primo di questo tipo, il punto $q = (0, 1)$. Quindi $D(1 - y)$ è la circonferenza privata di $q$. Su questo insieme abbiamo la funzione $s = x/(1 - y)$. Sull'insieme più piccolo $D(x)$ abbiamo anche $(1 + y)/x$, e per l'@eq:aff-circle lì le due frazioni sono uguali:
$$ \frac{x}{1 - y} = \frac{1 + y}{x} \in A_{x(1 - y)} . $$
La seconda formula sembra avere un polo nel punto $(0, -1)$. Ma lì $1 - y$ ha valore $2$. Se $1 + 1 \ne 0$ in $k$, la prima formula mostra che $s$ è definita in $(0, -1)$ e ha valore $0$.
:::

## Le frazioni concordanti si incollano

Arriviamo al teorema principale della sezione. Prima un caso con i numeri. Gli interi $6$, $10$ e $15$ non hanno un fattore primo comune, quindi gli insiemi $D(6)$, $D(10)$ e $D(15)$ ricoprono $\operatorname{Spec}\mathbb{Z}$. La relazione
$$ 1 = 6 + 10 - 15 $$ {#eq:aff-partition}
fa per questo ricoprimento ciò che una [[partition-of-unity|partizione di unità]] fa su una varietà: scrive la funzione $1$ come somma di tre funzioni, ciascuna delle quali è zero fuori da uno degli insiemi (@fig:aff-basis). Ora siano le frazioni $a_1/6$, $a_2/10$ e $a_3/15$ uguali come numeri razionali. Se $b$ è il valore comune, allora $a_1 = 6b$, $a_2 = 10b$ e $a_3 = 15b$, quindi
$$ a_1 + a_2 - a_3 = (6 + 10 - 15) b = b . $$
Quindi $b$ è un intero, e la relazione lo calcola dai numeratori. Per $42/6$, $70/10$ e $105/15$ dà $b = 42 + 70 - 105 = 7$.

::: figure fig:aff-basis {fig=g13-aff-basis width=0.95}
Una partizione di unità su $\operatorname{Spec}\mathbb{Z}$. Ogni riga mostra i valori di un termine di $1 = 6 + 10 - 15$ nei primi. Un termine è zero nei primi esterni al suo aperto principale. In ogni primo almeno un termine non è zero, e i valori in una colonna hanno somma $1$.
:::

::: theorem thm:aff-exact (Le frazioni concordanti sulle intersezioni si incollano) {lean="none: the proof is long and is left to a later pass"}
Sia $A$ un anello, siano $f_1, \dots, f_n \in A$ generatori dell'ideale unità, e sia $M$ un $A$-modulo. Allora la successione
$$ 0 \to M \xrightarrow{\ \alpha\ } \prod_{i = 1}^n M_{f_i} \xrightarrow{\ \beta\ } \prod_{i, j = 1}^n M_{f_i f_j} $$ {#eq:aff-exact}
è esatta. Qui $\alpha(m) = (m/1)_i$, e $\beta$ manda $(m_i)_i$ nella famiglia delle differenze $m_i - m_j$ in $M_{f_i f_j}$.
:::

::: proof
*Potenze.* Per ogni $N \ge 1$ le potenze $f_1^N, \dots, f_n^N$ generano anch'esse l'ideale unità. Altrimenti un ideale massimale conterrebbe tutti gli $f_i^N$. È primo, quindi conterrebbe tutti gli $f_i$, il che è impossibile. Quindi abbiamo una relazione
$$ 1 = c_1 f_1^N + \dots + c_n f_n^N , \qquad c_i \in A . $$ {#eq:aff-relation}

*Iniettività.* Sia $m \in M$ con $m/1 = 0$ in $M_{f_i}$ per ogni $i$. Per ogni $i$ esiste un esponente $N_i$ con $f_i^{N_i} m = 0$. Sia $N \ge 1$ maggiore o uguale a tutti gli $N_i$. Allora l'@eq:aff-relation dà $m = \sum_i c_i f_i^N m = 0$.

*La composizione è nulla.* Le immagini di $m/1$ in $M_{f_i f_j}$ da $M_{f_i}$ e da $M_{f_j}$ sono entrambe $m/1$.

*Incollamento.* Sia $(m_i)_i$ nel nucleo di $\beta$. Scrivi $m_i = a_i/f_i^r$ con $a_i \in M$ e un unico esponente $r \ge 1$ per tutti gli $i$. Questo è possibile, poiché $a/f^s = f^{r - s}a/f^r$ per $r \ge s$. L'equazione $a_i/f_i^r = a_j/f_j^r$ in $M_{f_i f_j}$ dice che una potenza di $f_i f_j$ annulla $f_j^r a_i - f_i^r a_j$. Le coppie sono finite, quindi un unico esponente $N$ funziona per tutte:
$$ (f_i f_j)^N (f_j^r a_i - f_i^r a_j) = 0 \quad \text{per ogni } i, j . $$ {#eq:aff-agree}
Poni $g_i = f_i^{N + r}$ e $b_i = f_i^N a_i$. Allora $m_i = b_i/g_i$, e l'@eq:aff-agree dice
$$ g_j b_i = g_i b_j \quad \text{per ogni } i, j . $$
Prendi una relazione $1 = \sum_j c_j g_j$ dall'@eq:aff-relation, e poni
$$ m = \sum_j c_j b_j . $$ {#eq:aff-glued}
Per ogni $i$ ottieni $g_i m = \sum_j c_j g_i b_j = \sum_j c_j g_j b_i = b_i$. Quindi $m/1 = b_i/g_i = m_i$ in $M_{f_i}$, e $\alpha(m) = (m_i)_i$.
:::

La dimostrazione usa tre volte che gli $f_i$ sono finiti. L'esponente $N$ della prima parte e gli esponenti comuni dell'ultima parte lo richiedono, e la somma nell'@eq:aff-glued deve essere finita. Nell'@exr:aff-infinite-cover dimostrerai il teorema per famiglie infinite.

## Il fascio

::: theorem thm:aff-structure-sheaf (Il fascio strutturale di uno spettro) {lean="none: this library has not stated the sections over the basic open sets yet"}
Sia $A$ un anello e $X = \operatorname{Spec} A$.

1. Esiste un fascio di anelli $\mathcal{O}_X$ su $X$ con $\mathcal{O}_X(D(f)) = A_f$ per ogni $f \in A$ e con le applicazioni di restrizione tra questi anelli che rispettano gli omomorfismi da $A$. È unico a meno di un unico isomorfismo. In particolare $\Gamma(X, \mathcal{O}_X) = A$.
2. Sia $x \in X$ il punto dell'ideale primo $\mathfrak{p}$. La spiga $\mathcal{O}_{X,x}$ è $A_{\mathfrak{p}}$. Quindi $(X, \mathcal{O}_X)$ è uno spazio localmente anellato, e i suoi campi residui e i suoi valori sono quelli della @def:aff-residue-field.
:::

::: proof
1. Gli aperti principali formano una base $\mathcal{B}$ chiusa per intersezioni finite. Su $\mathcal{B}$ abbiamo gli anelli $\mathcal{O}(U)$ dell'@eq:aff-values con le loro applicazioni di restrizione. Per il @thm:lrs-basis basta mostrare che si tratta di un fascio di anelli su $\mathcal{B}$ nel senso della @def:lrs-basis-sheaf.

*Riduzione ai ricoprimenti finiti.* Ogni $D(f)$ è quasicompatto. Quindi ogni ricoprimento di un elemento di $\mathcal{B}$ con elementi di $\mathcal{B}$ ammette un sottoricoprimento finito, e per la @prop:lrs-finite-covers possiamo verificare solo i ricoprimenti finiti.

*Ricoprimenti finiti.* Sia $D(f) = D(f_1) \cup \dots \cup D(f_n)$. Un primo che contiene tutti gli $f_i$ contiene $f$. Quindi $f$ sta nel radicale di $(f_1, \dots, f_n)$ (@cor:prsp-radical-primes), e abbiamo $f^r = \sum_i d_i f_i$ con $r \ge 1$ e $d_i \in A$. In $A_f$ questo dà $1 = \sum_i (d_i/f^r) f_i$, quindi le immagini degli $f_i$ generano l'ideale unità di $A_f$. Applica il @thm:aff-exact all'anello $A_f$, al suo modulo $A_f$ e a queste immagini. La localizzazione di $A_f$ in $f_i$ è $A_{f f_i}$, e questa è $\mathcal{O}(D(f f_i)) = \mathcal{O}(D(f_i))$ poiché $D(f_i) \subseteq D(f)$. Allo stesso modo la localizzazione in $f_i f_j$ è $\mathcal{O}(D(f_i) \cap D(f_j))$. Queste identificazioni rispettano gli omomorfismi da $A$, quindi le applicazioni nella successione provengono dalle applicazioni di restrizione. Quindi la successione esatta @eq:aff-exact dice: una famiglia di funzioni $s_i \in \mathcal{O}(D(f_i))$ con restrizioni uguali sulle intersezioni proviene da un'unica funzione in $\mathcal{O}(D(f))$. Questa è la condizione per un fascio su $\mathcal{B}$. Il caso $n = 0$ è il ricoprimento vuoto di $D(f) = \varnothing$, dove $f$ è nilpotente e $A_f = 0$ ha un elemento.

2. Per il @thm:lrs-basis la spiga in $x$ è il colimite degli anelli $A_f$ con $f \notin \mathfrak{p}$. Ogni $f$ di questo tipo è invertibile in $A_{\mathfrak{p}}$, quindi esistono omomorfismi $A_f \to A_{\mathfrak{p}}$, compatibili con le restrizioni, e danno un omomorfismo $\mathcal{O}_{X,x} \to A_{\mathfrak{p}}$. È suriettivo, poiché $a/s$ con $s \notin \mathfrak{p}$ proviene da $A_s$. È iniettivo: se $a/f^n$ va in $0$, allora $sa = 0$ per un qualche $s \notin \mathfrak{p}$. Quindi $a/f^n$ è $0$ in $A_{sf}$, e $D(sf)$ contiene $x$. Quindi il germe in $x$ è $0$.

L'anello $A_{\mathfrak{p}}$ è locale con ideale massimale $\mathfrak{p}A_{\mathfrak{p}}$ (@prop:lclz-local). Il suo campo residuo è $\kappa(x)$, e la classe del germe di $f \in A$ in esso è $f(x)$.
:::

La stessa dimostrazione funziona per un modulo. Con $M(U)$ al posto di $\mathcal{O}(U)$ essa dà un fascio di gruppi abeliani su $X$ con valori $M_f$ sugli insiemi $D(f)$ e spighe $M_{\mathfrak{p}}$. Per l'anello di una varietà affine, l'equazione $\Gamma(X, \mathcal{O}_X) = A$ è il @thm:mrat-affine-regular: una funzione che è regolare in ogni punto è un polinomio.

::: definition def:aff-affine-scheme (Fascio strutturale e schema affine)
Il fascio $\mathcal{O}_X$ del @thm:aff-structure-sheaf è il fascio strutturale dello **spettro di un anello** $X = \operatorname{Spec} A$. D'ora in poi $\operatorname{Spec} A$ indica lo spazio localmente anellato $(\operatorname{Spec} A, \mathcal{O}_{\operatorname{Spec} A})$. Uno **schema affine** è uno spazio localmente anellato isomorfo a $\operatorname{Spec} A$ per un qualche anello $A$. Un *morfismo di schemi affini* è un morfismo di spazi localmente anellati.
:::

::: lean def:aff-affine-scheme
:::

L'anello nullo dà lo spazio vuoto con l'anello nullo come unico anello di funzioni. Quindi lo spazio vuoto con questo anello è uno schema affine, $\operatorname{Spec} 0 = \varnothing$. Un campo $k$ dà un punto con anello $k$. Campi isomorfi danno schemi isomorfi, ma $\operatorname{Spec}\mathbb{Q}$ e $\operatorname{Spec}\mathbb{R}$ sono diversi, benché ciascuno sia un punto.

::: proposition prop:aff-basic-affine (Gli aperti principali sono affini)
Sia $X = \operatorname{Spec} A$ e $f \in A$. Il sottospazio aperto $(D(f), \mathcal{O}_X|_{D(f)})$ è isomorfo a $\operatorname{Spec} A_f$.
:::

::: proof
La contrazione lungo $A \to A_f$ è una biiezione da $\operatorname{Spec} A_f$ all'insieme dei primi che non contengono $f$ (@thm:lclz-prime-correspondence), che è $D(f)$. È continua (@prop:prsp-functorial). L'aperto principale di $a/f^n$ in $\operatorname{Spec} A_f$ è l'aperto principale di $a/1$, poiché $f$ è invertibile, e la sua immagine è $D(a) \cap D(f) = D(af)$, un aperto. Quindi la biiezione è un omeomorfismo.

Gli insiemi $D(g)$ con $D(g) \subseteq D(f)$ formano una base di $D(f)$ chiusa per intersezioni. I due fasci vi hanno i valori $\mathcal{O}_X(D(g)) = A_g$ e $(A_f)_g = A_{fg}$. Poiché $D(fg) = D(g)$, questi sono canonicamente isomorfi per il @lem:aff-canonical, e gli isomorfismi rispettano le restrizioni. Per il @thm:lrs-basis i fasci sono isomorfi.
:::

::: lean prop:aff-basic-affine
:::

::: pitfall pit:aff-section-formula (Una funzione su un aperto non è necessariamente una frazione)
Su $D(f)$ ogni funzione è una singola frazione $a/f^n$. Su un altro aperto $U$ una funzione è una famiglia di frazioni su un ricoprimento di $U$ per aperti principali, concordi sulle intersezioni. Quindi trova un ricoprimento prima di descrivere $\mathcal{O}_X(U)$ con le frazioni. La @prop:aff-punctured è un esempio.
:::

::: check chk:aff-structure-sheaf
1. Per quali $n$ è $D(n) = D(12)$ in $\operatorname{Spec}\mathbb{Z}$? Scrivi $5/18$ come frazione con denominatore una potenza di $12$.
2. Trova gli anelli $\mathcal{O}_X(D(2))$ e $\mathcal{O}_X(D(3))$ per $X = \operatorname{Spec}\mathbb{Z}/12$. Verifica che $\mathbb{Z}/12$ è il loro prodotto.
3. Le frazioni $a_1/4$ e $a_2/9$ sono uguali come numeri razionali. Trova una formula per l'intero che entrambe rappresentano.
4. Nella dimostrazione del @thm:aff-exact, quale parte non funziona per $f_1 = 2$ in $\mathbb{Z}$ con $n = 1$?
:::
