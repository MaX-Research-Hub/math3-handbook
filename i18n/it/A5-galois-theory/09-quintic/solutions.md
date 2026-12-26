---
title: Soluzioni
source: content/A5-galois-theory/09-quintic/solutions.md
source_hash: "42bbe158"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:quin-general
1. $t_1^2 + t_2^2 + t_3^2 = (t_1 + t_2 + t_3)^2 - 2(t_1t_2 + t_1t_3 + t_2t_3) = e_1^2 - 2e_2$.
2. Una trasposizione cambia il segno di $\delta$, mentre un 3-ciclo lo conserva, quindi il sottogruppo è $A_3$ quando $K$ non ha caratteristica 2. Per il teorema fondamentale, $E(\delta)$ è il campo fisso di $A_3$, di grado $[S_3 : A_3] = 2$ su $E$.
3. Il teorema fondamentale parte da un'estensione di Galois, mentre all'inizio non sappiamo né che $F/E$ è di Galois né quale sia il suo gruppo. Il teorema di Artin parte da un gruppo finito di automorfismi, qui $S_n$, e produce l'estensione di Galois $F/F^{S_n}$ con quel gruppo.
:::

::: answer chk:quin-abel-ruffini
1. Sì. Il suo gruppo $S_4$ è risolubile, quindi è risolubile per radicali per il criterio di Galois (@thm:kumm-criterion), e il metodo di Ferrari (@thm:kumm-quartic) dà la formula.
2. Il polinomio di quinto grado $x^5 - 2$, con il gruppo $F_{20}$ di ordine 20 (@prop:kumm-x5-minus-2).
3. Il campo fisso di $A_5$ è $E(\sqrt\Delta)$, dove $\sqrt\Delta = \delta = \prod_{i < j}(t_i - t_j)$. È radicale su $E$ poiché $\delta^2 = \Delta$ appartiene a $E$.
:::

::: answer chk:quin-example
1. Soddisfa il criterio di Eisenstein con $p = 3$: il primo 3 divide $-6$ e $3$, non divide il coefficiente direttore 1, e 9 non divide 3.
2. I valori sono $-17$, $8$, $3$, $-2$ e $23$. I segni cambiano su $(-2, -1)$, $(0, 1)$ e $(1, 2)$, quindi ci sono almeno tre radici reali. La derivata $5x^4 - 6$ ha due zeri reali, quindi per il teorema di Rolle ce ne sono al più tre. Dunque ce ne sono esattamente tre.
3. L'ordine di una permutazione è il minimo comune multiplo delle lunghezze dei suoi cicli. Le lunghezze hanno somma 5, e il loro minimo comune multiplo è 5 solo quando una di esse è 5.
:::

::: answer chk:quin-prime-degree
1. Qui $m = 1$, quindi $g = (x^2 + 2)\,x\,(x^2 - 4) = x^5 - 2x^3 - 8x$ e $f = x^5 - 2x^3 - 8x - 2$. Soddisfa il criterio di Eisenstein con $p = 2$: il primo 2 divide $-2$, $-8$ e $-2$, e 4 non divide 2.
2. Il grado 4 non è primo. Il gruppo ha un elemento di ordine 2 per il teorema di Cauchy, ma non necessariamente un 4-ciclo, e un 4-ciclo con una trasposizione può generare un gruppo di ordine 8 (@exr:quin-s4-not-generated).
3. No. Il coniugio complesso fissa ogni radice, quindi dà l'identità e nessuna trasposizione. Il gruppo si determina allora con altri metodi, come per il polinomio di quinto grado della @fig:quin-cos11.
:::

