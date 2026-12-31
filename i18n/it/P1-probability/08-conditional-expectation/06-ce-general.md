---
title: La definizione generale
source: content/P1-probability/08-conditional-expectation/06-ce-general.md
source_hash: "b5fde472"
translator: agent
reviewed_by: ""
---

Le Sezioni 1-3 coprono due casi: $X$ discreta, oppure $(X, Y)$ con densità congiunta. Molte coppie non rientrano in nessuno dei due casi. Nel controesempio della Sezione 2, $X$ è uniforme su $(0, 1)$ e $Y = X$; la coppia non ha densità congiunta. Oppure sia $W = \max(U, \frac12)$ un tempo di attesa con $U$ uniforme su $(0, 1)$: vale $\frac12$ con probabilità $\frac12$ e ha una densità sopra $\frac12$, quindi non è né discreto né continuo. Vogliamo comunque $\mathbb{E}[Y \mid X]$ in questi casi, e vogliamo che rispetti le regole delle sezioni dalla 3 alla 5.

La regola della torre mostra la strada. Prendi $h = \mathbf{1}_B$, l'indicatrice di un boreliano $B$, nel @thm:tower-rule. Allora $h(X) = \mathbf{1}_{\{X \in B\}}$, e il teorema dice
$$ \mathbb{E}\big[Y \, \mathbf{1}_{\{X \in B\}}\big] = \mathbb{E}\big[g(X) \, \mathbf{1}_{\{X \in B\}}\big] \quad \text{per ogni boreliano } B . $$
A parole: su ogni evento che si può decidere con $X$, la variabile $g(X)$ ha lo stesso totale di $Y$. Per una $X$ discreta e $B = \{x\}$ questo diventa $\mathbb{E}[Y \mathbf{1}_{\{X = x\}}] = g(x) \, p_X(x)$, che è di nuovo la definizione di $g(x)$. Quindi la proprietà vale in tutti e due i nostri casi, e ha senso per ogni coppia. Kolmogorov ne fece la definizione nel 1933 [@kolmogorov1933, Capitolo V].

## La definizione e il teorema

::: definition def:ce-general (Valore atteso condizionato in generale)
Sia $X$ una variabile aleatoria e sia $Y$ una variabile aleatoria integrabile (@def:expectation-general). Una variabile aleatoria $Z$ è un valore atteso condizionato di $Y$ dato $X$ quando

1. $Z = g(X)$ per una funzione di Borel $g$, e $Z$ è integrabile, e
2. $\mathbb{E}[Y \, \mathbf{1}_{\{X \in B\}}] = \mathbb{E}[Z \, \mathbf{1}_{\{X \in B\}}]$ per ogni boreliano $B$.

Una variabile $Z$ di questo tipo si chiama anche una versione di $\mathbb{E}[Y \mid X]$.
:::

::: lean def:ce-general
:::

::: theorem thm:conditional-expectation-exists (Esistenza e unicità del valore atteso condizionato)
Sia $X$ una variabile aleatoria e sia $Y$ integrabile. Allora esiste un valore atteso condizionato di $Y$ dato $X$. Due valori attesi condizionati qualsiasi sono uguali con probabilità 1. Quando $X$ è discreta o $(X, Y)$ ha densità congiunta, la variabile $\mathbb{E}[Y \mid X]$ della @def:conditional-expectation è una di queste.
:::

::: proof
Dimostriamo l'unicità e l'ultima frase; l'esistenza è dimostrata in N6, con il teorema di Radon e Nikodym, e di nuovo in P3. Siano $Z_1 = g_1(X)$ e $Z_2 = g_2(X)$ due variabili che soddisfano la definizione, e sia $B = \{x : g_1(x) > g_2(x)\}$, un boreliano. La proprietà 2 per $Z_1$ e $Z_2$ dà
$$ \mathbb{E}\big[(Z_1 - Z_2) \, \mathbf{1}_{\{X \in B\}}\big] = \mathbb{E}\big[Y \, \mathbf{1}_{\{X \in B\}}\big] - \mathbb{E}\big[Y \, \mathbf{1}_{\{X \in B\}}\big] = 0 . $$
La variabile $D = (Z_1 - Z_2) \mathbf{1}_{\{X \in B\}}$ è non negativa e ha valore atteso 0. Per la disuguaglianza di Markov (@thm:markov-inequality), $\mathbb{P}(D \ge \frac1n) \le n \, \mathbb{E}[D] = 0$ per ogni $n$, e per la continuità della probabilità $\mathbb{P}(D > 0) = 0$. Ma $D > 0$ esattamente quando $Z_1 > Z_2$. Quindi $\mathbb{P}(Z_1 > Z_2) = 0$, e nello stesso modo $\mathbb{P}(Z_2 > Z_1) = 0$.

