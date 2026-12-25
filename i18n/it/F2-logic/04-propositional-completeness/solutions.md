---
title: Soluzioni
source: content/F2-logic/04-propositional-completeness/solutions.md
source_hash: "a665da62"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:psc-soundness
1. $v(p) = 1$, $v(q) = 0$. Allora $p \vee q$ ha valore $1$ e $p \wedge q$ ha valore $0$.
2. I casi ${\bot}\mathrm{E}$ e RAA. In entrambi, la conclusione seguirebbe da una premessa $\bot$ vera secondo $v$, e la dimostrazione lo esclude con $\overline{v}(\bot) = 0$.
3. $\overline{w}(p \vee \neg p) = \max(\tfrac{1}{2}, 0) = \tfrac{1}{2}$, quindi $\neg (p \vee \neg p)$ ha valore $0$ e $\neg \neg (p \vee \neg p)$ ha valore $1$. Si accorda: la formula è derivabile intuizionisticamente, e la @prop:psc-peirce-not-intuitionistic afferma che una tale formula ha valore $1$.
:::

::: answer chk:psc-consistent
1. No. Da $p$ e $p \to q$, ${\to}\mathrm{E}$ dà $q$; con $q \to r$ dà $r$; con $\neg r$ dà $\bot$.
2. Se entrambi sono incoerenti, allora $\Gamma \vdash \neg \varphi$ per il punto 3 e $\Gamma \vdash \varphi$ per il punto 2 della @prop:psc-consistent-iff. Allora ${\to}\mathrm{E}$ dà $\Gamma \vdash \bot$, contro la coerenza di $\Gamma$.
3. $\{p_0, \ p_0 \to p_1, \ p_1 \to p_2, \ p_2 \to p_3\}$, con tre passi di ${\to}\mathrm{E}$.
:::

::: answer chk:psc-maximal
1. $p \to q \notin \Gamma$, per il punto 6, poiché $p \in \Gamma$ e $q \notin \Gamma$. $q \to p \in \Gamma$, poiché $q \notin \Gamma$. $\neg q \in \Gamma$ per il punto 3, e $p \wedge \neg q \in \Gamma$ per il punto 4.
2. No. Contiene $p_i$ o $\neg p_i$ per ogni $i$, quindi ha infiniti elementi.
3. L'insieme dopo il passo 6 è $\{p \vee q, \neg p, q, r\}$, e con $q \wedge r$ è soddisfatto da $p = 0$, $q = r = 1$. Quindi $q \wedge r$ viene aggiunto.
:::

::: answer chk:psc-completeness
1. Sì. Per il lemma di verità $\overline{v}(r) = 1$, quindi $\overline{v}((p \to q) \vee r) = 1$, e di nuovo per il lemma di verità la formula appartiene a $\Gamma^*$.
2. Punto 6. La sua dimostrazione usa ${\to}\mathrm{I}$, ${\to}\mathrm{E}$ e ${\bot}\mathrm{E}$, e il punto 3, che usa la @prop:pnd-move-assumption.
3. $p \to (q \to p)$ è una tautologia, quindi è derivabile. $(p \to q) \to p$ ha valore $0$ con $p = 0$, quindi non lo è.
:::

::: answer chk:psc-compactness
1. Sì a entrambe le domande. Prendi $p_0 = 0$, $p_1 = 1$, e $p_n = 0$ per $n \geq 2$. Allora $p_1 \to \neg p_2$ vale, e ogni $p_n \to \neg p_{n + 1}$ con $n \geq 2$ vale poiché $p_n = 0$.
2. No. $\{p, \neg p\}$ è insoddisfacibile, e ogni sua formula è soddisfacibile. La compattezza dà un sottoinsieme finito insoddisfacibile, che può avere più di una formula.
3. Nel punto 1, attraverso il punto 4 della @prop:psc-consistent-iff, e nel punto 2 direttamente. Entrambi si basano sulla @prop:pnd-finite-assumptions.
:::