::: answer chk:quin-solvable
1. I dieci elementi sono le cinque traslazioni $k \mapsto k + b$ e le cinque applicazioni $k \mapsto -k + b$, con $b \in \mathbb{Z}/5$. L'applicazione $k \mapsto -k$ fissa 0 e scambia 1 con 4 e 2 con 3, quindi è $(1\ 4)(2\ 3)$.
2. Ogni elemento di questo $S_4$ fissa il punto 5, quindi nessun elemento manda 5 in 1.
3. Un sottogruppo transitivo di ordine 10 è coniugato a $D_5$ per il @thm:quin-transitive-s5, che è risolubile, quindi il polinomio di quinto grado è risolubile per radicali. Per il @thm:quin-galois-prime, $L = \mathbb{Q}(\alpha, \beta)$ per due radici qualsiasi.
:::

::: answer chk:quin-beyond
1. Il polinomio minimo è $f(x - 1) = x^5 - 5x^4 + 10x^3 - 10x^2 + x + 5$. Per la @prop:quin-bring con $g = x + 1$, ha lo stesso campo di spezzamento di $x^5 - 4x + 2$, quindi il suo gruppo è $S_5$ (@thm:quin-example).
2. Prendiamo $\lambda = 2$, così che $\lambda^4 = 16$. Allora $32z^5 + 32z + 32 = 0$, cioè $z^5 + z + 1$.
3. L'identità dà 1. I 6 assi per vertici opposti portano ciascuno 4 rotazioni, 24 in tutto. I 10 assi per facce opposte ne portano ciascuno 2, 20 in tutto. I 15 assi per spigoli opposti ne portano ciascuno 1, 15 in tutto.
:::

## Esercizi

::: solution exr:quin-x5-6x-3-roots
Sia $f = x^5 - 6x + 3$. Allora $f(-2) = -17$, $f(-1) = 8$, $f(0) = 3$, $f(1) = -2$ e $f(2) = 23$. Quindi c'è una radice in ciascuno degli intervalli $(-2, -1)$, $(0, 1)$ e $(1, 2)$. La derivata $5x^4 - 6$ ha solo i due zeri reali $\pm(6/5)^{1/4}$, quindi per il teorema di Rolle $f$ ha al più tre radici reali. Le radici sono vicine a $-1.6709$, $0.5055$ e $1.4016$.
:::

::: solution exr:quin-x5-5x-12-irreducible
Sì. Il criterio di Eisenstein rispetto a un primo $q$ richiede $q \mid 5$ e $q \mid 12$, e nessun primo soddisfa entrambe le condizioni. Una traslazione cambia i coefficienti ma non l'irriducibilità, poiché $h(x) \mapsto h(x - 2)$ è un automorfismo dell'anello $\mathbb{Q}[x]$. Qui
$$ f(x - 2) = x^5 - 10x^4 + 40x^3 - 80x^2 + 75x - 10 . $$
Il primo 5 divide $-10$, $40$, $-80$, $75$ e $-10$, e 25 non divide 10. Quindi $f(x - 2)$ è irriducibile per Eisenstein, e lo è anche $f$.
:::

::: solution exr:quin-which-transpositions
1. Tutte e dieci, per la @prop:quin-cycle-transposition, poiché 5 è primo. Il pacchetto lo conferma: `GroupOrder(5, "(1 2 3 4 5)", tau)` vale 120 per ogni $\tau$.
2. Prendiamo le coppie $\{1, 4\}$, $\{2, 5\}$ e $\{3, 6\}$. Il 6-ciclo le manda in $\{2, 5\}$, $\{3, 6\}$ e $\{4, 1\}$, e $(1\ 4)$ manda ogni coppia in sé stessa. Quindi ogni elemento del gruppo manda le tre coppie nelle tre coppie. La trasposizione $(1\ 2)$ manda $\{1, 4\}$ in $\{2, 4\}$, che non è una di queste, quindi il gruppo non è $S_6$. Il suo ordine è 24.
:::

::: solution exr:quin-conjugation-type
Le radici non reali sono a coppie di coniugate, poiché $f(\bar z) = \overline{f(z)}$. Quindi $5 - r$ è pari e $r$ vale 1, 3 o 5. Il coniugio fissa le radici reali e scambia ogni coppia. Per $r = 5$ è l'identità, per $r = 3$ è una trasposizione, e per $r = 1$ è un prodotto di due trasposizioni disgiunte.
:::

