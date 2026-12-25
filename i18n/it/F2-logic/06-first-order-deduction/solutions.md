---
title: Soluzioni
source: content/F2-logic/06-first-order-deduction/solutions.md
source_hash: "9dac2de4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fnd-forall
1. Supponi $[\forall x \, P(x)]^1$. ${\forall}\mathrm{E}$ con il termine $f(c)$ dà $P(f(c))$, e ${\to}\mathrm{I}^1$ dà la tesi. Il termine $f(c)$ non ha variabili, quindi è sostituibile.
2. Sì, una derivazione da $\forall x \, R(x, x)$. ${\forall}\mathrm{E}$ usa il termine $y$, e $y$ non è libera nell'ipotesi aperta, quindi ${\forall}\mathrm{I}$ su $y$ è ammesso.
3. Il termine $y$ non è sostituibile per $x$ in $\exists y \, R(x, y)$. In $\mathbb{N}$ con $R$ interpretato come $<$, l'ipotesi è vera e $\exists y \, (y < y)$ è falsa.
:::

::: answer chk:fnd-exists
1. Per $\exists x \, R(x, c)$: $\varphi = R(x, c)$ e $t = c$. Per $\exists x \, R(x, x)$: $\varphi = R(x, x)$ e $t = c$. In entrambi i casi, $\varphi[c/x] = R(c, c)$.
2. Usa ${\exists}\mathrm{E}$ con l'ipotesi $[\forall y \, R(x, y)]^1$. ${\forall}\mathrm{E}$ con il termine $x$ dà $R(x, x)$, e ${\exists}\mathrm{I}$ con $\varphi = R(x, x)$ e $t = x$ dà $\exists x \, R(x, x)$. In questa formula $x$ è legata, e la derivazione della seconda premessa non ha altre ipotesi aperte.
3. No. L'ipotesi che ${\exists}\mathrm{E}$ scarica è proprio $\varphi$, qui $P(x) \wedge Q(x)$, non $P(z) \wedge Q(z)$. Per usare $z$, deriva prima $\exists z \, (P(z) \wedge Q(z))$ per la @prop:fnd-renaming.
:::

::: answer chk:fnd-equality
1. ${=}\mathrm{I}$ dà $f(f(x)) = f(f(x))$. ${=}\mathrm{E}$ con $x = y$ e la formula $f(f(x)) = f(f(z))$, con il segnaposto $z$, dà $f(f(x)) = f(f(y))$. Per la seconda tesi, il punto 2 della @prop:fnd-equality-derived dà $t = v$, e il punto 1 dà $v = t$.
2. Con il segnaposto $z$: $R(x, z)$ dà $R(x, y)$, e $R(z, z)$ dà $R(y, y)$. La formula $R(z, x)$ dà invece $R(y, x)$.
3. ${=}\mathrm{I}$ dà $x = x$. ${\exists}\mathrm{I}$ con $\varphi = (x = y)$ e il termine $x$ per $y$ dà $\exists y \, (x = y)$, e ${\forall}\mathrm{I}$ su $x$ dà la tesi, senza ipotesi aperte.
:::

::: answer chk:fnd-practice
1. ${\forall}\mathrm{E}$ con il termine $x$ applicato due volte dà $R(x, x)$, e ${\forall}\mathrm{I}$ dà $\forall x \, R(x, x)$. Per la seconda tesi, ${\exists}\mathrm{E}$ con $[R(x, x)]^1$: ${\exists}\mathrm{I}$ con $\varphi = R(x, y)$ e il termine $x$ per $y$ dà $\exists y \, R(x, y)$, e ${\exists}\mathrm{I}$ con il termine $x$ dà $\exists x \, \exists y \, R(x, y)$.
2. $\mathrm{RAA}^1$ sta sopra ${\forall}\mathrm{I}$ e scarica $\neg \varphi$. Quindi $\neg \varphi$ non è aperta nella premessa di ${\forall}\mathrm{I}$, e l'unica ipotesi aperta lì è $\neg \exists x \, \neg \varphi$, in cui $x$ è legata.
3. Il nuovo assioma dà $y \cdot e = y$ con un passo di ${\forall}\mathrm{E}$, e il passo ${\wedge}\mathrm{E}$ scompare. Il resto è uguale.
:::