::: answer chk:psc-konig
1. Sì: un segmento iniziale di una stringa ha al massimo tanti simboli $1$ quanti la stringa. Ogni sequenza con al più due simboli $1$ è un cammino infinito, per esempio $0, 0, 0, \dots$.
2. La ricerca ritorna al nodo $0$ e visita $01$.
3. Le variabili $p_{i, c}$ devono essere rinominate in $p_0, p_1, \dots$, e il Capitolo 1 ha un numero numerabile di variabili. La @sec:psc-zorn elimina la condizione.
:::

## Esercizi

::: solution exr:psc-not-derivable
In ogni caso il contromodello soddisfa le ipotesi e dà alla conclusione il valore $0$, quindi la correttezza esclude una derivazione.

1. $p = 0$, $q = 1$: $p \to q = 1$, $\neg p = 1$, $\neg q = 0$.
2. $p = 0$, $q = 1$: $p \to q = 1$ e $q \to p = 0$.
3. $p = 1$, $q = 0$: $\neg (p \wedge q) = 1$ e $\neg p = 0$.
4. $p = 0$, $q = 1$, $r = 0$: $p \vee q = 1$, $p \to r = 1$, $r = 0$.
:::

::: solution exr:psc-consistent-sets
1. Incoerente. ${\vee}\mathrm{E}$ su $p \vee q$: nel caso $[p]^1$, ${\to}\mathrm{E}$ con $\neg p$ dà $\bot$; nel caso $[q]^2$, ${\to}\mathrm{E}$ con $\neg q$ dà $\bot$.
2. Incoerente. ${\vee}\mathrm{E}$ su $p \vee q$: da $[p]^1$, ${\to}\mathrm{E}$ con $p \to q$ dà $q$, e con $\neg q$ dà $\bot$; da $[q]^2$, ${\to}\mathrm{E}$ con $\neg q$ dà $\bot$.
3. Coerente: $p_n = 1$ per $n$ pari e $p_n = 0$ per $n$ dispari.
4. Coerente: $p_0 = 1$ e $p_n = 0$ per $n \geq 1$. Allora $p_0 \to \neg p_1$ vale, e le altre implicazioni hanno una premessa falsa.
:::

::: solution exr:psc-maximal-basic
1. Una tautologia $\tau$ soddisfa $\vdash \tau$ per il @cor:psc-strong-completeness, quindi $\Gamma \vdash \tau$ e $\tau \in \Gamma$ per il punto 1 della @prop:psc-maximal-properties.
2. $\varphi \notin \Gamma$ per il punto 3, quindi $\psi \in \Gamma$ per il punto 5.
3. $\neg (\varphi \wedge \psi) \in \Gamma$ se e solo se $\varphi \wedge \psi \notin \Gamma$ (punto 3), se e solo se $\varphi \notin \Gamma$ oppure $\psi \notin \Gamma$ (punto 4), se e solo se $\neg \varphi \in \Gamma$ oppure $\neg \psi \in \Gamma$ (punto 3).
4. $\Gamma \setminus \{\varphi\}$ è coerente, come sottoinsieme di $\Gamma$. Non contiene $\varphi$, e aggiungere $\varphi$ dà $\Gamma$, che è coerente. Quindi non è massimale.
:::

::: solution exr:psc-completeness-converse
1. Sia $\Gamma$ coerente e supponi che nessuna assegnazione lo soddisfi. Allora $\Gamma \models \bot$, poiché non c'è nessuna assegnazione che soddisfa $\Gamma$ da controllare. Per ipotesi $\Gamma \vdash \bot$, il che è falso.
2. Se $\Gamma \vdash \bot$, prendi un qualsiasi $\varphi$: ${\bot}\mathrm{E}$ dà $\varphi$ e $\neg \varphi$. Viceversa, ${\to}\mathrm{E}$ su $\neg \varphi = \varphi \to \bot$ e $\varphi$ dà $\bot$.
3. Se $\Gamma$ è incoerente, ${\bot}\mathrm{E}$ dà $\varphi \wedge \neg \varphi$. Se $\Gamma \vdash \varphi \wedge \neg \varphi$, allora ${\wedge}\mathrm{E}$ e il punto 2 danno $\Gamma \vdash \bot$.
:::