::: solution exr:quin-x5-6x-3-group
Il polinomio soddisfa il criterio di Eisenstein con $p = 3$, quindi è irriducibile. Ha esattamente tre radici reali (@exr:quin-x5-6x-3-roots), quindi esattamente due radici non reali. Per il @thm:quin-prime-two-nonreal con $p = 5$, il suo gruppo è $S_5$. Il campo di spezzamento ha grado $\lvert S_5\rvert = 120$.
:::

::: solution exr:quin-s4-not-generated
1. Disegniamo il quadrato con vertici $1, 2, 3, 4$ in ordine. Il 4-ciclo $(1\ 2\ 3\ 4)$ è una rotazione di un quarto di giro. La trasposizione $(1\ 3)$ è la riflessione rispetto alla diagonale per 2 e 4. Entrambe mandano lati del quadrato in lati, quindi il gruppo è contenuto nel gruppo di simmetrie del quadrato, di ordine 8. Contiene la rotazione di ordine 4 e una riflessione fuori dalle rotazioni, quindi ha ordine 8.
2. Coniugando $(1\ 2)$ per potenze di $(1\ 2\ 3\ 4)$ si ottengono $(2\ 3)$ e $(3\ 4)$. Le trasposizioni adiacenti generano $S_4$ (@prop:alt-transpositions-generate).
3. La potenza di $\sigma = (1\ 2\ 3\ 4)$ che manda 1 in 3 è $\sigma^2 = (1\ 3)(2\ 4)$. Non è un 4-ciclo, poiché 2 divide 4, quindi non si possono numerare di nuovo i punti come nella dimostrazione.
:::

::: solution exr:quin-x5-x-1
1. La derivata $5x^4 - 1$ si annulla in $\pm a$ con $a = 5^{-1/4} \approx 0.6687$. Quindi $f$ cresce su $(-\infty, -a)$, decresce su $(-a, a)$ e cresce su $(a, \infty)$. Il massimo locale $f(-a) = a - a^5 - 1 = \tfrac45 a - 1 \approx -0.465$ è negativo. Quindi $f$ è negativa su $(-\infty, a]$ e ha esattamente una radice reale, in $(1, 2)$ poiché $f(1) = -1$ e $f(2) = 29$.
2. Con una sola radice reale ci sono due coppie coniugate, quindi il coniugio complesso è un prodotto di due trasposizioni (@exr:quin-conjugation-type). La dimostrazione del @thm:quin-example richiede una trasposizione, e nessuna compare.
3. Modulo 2, $(x^2 + x + 1)(x^3 + x^2 + 1) = x^5 + 2x^4 + 2x^3 + 2x^2 + x + 1 = x^5 + x + 1$, che è $f$ poiché $-1 = 1$. Sia $\pi$ un elemento di tipo $(2, 3)$, una trasposizione per un 3-ciclo ad esso disgiunto. Allora $\pi^3$ è la trasposizione. Il gruppo è transitivo di grado 5, quindi ha un 5-ciclo, come nella dimostrazione del @thm:quin-example. Per la @prop:quin-cycle-transposition è $S_5$. L'irriducibilità segue dal fatto che $f$ è irriducibile modulo 5. Sia $\beta$ una radice di $x^5 - x - 1$ su $\mathbb{F}_5$. L'applicazione di Frobenius manda $\beta$ in $\beta^5 = \beta + 1$, quindi le sue potenze mandano $\beta$ in $\beta, \beta + 1, \dots, \beta + 4$. Sono cinque coniugate distinte, quindi $\beta$ ha grado 5 su $\mathbb{F}_5$. Una scomposizione di $f$ su $\mathbb{Z}$ in fattori monici ne darebbe una modulo 5.
:::

