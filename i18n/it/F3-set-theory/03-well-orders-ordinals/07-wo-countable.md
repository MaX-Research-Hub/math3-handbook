---
title: Ordinali numerabili
source: content/F3-set-theory/03-well-orders-ordinals/07-wo-countable.md
source_hash: "1ba080b4"
translator: agent
reviewed_by: ""
---

Gli ordinali nella @fig:wo-opening sono tutti numerabili: ciascuno è il tipo di un buon ordinamento su un insieme numerabile. Sono tutti disegnati anche dentro l'intervallo $[0, 1]$ dei razionali. Questo non è un caso. Questa sezione mostra che ogni ordinale numerabile è il tipo di un insieme ben ordinato di numeri razionali, dà tali insiemi per alcuni ordinali numerabili grandi, e nomina il primo ordinale che non è numerabile.

Un ordinale è *numerabile* se è un insieme numerabile nel senso di F1 (F1, Sezione 10.3): finito o equinumeroso a $\mathbb{N}$. Gli ordinali $n$, $\omega$, $\omega + 1$, $\omega \cdot 2$ e $\omega^2$ sono numerabili. L'ultimo è il tipo di $\mathbb{N} \times \mathbb{N}$, che è numerabile per F1 (@prop:card-product-countable).

## Ordini numerabili dentro i razionali

::: theorem thm:wo-countable-in-q (Ordini numerabili si immergono in ℚ)
Sia $(A, <)$ un ordine lineare numerabile. Esiste allora un'applicazione crescente $f : A \to \mathbb{Q}$. La sua immagine è un sottoinsieme di $\mathbb{Q}$ isomorfo ad $A$. In particolare, ogni ordinale numerabile è il tipo d'ordine di un sottoinsieme ben ordinato di $\mathbb{Q}$, e anche di $\mathbb{Q} \cap (0, 1)$.
:::

::: proof
Elenca gli elementi di $A$ come $a_0, a_1, a_2, \dots$, senza ripetizioni (una lista finita se $A$ è finito). Definiamo $f(a_n)$ per ricorsione su $n$, in modo che $f$ sia crescente su $\{a_0, \dots, a_n\}$ a ogni passo. Poniamo $f(a_0) = 0$. Supponiamo che $f(a_0), \dots, f(a_{n-1})$ siano definiti. Sia $L$ l'insieme degli $f(a_i)$ con $i < n$ e $a_i < a_n$, e $U$ l'insieme degli $f(a_i)$ con $i < n$ e $a_i > a_n$. Ogni elemento di $L$ sta sotto ogni elemento di $U$, poiché $f$ è crescente fin qui. Poniamo
$$ f(a_n) = \begin{cases} (\max L + \min U)/2 & \text{se } L \text{ e } U \text{ non sono vuoti,} \\ \max L + 1 & \text{solo se } L \text{ non è vuoto,} \\ \min U - 1 & \text{solo se } U \text{ non è vuoto,} \\ 0 & \text{se } n = 0 . \end{cases} $$
Allora $f(a_n)$ sta sopra ogni elemento di $L$ e sotto ogni elemento di $U$, quindi $f$ è crescente su $\{a_0, \dots, a_n\}$. Quindi $f$ è crescente su $A$. Per cadere in $(0, 1)$, componi $f$ con l'applicazione crescente $x \mapsto \tfrac{1}{2} + \tfrac{x}{2(1 + |x|)}$, che manda $\mathbb{Q}$ in $\mathbb{Q} \cap (0, 1)$.
:::

::: lean thm:wo-countable-in-q
:::

La dimostrazione usa solo una proprietà di $\mathbb{Q}$: tra due razionali c'è un terzo, e non esiste un razionale minimo o massimo. Non fa scelte oltre alla lista di $A$, poiché ogni valore è dato da una formula. È metà del ragionamento «avanti e indietro» di Cantor, che mostra che ogni ordine lineare numerabile non vuoto e denso senza estremi è isomorfo a $\mathbb{Q}$ (@exr:wo-embed-in-q).

Il viceversa non costa nulla: un sottoinsieme di $\mathbb{Q}$ è numerabile, poiché $\mathbb{Q}$ lo è. Quindi gli ordinali numerabili sono esattamente i tipi dei sottoinsiemi ben ordinati di $\mathbb{Q}$. Lo stesso vale con $\mathbb{R}$ al posto di $\mathbb{Q}$: un sottoinsieme ben ordinato di $\mathbb{R}$ è numerabile, benché $\mathbb{R}$ non lo sia (@exr:wo-real-countable).

## Ordinali numerabili grandi, disegnati

La dimostrazione del @thm:wo-countable-in-q dà un insieme di razionali, ma non un disegno. Per gli ordinali della @fig:wo-opening possiamo fare di meglio, e collocare i punti con una regola.

*L'ordinale $\omega$.* Poniamo $n$ in $1 - 2^{-n}$. I punti $0, \tfrac{1}{2}, \tfrac{3}{4}, \tfrac{7}{8}, \dots$ salgono verso 1 e non lo raggiungono mai.

