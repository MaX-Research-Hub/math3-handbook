---
title: Soluzioni
source: content/F3-set-theory/10-cumulative-hierarchy/solutions.md
source_hash: "b82aa0ee"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cum-stages
1. L'insieme $\{\{\emptyset\}\}$ ha codice $2^1 = 2$, quindi $\{\{\{\emptyset\}\}\}$ ha codice $2^2 = 4$. Gli elementi di $V_3$ hanno codici da $0$ a $3$, quindi l'insieme non appartiene a $V_3$. Appartiene a $V_4$, i cui codici vanno da $0$ a $15$.
2. Gli insiemi $\{\{\emptyset\}\}$ e $\{\emptyset, \{\emptyset\}\}$, con codici $2$ e $3$.
3. Ogni elemento di $V_\omega$ appartiene a qualche $V_n$, e gli elementi di $V_n$ sono insiemi finiti. L'insieme $V_\omega$ è infinito. Inoltre nessun insieme è un elemento di sé stesso.
:::

::: answer chk:cum-rank
1. I ranghi sono $2$, $3$ e $\omega$. Per il secondo insieme, $\operatorname{rank}(\{\{\emptyset\}\}) = 2$, quindi l'insieme ha rango $\max(0 + 1, 2 + 1) = 3$.
2. $\{\{\{\emptyset\}\}, \{\emptyset\}, \emptyset\}$.
3. $x \in V_\alpha$ esattamente quando $\alpha > 5$, quindi $x$ appartiene a $V_6, V_7, \dots$ e a ogni $V_\alpha$ con $\alpha \ge 6$.
:::

::: answer chk:cum-epsilon-induction
1. Supponiamo che ogni $y \in x$ appartenga a qualche stadio, e sia $\alpha_y$ il più piccolo indice con questa proprietà. Il rimpiazzamento dà l'insieme $\{\alpha_y : y \in x\}$, con estremo superiore $\alpha$. Allora $x \subseteq V_\alpha$, quindi $x \in V_{\alpha + 1}$. Il passo usa il rimpiazzamento. Con l'induzione su $\in$ si ottiene una seconda dimostrazione del @thm:cum-foundation-hierarchy.
2. No. Per induzione $F(n) = n$ per $n \in \omega$, ma $F(\omega) = \omega + 1$, mentre $\operatorname{rank}(\omega) = \omega$. Le due coincidono sugli insiemi i cui elementi hanno un rango massimo, e su $\emptyset$.
:::

::: answer chk:cum-where
1. $\omega + 2$.
2. No. Una coppia di reali ha rango $\omega + 6$, quindi $\mathbb{R} \times \mathbb{R}$ ha rango $\omega + 7$. È un sottoinsieme di $V_{\omega + 7}$ ed è un elemento di $V_{\omega + 8}$.
3. No. L'insieme $\mathcal{P}(\omega)$ ha rango $\omega + 1$, quindi appartiene a $V_{\omega + 2}$, ma il suo insieme delle parti ha rango $\omega + 2$. La dimostrazione usa il fatto che $\operatorname{rank}(x) + 1 < \lambda$, il che richiede un $\lambda$ limite.
:::

::: answer chk:cum-inaccessible
1. $\aleph_\omega$ è singolare, poiché la sua cofinalità è $\omega$. $\aleph_1$ non è un limite forte, poiché $2^{\aleph_0} \ge \aleph_1$.
2. Sì in entrambi i casi. $\mathbb{R} \in V_{\omega + 6}$ e $V_{\omega + \omega} \in V_{\omega + \omega + 1}$, e i due indici sono minori di $\kappa$.
3. La regolarità limita i ranghi dei valori di $F$ sotto $\kappa$, e limita le grandezze degli stadi limite. La proprietà di limite forte dà $|V_{\alpha + 1}| = 2^{|V_\alpha|} < \kappa$, e con essa $|x| < \kappa$ per ogni $x \in V_\kappa$.
:::

::: answer chk:cum-reflection
1. Sì per il primo: $V_\omega$ è transitivo, quindi un elemento di $x \in V_\omega$ appartiene a $V_\omega$. No per il secondo: l'enunciato è vera in $V$ ma falsa in $V_\omega$. Ogni elemento $x$ di $V_\omega$ è finito, e una biiezione da qualche $n \in \omega$ su $x$ è a sua volta un elemento di $V_\omega$, quindi $x$ è finito anche in $V_\omega$.
2. È vera in $V_{\omega + \omega}$ per la @prop:cum-zermelo-model, ed è vera in $V$. Non ha parametri, quindi $V_{\omega + \omega}$ la riflette.
3. La dimostrazione richiede un enunciato $\sigma$ che dimostri tutta ZFC. ZFC dimostra che ogni parte finita di ZFC ha un modello $V_\alpha$, una parte finita alla volta. Non dimostra che un singolo $V_\alpha$ sia un modello di tutti gli assiomi.
:::

