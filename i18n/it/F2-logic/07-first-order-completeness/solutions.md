---
title: Soluzioni
source: content/F2-logic/07-first-order-completeness/solutions.md
source_hash: "71870826"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:henk-statement
1. In un modello di $\forall x \, P(x)$ ogni elemento appartiene a $P$, quindi $\exists x \, \neg P(x)$ è falso. La teoria non ha modelli, quindi per la forma (B) non è coerente.
2. $T$ non può derivare $\forall x \, \forall y \, (x = y)$: per la correttezza sarebbe vero nel modello con due elementi. Se $T$ derivi la negazione, dipende da $T$. La teoria $\{\exists x \, \exists y \, \neg (x = y)\}$ la deriva, mentre una teoria con un modello di un elemento non lo fa.
3. Il passo 4. Un'estensione coerente massimale della teoria, costruita senza testimoni, contiene $\exists x \, P(x)$ e $\neg P(t)$ per ogni termine chiuso $t$. Il suo modello dei termini rende $P$ vuoto, quindi in esso $\exists x \, P(x)$ è falso.
:::

::: answer chk:henk-witnesses
1. L'enunciato $\exists x \, (x = c_{\exists x \, P(x)})$ appartiene a $\mathcal{L}_1$ ma non a $\mathcal{L}_0$, quindi il suo testimone è in $\mathcal{L}_2$. L'enunciato $\exists x \, \exists y \, \neg (x = y)$ appartiene a $\mathcal{L}_0$, quindi il suo testimone è in $\mathcal{L}_1$.
2. $S$ è coerente, poiché $\{0, 1\}$ con $c = 0$ e $P = \{1\}$ è un modello. Con l'assioma $\exists x \, P(x) \to P(c)$, ${\to}\mathrm{E}$ dà $P(c)$, e con $\neg P(c)$ questo produce $\bot$.
3. La dimostrazione sostituisce $c$ con $y$ e poi usa ${\forall}\mathrm{E}$ con il termine $x$ per tornare da $\varphi[y/x]$ a $\varphi$. Se $y$ compare legata in $\varphi$, come in $\exists y \, \neg (x = y)$, allora $\varphi[y/x]$ cattura $y$: sarebbe $\exists y \, \neg (y = y)$, e $y$ non è sostituibile per $x$.
:::

::: answer chk:henk-maximal
1. Sì. $\neg (a = b) \in T^{*}$, e per la simmetria si ha $T^{*} \vdash \neg (b = a)$, quindi ${\exists}\mathrm{I}$ dà $\exists x \, \neg (x = a)$, che appartiene a $T^{*}$ per il punto 1. Il termine $t = b$ soddisfa $\neg (b = a) \in T^{*}$.
2. Per il punto 3, $\sigma \in T^{*}$ oppure $\neg \sigma \in T^{*}$. In entrambi i casi il punto 5 dà $\sigma \vee \neg \sigma \in T^{*}$.
3. La direzione da destra a sinistra. Usa il punto 7 da sinistra a destra, che richiede il testimone.
:::

::: answer chk:henk-term-model
1. $10 - 1 = 9$ è divisibile per $3$, quindi $f^{10}(c) \in [f(c)]$.
2. Infiniti. Le classi sono $\{f^n(c), f^n(d)\}$ per $n \geq 0$. Sono diverse, poiché $\mathbb{N}$ con $c = d = 0$ e $f$ l'applicazione $n \mapsto n + 1$ è un modello di $T$ in cui $f^n(c)$ ha valore $n$.
3. $f^{\mathfrak{B}}$ deve essere definito su ogni classe, anche dove nessun termine di $S$ dà un valore. Per $S$ di profondità $d$ in $\{c, f\}$, il termine $v = f^d(c)$ è in $S$, ma $f(v)$ non lo è, quindi $f^{\mathfrak{B}}([v])$ richiede un valore. Con $\star$ non è necessario decidere quale classe sia.
:::

::: answer chk:henk-completeness
1. I punti 1, 3 e 7, e il punto 1 della @prop:fnd-quantifier-negation.
2. Dai testimoni di $\mathcal{L}^{+}$, per esempio il testimone di $\exists x \, (x = x)$, che è un enunciato di ogni linguaggio.
3. Se $\sigma$ non fosse valido, $\neg \sigma$ avrebbe un modello, quindi $\{\neg \sigma\}$ sarebbe coerente per il @cor:fnd-consistent-if-model. Per il @cor:henk-countable-model avrebbe un modello numerabile, in cui $\sigma$ è falso.
:::