::: solution exr:psc-iff-case
1. Per il punto 4 della @prop:psc-maximal-properties, $\varphi \leftrightarrow \psi \in \Gamma$ se e solo se $\varphi \to \psi \in \Gamma$ e $\psi \to \varphi \in \Gamma$. Per il punto 6, ciò vale se e solo se ($\varphi \notin \Gamma$ oppure $\psi \in \Gamma$) e ($\psi \notin \Gamma$ oppure $\varphi \in \Gamma$), cioè se entrambi o nessuno appartiene a $\Gamma$.
2. $\overline{v}(\varphi \leftrightarrow \psi) = 1$ se e solo se $\overline{v}(\varphi) = \overline{v}(\psi)$. Per l'ipotesi di induzione ciò vale se e solo se entrambi o nessuno di $\varphi$, $\psi$ appartiene a $\Gamma$, e per il punto 1 se e solo se $\varphi \leftrightarrow \psi \in \Gamma$.
:::

::: solution exr:psc-maximal-is-assignment
1. Per il @lem:psc-truth-lemma, $\varphi \in \Gamma$ se e solo se $\overline{v}(\varphi) = 1$, se e solo se $\varphi \in \Gamma_v$.
2. Sia $v(p) \neq u(p)$, diciamo $v(p) = 1$ e $u(p) = 0$. Allora $p \in \Gamma_v$ e $p \notin \Gamma_u$.
3. Ogni $\Gamma_v$ è coerente massimale, come mostrato dopo la @def:psc-maximal-consistent. L'applicazione è iniettiva per il punto 2 e suriettiva per il punto 1.
:::

::: solution exr:psc-infinite-path
1. Sono le stringhe senza $11$, l'albero della @fig:psc-binary-tree. I suoi cammini infiniti sono le sequenze senza due simboli $1$ adiacenti. Ve ne sono più che numerabili.
2. Un albero: un segmento iniziale di $0^n 1^m$ è $0^k$ con $k \leq n$, oppure $0^n 1^j$ con $j \leq m \leq n$. È infinito, e il suo unico cammino infinito è $0, 0, 0, \dots$: un cammino che ha un $1$ in posizione $n$ prosegue solo con $1$, e lascia l'albero dopo $n$ posizioni.
3. Non è un albero: $10$ è nell'insieme, e il suo segmento iniziale $1$ non lo è.
4. È un albero, poiché la condizione riguarda tutti i segmenti iniziali. I suoi cammini infiniti sono le sequenze in cui ogni segmento iniziale ha al più un $1$ in più dei $0$, per esempio $1, 0, 1, 0, \dots$ e $0, 0, 0, \dots$.
:::

::: solution exr:psc-three-valued
1. Prendi $w(p) = \tfrac{1}{2}$, $w(q) = 1$. Allora $\neg p = 0$ e $\neg q = 0$, quindi $\neg p \to \neg q = 1$. Inoltre $q \to p = (1 \to \tfrac{1}{2}) = \tfrac{1}{2}$. La formula ha valore $1 \to \tfrac{1}{2} = \tfrac{1}{2}$.
2. Di due valori $a$ e $b$, uno è al massimo l'altro, quindi $a \to b = 1$ oppure $b \to a = 1$, e il massimo è $1$. Non segue: la @prop:psc-peirce-not-intuitionistic dà solo una direzione. Infatti $(p \to q) \vee (q \to p)$ non è derivabile intuizionisticamente, come mostrano i modelli di Kripke [@vandalen2013].
3. Con $p = 0$, $\neg p = 1$. Con $p = \tfrac{1}{2}$ e con $p = 1$, $\neg p = 0$ e $\neg \neg p = 1$. Quindi il valore è sempre $1$. Nemmeno questa formula è derivabile intuizionisticamente [@vandalen2013]. I tre valori mostrano alcune non-derivabilità, ma non possono mostrarle tutte.
:::

::: solution exr:psc-finite-cover
Nessuna assegnazione soddisfa $\Delta = \{\neg \varphi : \varphi \in \Gamma\}$, poiché ogni assegnazione rende vera qualche $\varphi \in \Gamma$. Per il punto 1 del @thm:psc-compactness, un sottoinsieme finito $\{\neg \varphi_1, \dots, \neg \varphi_k\}$ di $\Delta$ è insoddisfacibile. Quindi ogni assegnazione rende vera qualche $\varphi_i$, e $\varphi_1 \vee \dots \vee \varphi_k$ è una tautologia.
:::