::: answer chk:fnd-soundness
1. L'ultimo passo: l'ipotesi induttiva dà $P(x)$ rispetto a $s(x \mid a)$ per il testimone $a$, e poiché $x$ è libera in $P(x)$, il lemma di coincidenza non trasporta questo a $s$. Con $P = \{0\}$ e $s(x) = 1$, l'ipotesi $\exists x \, P(x)$ vale e $P(x)$ non vale.
2. L'universo $\{0, 1\}$, $P = \{0\}$ e $s(x) = 1$.
3. Il lemma di sostituzione richiede termini sostituibili. Senza questa condizione, l'esempio della @sec:fnd-equality dà premesse vere e la conclusione falsa $\forall y \, P(y)$.
:::

::: answer chk:fnd-theories
1. ${\exists}\mathrm{E}$ su $\exists x \, \neg P(x)$ con $[\neg P(x)]^1$: ${\forall}\mathrm{E}$ dà $P(x)$, e ${\to}\mathrm{E}$ dà $\bot$. Poi ${\exists}\mathrm{E}^1$ conclude $\bot$, in cui $x$ non è libera.
2. È coerente, poiché ogni struttura con due elementi è un modello (@cor:fnd-consistent-if-model). Non deriva $\forall x \, \forall y \, (x = y)$, poiché quell'enunciato è falso nello stesso modello.
3. Se $T \vdash \sigma$, allora ${\to}\mathrm{E}$ con $\neg \sigma$ dà $T \cup \{\neg \sigma\} \vdash \bot$. Viceversa, il @thm:fnd-deduction per l'enunciato $\neg \sigma$ dà $T \vdash \neg \sigma \to \bot$, e RAA dà $T \vdash \sigma$.
:::

::: answer chk:fnd-checking
1. `(allI {∀y ∃x R(x, y)} (exE 1 {∃x R(x, y)} (hyp 0 {∃x ∀y R(x, y)}) (exI {∃x R(x, y)} (allE {R(x, y)} (hyp 1 {∀y R(x, y)})))))`
2. Alla radice, prima di visitare una foglia: `nd: exE su x viola la condizione sulla variabile propria: x è libera nella conclusione P(x)`.
3. Per $P(x)$ e $P(y)$, il termine $y$. Per $R(x, x)$ e $R(c, y)$, nessun termine: le due occorrenze di $x$ richiederebbero $c$ e $y$.
:::

## Esercizi

::: solution exr:fnd-derive-basic
1. Dall'ipotesi, ${\forall}\mathrm{E}$ con il termine $x$ e ${\wedge}\mathrm{E}$ danno $P(x)$, e ${\forall}\mathrm{I}$ dà $\forall x \, P(x)$; lo stesso per $Q$, e ${\wedge}\mathrm{I}$ le unisce. L'ipotesi aperta è un enunciato.
2. ${\wedge}\mathrm{E}$ e ${\forall}\mathrm{E}$ danno $P(x)$ e $Q(x)$, ${\wedge}\mathrm{I}$ dà $P(x) \wedge Q(x)$, e ${\forall}\mathrm{I}$ si applica, poiché l'ipotesi è un enunciato.
3. ${\vee}\mathrm{E}$ sull'ipotesi. Nel primo caso, ${\exists}\mathrm{E}$ con $[P(x)]^2$: ${\vee}\mathrm{I}$ dà $P(x) \vee Q(x)$, e ${\exists}\mathrm{I}$ con il termine $x$ dà $\exists x \, (P(x) \vee Q(x))$, in cui $x$ è legata. Il secondo caso è analogo.
4. Supponi $[\exists x \, P(x)]^1$ e usa ${\exists}\mathrm{E}$ con $[P(x)]^2$: ${\forall}\mathrm{E}$ dà $P(x) \to Q(c)$, e ${\to}\mathrm{E}$ dà $Q(c)$. La variabile $x$ non è libera in $Q(c)$ né nell'altra ipotesi aperta $\forall x \, (P(x) \to Q(c))$. Poi ${\to}\mathrm{I}^1$.
:::