::: answer chk:henk-consequences
1. Infinite stringhe iniziano con $\forall$, quindi il programma non raggiungerebbe mai una stringa che inizia con un altro simbolo, come la maggior parte delle derivazioni. Nell'ordine per lunghezza, ogni stringa ha un numero finito di stringhe davanti a sé.
2. È valido: un universo non è vuoto, quindi $\exists x \, (x = x)$ è vero in ogni struttura, e così pure l'implicazione. Per la @prop:henk-listable il programma lo stampa.
3. Esegui il programma per le conseguenze di $T$ e attendi che stampi $\sigma$ o $\neg \sigma$. Uno dei due arriva, poiché $T$ decide $\sigma$. Rispondi sì per $\sigma$ e no per $\neg \sigma$. La risposta è corretta, poiché una $T$ coerente non li deriva entrambi.
:::

## Esercizi

::: solution exr:henk-closed-terms
1. Profondità al massimo $1$: $c$ e $f(c)$. Profondità al massimo $2$: tre termini.
2. Profondità al massimo $1$: $a$, $b$, $g(a, a)$, $g(a, b)$, $g(b, a)$ e $g(b, b)$. Profondità al massimo $2$: $2 + 6^2 = 38$ termini.
3. Il linguaggio non ha simboli di costante, quindi non ha termini chiusi. L'enunciato $\exists x \, P(x)$ appartiene a $\mathcal{L}_0$ e ha un testimone $c$ in $\mathcal{L}_1$. I termini chiusi di $\mathcal{L}_1$ sono $f^n(d)$ per $n \geq 0$ e ogni testimone $d$ di $\mathcal{L}_1$, uno per ogni enunciato $\exists$ di $\mathcal{L}$.
:::

::: solution exr:henk-two-constants
Per la congruenza, $T \vdash f^{n + 1}(a) = f^n(b)$ per ogni $n$. Le classi sono $\{a\}$ e $\{f^n(b), f^{n + 1}(a)\}$ per $n \geq 0$, e $f^{\mathfrak{A}_T}$ manda $[a]$ in $[b]$ e $[f^n(b)]$ in $[f^{n + 1}(b)]$. Le classi sono diverse: $\mathbb{N}$ con $a = 0$, $b = 1$ e $f$ l'applicazione $n \mapsto n + 1$ è un modello di $T$ in cui $a$ ha valore $0$ e $f^n(b)$ ha valore $n + 1$. Lo stesso modello mostra che $T \nvdash a = b$. $\mathfrak{A}_T$ è un modello di $T$ per il punto 3 della @prop:henk-well-defined.
:::

::: solution exr:henk-two-derivations
La prima: supponi $[\neg \alpha]^1$ e $[\alpha]^2$. ${\to}\mathrm{E}$ dà $\bot$, ${\bot}\mathrm{E}$ dà $\beta$, e ${\to}\mathrm{I}^2$ dà $\alpha \to \beta$. Con $\neg (\alpha \to \beta)$, ${\to}\mathrm{E}$ dà $\bot$, e RAA$^1$ dà $\alpha$. La seconda: da $\beta$, ${\to}\mathrm{I}$ senza foglie scaricate dà $\alpha \to \beta$, e ${\to}\mathrm{E}$ con $\neg (\alpha \to \beta)$ dà $\bot$. Solo la prima usa RAA.
:::

::: solution exr:henk-not-model
L'unico termine chiuso è $c$, quindi il modello dei termini ha un elemento $[c]$. $T \nvdash P(c)$, poiché $T$ contiene $\neg P(c)$ ed è coerente (un modello: $\{0, 1\}$ con $c = 0$ e $P = \{1\}$). Quindi $P^{\mathfrak{A}_T}$ è vuoto, e $\exists x \, P(x)$ è falso. I passi 1 e 2 sono stati omessi. Il passo 1 aggiungerebbe un testimone $d$ con $P(d)$.
:::