::: solution exr:psc-konig-from-compactness
L'albero $T$ ha un nodo di ogni lunghezza $n$: se tutti i nodi avessero lunghezza minore di $n$, allora $T$ avrebbe al massimo $2^n - 1$ elementi. Metti in $\Gamma$, per ogni $n$, la disgiunzione dei $p_\sigma$ sulle stringhe $\sigma \in T$ di lunghezza $n$, una disgiunzione finita non vuota. Aggiungi $\neg (p_\sigma \wedge p_\tau)$ per stringhe distinte $\sigma$, $\tau$ della stessa lunghezza, $\neg p_\sigma$ per $\sigma \notin T$, e $p_{\sigma i} \to p_\sigma$ per ogni $\sigma$ e $i \in \{0, 1\}$. Un sottoinsieme finito di $\Gamma$ menziona stringhe di lunghezza al massimo $N$. Prendi $\tau \in T$ di lunghezza $N$, e poni $p_\sigma$ vera esattamente quando $\sigma$ è un segmento iniziale di $\tau$. Ciò soddisfa il sottoinsieme. Per la compattezza qualche $v$ soddisfa $\Gamma$. Per ogni $n$ esattamente una stringa $\sigma^{(n)}$ di lunghezza $n$ ha $p_{\sigma^{(n)}}$ vera, ed essa appartiene a $T$. Le ultime formule fanno di $\sigma^{(n)}$ un segmento iniziale di $\sigma^{(n + 1)}$, quindi queste stringhe sono i segmenti iniziali di un unico cammino infinito.
:::

::: solution exr:psc-order-extension
1. Le formule $p_{x, x}$ danno la riflessività. Le formule $p_{x, y} \wedge p_{y, x} \to \bot$ danno l'antisimmetria, il terzo tipo dà la transitività, e $p_{x, y} \vee p_{y, x}$ dà la totalità. Le formule $p_{x, y}$ per $x \leq y$ danno $x \preceq y$.
2. Per induzione sulla cardinalità di $Y$. L'insieme vuoto è ovvio. Un $Y$ finito non vuoto ha un elemento minimale $m$: nessun $y \neq m$ in $Y$ ha $y \leq m$, poiché una catena strettamente decrescente in $Y$ è finita. Ordina $Y \setminus \{m\}$ per ipotesi induttiva e poni $m$ per primo. Se $x \leq y$ con $x \neq y$, allora $y \neq m$, quindi o $x = m$, che viene per primo, oppure entrambi appartengono a $Y \setminus \{m\}$, dove l'ordine contiene $\leq$.
3. Un sottoinsieme finito $\Delta$ di $\Gamma$ menziona un numero finito di elementi; sia $Y$ l'insieme di essi. Ordina $Y$ totalmente per il punto 2, e poni $p_{x, y}$ vera quando $x$, $y \in Y$ e $x$ viene prima di o è uguale a $y$. Ogni formula di $\Delta$ menziona solo elementi di $Y$, quindi vale. Per la compattezza $\Gamma$ è soddisfacibile, e il punto 1 dà l'ordine totale.
:::

::: solution exr:psc-three-colors
Prendi le variabili $p_{u, c}$ per $u \in V$ e $c \in \{1, 2, 3\}$. Metti in $\Gamma$ $p_{u, 1} \vee p_{u, 2} \vee p_{u, 3}$ e $\neg (p_{u, c} \wedge p_{u, d})$ per $c \neq d$, per ogni vertice $u$, e $\neg (p_{u, c} \wedge p_{w, c})$ per ogni spigolo $\{u, w\}$ e ogni $c$. Un'assegnazione che soddisfa $\Gamma$ assegna a ogni vertice esattamente un colore, con colori diversi agli estremi di ogni spigolo. Un sottoinsieme finito di $\Gamma$ menziona un insieme finito $W$ di vertici. Colora $W$ con gli spigoli tra i suoi vertici per ipotesi, e poni $p_{u, c}$ vera quando $u \in W$ ha il colore $c$. Ciò soddisfa il sottoinsieme. Per la compattezza $\Gamma$ è soddisfacibile.
:::