::: solution exr:fnd-find-fault
1. Il termine $y$ non è sostituibile per $x$ in $\exists y \, R(x, y)$. Contromodello: $\mathbb{N}$ con $R$ interpretato come $<$.
2. Il primo ${\forall}\mathrm{I}$: $x = c$ è aperta e $x$ è libera. La conclusione è un enunciato; è falsa in $\{0, 1\}$ con $c = 0$, per $x = 0$.
3. Il passo ${\forall}\mathrm{I}$ nel primo caso: $P(x)$ è aperta lì. Contromodello: $\{0, 1\}$ con $P = \{0\}$ e $Q = \{1\}$.
:::

::: solution exr:fnd-exists-forall
${=}\mathrm{I}$ dà $x = x$, e ${\exists}\mathrm{I}$ con il termine $x$ dà $\exists x \, (x = x)$. Per la seconda tesi, ${\forall}\mathrm{E}$ con il termine $z$ applicato due volte dà $R(z, z)$. ${\exists}\mathrm{I}$ con $\varphi = R(y, z)$ e il termine $z$ per $y$ dà $\exists y \, R(y, z)$, e ${\exists}\mathrm{I}$ con $\varphi = \exists y \, R(y, x)$ e il termine $z$ per $x$ dà la tesi. Qui $y$ non può essere il primo termine, poiché non è sostituibile per $x$ in $\forall y \, R(x, y)$. In entrambe le tesi il passo ${\exists}\mathrm{I}$ usa una variabile come elemento. In un universo vuoto, ogni enunciato $\exists$ è falso e ogni enunciato $\forall$ è vero.
:::

::: solution exr:fnd-equality-basic
1. ${\forall}\mathrm{E}$ con i termini $f(c)$ e $c$ dà $f(f(c)) = f(c)$ e $f(c) = c$. ${=}\mathrm{E}$ con $f(c) = c$ e $\varphi = (f(f(c)) = x)$ dà $f(f(c)) = c$.
2. ${\forall}\mathrm{E}$ con il termine $c$ e ${\to}\mathrm{E}$ con $P(c)$ danno $c = e$. Non serve alcun passo di ${=}\mathrm{E}$.
3. Supponi $[x = y]^1$; il punto 1 della @prop:fnd-equality-derived dà $y = x$, con $\varphi = (z = x)$. Poi ${\to}\mathrm{I}^1$ e ${\forall}\mathrm{I}$ su $y$ e su $x$, senza ipotesi aperte.
:::

::: solution exr:fnd-negation-laws
Punto 2: supponi $[\forall x \, \varphi]^1$, e usa ${\exists}\mathrm{E}$ su $\exists x \, \neg \varphi$ con $[\neg \varphi]^2$; ${\forall}\mathrm{E}$ dà $\varphi$, e ${\to}\mathrm{E}$ dà $\bot$. Poi ${\to}\mathrm{I}^1$. Punto 4: supponi $[\exists x \, \varphi]^1$, usa ${\exists}\mathrm{E}$ con $[\varphi]^2$; ${\forall}\mathrm{E}$ dà $\neg \varphi$, ${\to}\mathrm{E}$ dà $\bot$, poi ${\to}\mathrm{I}^1$. In entrambi i casi, $\bot$ non ha variabili libere e l'altra ipotesi aperta è una formula con $x$ legata. $\forall x \, \varphi \vdash \neg \exists x \, \neg \varphi$ è il punto 2 con le ipotesi scambiate. Per l'ultima tesi, RAA su $[\neg \varphi]^1$ dà $\varphi$ da $\neg \exists x \, \neg \varphi$ come nel punto 1 della @prop:fnd-quantifier-negation, e segue ${\forall}\mathrm{I}$.
:::