Per l'ultima frase, $\mathbb{E}[Y \mid X] = g(X)$ è una funzione di Borel di $X$, e la proprietà 2 è il caso $h = \mathbf{1}_B$ del @thm:tower-rule, come abbiamo visto sopra.
:::

::: lean thm:conditional-expectation-exists
:::

L'unicità ha un prezzo. Un valore atteso condizionato è determinato solo a meno di un evento di probabilità 0. Quindi possiamo modificare $g$ su un insieme $B$ con $\mathbb{P}(X \in B) = 0$, e otteniamo un'altra versione di $\mathbb{E}[Y \mid X]$. Per questo nella Sezione 3 potevamo porre $g(x) = 0$ dove $f_X(x) = 0$. Le uguaglianze tra valori attesi condizionati, come $\mathbb{E}[Y \mid X] = \mathbb{E}[Y]$ per $X$ e $Y$ indipendenti, valgono con probabilità 1, non per ogni esito.

::: example ex:ce-general-examples (Valori attesi condizionati dalla definizione)
1. Se $Y = h(X)$ per una funzione di Borel $h$ e $Y$ è integrabile, allora $Z = h(X)$ soddisfa tutte e due le proprietà, quindi $\mathbb{E}[Y \mid X] = Y$. Questo copre la coppia $Y = X$ dell'introduzione, che non ha densità congiunta.
2. Sia $X$ costante, $X = c$. Allora $\{X \in B\}$ è $\Omega$ o $\emptyset$, e la proprietà 2 dice solo che $\mathbb{E}[Z] = \mathbb{E}[Y]$. Una funzione di una costante è una costante, quindi $\mathbb{E}[Y \mid X] = \mathbb{E}[Y]$. Una costante non ti dice niente.
3. Sia $W = \max(U, \frac12)$ come nell'introduzione, e sia $Y = U$. La variabile $g(W)$ con $g(w) = w$ per $w > \frac12$ e $g(\frac12) = \frac14$ è una versione di $\mathbb{E}[U \mid W]$. Su $\{W > \frac12\}$ sappiamo che $U = W$, e su $\{W = \frac12\}$ la variabile $U$ è uniforme su $(0, \frac12)$ con valore atteso $\frac14$. L'@exr:ce-general-check ti chiede di verificare la proprietà 2.
:::

La proprietà 2 usa $X$ solo attraverso gli eventi $\{X \in B\}$. Questi eventi formano una σ-algebra, la σ-algebra $\sigma(X)$ dell'informazione che $X$ dà. Quindi $\mathbb{E}[Y \mid X]$ dipende dall'informazione di $X$, non dai suoi valori: $\mathbb{E}[Y \mid X] = \mathbb{E}[Y \mid 2X + 1]$, poiché $X$ e $2X + 1$ determinano gli stessi eventi. In generale si condiziona rispetto a una σ-algebra $\mathcal{G}$ contenuta in $\mathcal{F}$: $\mathbb{E}[Y \mid \mathcal{G}]$ è la variabile $Z$ i cui eventi $\{Z \le z\}$ appartengono a $\mathcal{G}$ e tale che $\mathbb{E}[Y \mathbf{1}_G] = \mathbb{E}[Z \mathbf{1}_G]$ per ogni $G \in \mathcal{G}$. Per $\mathbb{E}[Y^2] < \infty$, l'esistenza è la proiezione della Sezione 5 in uno spazio di dimensione infinita, come suggerisce l'@rem:ce-link-a1.

## Condizionare a un evento di probabilità 0

La definizione generale non divide per niente, e qualsiasi versione può modificare $g(x)$ in un punto $x$ con $\mathbb{P}(X = x) = 0$. L'osservazione seguente mostra che non si tratta di un dettaglio tecnico.

