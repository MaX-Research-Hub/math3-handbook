---
title: Ricorrenza
source: content/N10-dynamical-systems/11-ergodic-basics/06-erg-recurrence.md
source_hash: "c178c37c"
translator: agent
reviewed_by: ""
---

Le medie chiedono quanto spesso un'orbita visita una regione. Una domanda più semplice è se ci torna. La @fig:erg-recurrence segue la rotazione $(x, y) \mapsto (x + \sqrt2 - 1, \ y + \sqrt3 - 1)$ del toro $\mathbb{R}^2/\mathbb{Z}^2$ a partire da $(0, 0)$. La distanza dal punto di partenza segna un nuovo record per $n = 1, 3, 7, 19, 22, 34, 41, 1183, 1463, 2646, 4109$ per $n \le 5000$. Il record scende da $0.0223$ per $n = 41$ a $0.0048$ per $n = 4109$.

::: figure fig:erg-recurrence {fig=n10-erg-recurrence panels=2 width=1.0}
L'orbita di $(0, 0)$ rispetto a $(x, y) \mapsto (x + \sqrt2 - 1, \ y + \sqrt3 - 1)$ sul toro, disegnata come il quadrato $(-\frac12, \frac12]^2$ centrato nel punto di partenza. (a)~I primi $50$ punti, con i record di vicinanza in colore. (b)~Il quadrato di lato $0.06$ attorno al punto di partenza, con i suoi $16$ punti dell'orbita per $n \le 5000$; i record $41, 1183, 1463, 2646, 4109$ sono etichettati.
:::

::: definition def:erg-recurrent (Punto ricorrente)
Un punto $x$ è un **punto ricorrente** di $f$ quando $x \in \omega(x)$, cioè quando $f^{n_i}(x) \to x$ per qualche $n_i \to \infty$.
:::

I punti periodici sono ricorrenti, e lo è ogni punto di una rotazione irrazionale. Per l'applicazione $S$ della @fig:erg-two-integrals solo i tre punti fissi sono ricorrenti: ogni altra orbita lascia il suo punto iniziale e tende a $0$ o a $1$. Per l'applicazione di raddoppio i punti con orbita densa sono ricorrenti (confronta la @prop:symb-dense-orbit). I punti ricorrenti vengono da insiemi che non si possono rimpicciolire.

::: definition def:erg-minimal-set (Insieme minimale)
Un insieme $M \subseteq X$ è un **insieme minimale** di $f$ quando è non vuoto, chiuso e invariante, cioè $f(M) \subseteq M$, e nessun sottoinsieme proprio di $M$ ha queste tre proprietà.
:::

::: proposition prop:erg-minimal-exists (Esistenza degli insiemi minimali)
Ogni sottoinsieme non vuoto, chiuso e invariante $Y$ di $X$ contiene un insieme minimale. Se $M$ è un insieme minimale, allora $\omega(x) = M$ per ogni $x \in M$, quindi l'orbita di ogni punto di $M$ è densa in $M$.
:::

::: proof
Sia $\mathcal{F}$ la famiglia dei sottoinsiemi non vuoti, chiusi e invarianti di $Y$, ordinata per inclusione inversa. Una catena $\mathcal{C}$ in $\mathcal{F}$ ha la proprietà dell'intersezione finita, poiché ogni famiglia finita dei suoi insiemi è annidata. Poiché $X$ è compatto, l'intersezione di $\mathcal{C}$ non è vuota. È chiusa e invariante, quindi sta in $\mathcal{F}$ ed è un maggiorante di $\mathcal{C}$ in questo ordine. Per il lemma di Zorn (@thm:fld-zorn), $\mathcal{F}$ ha un elemento massimale rispetto a questo ordine, che è un insieme minimale.

Sia $x \in M$. L'orbita di $x$ resta nell'insieme chiuso $M$, quindi $\omega(x) \subseteq M$. Per l'osservazione dopo l'@eq:orb-omega-intersection, $\omega(x)$ è non vuoto, chiuso e invariante. Quindi $\omega(x) = M$.
:::

::: theorem thm:erg-birkhoff-recurrence (Teorema della ricorrenza di Birkhoff)
Un'applicazione continua di uno spazio metrico compatto ha un punto ricorrente. Ogni punto di un insieme minimale è ricorrente.
:::

::: proof
Per la @prop:erg-minimal-exists con $Y = X$ esiste un insieme minimale $M$, e ogni $x \in M$ soddisfa $x \in M = \omega(x)$.
:::