::: solution exr:henk-witness-tree
Parte sinistra: da $\chi$, ${\forall}\mathrm{E}$ con il termine $y$ dà $\neg (\exists x \, P(x) \to P(y))$, e la prima derivazione dell'@exr:henk-two-derivations dà $\exists x \, P(x)$. Parte destra: da $\chi$, ${\forall}\mathrm{E}$ con il termine $x$ dà $\neg (\exists x \, P(x) \to P(x))$. Da $[P(x)]^1$, ${\to}\mathrm{I}$ senza foglie scaricate dà $\exists x \, P(x) \to P(x)$, e ${\to}\mathrm{E}$ dà $\bot$. La radice è ${\exists}\mathrm{E}^1$ con la parte sinistra come prima premessa e la parte destra come seconda, e conclude $\bot$. La variabile $x$ non è libera in $\bot$, e l'altra ipotesi aperta della seconda premessa è l'enunciato $\chi$.
:::

::: solution exr:henk-numerals
I termini chiusi sono $S^n(0)$ per $n \geq 0$. Se $m \neq n$, allora $\nvdash S^m(0) = S^n(0)$, poiché l'equazione è falsa in $\mathbb{N}$. Quindi ogni classe ha un termine, e $[S^n(0)] \mapsto n$ è una biiezione. Manda $0^{\mathfrak{A}}$ in $0$, e $S^{\mathfrak{A}}([S^n(0)]) = [S^{n + 1}(0)]$ in $n + 1$, quindi è un isomorfismo. L'enunciato $\forall x \, \neg (S(x) = 0)$ è vero in $\mathbb{N}$. Nel modello dei termini di $\{S(S(0)) = 0\}$, l'elemento $[S(0)]$ soddisfa $S^{\mathfrak{A}}([S(0)]) = [S(S(0))] = [0]$, quindi l'enunciato è falso.
:::

::: solution exr:henk-witness-semantic
Sia $\mathfrak{B}_0 = \mathfrak{B}$. Data un'espansione $\mathfrak{B}_n$ a $\mathcal{L}_n$, interpreta ogni nuovo testimone $c_\sigma$ di un enunciato $\sigma = \exists x \, \varphi$ di $\mathcal{L}_n$. Se $\mathfrak{B}_n \models \sigma$, scegli un elemento $a$ per cui $\varphi$ vale, e prendilo come valore di $c_\sigma$. Altrimenti il valore di $c_\sigma$ sia un elemento qualsiasi. Per il lemma di sostituzione, $\varphi[c_\sigma/x]$ vale in $\mathfrak{B}_{n + 1}$ esattamente quando $\varphi$ vale per il valore di $c_\sigma$. Quindi l'assioma del testimone di $\sigma$ è vero in $\mathfrak{B}_{n + 1}$. L'unione delle espansioni è $\mathfrak{B}^{+}$, e gli enunciati di ogni $\mathcal{L}_n$ mantengono in esso i loro valori di verità. La dimostrazione sceglie un elemento per ogni testimone, il che richiede l'assioma della scelta quando l'universo non è numerabile. Parte da un modello di $T$, e l'esistenza di un modello è proprio ciò che il teorema di completezza deve dimostrare.
:::

::: solution exr:henk-no-witness
$T^{*}$ è coerente, poiché $\mathfrak{B}$ è un modello (@cor:fnd-consistent-if-model). Se $\sigma \notin T^{*}$, allora $\neg \sigma$ è vero in $\mathfrak{B}$, quindi $\neg \sigma \in T^{*}$ e $T^{*} \cup \{\sigma\}$ è incoerente. $\exists x \, P(x)$ è vero in $\mathfrak{B}$, poiché $1 \in P^{\mathfrak{B}}$. L'unico termine chiuso è $c$, e $P(c)$ è falso in $\mathfrak{B}$. L'unico testimone possibile è $c$, e $\exists x \, P(x) \to P(c)$ è falso in $\mathfrak{B}$, quindi $T^{*}$ non lo deriva.
:::

::: solution exr:henk-equational
Per ogni equazione $t = u$ di $E$, $E \vdash t = u$, quindi $\mathfrak{A}_E \models t = u$ per il punto 3 della @prop:henk-well-defined. Quindi $\mathfrak{A}_E \models E$. Se $E \models t = u$, allora $\mathfrak{A}_E \models t = u$, e il punto 3 dà $E \vdash t = u$. Per un enunciato $\sigma$ non atomico, la verità in $\mathfrak{A}_E$ non comporta per forza $E \vdash \sigma$. Per $E = \varnothing$ nel linguaggio $\{c\}$, il modello dei termini ha un elemento, quindi $\forall x \, \forall y \, (x = y)$ è vero in esso. Ma $\nvdash \forall x \, \forall y \, (x = y)$, per la correttezza e per un modello con due elementi.
:::