::: solution exr:quin-x5-2-two-roots
Il campo $\mathbb{Q}(\alpha, \alpha\zeta)$ contiene $\zeta = (\alpha\zeta)/\alpha$, quindi contiene $\mathbb{Q}(\alpha, \zeta)$, che contiene tutte le cinque radici $\alpha\zeta^k$. È contenuto nel campo di spezzamento, quindi gli è uguale. Il suo grado è 20 (@prop:kumm-x5-minus-2). Un automorfismo che fissa $\alpha$ e $\alpha\zeta$ fissa $\zeta$, quindi fissa ogni radice ed è l'identità. È la condizione 2 del @thm:quin-galois-prime per il gruppo risolubile $F_{20}$.
:::

::: solution exr:quin-cos11
Poniamo $d_k = \zeta^k + \zeta^{-k}$. Il teorema del binomio dà
$$ c^2 = d_2 + 2, \quad c^3 = d_3 + 3d_1, \quad c^4 = d_4 + 4d_2 + 6, \quad c^5 = d_5 + 5d_3 + 10d_1 . $$
Quindi $c^5 + c^4 - 4c^3 - 3c^2 + 3c + 1 = d_5 + d_4 + d_3 + d_2 + d_1 + 1$. La somma è $1 + \zeta + \dots + \zeta^{10} = 0$. Per l'irriducibilità, $\zeta$ è una radice di $x^2 - cx + 1$ su $\mathbb{Q}(c)$, quindi $[\mathbb{Q}(\zeta) : \mathbb{Q}(c)] \le 2$ e $[\mathbb{Q}(c) : \mathbb{Q}] \ge 5$. Il polinomio minimo di $c$ divide questo polinomio di quinto grado e ha grado almeno 5, quindi coincide con esso.
:::

::: solution exr:quin-septic
Poiché $\lvert g\rvert \ge 135 > 2$ nei sei punti $\pm 1, \pm 3, \pm 5$, il polinomio $f = g - 2$ ha lì il segno di $g$. I segni in $-5, -3, -1, 1, 3, 5$ sono $-, +, -, +, -, +$, con cinque cambi. Quindi $f$ ha una radice in ciascuno di cinque intervalli. I coefficienti $-18$, $24$, $128$ e $-2$ sono pari, e 4 non divide 2, quindi $f$ soddisfa il criterio di Eisenstein con $p = 2$ ed è irriducibile. Avendo esattamente cinque radici reali, ha due radici non reali, e per il @thm:quin-prime-two-nonreal con $p = 7$ il suo gruppo è $S_7$, di ordine 5040.
:::

::: solution exr:quin-compute-search
1. `RealRoots` dà 3 per $x^5 - 4x + 2$, 1 per $x^5 - x - 1$ e 5 per il polinomio di settimo grado, come verifica il test `TestRealRoots`.
2. `Search(20)` restituisce 96 trinomi, tra cui $x^5 - 4x + 2$ con il primo 2 e $x^5 - 6x + 3$ con il primo 3. Ciascuno è irriducibile per il criterio di Eisenstein, di grado primo 5, con esattamente due radici non reali. Quindi il @thm:quin-prime-two-nonreal dà il gruppo $S_5$.
3. Contando con `RealRoots` e nessun altro test si ottengono 422 trinomi con tre radici reali distinte. Non tutti sono irriducibili. Con $b = 0$, il polinomio $x(x^4 + a)$ ha le tre radici reali $0, \pm\lvert a\rvert^{1/4}$ per $a < 0$. E $x^5 - 20x - 19$ ha la radice $-1$. Un sistema di algebra computerizzata ne trova 348 irriducibili tra i 422.
:::

::: solution exr:quin-lean-s5
Il lemma richiede $5 \le \#(\mathrm{Fin}\ n)$ come cardinali, e `simpa` lo trasforma in $5 \le n$.

```lean
example (n : ℕ) (hn : 5 ≤ n) : ¬ Group.IsSolvable (Equiv.Perm (Fin n)) := by
  apply Equiv.Perm.not_isSolvable
  simpa using hn
```

Per $n = 5$ Mathlib ha anche il caso particolare `Equiv.Perm.not_isSolvable_fin_5`.
:::