::: solution exr:fnd-exists-monotone
Supponi $[\forall x \, (\varphi \to \psi)]^1$ e $[\forall x \, \varphi]^2$; ${\forall}\mathrm{E}$ applicato due volte e ${\to}\mathrm{E}$ danno $\psi$, ${\forall}\mathrm{I}$ dà $\forall x \, \psi$, poiché $x$ è legata in entrambe le ipotesi; poi ${\to}\mathrm{I}^2$ e ${\to}\mathrm{I}^1$. Per la seconda tesi, supponi $[\forall x \, (\varphi \to \psi)]^1$ e $[\exists x \, \varphi]^2$, e usa ${\exists}\mathrm{E}$ con $[\varphi]^3$: ${\forall}\mathrm{E}$, ${\to}\mathrm{E}$ e ${\exists}\mathrm{I}$ danno $\exists x \, \psi$, e $x$ è legata sia in questa sia nell'ipotesi 1. Contromodello: $\{0, 1\}$ con $P = \{0, 1\}$ e $Q = \{0\}$. Allora $\exists x \, Q(x)$ è vera, quindi la premessa vale, e $P(1) \to Q(1)$ non vale.
:::

::: solution exr:fnd-equality-rules
1. Con l'ipotesi $[\varphi[t/x]]^1$, ${=}\mathrm{E}$ dà $\varphi[u/x]$, e ${\to}\mathrm{I}^1$. Per il viceversa, il punto 1 della @prop:fnd-equality-derived dà $u = t$, e ${=}\mathrm{E}$ funziona allo stesso modo. Poi ${\wedge}\mathrm{I}$.
2. ${\exists}\mathrm{E}$ con $[\forall y \, (y = x)]^1$. ${\forall}\mathrm{E}$ con i termini $u$ e $v$ dà $u = x$ e $v = x$, e la @prop:fnd-equality-derived dà $u = v$. ${\forall}\mathrm{I}$ su $v$ e $u$ è ammesso, poiché nessuna delle due è libera nell'ipotesi, e dà $\forall u \, \forall v \, (u = v)$, in cui $x$ non è libera. Dopo ${\exists}\mathrm{E}^1$, la rinomina (@prop:fnd-renaming, applicata due volte) dà $\forall x \, \forall y \, (x = y)$. ${\forall}\mathrm{I}$ su $x$ dentro ${\exists}\mathrm{E}$ violerebbe la condizione.
3. ${\forall}\mathrm{E}$ con i termini $c$ ed $e$ dà $f(c) = f(e) \to c = e$, e ${\to}\mathrm{E}$.
:::

::: solution exr:fnd-countermodel
1. $\mathbb{N}$ con $R(x, y)$ interpretato come $x > y$: ogni $y$ soddisfa $y + 1 > y$, e nessun $x$ soddisfa $x > x$.
2. $\{0, 1\}$ con $P = \{0\}$ e $Q = \{1\}$.
3. $\{0, 1\}$ con $P = \{0\}$.
4. $\mathbb{N}$ con $f(0) = 0$ e $f(n) = n - 1$ per $n \geq 1$: ogni $x$ è $f(x + 1)$, e $f(0) = f(1)$ con $0 \neq 1$. Su un universo finito ogni funzione suriettiva sull'universo è iniettiva, quindi il contromodello deve essere infinito.
:::