*L'ordinale $\omega^2$.* Dividi $[0, 1)$ nei pezzi $I_j = [1 - 2^{-j}, 1 - 2^{-(j+1)})$ per $j = 0, 1, 2, \dots$ Ogni pezzo è un intervallo semiaperto di lunghezza $2^{-(j+1)}$. Poniamo una copia di $\omega$ in $I_j$, riscalata, come sopra. La copia in $I_j$ viene prima della copia in $I_{j+1}$, quindi l'ordine è l'ordine lessicografico su $\mathbb{N} \times \mathbb{N}$, di tipo $\omega^2$. La @fig:wo-omega-squared-q mostra le prime copie.

::: figure fig:wo-omega-squared-q {fig=f3-wo-omega-squared-q width=0.95}
L'ordinale $\omega^2$ come insieme di razionali. Una copia riscalata di $\omega$ riempie il pezzo $[0, \tfrac{1}{2})$ e si affolla verso $\tfrac{1}{2}$, la copia successiva riempie $[\tfrac{1}{2}, \tfrac{3}{4})$, e così via. Le copie si affollano verso 1, che non appartiene all'insieme.
:::

*Gli ordinali $\omega^n$.* Lo stesso passo, ripetuto, dà $\omega^3$: poni una copia dell'insieme per $\omega^2$ in ogni pezzo $I_j$. Per induzione su $n$ esiste un insieme $Q_n \subseteq [0, 1)$ di razionali di tipo $\omega^n$, dove $\omega^n$ nomina il tipo di $\mathbb{N}^n$ nell'ordine lessicografico.

*L'ordinale $\omega^\omega$.* Poniamo una copia riscalata di $Q_j$ nel pezzo $I_j$, per ogni $j$. Il risultato ha una copia di $\omega^0 = 1$, poi una copia di $\omega^1$, poi una copia di $\omega^2$, e così via, una dopo l'altra. Il suo tipo è detto $\omega^\omega$. È il più piccolo ordinale maggiore di tutti gli $\omega^n$, come mostra il Capitolo 5.

*L'ordinale $\varepsilon_0$.* Il Capitolo 5 definisce $\omega^\alpha$ per ogni ordinale $\alpha$. Il tipo di $\omega$ copie di $\omega^\alpha$ in fila è $\omega^{\alpha + 1}$, come sopra, e un passo limite mette in fila blocchi uno dopo l'altro, come per $\omega^\omega$. Questo dà gli ordinali $\omega^{\omega^\omega}$, poi $\omega^{\omega^{\omega^\omega}}$, e così via. Il più piccolo ordinale maggiore di tutti questi si chiama $\varepsilon_0$. Il Capitolo 5 mostra che è il più piccolo ordinale $\varepsilon$ tale che $\omega^\varepsilon = \varepsilon$, e che è numerabile. Quindi per il @thm:wo-countable-in-q è anche il tipo di un insieme di razionali. È l'ordinale alla base del teorema di Goodstein nel Capitolo 5.

Ciascuno di questi insiemi è un insieme di razionali con una regola semplice, e ciascuno è ben ordinato. I tipi d'ordine crescono in fretta, ma tutti sono numerabili, e tutti entrano in $[0, 1)$.

## Il primo ordinale non numerabile

Tutti gli ordinali sono numerabili? No. Un ordinale numerabile è il tipo di un buon ordinamento su un sottoinsieme di $\mathbb{N}$, e i buoni ordinamenti sui sottoinsiemi di $\mathbb{N}$ formano un insieme $\mathcal{W}$, un sottoinsieme di $\mathcal{P}(\mathbb{N} \times \mathbb{N})$. Per rimpiazzamento i tipi d'ordine degli elementi di $\mathcal{W}$ formano un insieme
$$ \omega_1 = \{\operatorname{type}(R) : R \in \mathcal{W}\} , $$
L'insieme di tutti gli ordinali numerabili. È transitivo, poiché un elemento di un ordinale numerabile è un suo sottoinsieme, quindi numerabile. Per la @prop:wo-sup è un ordinale. Se $\omega_1$ fosse numerabile, allora $\omega_1 \in \omega_1$, il che è falso. Quindi $\omega_1$ è il più piccolo ordinale che non è numerabile: ogni ordinale più piccolo ne è un elemento, e quindi è numerabile.

Il ragionamento non usa alcuna scelta. Il Capitolo 6 lo esegue per un qualsiasi insieme al posto di $\mathbb{N}$, come teorema di Hartogs, e lì usa l'ordinale $\omega_1$ come primo cardinale più che numerabile.

::: pitfall
L'ordinale $\omega_1$ non è il tipo di alcun sottoinsieme di $\mathbb{Q}$ o di $\mathbb{R}$, per l'@exr:wo-real-countable. Quindi il metodo di questa sezione, che disegna ordinali come file di punti in $[0, 1)$, si ferma a $\omega_1$. Un disegno di $\omega_1$ come una retta deve avere un insieme più che numerabile di punti, ciascuno con solo un insieme numerabile di punti alla sua sinistra.
:::

::: check chk:wo-countable
1. Dai i cinque valori $f(a_0), \dots, f(a_4)$ della dimostrazione del @thm:wo-countable-in-q per l'ordine $\mathbb{N}$ elencato come $3, 0, 1, 4, 2$.
2. Nell'insieme per $\omega^2$, quale razionale rappresenta il punto $(2, 1)$?
3. $\omega + 5$ è un elemento di $\omega_1$? $\omega_1$ è un elemento di $\omega_1 + 1$?
:::