::: solution exr:psc-interpolation
1. Sia $v$ un'assegnazione che soddisfa $\varphi$. Se $v(p) = 1$, allora $\varphi[\top/p]$ ha lo stesso valore di $\varphi$ secondo $v$, che è $1$, poiché $\top$ ha valore $1$. Se $v(p) = 0$, lo stesso vale per $\varphi[\bot/p]$. Quindi $\models \varphi \to \varphi'$. Ora sia $v$ un'assegnazione che soddisfa $\varphi[\top/p]$, e sia $v'$ concorde con $v$ tranne che per $v'(p) = 1$. Allora $v'$ soddisfa $\varphi$, poiché $p$ non compare in $\varphi[\top/p]$. Quindi $v'$ soddisfa $\psi$, e lo soddisfa anche $v$, poiché $p$ non compare in $\psi$. Il caso $\varphi[\bot/p]$ è analogo con $v'(p) = 0$.
2. Ogni passo elimina una variabile che non è in $\psi$, e non ne aggiunge alcuna. Mantiene $\models \varphi \to \varphi'$ e $\models \varphi' \to \psi$. Dopo l'ultimo passo si ha $\chi$ con le sue variabili tra $q_1, \dots, q_m$, e $\models \varphi \to \chi$ e $\models \chi \to \psi$ per la transitività di $\models$.
3. Allora $\chi$ non ha variabili, quindi ha lo stesso valore per ogni assegnazione. Se il valore è $0$, allora $\varphi$ è insoddisfacibile, e $\chi$ è equivalente a $\bot$. Se è $1$, allora $\psi$ è una tautologia, e $\chi$ è equivalente a $\top$.
:::

::: solution exr:psc-rows
1. Scrivi $\Delta_v = \{p_1^v, \dots, p_n^v\}$. Il Capitolo 3 legge $\neg \psi$ come $\psi \to \bot$ e $\leftrightarrow$ con $\to$ e $\wedge$, quindi i casi seguenti coprono tutte le formule. Per una variabile, $p_i^v \in \Delta_v$. Per $\bot$, $\bot^v = \neg \bot$, derivato per ${\to}\mathrm{I}$ da $[\bot]^1$. Per $\psi \wedge \chi$: se entrambe sono vere, ${\wedge}\mathrm{I}$; se $\psi$ è falsa, supponi $[\psi \wedge \chi]^1$, applica ${\wedge}\mathrm{E}$ e ${\to}\mathrm{E}$ con $\neg \psi$, e ${\to}\mathrm{I}^1$. Per $\psi \vee \chi$: se una è vera, ${\vee}\mathrm{I}$; se entrambe sono false, ${\vee}\mathrm{E}$ su $[\psi \vee \chi]^1$ dà $\bot$ in entrambi i casi, e ${\to}\mathrm{I}^1$. Per $\psi \to \chi$: se $\chi$ è vera, usa ${\to}\mathrm{I}$ senza foglie scaricate. Se $\psi$ è falsa, da $[\psi]^1$ e $\neg \psi$ deriva $\bot$ e $\chi$ per ${\bot}\mathrm{E}$, poi ${\to}\mathrm{I}^1$. Se $\psi$ è vera e $\chi$ falsa, supponi $[\psi \to \chi]^1$, deriva $\chi$ e poi $\bot$, e applica ${\to}\mathrm{I}^1$.
2. Per una tautologia $\varphi^v = \varphi$ per ogni $v$. Siano $v$ e $v'$ diverse solo in $p_n$. Il punto 1 dà $\Delta \cup \{p_n\} \vdash \varphi$ e $\Delta \cup \{\neg p_n\} \vdash \varphi$, dove $\Delta = \{p_1^v, \dots, p_{n - 1}^v\}$. Con ${\vee}\mathrm{E}$ su $p_n \vee \neg p_n$ e taglio, $\Delta \vdash \varphi$. Ripeti per $p_{n - 1}, \dots, p_1$ per ottenere $\vdash \varphi$.
3. Una per ciascuna delle $2^n$ assegnazioni a $p_1, \dots, p_n$.
:::

