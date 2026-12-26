---
title: Sottoalgebre di Cartan
source: content/A9-lie-algebras/06-root-space-decomposition/04-rtsp-cartan.md
source_hash: "fcd9046f"
translator: agent
reviewed_by: ""
---

Per $\mathfrak{sl}_3$ lo spazio $L_0$ era proprio $H$. Per la retta di $\operatorname{diag}(1, 1, -2)$ era più grande. Questa sezione mostra che $L_0 = H$ non appena $H$ è una sottoalgebra torale massimale.

## Il centralizzatore di una sottoalgebra torale massimale

Per un sottoinsieme $K$ di un'algebra di Lie $L$ indichiamo con $C_L(K)$ l'insieme degli $x \in L$ tali che $[x, y] = 0$ per ogni $y \in K$. Questo è il centralizzatore[centralizer]{.idx} di $K$. È una sottoalgebra per l'identità di Jacobi: $[[x, x'], y] = [x, [x', y]] - [x', [x, y]] = 0$. Per una sottoalgebra torale $H$ si ha $C_L(H) = L_0$.

::: theorem thm:rtsp-centralizer (Il centralizzatore di una sottoalgebra torale massimale)
Sia $L$ un'algebra di Lie semisemplice su $\mathbb{C}$ e sia $H$ una sottoalgebra torale massimale di $L$. Allora $C_L(H) = H$.
:::

::: proof
Sia $C = C_L(H)$. Per la @prop:rtsp-toral-abelian, $H \subseteq C$. Dimostriamo $C \subseteq H$ in sei passi.

*Passo 1. Se $x \in C$, allora $x_s \in C$ e $x_n \in C$.* Sia $h \in H$. Da $[x, h] = 0$ la decomposizione di Jordan astratta dà $[x_s, h] = [x_n, h] = 0$ (@thm:ssla-abstract-jordan).

*Passo 2. Se $x \in C$, allora $x_s \in H$.* Per il passo 1, $x_s$ commuta con $H$. Per la @prop:rtsp-commuting-toral, $H + \mathbb{C}x_s$ è una sottoalgebra torale. Contiene $H$, e $H$ è massimale. Quindi $x_s \in H$.

*Passo 3. La forma $\kappa$ è non degenere su $C$.* Poiché $C = L_0$, questo è il punto 3 della @prop:rtsp-orthogonality.

*Passo 4. $C$ è un'algebra di Lie nilpotente.* Sia $x \in C$. Allora $x_s \in H$ per il passo 2, quindi $x_s$ commuta con $C$, e $\operatorname{ad}_C x = \operatorname{ad}_C x_n$. L'operatore $\operatorname{ad} x_n$ è nilpotente su $L$, quindi è nilpotente su $C$. Così $\operatorname{ad}_C x$ è nilpotente per ogni $x \in C$, e $C$ è nilpotente per il @thm:nsol-engel.

*Passo 5. $C$ è abeliana.* Per il passo 4 e la @prop:nsol-nilpotent-solvable, $C$ è risolubile. Quindi $\operatorname{ad}_L C$ è una sottoalgebra risolubile di $\mathfrak{gl}(L)$. Per il @cor:nsol-triangular, $L$ ammette una base in cui $\operatorname{ad} x$ è triangolare superiore per ogni $x \in C$. Per $y \in [C, C]$ la matrice di $\operatorname{ad} y$ è una somma di commutatori di matrici triangolari superiori, quindi la sua diagonale è $0$. Allora $\operatorname{ad} x \operatorname{ad} y$ è triangolare superiore con diagonale $0$, e
$$ \kappa(x, y) = \operatorname{tr}(\operatorname{ad} x \operatorname{ad} y) = 0 \qquad \text{per } x \in C,\ y \in [C, C] . $$
Poiché $[C, C] \subseteq C$, il passo 3 dà $[C, C] = 0$.

*Passo 6. Se $x \in C$, allora $x_n = 0$.* Per il passo 1, $x_n \in C$. Sia $c \in C$. Per il passo 5, $[x_n, c] = 0$, quindi $\operatorname{ad} x_n$ e $\operatorname{ad} c$ commutano. Poiché $\operatorname{ad} x_n$ è nilpotente, il prodotto $\operatorname{ad} x_n \operatorname{ad} c$ è nilpotente e la sua traccia $\kappa(x_n, c)$ è $0$. Per il passo 3, $x_n = 0$.

Quindi per ogni $x \in C$ si ha $x = x_s$, e $x_s \in H$ per il passo 2.
:::

::: lean thm:rtsp-centralizer
:::

::: corollary cor:rtsp-form-on-h (La forma su $H$)
Sia $H$ una sottoalgebra torale massimale di $L$. La restrizione di $\kappa$ a $H$ è non degenere. Dunque per ogni $\lambda \in H^*$ esiste un unico $t_\lambda \in H$ tale che
$$ \lambda(h) = \kappa(t_\lambda, h) \qquad \text{per ogni } h \in H, $$ {#eq:rtsp-t-lambda}
e l'applicazione $\lambda \mapsto t_\lambda$ è un isomorfismo di spazi vettoriali $H^* \to H$.
:::

::: proof
Per il @thm:rtsp-centralizer, $H = L_0$, e $\kappa$ è non degenere su $L_0$ (@prop:rtsp-orthogonality). Quindi l'applicazione lineare $H \to H^*$, $t \mapsto \kappa(t, \,\cdot\,)$, è iniettiva. Entrambi gli spazi hanno la stessa dimensione, quindi è un isomorfismo. La sua inversa è $\lambda \mapsto t_\lambda$.
:::

::: lean cor:rtsp-form-on-h
:::

::: example ex:rtsp-t-sl3 (Gli elementi $t_\lambda$ in $\mathfrak{sl}_3$)
Per la @prop:kill-sl-n, $\kappa(x, y) = 6\operatorname{tr}(xy)$ su $\mathfrak{sl}_3$. Sia $\alpha = \varepsilon_1 - \varepsilon_2$ e $t = \tfrac16\operatorname{diag}(1, -1, 0)$. Per $h = \operatorname{diag}(h_1, h_2, h_3)$ si ottiene $\kappa(t, h) = h_1 - h_2 = \alpha(h)$. Quindi $t_\alpha = \tfrac16(E_{11} - E_{22})$. Per $\lambda = \varepsilon_1$ la matrice $\tfrac16E_{11}$ dà anch'essa i valori $h_1$, ma ha traccia $\tfrac16$ e non appartiene a $H$. Si sottrae un multiplo di $I$, che ha forma di traccia $0$ con $H$: $t_{\varepsilon_1} = \tfrac16\operatorname{diag}(\tfrac23, -\tfrac13, -\tfrac13) = \tfrac1{18}\operatorname{diag}(2, -1, -1)$.
:::

## Una definizione senza elementi semisemplici

La definizione di sottoalgebra torale usa la decomposizione di Jordan. Esiste una seconda descrizione che ha senso in ogni algebra di Lie. Per una sottoalgebra $K \subseteq L$ il normalizzatore[normalizer]{.idx} è
$$ N_L(K) = \{x \in L : [x, K] \subseteq K\} . $$
È una sottoalgebra che contiene $K$, e $K$ è un ideale di essa.

::: definition def:rtsp-cartan (Sottoalgebre di Cartan)
Sia $L$ un'algebra di Lie di dimensione finita su $\mathbb{C}$. Una **sottoalgebra di Cartan** di $L$ è una sottoalgebra [[nilpotent-lie-algebra|nilpotente]] $K$ con $N_L(K) = K$.
:::

::: lean def:rtsp-cartan
:::

::: proposition prop:rtsp-toral-cartan (Le sottoalgebre torali massimali sono sottoalgebre di Cartan) {lean="none: needs toral subalgebras, which Mathlib does not have"}
Sia $H$ una sottoalgebra torale massimale dell'algebra di Lie semisemplice $L$. Allora $H$ è una sottoalgebra di Cartan di $L$. Quindi ogni algebra di Lie semisemplice su $\mathbb{C}$ ha una sottoalgebra di Cartan non nulla.
:::

::: proof
$H$ è abeliana, quindi è nilpotente. Sia $x \in N_L(H)$ e $h \in H$. Allora $[h, x] \in H$, e $H$ è abeliana, quindi $(\operatorname{ad} h)^2x = [h, [h, x]] = 0$. L'operatore $\operatorname{ad} h$ è diagonalizzabile, quindi $\ker(\operatorname{ad} h)^2 = \ker \operatorname{ad} h$, e $[h, x] = 0$. Ciò vale per ogni $h \in H$, quindi $x \in C_L(H) = H$ per il @thm:rtsp-centralizer. L'affermazione finale segue dal @lem:rtsp-toral-exists.
:::

::: example ex:rtsp-cartan-tests (Tre verifiche)
1. Le matrici diagonali di traccia $0$ formano una sottoalgebra di Cartan di $\mathfrak{sl}_n$ per $n \geq 2$. Una matrice $x$ tale che $[h, x]$ sia diagonale per ogni $h$ diagonale soddisfa $(h_i - h_j)x_{ij} = 0$ per $i \neq j$ e per tutte le $h$ di questo tipo, quindi $x_{ij} = 0$.
2. In $\mathfrak{sl}_2$ la retta $\mathbb{C}e$ è nilpotente, ma $[h, e] = 2e$. Quindi il suo normalizzatore contiene $h$. Il normalizzatore è $\mathbb{C}e \oplus \mathbb{C}h$, poiché $[f, e] = -h$ non appartiene a $\mathbb{C}e$. Quindi $\mathbb{C}e$ non è una sottoalgebra di Cartan.
3. Sia $L$ la [[heisenberg-lie-algebra|algebra di Heisenberg]] con $[p, q] = z$ e $z$ centrale. $L$ è nilpotente e coincide con il proprio normalizzatore, quindi $L$ è una sottoalgebra di Cartan di sé stessa. Non ne ha un'altra. Sia $K \neq L$ una sottoalgebra. Se $z \notin K$, allora $[z, K] = 0$ mostra che $z \in N_L(K)$. Se $z \in K$, allora $[L, K] \subseteq \mathbb{C}z \subseteq K$ e $N_L(K) = L$. In entrambi i casi $N_L(K) \neq K$.
:::

Il terzo esempio mostra che una sottoalgebra di Cartan in generale non è necessariamente abeliana. In un'algebra semisemplice ogni sottoalgebra di Cartan è una sottoalgebra torale massimale. Questa è una delle conseguenze del teorema seguente.

## La scelta di $H$

Due sottoalgebre torali massimali di $L$ possono essere diverse. In $\mathfrak{sl}_2$ le rette $\mathbb{C}h$ e $\mathbb{C}(e + f)$ sono entrambe massimali. La scelta è importante per quello che segue? La risposta è un teorema di Chevalley. Lo enunciamo senza dimostrazione. I prodotti che vi compaiono sono automorfismi di $L$: se $\operatorname{ad} x$ è nilpotente, allora $\exp(\operatorname{ad} x)$ è un automorfismo di $L$. Infatti $D = \operatorname{ad} x$ è una derivazione, quindi $\frac{D^n}{n!}[y, z] = \sum_{i + j = n} [\frac{D^i}{i!}y, \frac{D^j}{j!}z]$. Le somme su $n$ sono finite poiché $D$ è nilpotente, e $\exp(-D)$ è l'inversa di $\exp D$.

::: theorem thm:rtsp-conjugacy (Teorema di coniugio di Chevalley, senza dimostrazione) {lean="none: Mathlib has no conjugacy theorem for Cartan subalgebras"}
Sia $L$ un'algebra di Lie semisemplice su $\mathbb{C}$ e siano $K$ e $K'$ sottoalgebre di Cartan di $L$. Allora esistono elementi ad-nilpotenti $x_1, \dots, x_r \in L$ tali che l'automorfismo $g = \exp(\operatorname{ad} x_1) \cdots \exp(\operatorname{ad} x_r)$ soddisfa $g(K) = K'$.
:::

Una dimostrazione si trova in [@humphreys1972, Sezione 16], che tratta tutte le algebre di Lie su un campo algebricamente chiuso di caratteristica $0$. Due conseguenze servono a orientarsi, e nessuna dimostrazione di questo capitolo dipende da esse.

- Ogni sottoalgebra di Cartan di $L$ è una sottoalgebra torale massimale, poiché qualche $g$ la trasforma in una di queste. Quindi la sua dimensione dipende solo da $L$. Questo numero è chiamato il rango[rank of a semisimple Lie algebra]{.idx} di $L$.
- Le funzioni che si ottengono da $K$ e da $K'$ corrispondono l'una all'altra tramite l'applicazione lineare $\lambda \mapsto \lambda \circ g^{-1}$ da $K^*$ a $(K')^*$.

Per $\mathfrak{sl}_n$ entrambi i fatti hanno una dimostrazione con l'algebra lineare (@exr:rtsp-sln-conjugate).

::: check chk:rtsp-cartan
1. Quali passi della dimostrazione del @thm:rtsp-centralizer non valgono per la retta $H$ di $\operatorname{diag}(1, 1, -2)$ in $\mathfrak{sl}_3$?
2. Sia $L$ con base $x, y$ tale che $[x, y] = y$. La retta $\mathbb{C}x$ è una sottoalgebra di Cartan? E la retta $\mathbb{C}y$?
3. Trova $t_\alpha$ per $\alpha = \varepsilon_2 - \varepsilon_3$ in $\mathfrak{sl}_3$, e calcola $\alpha(t_\alpha)$.
:::