::: solution exr:fnd-inverse-unique
Supponi $[y \cdot x = e \wedge x \cdot z = e]^1$. G2 e ${\forall}\mathrm{E}$ danno $y \cdot e = y$ ed $e \cdot z = z$, e G1 dà $(y \cdot x) \cdot z = y \cdot (x \cdot z)$. Con il segnaposto $w$, i passi di ${=}\mathrm{E}$ sono: $x \cdot z = e$ in $(y \cdot x) \cdot z = y \cdot w$, che dà $(y \cdot x) \cdot z = y \cdot e$; $y \cdot x = e$ in $w \cdot z = y \cdot e$, che dà $e \cdot z = y \cdot e$; $y \cdot e = y$ in $e \cdot z = w$, che dà $e \cdot z = y$; e $e \cdot z = z$ in $w = y$, che dà $z = y$. La simmetria dà $y = z$. Poi ${\to}\mathrm{I}^1$ e ${\forall}\mathrm{I}$ tre volte; le ipotesi aperte G1 e G2 sono enunciati. G3 non è usata.
:::

::: solution exr:fnd-prenex-derive
1. Da sinistra a destra: ${\wedge}\mathrm{E}$, ${\forall}\mathrm{E}$, ${\wedge}\mathrm{I}$ e ${\forall}\mathrm{I}$, che è ammesso perché l'ipotesi non ha $x$ libera. Da destra a sinistra: ${\forall}\mathrm{E}$ e ${\wedge}\mathrm{E}$ danno $\varphi$ e $\psi$, poi ${\forall}\mathrm{I}$ su $\varphi$. Nessun RAA.
2. Da sinistra a destra: supponi $[\varphi]^1$, ${\exists}\mathrm{I}$ e ${\to}\mathrm{E}$ danno $\psi$, ${\to}\mathrm{I}^1$, e ${\forall}\mathrm{I}$, poiché $x$ non è libera in $\exists x \, \varphi \to \psi$. Da destra a sinistra è il punto 4 dell'@exr:fnd-derive-basic in forma generale. Nessun RAA.
3. Da sinistra a destra serve RAA. Usa il terzo escluso per $\psi$. Se $\psi$, allora $\exists x \, \varphi$, e ${\exists}\mathrm{E}$ con $[\varphi]$ dà $\psi \to \varphi$ per ${\to}\mathrm{I}$ senza scaricare nulla, poi ${\exists}\mathrm{I}$. Se $\neg \psi$, allora $[\psi]$ dà $\bot$ e $\varphi$, quindi $\psi \to \varphi$ e ${\exists}\mathrm{I}$ con il termine $x$, il che usa l'universo non vuoto. Da destra a sinistra: ${\exists}\mathrm{E}$ con $[\psi \to \varphi]$, poi con $[\psi]$, ${\to}\mathrm{E}$ e ${\exists}\mathrm{I}$. Nessun RAA.

Questi sono i passi del @lem:fol-prenex-rules come derivazioni.
:::

::: solution exr:fnd-compute
Il punto 3 è `(allI {∀x ¬P(x)} (impI 1 {¬P(x)} (impE {⊥} (hyp 0 {¬∃x P(x)}) (exI {∃x P(x)} (hyp 1 {P(x)})))))`; le altre due sono nel file di test del pacchetto. La funzione $q$ è una ricorsione: $q(D)$ è il massimo $q$ delle premesse, più $1$ a un passo di `allI` o `exE`. I valori sono $1$, $2$ e $1$. Per una condizione violata, elimina il passo `impI` del punto 3: in `(allI {∀x ⊥} (impE {⊥} (hyp 0 {¬∃x P(x)}) (exI {∃x P(x)} (hyp 1 {P(x)}))))` la foglia $P(x)$ è aperta, e il verificatore riporta `nd: allI on x breaks the eigenvariable condition: x is free in the open assumption P(x)`.
:::

::: solution exr:fnd-soundness-rules
1. Corretta. Se $\mathfrak{A} \models \forall x \, \varphi [s]$ e $a \in A$, allora $\mathfrak{A} \models \varphi [s(x \mid a)]$, e per il @thm:fol-substitution con il termine $y$ e l'assegnazione $s(y \mid a)$, che coincide con $s(x \mid a)$ sulle variabili libere di $\varphi$, si ottiene $\mathfrak{A} \models \varphi[y/x] [s(y \mid a)]$.
2. Corretta. La dimostrazione del caso ${\exists}\mathrm{E}$ funziona con il testimone $a$ e l'assegnazione $s(y \mid a)$, e il @thm:fol-substitution trasforma $\varphi [s(x \mid a)]$ in $\varphi[y/x] [s(y \mid a)]$, poiché $y$ non è libera in $\exists x \, \varphi$.
3. Non corretta: lo mostra l'@ex:fnd-exists-faulty.
:::

