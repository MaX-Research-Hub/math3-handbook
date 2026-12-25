---
title: Soluzioni
source: content/F1-proofs/05-functions/solutions.md
source_hash: "0c40b192"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fun-rules
1. Sì: i valori $1, 0, 1$ appartengono a $\{0, 1\}$. No: il valore in 2 è $3$, che non appartiene al codominio $\{0, 1, 2\}$.
2. Solo $\{(1, a), (2, a)\}$. Il secondo insieme ha due coppie che iniziano con 1 e nessuna che inizia con 2. Il terzo non ha alcuna coppia che inizia con 2.
3. $(-\infty, 3]$. Ogni valore $3 - x^2$ è al più 3. Viceversa, per $y \leq 3$ il numero $x = \sqrt{3 - y}$ dà $h(x) = y$.
:::

::: answer chk:fun-images
1. $f(\{1, 2\}) = \{a, b\}$, $f^{-1}(\{a\}) = \{1, 3, 4\}$, $f^{-1}(\{c\}) = \varnothing$ e $f^{-1}(\{b, c\}) = \{2\}$.
2. $g([0, 1]) = [1, 3]$. Inoltre $0 \leq 2x + 1 \leq 1$ vale esattamente quando $-\tfrac12 \leq x \leq 0$, quindi $g^{-1}([0, 1]) = [-\tfrac12, 0]$.
3. Per definizione $f^{-1}(B) \subseteq A$. Viceversa, per $a \in A$ il valore $f(a)$ appartiene a $B$, quindi $a \in f^{-1}(B)$.
:::

::: answer chk:fun-composition
1. $(g \circ f)(2) = g(r) = x$ e $(g \circ f)(3) = g(r) = x$. L'elemento 1 viene mandato in $y$, poiché $g(f(1)) = g(p) = y$.
2. $(g \circ f)(x) = 2x + 6$, $(f \circ g)(x) = 2x + 3$ e $(f \circ f)(x) = x + 6$.
3. Per esempio $f(x) = x + 1$ e $g(x) = x + 2$: entrambe le composizioni danno $x + 3$. Un'altra risposta è $f(x) = 2x$ e $g(x) = 3x$.
:::

::: answer chk:fun-inj-surj
1. Entrambe. Se $x^3 = x'^3$, allora $x$ e $x'$ sono entrambi la radice cubica reale dello stesso numero, quindi $x = x'$. Per $y \in \mathbb{R}$, la radice cubica $x = \sqrt[3]{y}$ dà $x^3 = y$.
2. Iniettiva, poiché $n + 1 = n' + 1$ dà $n = n'$. Non suriettiva, poiché $n + 1 \geq 1$, quindi $0$ non è un valore assunto.
3. Nessuna iniettiva, poiché due dei tre elementi devono condividere un valore. Una suriettiva è $1 \mapsto a$, $2 \mapsto b$, $3 \mapsto b$.
:::

::: answer chk:fun-inverses
1. Risolvendo $y = 5 - 2x$ si ottiene $f^{-1}(y) = \tfrac{5 - y}{2}$. Verifica: $f^{-1}(f(x)) = \tfrac{5 - (5 - 2x)}{2} = x$ e $f(f^{-1}(y)) = 5 - (5 - y) = y$.
2. Un'inversa sinistra $g$ deve avere $g(c) = 1$ e $g(a) = 2$, e $g(b)$ può essere 1 oppure 2. Questo dà due inverse sinistre. Un'inversa destra renderebbe $f$ suriettiva per la @prop:left-inverse-injective, ma $b$ non è un valore di $f$.
3. $(f^{-1} \circ f)(7) = 7$. Inoltre $f^{-1}(f^{-1}(f(f(7)))) = f^{-1}(f(7)) = 7$.
:::

::: answer chk:fun-sequences
1. $0, 0, 2, 6, 12$. Non iniettiva, poiché $c_0 = c_1 = 0$.
2. $3^2 = 9$ funzioni, di cui $3 \cdot 2 = 6$ sono iniettive. Nessuna è suriettiva, poiché due valori non possono coprire tre elementi.
3. $\{2, 3\}$.
:::

::: answer chk:fun-lean
1. Il tipo è `ℕ → ℕ`, e il comando stampa `5`.
2. `Function.Injective (fun n : ℕ => n + 1)`.
3. L'obiettivo `f a = f b`.
:::

## Esercizi