## Esercizi

::: solution exr:cum-list-stages
$V_2 = \{\emptyset, \{\emptyset\}\}$, con codici $0$ e $1$. $V_3 = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\}$, con codici $0$, $1$, $2$ e $3$. Gli alberi sono: un singolo nodo; una radice con un figlio; una radice con un figlio che ha un figlio; e una radice con due figli, uno dei quali ha un figlio. La @fig:cum-small-stages li mostra.
:::

::: solution exr:cum-small-ranks
1. $3$. 2. $\{\emptyset, \{\emptyset\}\}$ ha rango $2$, quindi l'insieme ha rango $3$. 3. $\max(5 + 1, 4 + 1) = 6$, poiché $\{3\}$ ha rango $4$. 4. $\{\omega\}$ e $\omega + 1 = \omega \cup \{\omega\}$ hanno entrambi rango $\omega + 1$. 5. Ogni coppia $(m, n)$ ha rango finito $\max(m, n) + 2$, e questi ranghi non sono limitati, quindi $\omega \times \omega$ ha rango $\omega$.
:::

::: solution exr:cum-v4-size
$|V_4| = 2^4 = 16$. Gli elementi di rango esattamente $3$ sono quelli di $V_4$ che non appartengono a $V_3$, quindi ce ne sono $16 - 4 = 12$. Un elemento di $V_5$ con due elementi è una coppia di elementi distinti di $V_4$, quindi ce ne sono $\binom{16}{2} = 120$.
:::

::: solution exr:cum-stage-transitive
Sia $x$ transitivo, e sia $z \in y \in \mathcal{P}(x)$. Allora $y \subseteq x$, quindi $z \in x$ e $z \subseteq x$, e $z \in \mathcal{P}(x)$. Viceversa, sia $\mathcal{P}(x)$ transitivo, e sia $z \in y \in x$. Allora $y \in \{y\} \in \mathcal{P}(x)$, quindi $y \in \mathcal{P}(x)$, cioè $y \subseteq x$, e $z \in x$. Per la seconda dimostrazione, usa l'induzione su $\alpha$: $V_0$ è transitivo, $V_{\alpha + 1} = \mathcal{P}(V_\alpha)$ è transitivo quando $V_\alpha$ lo è, e un'unione di insiemi transitivi è transitiva.
:::

::: solution exr:cum-rank-powerset
Per l'@exr:cum-subset-rank, $y \subseteq x$ implica $\operatorname{rank}(y) \le \operatorname{rank}(x)$. Ogni $y \in \mathcal{P}(x)$ ha rango al più $\operatorname{rank}(x)$, e $x$ stesso appartiene a $\mathcal{P}(x)$. Quindi per la @prop:cum-rank-properties, punto 3, $\operatorname{rank}(\mathcal{P}(x)) = \operatorname{rank}(x) + 1$. Lo stesso punto dà $\operatorname{rank}(\{x\}) = \operatorname{rank}(x) + 1$. Ogni elemento di $\bigcup x$ è un elemento di qualche $y \in x$, quindi ha rango minore di $\operatorname{rank}(y) < \operatorname{rank}(x)$; dunque $\operatorname{rank}(\bigcup x) \le \operatorname{rank}(x)$. Per $x = \omega$, $\bigcup \omega = \omega$, e i ranghi sono uguali.
:::

::: solution exr:cum-subset-rank
Per la @def:cum-rank, $\operatorname{rank}(x) \le \alpha$ dà $x \subseteq V_{\operatorname{rank}(x)} \subseteq V_\alpha$. Viceversa, se $x \subseteq V_\alpha$, allora $\alpha$ è uno degli ordinali nella definizione, quindi il più piccolo è al più $\alpha$. Se $x \subseteq y$, allora $x \subseteq y \subseteq V_{\operatorname{rank}(y)}$, quindi $\operatorname{rank}(x) \le \operatorname{rank}(y)$. Infine, $V_\alpha \subseteq V_\alpha$ dà $\operatorname{rank}(V_\alpha) \le \alpha$, e $\alpha \subseteq V_\alpha$ per la @prop:cum-rank-properties, punto 1, quindi $\alpha = \operatorname{rank}(\alpha) \le \operatorname{rank}(V_\alpha)$.
:::