::: solution exr:henk-compute
Per il primo insieme, la profondità $3$ è troppo piccola: $f^5(c)$ ha profondità $5$, e `Closure` restituisce un errore. Alla profondità $5$ c'è una sola classe: $f^5(c) = f^2(f^3(c))$ e $f^3(c) = c$ danno $f^2(c) = c$, e con $f^3(c) = c$ questo dà $f(c) = c$. Per il secondo insieme alla profondità $1$ ci sono quattro classi: $\{a, g(a, b)\}$, $\{b, g(a, a)\}$, $\{g(b, a)\}$ e $\{g(b, b)\}$. Alla profondità $3$ i $1446$ termini cadono in $256$ classi. La funzione decisionale usa come $d$ la profondità massima di $t$, $u$ e dei termini di $E$, chiama `Closure` e `Same`. Per una risposta negativa restituisce `Structure`, e `Value` assegna valori uguali ai due membri di ogni equazione di $E$ e valori diversi a $t$ e $u$.
:::

::: solution exr:henk-truth-lemma-fails
L'unico termine chiuso è $c$, quindi $\mathfrak{A}_{T^{*}}$ ha un elemento $[c]$, e $P^{\mathfrak{A}}$ è vuoto, poiché $P(c) \notin T^{*}$. Il caso di $\exists$ non funziona, poiché il punto 7 della @prop:henk-maximal-properties non vale da sinistra a destra. $\sigma = \exists x \, P(x)$ è in $T^{*}$ ma falso nel modello dei termini. $\tau = \forall x \, \forall y \, (x = y)$ è vero nel modello dei termini ma non in $T^{*}$, poiché $\mathfrak{B}$ ha due elementi.
:::

::: solution exr:henk-compactness
1. Una derivazione di $\bot$ da $T$ ha un numero finito di ipotesi aperte, e queste formano un sottoinsieme finito di $T$ che deriva $\bot$.
2. Ogni sottoinsieme finito ha un modello, quindi è coerente per il @cor:fnd-consistent-if-model. Per il punto 1, $T$ è coerente, e per il @thm:henk-model-existence ha un modello.
3. Sia $T' = T \cup \{\lambda_n : n \geq 1\}$. Un sottoinsieme finito di $T'$ è contenuto in $T \cup \{\lambda_1, \dots, \lambda_N\}$ per un certo $N$, e un modello di $T$ con almeno $N$ elementi è un suo modello, per la @prop:fol-at-least-n. Per il punto 2, $T'$ ha un modello, e questo è infinito per il punto 3 della @prop:fol-at-least-n.
:::

::: solution exr:henk-no-equality
Sia $T^{*}$ una teoria di Henkin coerente massimale. L'universo è l'insieme dei termini chiusi di $\mathcal{L}^{+}$, con $c^{\mathfrak{A}} = c$, $f^{\mathfrak{A}}(t_1, \dots, t_n) = f(t_1, \dots, t_n)$, e $R^{\mathfrak{A}}$ l'insieme delle ennuple con $R(t_1, \dots, t_n) \in T^{*}$. Non c'è nulla di cui controllare la buona definizione, quindi la @prop:henk-congruence non serve, $t^{\mathfrak{A}} = t$ è immediato, e il lemma di verità perde il caso delle equazioni. Il linguaggio $\mathcal{L}^{+}$ ha infiniti testimoni, per gli enunciati $\exists x \, P(x)$, $\exists x \, (P(x) \wedge P(x))$ e così via, e ogni testimone è un elemento diverso. Quindi l'universo è infinito. Data una struttura $\mathfrak{B}$, sia $\mathfrak{B}'$ la struttura con due copie di ogni elemento, in cui una relazione vale quando vale per gli originali. Per induzione sulle formule, $\mathfrak{B}$ e $\mathfrak{B}'$ soddisfano le stesse formule senza uguaglianza, per assegnazioni in cui le copie corrispondono agli originali. La struttura $\mathfrak{B}'$ non ha mai esattamente un elemento, quindi nessun enunciato senza uguaglianza dice «al più un elemento».
:::