Il teorema non dice niente sui tempi di ritorno: nella @fig:erg-recurrence il record dopo $41$ arriva solo per $n = 1183$.

::: proposition prop:erg-minimal-rotation (Insiemi minimali delle rotazioni e dello shift)
1. Per $\alpha$ irrazionale tutta la circonferenza è l'unico insieme minimale di $R_\alpha$.
2. Per $\alpha = p/q$ gli insiemi minimali di $R_\alpha$ sono le sue orbite periodiche.
3. Ogni orbita periodica dello shift $\sigma$ su $\{0, 1\}^{\mathbb{N}}$ è un insieme minimale, e tutto lo spazio non lo è.
:::

::: proof
1. Un insieme non vuoto, chiuso e invariante contiene l'orbita di uno dei suoi punti, che è densa per il @thm:orb-irrational-rotation, quindi è tutta la circonferenza.
2. e 3. Un'orbita periodica è finita, quindi chiusa, ed è invariante. Un sottoinsieme invariante che contiene uno dei suoi punti li contiene tutti. Quindi è minimale. Per $R_{p/q}$ ogni punto è periodico e un insieme minimale contiene un'orbita, quindi è quell'orbita. Lo shift completo contiene il punto fisso $000\ldots$, un insieme chiuso e invariante più piccolo.
:::

Lo shift ha anche insiemi minimali infiniti, come la chiusura dell'orbita della successione $c_n = \lfloor (n + 1)\alpha \rfloor - \lfloor n\alpha \rfloor$ per $\alpha \in (0, 1)$ irrazionale. Un punto con orbita densa è ricorrente, ma la chiusura della sua orbita, che è tutto lo spazio, può non essere minimale.

La @fig:erg-minimal mostra un omeomorfismo della circonferenza con numero di rotazione $\frac13$. Il suo sollevamento $F(x) = x + \frac13 + 0.03 \sin 6\pi x$ ha $F' \ge 1 - 0.18\pi = 0.4345$. L'orbita $\{0, \frac13, \frac23\}$ ha moltiplicatore $(1 + 0.18\pi)^3 = 3.837$ ed è repulsiva, mentre $\{\frac16, \frac12, \frac56\}$ ha $(1 - 0.18\pi)^3 = 0.0820$ ed è attrattiva. Il grafico di $F^3 - 1$ incontra la diagonale solo in questi sei punti. Ogni altra orbita tende al ciclo attrattivo (@prop:rotn-rational-limit), e dopo $30$ passi l'orbita di $0.02$ dista meno di $10^{-6}$ da questo ciclo. Quindi gli insiemi minimali sono i due cicli, e i punti ricorrenti sono i loro sei punti.

::: figure fig:erg-minimal {fig=n10-erg-minimal panels=2 width=1.0}
L'omeomorfismo della circonferenza $f(x) = x + \frac13 + 0.03 \sin 6\pi x \bmod 1$. (a)~$F^3(x) - 1$ in funzione di $x$ con la diagonale; si incontrano nei sei punti dei due cicli. (b)~La circonferenza con il ciclo repulsivo $\{0, \frac13, \frac23\}$, il ciclo attrattivo $\{\frac16, \frac12, \frac56\}$ e l'orbita di $0.02$.
:::

Anche i cammini casuali tornano indietro, e per questi c'è una formula per il tempo medio di ritorno. Sia $P$ una catena regolare (@def:regular-chain) con stato stazionario $\mathbf{q}$ (@def:steady-state). Il lemma di Kac dice che una catena partita dallo stato $i$ ritorna a $i$ dopo un tempo casuale che in media è $1/q_i$. Per la catena a due stati dell'@ex:mk-two-state, con $\mathbf{q} = (b, a)/(a + b)$, il tempo medio di ritorno al primo stato è $1 + a/b$ (@exr:erg-kac-two-state). Negli stati rari il ritorno è lento, in proporzione esatta.

::: check chk:erg-recurrence
1. Trova gli insiemi minimali e i punti ricorrenti dell'applicazione $x \mapsto x^2$ di $[0, 1]$.
2. L'insieme $\{0\} \cup \{1/n : n \ge 1\}$ è un insieme minimale di un'applicazione continua da questo insieme in se stesso?
3. Un insieme minimale di un omeomorfismo di uno spazio connesso può non essere connesso. Trova un esempio in questa sezione.
:::
