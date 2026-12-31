---
title: Il teorema di Hopf sui gradi
source: content/G9-differential-topology/04-oriented-intersection/04-oint-hopf.md
source_hash: "73a58f1b"
translator: agent
reviewed_by: ""
---

Due applicazioni omotope a $S^n$ hanno lo stesso grado. Hopf dimostrò nel 1927 che vale anche il viceversa, quindi un intero basta a decidere [@hopf1927c]. Lo schema della dimostrazione è facile da esporre: si spostano gli zeri di un'applicazione in una sola palla e lì si fanno cancellare.

## Spostamento di punti

::: lemma lem:oint-move-points (Spostamento di punti) {lean="none: Mathlib has no such statement for manifolds"}
Sia $N$ una varietà connessa di dimensione $n \geq 1$ senza bordo. Siano $x_1, \dots, x_r$ punti distinti di $N$ e $y_1, \dots, y_r$ punti distinti di $N$. Sia $n \geq 2$ oppure $r = 1$. Allora esistono un compatto $K \subseteq N$ e un'applicazione liscia $\Phi \colon [0, 1] \times N \to N$, $\phi_t = \Phi(t, \cdot)$, tali che

1. ogni $\phi_t$ è un diffeomorfismo, $\phi_0$ è l'identità e $\phi_t(x) = x$ per ogni $t$ e ogni $x \notin K$;
2. $\phi_1(x_i) = y_i$ per $i = 1, \dots, r$.
:::

::: proof
*Un punto.* Diciamo che $x$ e $y$ sono correlati se esiste una famiglia di questo tipo con $\phi_1(x) = y$. Due famiglie $\phi_t$ e $\psi_t$ hanno come composizione $\psi_t \circ \phi_t$. La famiglia $\phi_t^{-1}$ è liscia in $(t, x)$, per il teorema della funzione inversa applicato all'applicazione $(t, x) \mapsto (t, \phi_t(x))$. Quindi la relazione è una relazione di equivalenza. La dimostrazione del @lem:pou-homogeneity dà, per ogni punto $\mathbf{v}$ vicino a $x = \mathbf{0}$ in una carta, la famiglia $\phi_t(\mathbf{x}) = \mathbf{x} + t\beta(\mathbf{x})\mathbf{v}$ con una funzione a gobba $\beta$. Questi sono diffeomorfismi, l'identità fuori da un compatto, e $\phi_1(\mathbf{0}) = \mathbf{v}$. Quindi le classi sono aperte. Poiché $N$ è connessa, c'è una sola classe.

*Più punti, $n \geq 2$.* Li spostiamo uno dopo l'altro. Supponi di aver trovato una famiglia la cui ultima applicazione porta $x_j$ in $y_j$ per $j < i$, e sia $x'$ l'immagine di $x_i$. L'insieme $N' = N \setminus \{y_1, \dots, y_{i-1}\}$ contiene $x'$ e $y_i$ ed è connesso per la @prop:trnv-complement, poiché i punti hanno codimensione $n \geq 2$. Quindi esiste una famiglia su $N'$ che porta $x'$ in $y_i$. È l'identità fuori da un sottoinsieme compatto di $N'$. Così si prolunga per l'identità a $N$ e fissa $y_1, \dots, y_{i-1}$. Si compongono le due famiglie.
:::

Una famiglia come nella parte 1 è un'isotopia a supporto compatto. In dimensione $1$ il lemma è falso per due punti: un diffeomorfismo di $\mathbb{R}$ isotopo all'identità mantiene l'ordine dei punti.

## Il teorema

Se $W$ è una varietà compatta orientabile di dimensione $n + 1$, allora $\partial W$ può avere più componenti. Il grado di un'applicazione $\partial W \to S^n$ è il numero $I(f, \{y\})$, quindi è la somma dei gradi sulle componenti.

::: theorem thm:oint-hopf-degree (Teorema del grado di Hopf) {lean="none: Mathlib has no degree of maps between manifolds"}
Sia $n \geq 1$.

1. Sia $W$ una varietà compatta, connessa e orientabile di dimensione $n + 1$ con bordo. Un'applicazione continua $f \colon \partial W \to S^n$ si prolunga a un'applicazione continua $W \to S^n$ esattamente se $\deg f = 0$.
2. Sia $M$ una varietà compatta, connessa e orientabile di dimensione $n$ senza bordo. Due applicazioni continue $f_0, f_1 \colon M \to S^n$ sono omotope esattamente se $\deg f_0 = \deg f_1$.
3. Per $M$ come nella parte 2, ogni intero è il grado di un'applicazione $M \to S^n$.
:::

Questo è il **teorema del grado di Hopf**. Se $f$ si prolunga, allora $\deg f = 0$ per il @thm:oint-boundary. Il resto della parte 1 ha due passi. Il passo 1 è il caso della palla, per induzione su $n$. La @fig:oint-hopf mostra l'idea di tutti e due i passi per $n = 1$.