::: solution exr:cum-v-omega-countable
La codifica di Ackermann del @thm:zfc-ackermann è una biiezione da $V_\omega$ su $\omega$, quindi $V_\omega$ è numerabile, e la dimostrazione definisce la biiezione senza scelta. Per la seconda affermazione, usa l'induzione su $\alpha$. Per $\alpha = 0$, $|V_\omega| = \aleph_0 = \beth_0$. Per un successore, $|V_{\omega + \alpha + 1}| = 2^{|V_{\omega + \alpha}|} = 2^{\beth_\alpha} = \beth_{\alpha + 1}$. Per un limite $\lambda$, $V_{\omega + \lambda}$ è l'unione dei $V_{\omega + \alpha}$ con $\alpha < \lambda$. La sua cardinalità è maggiore o uguale a ogni $\beth_\alpha$, ed è al più $|\lambda| \cdot \sup_{\alpha < \lambda} \beth_\alpha = \beth_\lambda$ per il @thm:crd-union-bound. La stima per l'unione richiede la scelta, per scegliere una biiezione per ogni insieme dell'unione; la richiede anche l'uso dei cardinali per insiemi non ben ordinati.
:::

::: solution exr:cum-compute-sizes
Il programma dà $|V_n| = 0, 1, 2, 4, 16, 65536$. In $V_5$ ci sono $1, 1, 2, 12, 65520$ elementi dei ranghi $0, 1, 2, 3, 4$. Queste sono le differenze $|V_{r+1}| - |V_r|$ per $r = 0, \dots, 4$, poiché gli elementi di rango $r$ sono gli elementi di $V_{r+1}$ che non appartengono a $V_r$.
:::

::: solution exr:cum-compute-rank
I ranghi dei codici da $0$ a $20$ sono $0, 1, 2, 2, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 4, 4, 4, 4, 4$. I codici $1000$ e $65535$ hanno rango $4$, e $2^{40}$ ha rango $5$, poiché $40$ ha come elementi $3$ e $5$, di rango $2$ e $3$. Il rango coincide esattamente con la lunghezza in bit per i codici da $0$ a $7$. Da $8$ in poi, il rango è $r$ per i codici da $t(r)$ a $t(r + 1) - 1$, e cresce molto più lentamente della lunghezza in bit.
:::