::: remark rem:ce-borel-kolmogorov (Il paradosso di Borel e Kolmogorov)
Scegli un punto uniformemente sulla superficie della Terra, una sfera. Sapendo che sta su una circonferenza massima fissata, qual è la sua legge sulla circonferenza? La simmetria suggerisce l'uniformità. Émile Borel discusse questa questione nel 1909 [@borel1909elements], e nel 1933 Kolmogorov spiegò il paradosso [@kolmogorov1933, Capitolo V]: la risposta dipende da come viene descritta la circonferenza.

Descrivi il punto con la sua longitudine $\Lambda \in [-\pi, \pi)$ e la sua latitudine $\Phi \in [-\frac{\pi}{2}, \frac{\pi}{2}]$. L'area di un piccolo pezzo di superficie è $\cos \varphi \, d\lambda \, d\varphi$ su una sfera di raggio 1, con area totale $4\pi$. Quindi la coppia ha densità $\frac{1}{4\pi} \cos \varphi$, la longitudine è uniforme, e la latitudine ha densità $\frac12 \cos \varphi$.

Prendi prima l'equatore, $\{\Phi = 0\}$. Per la @def:conditional-density, $f_{\Lambda \mid \Phi}(\lambda \mid 0) = \frac{1/(4\pi)}{1/2} = \frac{1}{2\pi}$: il punto è uniforme sull'equatore. Prendi poi la circonferenza massima per i poli formata dai meridiani $\Lambda = 0$ e $\Lambda = -\pi$. Dato $\Lambda = 0$, la densità condizionata della latitudine è $\frac{\cos \varphi/(4\pi)}{1/(2\pi)} = \frac12 \cos \varphi$, e lo stesso vale sull'altra metà. Quindi su questa circonferenza massima il punto non è uniforme: si trova vicino all'equatore più spesso che vicino ai poli.

La @fig:ce-paradox mostra il perché. Condizionare a $\Phi = 0$ è il limite del condizionamento a una fascia $|\Phi| < \varepsilon$, che ha la stessa larghezza ovunque. Condizionare ai meridiani è il limite del condizionamento a una coppia di spicchi $|\Lambda| < \varepsilon$ oppure $|\Lambda + \pi| < \varepsilon$, che sono larghi all'equatore e stretti ai poli. L'evento «il punto sta su questa circonferenza massima» ha probabilità 0, e le due descrizioni si avvicinano a questo evento attraverso eventi diversi. Una legge condizionata a un evento di probabilità 0 da sola non ha significato; serve la variabile aleatoria il cui valore si conosce.
:::

::: figure fig:ce-paradox {fig=p1-conditioning-paradox width=1}
Il paradosso di Borel e Kolmogorov. (a) Una fascia di latitudini $|\Phi| < \varepsilon$ attorno all'equatore ha la stessa larghezza ovunque e nel limite il punto è uniforme sulla circonferenza. (b) Una coppia di spicchi di longitudini attorno a una circonferenza massima per i poli è larga all'equatore e stretta ai poli. (c) Le due densità condizionate lungo la circonferenza massima, in funzione dell'angolo $\psi$ dall'equatore: $\frac{1}{2\pi}$ per la fascia e $\frac14 |\cos \psi|$ per gli spicchi.
:::

::: pitfall pit:ce-condition-on-variable (Condizionare a una variabile, non a un evento di probabilità nulla)
Quando $\mathbb{P}(X = x) = 0$, le parole «dato $X = x$» appartengono alla variabile $X$, non all'evento $\{X = x\}$. Se due variabili $X$ e $X'$ soddisfano $\{X = x\} = \{X' = x'\}$, le leggi date $X = x$ e date $X' = x'$ possono comunque essere diverse. Prima di condizionare a un valore esatto di una quantità continua, indica quale variabile misuri.
:::

::: check chk:ce-general
1. Sia $X$ discreta. Dimostra che la proprietà 2 della @def:ce-general per tutti gli insiemi $B = \{x\}$ dà $g(x) = \mathbb{E}[Y \mid X = x]$ quando $p_X(x) > 0$.
2. Spiega perché $\mathbb{E}[Y \mid X] = \mathbb{E}[Y \mid X^3]$, mentre $\mathbb{E}[Y \mid X]$ e $\mathbb{E}[Y \mid X^2]$ possono essere diversi.
3. Nell'osservazione, trova la probabilità che il punto stia nella fascia $|\Phi| < \varepsilon$, e negli spicchi.
:::