::: solution exr:fnd-deduction-free
1. $\{P(x)\}^{\forall} = \{\forall x \, P(x)\}$, che deriva $\forall x \, P(x)$. La chiusura dell'insieme vuoto è l'insieme vuoto, e $P(x) \to \forall x \, P(x)$ non vale in $\{0, 1\}$ con $P = \{0\}$ e $s(x) = 0$, quindi non ha derivazione.
2. La chiusura di un enunciato è l'enunciato stesso, quindi $(\Gamma \cup \{\sigma\})^{\forall} = \Gamma^{\forall} \cup \{\sigma\}$, e il @thm:fnd-deduction si applica.
3. Una struttura che soddisfa $\gamma$ per tutte le assegnazioni soddisfa la sua chiusura. Quindi è un modello di $\Gamma^{\forall}$, e il @thm:fnd-soundness dà $\varphi$ rispetto a ogni assegnazione.
:::

::: solution exr:fnd-renaming
1. ${\forall}\mathrm{E}$ con il termine $y$, che è sostituibile poiché $y$ non compare in $\varphi$, dà $\varphi[y/x]$, e ${\forall}\mathrm{I}$ su $y$ dà $\forall y \, \varphi[y/x]$; $y$ non è libera in $\forall x \, \varphi$. Viceversa: ${\forall}\mathrm{E}$ con il termine $x$ dà $\varphi[y/x][x/y] = \varphi$, e ${\forall}\mathrm{I}$ su $x$. Per $\exists$, ${\exists}\mathrm{E}$ su $x$ con $[\varphi]$ e ${\exists}\mathrm{I}$ con il termine $x$; viceversa, ${\exists}\mathrm{E}$ su $y$ con $[\varphi[y/x]]$ e ${\exists}\mathrm{I}$ con il termine $y$.
2. Da $\vdash \varphi \to \psi$ e dall'ipotesi $\forall x \, \varphi$, ${\forall}\mathrm{E}$, ${\to}\mathrm{E}$ e ${\forall}\mathrm{I}$ danno $\forall x \, \psi$. Per $\exists$, usa ${\exists}\mathrm{E}$ e ${\exists}\mathrm{I}$. La derivazione di $\varphi \to \psi$ non ha ipotesi aperte, quindi nessuna condizione non vale.
3. Per induzione su $\varphi$: i casi dei connettivi usano la sostituzione proposizionale, e i casi dei quantificatori usano i punti 1 e 2.
:::

::: solution exr:fnd-drinker-intuitionistic
In $w_0$ l'unico elemento è $a$, quindi $w_0$ forza la formula del bevitore solo se forza $D(a) \to \forall y \, D(y)$. Forza $D(a)$, ma non $\forall y \, D(y)$, poiché $b$ è nel dominio di $w_1$ e $D(b)$ non è un fatto lì. Quindi $w_0$ non forza la formula, e per il teorema di correttezza per i modelli di Kripke non esiste una derivazione intuizionistica. La doppia negazione è forzata in $w_0$: $w_1$ forza $D(b) \to \forall y \, D(y)$, poiché nessun mondo sopra $w_1$ forza $D(b)$. Quindi ogni mondo sopra $w_0$ ha un mondo sopra di esso che forza la formula del bevitore, e nessun mondo forza la sua negazione.
:::