::: solution exr:cum-compute-closure
$\operatorname{TC}(4) = 7$, con elementi $0, 1, 2$. $\operatorname{TC}(16) = 23$, con elementi $0, 1, 2, 4$. $\operatorname{TC}(100) = 103$, con elementi $0, 1, 2, 5, 6$. $\operatorname{TC}(1000) = 1007$, con elementi $0, 1, 2, 3, 5, 6, 7, 8, 9$. I codici transitivi minori di $64$ sono $0, 1, 3, 7, 11, 15, 23, 31, 39, 47, 55, 63$. I numeri di von Neumann $0, 1, 2, 3, 4$ hanno codici $0, 1, 3, 11, 2059$, quindi i primi quattro sono in questa lista. Gli altri sono insiemi transitivi che non sono ordinali, come $7 = \{0, 1, \{1\}\}$ scritto con i codici, cioè $\{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$.
:::

::: solution exr:cum-foundation-converse
Supponiamo che ogni insieme appartenga a $\mathrm{WF}$, e sia $x$ un insieme non vuoto. Ogni elemento di $x$ ha un rango, quindi qualche $y \in x$ ha il rango più piccolo. Se $z \in x \cap y$, allora $\operatorname{rank}(z) < \operatorname{rank}(y)$ per la @prop:cum-rank-properties, punto 2, il che contraddice la scelta di $y$. Quindi $x \cap y = \emptyset$, e l'assioma di fondazione vale. Le dimostrazioni delle parti della @prop:cum-rank-properties usano solo gli stadi, non la fondazione, quindi valgono in $\mathrm{WF}$ senza di esso.
:::

::: solution exr:cum-omega-one
Ogni relazione $R \subseteq \omega \times \omega$ ha rango al più $\omega$, quindi $R \in V_{\omega + 1}$, e l'insieme $W$ dei buoni ordinamenti di $\omega$ appartiene a $V_{\omega + 2}$. Ogni ordinale infinito numerabile $\beta$ è il tipo d'ordine di qualche $R \in W$, e ogni tipo d'ordine di qualche $R \in W$ è infinito e numerabile. Il collasso di Mostowski di $R$ è un isomorfismo su $\beta$, un insieme di coppie di rango minore di $\omega_1$, quindi appartiene a $V_{\omega_1}$. Quindi l'enunciato «$\beta$ è il tipo d'ordine di $R$» ha lo stesso significato in $V_{\omega_1}$ e in $V$. Il rimpiazzamento in $V_{\omega_1}$ renderebbe l'immagine $\omega_1 \setminus \omega$ di questa applicazione un elemento di $V_{\omega_1}$, ma il rango di questa immagine è $\omega_1$.
:::

::: solution exr:cum-inaccessible-model
1. Insieme delle parti: se $x \in V_\kappa$, allora $\operatorname{rank}(\mathcal{P}(x)) = \operatorname{rank}(x) + 1 < \kappa$, poiché $\kappa$ è un limite. I sottoinsiemi di $x$ in $V_\kappa$ sono tutti i sottoinsiemi di $x$, quindi $\mathcal{P}(x)$ ha lo stesso significato in $V_\kappa$. Questo usa solo il fatto che $\kappa$ è un ordinale limite. Il rimpiazzamento è la dimostrazione del @thm:cum-inaccessible-model. Usa la proprietà di limite forte per ottenere $|x| < \kappa$, e la regolarità per limitare i ranghi dei valori.
2. Sia $\mu < \kappa$ un cardinale. Allora $\mu \in V_\kappa$, e $\mathcal{P}(\mu) \in V_\kappa$ per l'assioma dell'insieme delle parti in $V_\kappa$, con lo stesso significato che in $V$. Per la scelta in $V_\kappa$, esiste una biiezione in $V_\kappa$ da $\mathcal{P}(\mu)$ su un ordinale $\beta \in V_\kappa$. Allora $2^\mu = |\beta| \le \beta < \kappa$.
:::

::: solution exr:cum-reflection-one
Per ogni $x$ con $\exists y\, \psi(x, y)$, sia $f(x)$ il più piccolo $\gamma$ con un testimone $y \in V_\gamma$, e sia $f(x) = 0$ per gli altri $x$. Per un ordinale $\delta$, sia $g(\delta) = \sup\{f(x) + 1 : x \in V_\delta\} + \delta + 1$, che esiste per rimpiazzamento. Sia $\beta_0 = \beta$, $\beta_{m+1} = g(\beta_m)$ e $\alpha = \sup_m \beta_m$. Per $x \in V_\alpha$, se $\varphi(x)$, allora un testimone appartiene a $V_\alpha$, e $\psi^{V_\alpha}(x, y)$ vale poiché $\psi$ è limitata e $V_\alpha$ è transitivo. Viceversa, $\varphi^{V_\alpha}(x)$ dà un $y \in V_\alpha$ con $\psi(x, y)$. Per la classe chiusa, sia $\alpha$ un limite di ordinali $\alpha_i$ con la proprietà. Ogni $x \in V_\alpha$ appartiene a qualche $V_{\alpha_i}$, quindi un testimone appartiene a $V_{\alpha_i} \subseteq V_\alpha$.
:::

::: solution exr:cum-zermelo-paper
I numeri di confine di Zermelo sono le altezze dei modelli dei suoi assiomi, letti con il rimpiazzamento per tutte le sottoclassi del modello e non solo per quelle definibili. Senza atomi, un modello di questo tipo è uno stadio $V_\kappa$. In ZFC, un cardinale $\kappa$ è inaccessibile esattamente quando $V_\kappa$ è un modello di ZFC in questo senso del secondo ordine; è il teorema di categoricità di Zermelo. Il @thm:cum-inaccessible-model è la direzione da $\kappa$ al modello, per gli assiomi del primo ordine. Gli atomi cambiano solo lo stadio iniziale: la gerarchia su un insieme $U$ di atomi inizia con $U$ al posto di $\emptyset$.
:::

::: solution exr:cum-levy-paper
I principi dell'articolo richiedono più del @thm:cum-reflection. Il nostro dà uno stadio $V_\alpha$ con $\alpha$ ordinale limite, ed è un teorema di ZF. Un principio che richiede uno stadio $V_\alpha$ che riflette e in cui $\alpha$ ha una proprietà aggiuntiva, come un $\alpha$ inaccessibile, dimostra che esistono ordinali con questa proprietà. Se dimostra che esiste un cardinale inaccessibile, non è un teorema di ZFC, se ZFC è coerente, per la Sezione 10.5. Questi principi sono nuovi assiomi, assiomi di infinità forte, come dice il titolo dell'articolo.
:::