::: solution exr:fun-which-functions
1. No. In $x = 0$ il valore è $-1 \notin \mathbb{N}$.
2. Sì. Ogni intero ha un unico valore assoluto, che appartiene a $\mathbb{N}$.
3. No. La regola non assegna alcun valore in $x = 2$ e in $x = -2$.
4. No. Una persona senza fratelli non riceve alcun valore, e una persona con due fratelli ne riceve due.
5. Sì. Ogni sottoinsieme non vuoto di $\{1, 2, 3\}$ ha esattamente un elemento minimo.
6. No. L'elemento 4 non è la prima componente di alcuna coppia. L'insieme è il grafico di una funzione da $\{1, 2, 3\}$ a $\{a, b\}$.
:::

::: solution exr:fun-image-preimage-compute
1. $f(\{1, 3\}) = \{q\}$, $f(\{1, 2, 3\}) = \{q, s\}$, e l'immagine è $\{p, q, s\}$. $f^{-1}(\{q\}) = \{1, 3\}$, $f^{-1}(\{r\}) = \varnothing$ e $f^{-1}(\{p, s\}) = \{2, 4, 5\}$.
2. Scrivi $g(x) = (x - 1)^2 - 1$. Su $[0, 3]$ il valore minimo è $g(1) = -1$ e quello massimo è $g(3) = 3$, quindi $g([0, 3]) = [-1, 3]$. L'equazione $x^2 - 2x - 3 = (x - 3)(x + 1) = 0$ dà $g^{-1}(\{3\}) = \{-1, 3\}$. La condizione $-1 \leq (x - 1)^2 - 1 \leq 0$ significa $(x - 1)^2 \leq 1$, quindi $g^{-1}([-1, 0]) = [0, 2]$. Infine $g(x) \geq -1$ per ogni $x$, quindi $g^{-1}((-\infty, -2)) = \varnothing$.
3. $h(\{-2, -1, 0, 1, 2\}) = \{0, 1, 4\}$. I quadrati in $\{0, 1, 2, 3, 4\}$ sono $0$, $1$ e $4$, quindi $h^{-1}(\{0, 1, 2, 3, 4\}) = \{-2, -1, 0, 1, 2\}$.
:::

::: solution exr:fun-compose-compute
1. $(g \circ f)(x) = 3x^2 + 1$, $(f \circ g)(x) = (3x - 2)^2 + 1 = 9x^2 - 12x + 5$, $(f \circ f)(x) = (x^2 + 1)^2 + 1 = x^4 + 2x^2 + 2$ e $(g \circ g)(x) = 9x - 8$. In $x = 2$ i valori sono $13$, $17$, $26$ e $10$.
2. $u \circ u$ manda $1 \mapsto 3$, $2 \mapsto 1$, $3 \mapsto 2$. Allora $u \circ u \circ u$ riporta ogni elemento a sé stesso, quindi è $\operatorname{id}_{\{1, 2, 3\}}$.
3. Sia $a(x) = x - 1$ su $\mathbb{R}$, $b(y) = y^2 + 4$ da $\mathbb{R}$ a $(0, \infty)$ e $c(z) = \tfrac1z$ da $(0, \infty)$ a $\mathbb{R}$. Allora $F = c \circ b \circ a$.
:::

::: solution exr:fun-decide-injective
1. Biiezione. Se $5 - 4x = 5 - 4x'$, allora $x = x'$. Per $y \in \mathbb{R}$, il numero $x = \tfrac{5 - y}{4}$ dà $f(x) = y$.
2. Biiezione. Se $n + 7 = n' + 7$, allora $n = n'$, e $g(m - 7) = m$ per ogni $m \in \mathbb{Z}$.
3. Iniettiva, poiché $3n = 3n'$ dà $n = n'$. Non suriettiva: $3n = 1$ non ha soluzione in $\mathbb{N}$.
4. Nessuna delle due. $k(0) = k(-4) = 0$. Poiché $k(x) = (x + 2)^2 - 4 \geq -4$, il numero $-5$ non è un valore assunto.
5. Suriettiva, poiché $m(y) = y$ per $y \in [0, 1)$. Non iniettiva, poiché $m(0) = m(1) = 0$.
6. Suriettiva, poiché $s(n, 0) = n$. Non iniettiva, poiché $s(0, 1) = s(1, 0) = 1$.
:::

::: solution exr:fun-count-maps
1. Le otto liste $aaa$, $aab$, $aba$, $abb$, $baa$, $bab$, $bba$ e $bbb$, come prevede la @prop:fun-count-functions: $2^3 = 8$.
2. Tutte tranne $aaa$ e $bbb$, quindi sei sono suriettive. Nessuna è iniettiva, poiché tre elementi non possono avere tre valori distinti in un insieme di due elementi.
3. $3^2 = 9$ funzioni, e $3 \cdot 2 = 6$ di queste sono iniettive.
4. $4 \cdot 3 \cdot 2 \cdot 1 = 24$. Ogni iniezione di un insieme di quattro elementi in sé stesso è una biiezione.
:::