::: solution exr:quin-transitive-transposition
La relazione è riflessiva e simmetrica. Se $(i\ j)$ e $(j\ k)$ appartengono a $G$ con $i \neq k$, allora $(j\ k)(i\ j)(j\ k) = (i\ k)$ appartiene a $G$, quindi è transitiva. Per $\sigma \in G$, $\sigma(i\ j)\sigma^{-1} = (\sigma(i)\ \sigma(j))$, quindi $\sigma$ manda ogni classe su una classe. Poiché $G$ è transitivo sui punti, è transitivo sulle classi, quindi tutte le classi hanno la stessa dimensione $s$, e $s$ divide $p$. La trasposizione in $G$ dà una classe con due punti, quindi $s = p$. Così una classe contiene tutti i punti, ogni trasposizione appartiene a $G$, e $G = S_p$.
:::

::: solution exr:quin-cycle-gcd
Poniamo $d = b - a$, e leggiamo i punti modulo $n$. Il coniugio per $\sigma^j$ manda $(a\ b)$ in $(a + j\ \ b + j)$, quindi il gruppo $H$ contiene ogni $(i\ \ i + d)$.

Se $\gcd(d, n) = 1$, allora $\sigma^d$ è un $n$-ciclo, $i \mapsto i + d$. Le sue trasposizioni adiacenti $(i\ \ i + d)$ appartengono a $H$, quindi, numerando di nuovo i punti lungo $\sigma^d$, generano $S_n$ (@prop:alt-transpositions-generate).

Se $e = \gcd(d, n) > 1$, dividiamo i punti in $e$ classi modulo $e$. Poiché $e \le d < n$, ci sono almeno due classi, ciascuna con almeno due punti. Il ciclo $\sigma$ manda la classe di $i$ nella classe di $i + 1$, e $(a\ b)$ conserva ogni classe, poiché $a \equiv b \pmod e$. Quindi $H$ manda classi in classi. La trasposizione $(1\ 2)$ non lo fa: manda la classe di 1 in un insieme che contiene 2 e un altro punto della classe di 1. Quindi $H \neq S_n$.
:::

::: solution exr:quin-solvable-prime
1. Il sottogruppo dei commutatori $N'$ è caratteristico in $N$, quindi è normale in $G$. Poiché $N$ è risolubile e non è banale, $N' \neq N$, e per minimalità $N' = \{e\}$. Quindi $N$ è abeliano. Sia $q$ un primo che divide $\lvert N\rvert$. Gli elementi $x$ con $x^q = e$ formano un sottogruppo caratteristico di $N$, non banale per il teorema di Cauchy. Per minimalità è $N$.
2. Per $g \in G$, $g$ manda l'orbita di $i$ sotto $N$ nell'orbita di $g(i)$, poiché $gNg^{-1} = N$. Poiché $G$ è transitivo, tutte le orbite di $N$ hanno la stessa dimensione, che divide $p$. Non è 1, poiché $N \ne \{e\}$ sposta qualche punto. Quindi $N$ è transitivo, $p$ divide $\lvert N\rvert$ e $q = p$. In un gruppo abeliano transitivo, lo stabilizzatore di $i$ fissa anche $n(i)$ per ogni $n \in N$, quindi fissa ogni punto ed è banale. Allora $\lvert N\rvert = p$ per il teorema orbita-stabilizzatore.
3. Numeriamo i punti con $\mathbb{Z}/p$ in modo che un generatore $\sigma$ di $N$ sia $k \mapsto k + 1$. Per $\pi \in G$, $\pi\sigma\pi^{-1} = \sigma^a$ per un certo $a \neq 0$, cioè $\pi(k + 1) = \pi(k) + a$. Con $b = \pi(0)$ si ottiene $\pi(k) = ak + b$. Come nella dimostrazione del @thm:quin-galois-prime, una tale applicazione con due punti fissi è l'identità.
:::