::: solution exr:fnd-hilbert
1. Da H1 a H3 come nel Capitolo 3. Q1 per ${\forall}\mathrm{E}$ e ${\to}\mathrm{I}$. Q2: supponi $\forall x \, (\psi \to \varphi)$ e $\psi$; ${\forall}\mathrm{E}$ e ${\to}\mathrm{E}$ danno $\varphi$, e ${\forall}\mathrm{I}$ è ammesso poiché $x$ non è libera in nessuna delle due ipotesi. E1 per ${=}\mathrm{I}$, E2 per ${=}\mathrm{E}$ con $\varphi$ e il segnaposto $z$.
2. Per induzione sulla derivazione di Hilbert, con ${\to}\mathrm{E}$ per il modus ponens e ${\forall}\mathrm{I}$ per la generalizzazione, che non ha ipotesi aperte che la blocchino.
3. La generalizzazione dà $\forall x \, P(x)$ da $P(x)$. In deduzione naturale, il @cor:fnd-countermodel con $P = \{0\}$ in $\{0, 1\}$ e $s(x) = 0$.
4. Per induzione sulla derivazione, come nel @thm:pnd-deduction. A un passo di generalizzazione da $\varphi$ a $\forall x \, \varphi$, l'ipotesi induttiva dà $\sigma \to \varphi$, la generalizzazione dà $\forall x \, (\sigma \to \varphi)$, e Q2, che si applica perché $x$ non è libera in $\sigma$, dà $\sigma \to \forall x \, \varphi$.
:::

::: solution exr:fnd-gentzen
1. Un passo della variante da $\varphi$ a $\forall x \, \varphi[x/a]$ diventa ${\forall}\mathrm{I}$ su $a$, che dà $\forall a \, \varphi$, seguito dalla rinomina della @prop:fnd-renaming; la condizione su $a$ è la stessa. Un passo di ${\exists}\mathrm{E}$ della variante diventa una rinomina di $\exists x \, \varphi[x/a]$ in $\exists a \, \varphi$ e il nostro ${\exists}\mathrm{E}$ su $a$.
2. Rinomina ogni variabile legata con una della lista $x, y, \dots$ che non compare altrove, e ogni variabile libera con una della lista $a, b, \dots$. Poi aggiungi i passi di rinomina dove una regola per i quantificatori li richiede. Le condizioni delle nostre regole danno quelle della variante, poiché la rinomina preserva la proprietà di essere «libera in un'ipotesi aperta».
3. Nella derivazione dello scambio le formule sono $\exists x \, \forall y \, \varphi$, $\forall y \, \varphi$, $\varphi$, $\exists x \, \varphi$ e $\forall y \, \exists x \, \varphi$, ciascuna una sottoformula dell'ipotesi o della conclusione. La derivazione del bevitore contiene $\forall y \, D(y) \vee \neg \forall y \, D(y)$ e $\neg \exists y \, \neg D(y)$, che non sono istanze di sottoformule di $\exists x \, (D(x) \to \forall y \, D(y))$.
:::

::: solution exr:fnd-vandalen
Induzione su $\varphi$, per ogni $t$ e $u$ insieme. Il caso atomico è la regola. Per $\varphi = \neg \chi$, da $t = u$ e $\neg \chi[t/x]$, supponi $\chi[u/x]$, ottieni $\chi[t/x]$ per l'ipotesi induttiva con $u = t$ (per simmetria, che usa ${=}\mathrm{E}_{\mathrm{at}}$ come nella @prop:fnd-equality-derived), e $\bot$. Gli altri connettivi sono analoghi. Per $\varphi = \forall y \, \chi$ con $y$ non in $t$ né in $u$, il che la rinomina consente, ${\forall}\mathrm{E}$ con il termine $y$ dà $\chi[t/x]$ e l'ipotesi induttiva dà $\chi[u/x]$. Poi ${\forall}\mathrm{I}$ su $y$ è ammesso, poiché $y$ non è libera in $t = u$ né in $\forall y \, \chi[t/x]$. Il caso $\exists$ usa ${\exists}\mathrm{E}$ su $y$ e ${\exists}\mathrm{I}$.
:::