::: figure fig:oint-hopf {fig=g9-oint-hopf width=1}
(a) Quattro zeri di un'applicazione nel piano spostati in una sola palla. I loro segni hanno somma $0$. (b) L'applicazione $f$ sulla palla, con uno zero di ogni segno. Sulla circonferenza la sua direzione ha grado $0$. (c) Un'applicazione $g$ senza zeri che ha gli stessi valori sulla circonferenza. Dentro la palla sostituiamo $f$ con $g$.
:::

::: proof (Passo 1. Un'applicazione $f \colon S^n \to S^n$ di grado $0$ si prolunga a $D^{n+1}$)
Per la @prop:htpy-nullhomotopic-extends questo significa che $f$ è omotopa a un'applicazione costante.

*Il caso $n = 1$.* Sia $S^1$ la circonferenza unitaria in $\mathbb{C}$. Esiste una funzione continua $g \colon \mathbb{R} \to \mathbb{R}$ con $f(e^{is}) = e^{i g(s)}$, e $g(s + 2\pi) = g(s) + 2\pi d$ per un intero $d$. Le applicazioni $e^{i((1 - t) g(s) + t d s)}$ formano un'omotopia da $f$ a $z \mapsto z^d$. Per $d \neq 0$ questa applicazione ha $|d|$ punti sopra $1$, ognuno con il segno di $d$, quindi $\deg f = d$ per ogni $d$. Se $d = 0$, allora $z \mapsto z^d$ è costante.

*Il passo da $n - 1$ a $n$, per $n \geq 2$.* Per il @thm:trnv-whitney-approximation possiamo supporre che $f$ sia liscia. Per il @thm:pou-sard essa ammette due valori regolari distinti $a$ e $b$. Se $f$ evita $a$, allora $f$ è un'applicazione a valori in $S^n \setminus \{a\}$, che è contraibile, e la cosa è finita. Nell'altro caso $f^{-1}(a)$ e $f^{-1}(b)$ sono finiti e $U = S^n \setminus f^{-1}(b)$ è connesso (@prop:trnv-complement). Scegli una palla chiusa $B$ in una carta di $U$. Per il @lem:oint-move-points esiste una famiglia $\phi_t$ con supporto compatto in $U$ tale che $\phi_1$ porta i punti di $f^{-1}(a)$ nell'interno di $B$. L'applicazione $f \circ \phi_1^{-1}$ è omotopa a $f$. Quindi possiamo supporre che $f^{-1}(a)$ stia nell'interno di $B$ e che $f(B)$ non contenga $b$.

Identifica $S^n \setminus \{b\}$ con $\mathbb{R}^n$ con un diffeomorfismo che conserva l'orientazione e manda $a$ in $\mathbf{0}$. Così $f|_B$ è un'applicazione $F \colon B \to \mathbb{R}^n$. I suoi zeri sono i punti di $f^{-1}(a)$ e i segni di $\det dF$ in essi hanno somma $\deg f = 0$. Per il @lem:oint-direction l'applicazione $F/|F| \colon \partial B \to S^{n-1}$ ha grado $0$. Per il caso $n - 1$ essa si prolunga a un'applicazione $u \colon B \to S^{n-1}$. Sia $c \colon B \to (0, \infty)$ continua con $c = |F|$ su $\partial B$. Allora $g = cu$ non ha zeri e $g = F$ su $\partial B$. L'omotopia $(1 - t)F + tg$ in $\mathbb{R}^n$ è costante su $\partial B$. Così $f$ è omotopa all'applicazione che è $g$ su $B$ e $f$ fuori da $B$. Questa applicazione non passa per $a$, quindi è omotopa a una costante.
:::

::: proof (Passo 2. Un'applicazione $f \colon \partial W \to S^n$ di grado $0$ si prolunga a $W$)
*Un prolungamento con zeri.* Vediamo $f$ come un'applicazione a valori in $\mathbb{R}^{n+1}$. Per il teorema di Tietze (@thm:ury-tietze), per ogni coordinata essa si prolunga a un'applicazione continua $F \colon W \to \mathbb{R}^{n+1}$. Per la @prop:pou-cutoff esiste una funzione liscia $\rho \colon W \to [0, 1]$ che vale $1$ dove $|F| \leq 5/8$ e $0$ dove $|F| \geq 3/4$. Per il @thm:trnv-whitney-approximation e il @thm:pou-sard esiste un'applicazione liscia $G \colon W \to \mathbb{R}^{n+1}$ con $|G - F| < 1/4$ che ha $\mathbf{0}$ come valore regolare. Poni $F_1 = F + \rho (G - F)$. Su $\partial W$ si ha $|F| = 1$, quindi $F_1 = f$. Dove $|F| \geq 5/8$ si ha $|F_1| > 3/8$. Dove $|F| < 5/8$ si ha $F_1 = G$. Quindi $F_1$ ha un numero finito di zeri, tutti in $W \setminus \partial W$. Se non ne ha nessuno, $F_1/|F_1|$ è il prolungamento.

*In un'unica palla.* La varietà $W \setminus \partial W$ è connessa. Infatti ogni punto di $\partial W$ ha intorni piccoli in $W$ la cui parte esterna a $\partial W$ è connessa, quindi una decomposizione di $W \setminus \partial W$ in due parti aperte darebbe una decomposizione di $W$. La sua dimensione è $n + 1 \geq 2$. Per il @lem:oint-move-points esiste un diffeomorfismo $\phi$ di $W$, l'identità vicino a $\partial W$, che porta tutti gli zeri di $F_1$ nell'interno di una palla chiusa $B$ in una carta. Sia $F_2 = F_1 \circ \phi^{-1}$ e $u = F_2/|F_2|$. L'applicazione $u$ è definita su $W$ privata dell'interno di $B$, e il bordo orientato di questa varietà è $\partial W - \partial B$. Per il @thm:oint-boundary $\deg u|_{\partial B} = \deg f = 0$. Per il Passo 1 l'applicazione $u|_{\partial B}$ si prolunga a $B$. Insieme a $u$ all'esterno di $B$ questa dà un prolungamento di $f$ a $W$.
:::

::: proof (Parti 2 e 3)
Sia $W = [0, 1] \times M$, e sia $f$ uguale a $f_0$ su $\{0\} \times M$ e a $f_1$ su $\{1\} \times M$. Un'omotopia da $f_0$ a $f_1$ è un prolungamento di $f$ a $W$. Poiché $\partial W = \{1\} \times M - \{0\} \times M$, si ha $\deg f = \deg f_1 - \deg f_0$. Quindi la parte 2 è la parte 1 per questa $W$.

Per la parte 3 sia $q = (\mathbf{0}, 1) \in S^n$ e sia $B \subset \mathbb{R}^n$ la palla unitaria chiusa. Esiste un'applicazione liscia $c \colon B \to S^n$ della forma
$$ c(\mathbf{x}) = \Bigl( \sin(\pi s(|\mathbf{x}|)) \, \frac{\mathbf{x}}{|\mathbf{x}|}, \; -\cos(\pi s(|\mathbf{x}|)) \Bigr) , $$ {#eq:oint-collapse}
dove $s(r) = r$ vicino a $0$, $s' > 0$ su $[0, 3/4)$ e $s = 1$ su $[3/4, 1]$. È uguale a $q$ vicino a $\partial B$ e manda la palla aperta di raggio $3/4$ in modo diffeomorfo su $S^n \setminus \{q\}$. Se necessario, con una riflessione di $B$, i suoi determinanti hanno il segno che desideriamo. Per $d \neq 0$ prendi $|d|$ palle chiuse disgiunte in carte positive di $M$. Sia $f$ una tale applicazione $c$ su ogni palla, con il segno di $d$, e sia $f = q$ fuori dalle palle. Allora $f$ è liscia e ogni $y \neq q$ è un valore regolare con $|d|$ punti dello stesso segno. Quindi $\deg f = d$. Per $d = 0$ prendi un'applicazione costante.
:::

::: example ex:oint-torus-sphere (Un'applicazione che le sfere non vedono)
Sia $f \colon T^2 \to S^2$ l'applicazione della parte 3 con $d = 1$. Sia $\alpha \colon S^k \to T^2$ continua, $k \geq 1$. Per $k = 1$ l'applicazione $f \circ \alpha$ è omotopa a una costante, poiché $\pi_1(S^2)$ è banale. Per $k \geq 2$ l'applicazione $\alpha$ si solleva al piano, che è contraibile. Quindi $f \circ \alpha$ è omotopa a una costante per ogni applicazione $\alpha$ da una sfera. Ma $\deg f = 1$, quindi $f$ non è omotopa a una costante. Per il teorema le classi di omotopia delle applicazioni $T^2 \to S^2$ sono esattamente gli interi.
:::

*Dove abbiamo usato l'orientazione?* Sia $M$ compatta e connessa senza bordo, ma non orientabile. Allora gli interi si perdono, e *due applicazioni $M \to S^n$ sono omotope esattamente se hanno lo stesso grado modulo $2$*. Un senso di questa affermazione è il @thm:pou-mod2-degree. Ecco l'idea dell'altro senso. Sia $W = [0, 1] \times M$, per $n \geq 1$, e ripeti il passo 2. Ora $F_1$ ha un numero pari di zeri, con lo stesso conteggio modulo $2$. Uno zero che entra in $B$ lungo un cammino arriva con un segno relativo all'orientazione di $B$. Fai girare il cammino attorno a un laccio che inverte l'orientazione, e arriva con l'altro segno. Così possiamo fare in modo che metà dei segni sia $+1$. La somma è $0$, e la dimostrazione prosegue come prima.

::: check chk:oint-hopf
1. L'applicazione antipodale di $S^3$ è omotopa all'identità? E quella di $S^2$?
2. Sia $W$ un disco con due buchi. Dai un'applicazione $\partial W \to S^1$ che non è costante su nessuna componente e si prolunga a $W$.
3. Dove nell'induzione si usa che $n - 1 \geq 1$?
:::