::: solution exr:psc-craig
1. Una $v$ che soddisfa $\gamma$, $p$ e $\gamma'$ soddisfa entrambi gli insiemi, quindi soddisfa $p \leftrightarrow p'$, e quindi $p'$.
2. La formula $\gamma \wedge p$ ha le variabili $p, q_1, \dots, q_m$, e $\gamma' \to p'$ ha $p', q_1, \dots, q_m$. L'@exr:psc-interpolation dà $\chi$ in $q_1, \dots, q_m$ con $\models (\gamma \wedge p) \to \chi$ e $\models \chi \to (\gamma' \to p')$. Sostituisci $p$ a $p'$ nella seconda (@prop:plf-substitution); $\chi$ non cambia, quindi $\models \chi \to (\gamma \to p)$. Le due danno $\gamma \models p \to \chi$ e $\gamma \models \chi \to p$, quindi $\Gamma \models p \leftrightarrow \chi$.
3. $\chi = q_1 \wedge q_2$ per il primo insieme. Il secondo dice che esattamente uno tra $p$ e $q_1$ è vero, quindi $\chi = \neg q_1$.
:::

::: solution exr:psc-de-bruijn-erdos
1. Prendi le variabili $p_{u, c}$ per $u \in V$ e $c \leq k$, e le formule dell'@exr:psc-three-colors con $k$ colori. Un sottoinsieme finito è soddisfacibile per ipotesi. Con il @thm:psc-lindenbaum-zorn al posto del lemma di Lindenbaum, la dimostrazione di completezza vale per questo insieme di variabili (@sec:psc-zorn). La dimostrazione del @thm:psc-compactness usa solo completezza, correttezza e la @prop:pnd-finite-assumptions, quindi vale anch'essa. Quindi l'insieme è soddisfacibile, e un'assegnazione che lo soddisfa è una colorazione.
2. Sia $G$ un grafo con vertici $\mathbb{N}$ e uno spigolo tra due qualsiasi vertici. Un sottografo finito con $n$ vertici ha una colorazione con $n$ colori. Una colorazione di $G$ con $k$ colori darebbe a due dei vertici $0, \dots, k$ lo stesso colore, e sono uniti da uno spigolo.
3. Questo è il contronominale del punto 1 per questo grafo. Per $k = 2$, prendi i tre vertici di un triangolo con lati di lunghezza $1$. Ciascuna coppia è unita da uno spigolo, quindi servono tre colori.
:::

::: solution exr:psc-post
1. $\varphi^\circ$ non ha variabili, quindi il suo valore è lo stesso per ogni assegnazione. Quel valore è $\overline{v}(\varphi)$, poiché $\top$ e $\bot$ hanno i valori $1$ e $0$ che $v$ assegna alle variabili che sostituiscono. Quindi il valore è $0$.
2. $\neg \varphi^\circ$ è una tautologia, quindi $\vdash \neg \varphi^\circ$ per il @cor:psc-strong-completeness. Nel nuovo sistema $\varphi^\circ$ è una foglia che non conta come ipotesi, e ${\to}\mathrm{E}$ dà $\bot$. Allora ${\bot}\mathrm{E}$ deriva ogni formula.
:::

::: solution exr:psc-compute-branch
1. Nell'ordine $r$, $q$, $p$ la ricerca trova la stessa assegnazione $p = 0$, $q = 1$, $r = 1$, dopo $12$ nodi. Nell'ordine $p$, $q$, $r$ ne servono $6$. Le formule $p \vee q$ e $\neg p$ contengono $p$, l'ultima variabile, quindi non tagliano alcun nodo prima della profondità $3$.
2. Nell'ordine $p_1, \dots, p_n$ la ricerca visita $31$, $511$, $8191$ e $131071$ nodi, cioè $2^{n + 1} - 1$. Ogni formula contiene $p_n$, quindi nessun nodo sopra la profondità $n$ viene tagliato. La ricerca prova $0$ prima di $1$, e l'unica assegnazione che lo soddisfa, con tutti i valori uguali a $1$, è l'ultima foglia. Nell'ordine $p_n, \dots, p_1$ visita $9$, $17$, $25$ e $33$ nodi, cioè $2n + 1$. Il nodo $p_n = 0$ viene tagliato subito dalla formula $p_n$. Dopo di ciò, a ogni profondità il valore $0$ viene tagliato da una formula $p_n \to p_i$, e il valore $1$ prosegue.
:::