::: solution exr:quin-general-discriminant
Ogni $\sigma$ permuta le coppie non ordinate $\{i, j\}$, quindi $\sigma(\delta) = \varepsilon(\sigma)\delta$ con $\varepsilon(\sigma) = \pm 1$, e $\varepsilon$ è un omomorfismo. Per $(1\ 2)$, il fattore $t_1 - t_2$ cambia segno. Per $k > 2$ i fattori $t_1 - t_k$ e $t_2 - t_k$ si scambiano di posto. Quindi $\varepsilon((1\ 2)) = -1$. Tutte le trasposizioni sono coniugate, quindi $\varepsilon$ vale $-1$ su ciascuna, e $\varepsilon = \operatorname{sgn}$.

Quindi $A_n$ fissa $\delta$, mentre una permutazione dispari non lo fissa, poiché $\delta \neq -\delta$ in caratteristica 0. Il campo fisso di $A_n$ ha grado $[S_n : A_n] = 2$ su $E$ per il teorema fondamentale. Contiene $E(\delta)$, che non è $E$ poiché $\delta \notin F^{S_n} = E$. Quindi i due coincidono. Infine $\delta^2$ è fissato da $S_n$, quindi appartiene a $E$.
:::

::: solution exr:quin-abel1826b
1. Poiché $\sigma$ fissa $u \in E$, $\sigma(r)^p = u = r^p$, quindi $\sigma(r) = \zeta^{k(\sigma)}r$ per una radice primitiva $p$-esima dell'unità $\zeta \in K$. Poiché $\sigma$ fissa $\zeta$, $\sigma\tau(r) = \zeta^{k(\tau)}\zeta^{k(\sigma)}r$, quindi $k$ è un omomorfismo in $\mathbb{Z}/p$. Non è banale, poiché $r \notin E = F^{S_5}$, quindi è suriettivo.
2. Il kernel è un sottogruppo normale di $S_5$ di indice $p$. I sottogruppi normali di $S_5$ sono $\{e\}$, $A_5$ e $S_5$ (@cor:alt-normal-sn), quindi il kernel è $A_5$ e $p = 2$. Allora $\sigma(r) = \operatorname{sgn}(\sigma)r$, quindi $r/\delta$ è fissato da $S_5$ e appartiene a $E$.
3. Su $E(\delta)$ lo stesso ragionamento dà un omomorfismo da $A_5$ su $\mathbb{Z}/q$, il cui kernel sarebbe un sottogruppo normale di $A_5$ di indice $q$. Poiché $A_5$ è semplice, non esiste un sottogruppo simile. Quindi ogni estensione radicale successiva appartiene a $E(\delta)$, e la torre non lascia mai $E(\delta)$. Ma $t_1 \notin E(\delta)$, poiché il gruppo delle permutazioni che fissano $E(\delta)$ è $A_5$, che sposta $t_1$.
:::

::: solution exr:quin-ruffini1799
1. Le radici soddisfano $t_1 + t_2 = -b$ e $t_1t_2 = c$. Quindi $(t_1 - t_2)^2 = (t_1 + t_2)^2 - 4t_1t_2 = b^2 - 4c$, e $\sqrt{b^2 - 4c} = \pm(t_1 - t_2)$.
2. Prendiamo $\mathbb{Q} \subseteq \mathbb{Q}(i) \subseteq \mathbb{Q}(i, \sqrt[3]{2})$, con esponenti 2 e 3. Il campo di spezzamento $\mathbb{Q}(\sqrt[3]{2}, \omega)$ ha gruppo $S_3$, con un solo sottogruppo di indice 2, quindi il suo unico sottocampo quadratico è $\mathbb{Q}(\sqrt{-3})$. Questo non contiene $i$. Quindi il radicale $i$ di questa torre non è una funzione razionale delle radici.
3. Il criterio di Galois non richiede che i radicali appartengano al campo di spezzamento $L$. Per la @prop:kumm-radical-galois-closure la torre è contenuta in un'estensione radicale $M$ che è di Galois su $K$, con gruppo risolubile. La restrizione manda $\operatorname{Gal}(M/K)$ su $\operatorname{Gal}(L/K)$, e un quoziente di un gruppo risolubile è risolubile.
:::