::: solution exr:henk-free-variables
Per ogni variabile $x$ libera in $\Gamma$ o $\varphi$, prendi una nuova costante $c_x$, e scrivi $\psi'$ per $\psi$ con ogni $x$ libera sostituita da $c_x$. Allora $\Gamma' \models \varphi'$. Una struttura per il linguaggio più grande che soddisfa $\Gamma'$ soddisfa $\Gamma$ rispetto all'assegnazione $s(x) = c_x^{\mathfrak{A}}$, per il lemma di sostituzione, quindi soddisfa $\varphi$ rispetto a $s$, e così $\varphi'$. Il linguaggio più grande è numerabile, quindi il @thm:henk-completeness dà una derivazione di $\varphi'$ da un numero finito di $\gamma'_1, \dots, \gamma'_k$ in $\Gamma'$. Per ${\to}\mathrm{I}$, $\vdash \gamma'_1 \to (\cdots \to (\gamma'_k \to \varphi') \cdots)$. Sostituisci ogni $c_x$ con una variabile $z_x$ che non compare in nessuna parte della derivazione, per il @lem:henk-new-constant. Allora ${\forall}\mathrm{I}$ su ogni $z_x$ e ${\forall}\mathrm{E}$ con il termine $x$ riportano a $\vdash \gamma_1 \to (\cdots \to \varphi)$. Il termine $x$ è sostituibile, poiché $z_x$ compare solo dove $x$ era libera. Infine ${\to}\mathrm{E}$ con $\gamma_1, \dots, \gamma_k$ dà $\Gamma \vdash \varphi$.
:::

::: solution exr:henk-henkin
Ogni passo aggiunge al più due enunciati, quindi $T_n$ usa un numero finito dei $d_k$. La formula $\varphi$ è anch'essa finita, quindi esiste un $d_k$ non usato. Se $T_n \cup \{\exists x \, \varphi\}$ è coerente, allora per il @lem:henk-one-witness anche $T_n \cup \{\exists x \, \varphi, \exists x \, \varphi \to \varphi[d_k/x]\}$ lo è, e questo insieme deriva $\varphi[d_k/x]$. Quindi $T_{n + 1}$ è coerente. L'unione è coerente e massimale come nel @thm:psc-lindenbaum. È una teoria di Henkin: un enunciato $\exists x \, \varphi$ è qualche $\sigma_n$. Se è stato aggiunto, con esso è stato aggiunto $\varphi[d_k/x]$ per un certo $d_k$. Se non lo è, $\neg \exists x \, \varphi \in T^{*}$, e allora $T^{*} \vdash \exists x \, \varphi \to \varphi[d_0/x]$. In questa variante i testimoni non sono legati agli enunciati in anticipo, e il linguaggio è fissato prima che la costruzione inizi.
:::

::: solution exr:henk-godel
Sia $A$ l'insieme degli enunciati $\varphi(t_i, t_{i + 1})$ per $i \geq 0$, letti come formule proposizionali con gli enunciati atomici come variabili. Un sottoinsieme finito di $A$ è contenuto nella congiunzione per un certo $n$, che è soddisfacibile, quindi per il @thm:psc-compactness un'assegnazione $v$ rende veri tutti gli enunciati di $A$. Sia $\mathfrak{A}$ con universo $\mathbb{N}$, con $t_i$ interpretato come $i$ e $c = t_0$ come $0$, e con $R^{\mathfrak{A}}$ le ennuple $(i_1, \dots, i_m)$ per cui $v$ rende vera $R(t_{i_1}, \dots, t_{i_m})$. Allora ogni enunciato atomico nei $t_i$ ha il valore di verità che $v$ gli assegna, e per induzione anche ogni enunciato senza quantificatori. Per ogni $i$, $\varphi(t_i, t_{i + 1})$ è vero, quindi $i$ ha l'elemento $i + 1$ come testimone per $\exists y$, e $\mathfrak{A} \models \sigma$.
:::

::: solution exr:henk-hintikka
Sia l'universo l'insieme dei termini chiusi, con ogni termine interpretato come sé stesso, e sia $R^{\mathfrak{A}}$ l'insieme delle ennuple con $R(t_1, \dots, t_n) \in H$. Dimostra per induzione sul numero di connettivi e quantificatori: se $\sigma \in H$, allora $\mathfrak{A} \models \sigma$, e se $\neg \sigma \in H$, allora $\mathfrak{A} \not\models \sigma$. Ogni caso usa una condizione della definizione. Il lemma di verità usa il punto 1 della @prop:henk-maximal-properties, la chiusura rispetto a $\vdash$, e il punto 3, che afferma che $T^{*}$ decide ogni enunciato. Un insieme di Hintikka non ha nessuna di queste proprietà. Per questo il suo lemma ha una direzione per $\sigma$ e una per $\neg \sigma$, e nessun «se e solo se».
:::