::: solution exr:fun-image-intersection
1. Per $b \in B$: $b \in f(S \cup S')$ significa $b = f(s)$ per un certo $s$ in $S$ o in $S'$. Questo significa che $b = f(s)$ per un certo $s \in S$, oppure $b = f(s)$ per un certo $s \in S'$, cioè $b \in f(S) \cup f(S')$.
2. Sia $b \in f(S \cap S')$, quindi $b = f(s)$ con $s \in S$ e $s \in S'$. Allora $b \in f(S)$ e $b \in f(S')$.
3. Sia $f$ iniettiva e sia $b \in f(S) \cap f(S')$. Allora $b = f(s) = f(s')$ con $s \in S$ e $s' \in S'$. L'iniettività dà $s = s'$, quindi $s \in S \cap S'$ e $b \in f(S \cap S')$. Con il punto 2, i due insiemi sono uguali. Viceversa, supponi che l'uguaglianza valga per tutti i sottoinsiemi e sia $f(a) = f(a')$. Prendi $S = \{a\}$ e $S' = \{a'\}$. Allora $f(S) \cap f(S') = \{f(a)\}$ non è vuoto, quindi $f(S \cap S')$ non è vuoto, quindi $S \cap S' \neq \varnothing$. Quindi $a = a'$.
:::

::: solution exr:fun-preimage-operations
Per $a \in A$: $a \in f^{-1}(\bigcup_{i} T_i)$ significa $f(a) \in T_i$ per un certo $i$, il che significa $a \in f^{-1}(T_i)$ per un certo $i$, cioè $a \in \bigcup_{i} f^{-1}(T_i)$. Per l'intersezione si procede allo stesso modo sostituendo «per un certo $i$» con «per ogni $i$». Per la differenza, $a \in f^{-1}(T \setminus U)$ significa $f(a) \in T$ e $f(a) \notin U$, il che significa $a \in f^{-1}(T)$ e $a \notin f^{-1}(U)$. Per l'esempio, sia $f(x) = x^2$ su $\mathbb{R}$, $S = \{-1, 1\}$ e $S' = \{1\}$. Allora $f(S \setminus S') = f(\{-1\}) = \{1\}$, ma $f(S) \setminus f(S') = \{1\} \setminus \{1\} = \varnothing$.
:::

::: solution exr:fun-prove-bijective
1. Se $\tfrac{x + 1}{x - 1} = 1$, allora $x + 1 = x - 1$, quindi $1 = -1$, il che è falso. Quindi $f(x) \in A$ per ogni $x \in A$.
2. Moltiplica il numeratore e il denominatore per $x - 1$:
$$ f(f(x)) = \frac{\frac{x + 1}{x - 1} + 1}{\frac{x + 1}{x - 1} - 1} = \frac{(x + 1) + (x - 1)}{(x + 1) - (x - 1)} = \frac{2x}{2} = x . $$
3. Il punto 2 dice che $f \circ f = \operatorname{id}_A$. Quindi $f$ è inversa di sé stessa, e $f$ è una biiezione per il @thm:bijective-iff-inverse, con $f^{-1} = f$.
:::

::: solution exr:fun-image-preimage-equal
1. Sia $f$ suriettiva e $T \subseteq B$. Per la @prop:fun-image-preimage, $f(f^{-1}(T)) \subseteq T$. Viceversa, sia $b \in T$. Allora $b = f(a)$ per un certo $a \in A$, e $f(a) \in T$ dà $a \in f^{-1}(T)$, quindi $b \in f(f^{-1}(T))$. Se l'uguaglianza vale per ogni $T$, prendi $T = B$: allora $B = f(f^{-1}(B)) = f(A)$, quindi $f$ è suriettiva.
2. Sia $f$ iniettiva e $S \subseteq A$. Per la @prop:fun-image-preimage, $S \subseteq f^{-1}(f(S))$. Viceversa, sia $a \in f^{-1}(f(S))$. Allora $f(a) \in f(S)$, quindi $f(a) = f(s)$ per un certo $s \in S$, e l'iniettività dà $a = s \in S$. Se l'uguaglianza vale per ogni $S$, sia $f(a) = f(a')$ e prendi $S = \{a\}$. Allora $a' \in f^{-1}(f(\{a\})) = \{a\}$, quindi $a' = a$.
:::

::: solution exr:fun-lean-surjective-comp
```lean
example {α β γ : Type} (f : α → β) (g : β → γ)
    (hf : Function.Surjective f) (hg : Function.Surjective g) :
    Function.Surjective (g ∘ f) := by
  intro c
  obtain ⟨b, hb⟩ := hg c
  obtain ⟨a, ha⟩ := hf b
  exact ⟨a, by rw [Function.comp_apply, ha, hb]⟩
```

Il secondo `obtain` fornisce $a$ con $f(a) = b$. L'ultima riga offre $a$ e dimostra $(g \circ f)(a) = c$: riscrive $(g \circ f)(a)$ come $g(f(a))$, poi $f(a)$ come $b$, poi $g(b)$ come $c$. Questi sono i passi della dimostrazione della @prop:comp-surjective. La versione in Mathlib è `hg.comp hf`, con il lemma `Function.Surjective.comp`.
:::

::: hint exr:fun-right-inverse-choice
1. Ogni insieme $f^{-1}(\{b\})$ è non vuoto perché $f$ è suriettiva. Una funzione di scelta sceglie $h(b) \in f^{-1}(\{b\})$, il che significa $f(h(b)) = b$.
2. Se $h$ è un'inversa destra di $f$, allora $f$ è un'inversa sinistra di $h$. Usa la @prop:left-inverse-injective.
3. $h(a)$ è 1 oppure 2, e $h(b)$ è 3 oppure 4: quattro inverse destre.
4. Prendi $h(y) = \sqrt{y}$. Una formula rende tutte le scelte in una volta sola.
:::

::: hint exr:fun-comp-injective-converse
1. Se $f(a) = f(a')$, applica $g$ a entrambi i membri.
2. Ogni $c \in C$ è $g(f(a))$ per un certo $a$, quindi è un valore assunto da $g$.
3. Sia $A = C = \{1\}$, $B = \{1, 2\}$, $f(1) = 1$ e $g(1) = g(2) = 1$.
4. Sia $g(b) = g(b')$, e scrivi $b = f(a)$ e $b' = f(a')$, poiché $f$ è suriettiva. Allora $(g \circ f)(a) = (g \circ f)(a')$.
:::

::: hint exr:fun-cancel
1. Un verso usa la @prop:fun-equal-functions: confronta $u(x)$ e $v(x)$ per ogni $x$. Per l'altro verso, prendi un insieme $X = \{0\}$ con un solo elemento, e poni $u(0) = a$ e $v(0) = a'$ per due elementi con $f(a) = f(a')$.
2. Per il verso difficile prendi $Y = \{0, 1\}$. Poni $u(b) = 1$ per $b$ nell'immagine $f(A)$ e $u(b) = 0$ altrimenti, e poni $v(b) = 1$ per ogni $b$. Allora $u \circ f = v \circ f$.
:::

::: hint exr:fun-finite-inj-surj
1. Se $f$ è iniettiva, allora $f(A)$ è un sottoinsieme di $A$ con tanti elementi quanti ne ha $A$. Se $f$ non è iniettiva, allora due elementi condividono un valore, e $f(A)$ ha meno elementi di $A$.
2. Prova con $n \mapsto n + 1$ e $n \mapsto \lfloor n/2 \rfloor$.
3. Per il punto 1 la funzione $f$ è una biiezione, e lo sono anche le sue composizioni. Le biiezioni di $A$ sono in numero finito, quindi due composizioni $f^{i}$ e $f^{j}$ con $i < j$ sono uguali. Componi entrambi i membri $i$ volte con $f^{-1}$.
:::

::: hint exr:fun-lean-left-inverse
Dopo `intro a b hab`, la riga `rw [← h a, ← h b, hab]` trasforma l'obiettivo $a = b$ in $g(f(a)) = g(f(b))$ e poi in $g(f(b)) = g(f(b))$, che Lean chiude. La dimostrazione in una riga è `h.injective`, con il lemma `Function.LeftInverse.injective`.
:::

::: hint exr:fun-imo-1987
1. $f(f(f(n)))$ è sia $f(n + 1987)$ sia $f(n) + 1987$.
2. Per il punto 1, $f(n + 1987k) = f(n) + 1987k$ per ogni $k \in \mathbb{N}$.
3. $r(r(k))$ è il resto di $f(f(k)) = k + 1987$, che è $k$. Gli elementi $k$ con $r(k) \neq k$ vengono a coppie $\{k, r(k)\}$, quindi sono in numero pari. Poiché 1987 è dispari, almeno un $k$ soddisfa $r(k) = k$.
4. Allora $f(k) = k + 1987t$ per un certo $t \in \mathbb{N}$, poiché $f(k) \geq 0$ e $k < 1987$. Calcola $f(f(k))$ con il punto 2 e confronta con $k + 1987$: ottieni $2t = 1$.
5. Esattamente gli $m$ pari. Per $m = 2j$ prendi $f(n) = n + j$. Per $m$ dispari la stessa dimostrazione funziona.
:::
