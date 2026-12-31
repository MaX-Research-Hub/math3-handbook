---
title: Twist di Dehn
source: content/G17-geometric-group-theory/10-mapping-class-groups/04-mcgs-twists.md
source_hash: "675d2636"
translator: agent
reviewed_by: ""
---

::: definition def:mcgs-twist (Twist di Dehn)
Sia $a$ una curva in $S$. Scegli un omeomorfismo $\varphi$ dall'anello $A$ a un intorno di $a$ che preservi l'orientamento e mandi $S^1 \times \{ \frac12 \}$ in $a$. Il **twist di Dehn** $T_a$ è la classe dell'applicazione che è $\varphi T \varphi^{-1}$ su questo intorno e l'identità all'esterno, con $T$ dall'@eq:mcgs-model-twist.
:::

Non serve un'orientamento di $a$: chi arriva su $a$ gira a sinistra, fa un giro completo e prosegue (@fig:mcgs-twist). In formule, $(\theta, t) \mapsto (-\theta, 1 - t)$ conserva l'orientamento e commuta con $T$. Curve isotope hanno lo stesso twist. Se $a$ delimita un disco con al più un punto marcato, allora $T_a = 1$ per il @lem:mcgs-alexander.

::: figure fig:mcgs-twist {fig=g17-mcgs-twist width=0.9}
(a) Due tratti di una curva $c$ attraversano $a$. (b) I tratti di $T_a(c)$. Tutti e due girano a sinistra su $a$ e fanno un giro completo attorno all'anello.
:::

Per $f \in \operatorname{Mod}(S)$ l'applicazione $f\varphi$ dà un intorno di $f(a)$, quindi $(f\varphi) T (f\varphi)^{-1} = f(\varphi T \varphi^{-1})f^{-1}$ dà
$$ T_{f(a)} = f\, T_a\, f^{-1} . $$ {#eq:mcgs-conjugation}

::: example ex:mcgs-torus-twists (Il toro)
Su $\mathbb{T}$ la curva $b$ va verso destra e incontra $a$. Gira a sinistra, quindi sale lungo $a$, e $T_a(b) = a + b$. La curva $a$ sale e gira a sinistra su $b$, in direzione opposta a quella di $b$, quindi $T_b(a) = a - b$. Così per il @thm:mcgs-torus
$$ T_a = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}, \qquad T_b = \begin{pmatrix} 1 & 0 \\ -1 & 1 \end{pmatrix} . $$ {#eq:mcgs-torus-twists}
:::

::: proposition prop:mcgs-twist-formula (Twist e intersezioni) {lean="none: not in Mathlib"}
Siano $a, b, c$ curve in $S$ e $k \in \mathbb{Z}$. Allora
$$ i(T_a^k(c), b) \geq |k|\, i(a, b)\, i(a, c) - i(b, c), \qquad i(T_a^k(b), b) = |k|\, i(a, b)^2 . $$ {#eq:mcgs-twist-formula}
:::

::: proof
*Piano.* Disegniamo $T_a^k(c)$ e dimostriamo nel rivestimento universale che le sue intersezioni con $b$ vicino ad $a$ non si possono eliminare a vicenda.

*Riduzioni.* Se invertiamo l'orientamento di $S$, allora $T_a$ diventa $T_a^{-1}$, quindi possiamo supporre $k \geq 1$ (il caso $k = 0$ è ovvio). Se $i(a, b) = 0$, spostiamo $b$ fuori dall'anello di $a$. Allora $T_a^k(b) = b$ e tutte e due le affermazioni valgono. Se $i(a, c) = 0$, la prima affermazione vale. Quindi supponi tutte e tre le curve non banali con $i(a, b), i(a, c) \geq 1$. Per il @lem:mcgs-tight-family possiamo supporre che siano a due a due strette. Se $c$ è isotopa a $b$, prendiamo per $c$ una copia parallela di $b$.

*La figura.* Scegli l'anello di $a$ così sottile che $b$ e $c$ lo attraversino lungo le fibre $\{ \theta \} \times [0, 1]$, e che $b \cap c$ stia all'esterno. Sia $e = T_a^k(c)$. Nell'anello ogni fibra di $c$ diventa una spirale, che incontra ogni fibra di $b$ in $k$ punti. Quindi $e$ e $b$ hanno $N = k\, i(a, b)\, i(a, c)$ intersezioni interne, e le $i(b, c)$ intersezioni tra $c$ e $b$ come intersezioni esterne. Poiché $T_a^k(a) = a$, le curve $e$ e $a$ sono strette.

*Sollevamenti.* La controimmagine dell'anello nel rivestimento universale di $S'$ è formata da strisce disgiunte. Poiché le curve sono strette, un sollevamento $\tilde e$ di $e$ e un sollevamento $\tilde b$ di $b$ attraversano ogni striscia e ognuna delle sue due rette di bordo al più una volta. Affermazione: se $x$ e $y$ sono punti consecutivi di $\tilde e \cap \tilde b$ lungo $\tilde e$, non sono tutti e due intersezioni interne.

Supponi di sì. Una spirale incontra una fibra al più una volta in una striscia, quindi $x$ e $y$ stanno in strisce diverse. Sia $D$ il disco compreso tra l'arco di $\tilde e$ e l'arco di $\tilde b$ da $x$ a $y$. Una retta di bordo di una striscia che incontra $D$ attraversa ognuno dei due archi una volta. Quindi queste rette tagliano $D$ in un triangolo in $x$, un triangolo in $y$ e quadrati tra loro. Il triangolo in $x$ è compreso tra una fibra e una spirale. Poiché $e$ gira a sinistra, chi parte da $x$ lungo $\tilde e$ ha $D$ alla sua destra. Allo stesso modo chi parte da $y$ verso $x$ ha $D$ alla sua destra. Ma percorre il tratto in senso opposto, quindi $D$ è alla sua sinistra, una contraddizione.

*Conteggio.* Mettiamo due intersezioni di $e$ e $b$ nella stessa classe se si sollevano in intersezioni della stessa coppia $\tilde e, \tilde b$. Per l'affermazione, una classe ha al più un'intersezione interna in più di quelle esterne. Se una trasformazione di rivestimento $\neq 1$ conserva sia $\tilde e$ sia $\tilde b$, le intersezioni della coppia si ripetono con un periodo, e allora la classe ha al più tante intersezioni interne quante esterne. Ora spingiamo $e$ attraverso bigoni finché $e$ e $b$ non sono strette. Ogni spinta rimuove due intersezioni della stessa classe. Alla fine ogni classe ha al più un'intersezione, per la dimostrazione del @thm:mcgs-bigon, e una classe con un periodo non ne ha nessuna. La parità in una classe non cambia. Quindi da una classe con $m$ intersezioni interne e $n$ esterne rimangono almeno $m - n$. La somma su tutte le classi è $i(e, b) \geq N - i(b, c)$.

Per $c$ parallela a $b$ questo dà $i(e, b) \geq k\, i(a, b)^2$. La figura ha esattamente quel numero di intersezioni, quindi vale l'uguaglianza.
:::

::: corollary cor:mcgs-twist-facts (Twist uguali e twist che commutano) {lean="none: not in Mathlib"}
1. Se $a$ non è banale, allora $T_a$ ha ordine infinito.
2. Per curve essenziali $a, b$ si ha $T_a = T_b$ se e solo se $a$ e $b$ sono isotope.
3. $T_aT_b = T_bT_a$ se e solo se $i(a, b) = 0$.
:::

::: proof
1. Se $a$ è essenziale, scegli $b$ con $i(a, b) \geq 1$ dal @lem:mcgs-partner. Per $k \neq 0$ si ha $i(T_a^k(b), b) \neq 0 = i(b, b)$, quindi $T_a^k \neq 1$. Se $a$ è periferica, nessuna curva la attraversa. Allora incolla un toro con un buco a ogni circonferenza di bordo di $S$. Le applicazioni di $S$ si estendono con l'identità alla superficie più grande, e lì $a$ è essenziale.
2. Siano $a, b$ non isotope. Se $i(a, b) \geq 1$, allora $T_a(b) \neq b = T_b(b)$. Se $i(a, b) = 0$, scegli $c$ dalla parte 2 del @lem:mcgs-partner. Allora $T_a(c) \neq c = T_b(c)$.
3. Se $i(a, b) = 0$, i twist stanno in anelli disgiunti, quindi commutano. Viceversa, supponi che commutino e $i(a, b) \geq 1$, così tutte e due le curve sono essenziali. Per l'@eq:mcgs-conjugation il twist attorno a $T_a(b)$ è $T_aT_bT_a^{-1} = T_b$, quindi $T_a(b)$ è isotopa a $b$ per la parte 2. Ma $i(T_a(b), b) = i(a, b)^2 \neq 0$.
:::

::: proposition prop:mcgs-braid-relation (Relazione di treccia) {lean="none: not in Mathlib"}
Sia $i(a, b) = 1$. Allora $T_aT_b(a) = b$ e
$$ T_aT_bT_a = T_bT_aT_b . $$ {#eq:mcgs-braid-relation}
:::

::: proof
Le curve $a$ e $b$ si incontrano una volta. Orientale in modo che $b \cdot a = 1$. Un intorno $N$ di $a \cup b$ è un toro con un buco, il cui interno è $\mathbb{T} \setminus \{ 0 \}$. Quindi per la @prop:mcgs-torus-curves la classe in $\mathbb{Z}^2$ determina una curva in $N$ a meno di isotopia. Per l'@eq:mcgs-torus-twists si ha $T_b(a) = a - b$ e $T_a(a - b) = a - (a + b) = -b$. Quindi $T_aT_b(a) = b$ (@fig:mcgs-braid). Per l'@eq:mcgs-conjugation $T_b = (T_aT_b)T_a(T_aT_b)^{-1}$, che è l'enunciato.
:::

::: figure fig:mcgs-braid {fig=g17-mcgs-braid width=1.0}
Un toro con un buco, disegnato come un quadrato con un buco agli angoli. (a) Le curve $a$ e $b$. (b) L'immagine $T_b(a)$ di pendenza $-1$. (c) La curva $T_aT_b(a)$, che è $b$ con l'altra orientamento.
:::

Sul toro tutti e due i membri sono la matrice $\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ con il quadrato $-1$. Quindi su ogni superficie $(T_aT_bT_a)^2$ manda $a$ in $a$ e ne inverte l'orientamento. In $\operatorname{Mod}(\mathbb{T})$ si ottiene anche $(T_aT_b)^6 = (T_aT_bT_a)^4 = 1$.

Il gruppo $\pi_1(\mathbb{T} \setminus \{ 0 \})$ è libero su $a$ e $b$. A meno di coniugio una curva è una parola ciclica, e i twist sostituiscono lettere. Nel programma una lettera maiuscola indica l'inversa.

::: algorithm alg:mcgs-twist (Twist su parole)
**In ingresso:** la parola ciclica $w$ di una curva in $\mathbb{T} \setminus \{ 0 \}$. **In uscita:** le parole di $T_a(w)$ e $T_b(w)$.

1. Per $T_a$ sostituisci $b$ con $ba$, e per $T_b$ sostituisci $a$ con $ab^{-1}$, usando le parole inverse per le lettere inverse.
2. Annulla i vicini che sono inversi l'uno dell'altro, compresa l'ultima lettera con la prima.
:::

```go file=examples/G17/mapping_class/twist.go region=twist
// Le immagini delle lettere sotto i twist. Una lettera maiuscola è l'inversa della minuscola.
var (
    TwistA = map[byte]string{'a': "a", 'A': "A", 'b': "ba", 'B': "AB"}
    TwistB = map[byte]string{'b': "b", 'B': "B", 'a': "aB", 'A': "bA"}
)

// Apply sostituisce ogni lettera della parola ciclica w con la sua immagine e annulla.
func Apply(image map[byte]string, w string) string {
    out := Substitute(image, w)
    for len(out) > 1 && out[0] == out[len(out)-1]^32 {
        out = out[1 : len(out)-1]
    }
    return out
}

// Substitute fa lo stesso per una parola non ciclica.
func Substitute(image map[byte]string, w string) string {
    var out []byte
    for i := range len(w) {
        for _, c := range []byte(image[w[i]]) {
            if n := len(out); n > 0 && out[n-1] == c^32 {
                out = out[:n-1]
            } else {
                out = append(out, c)
            }
        }
    }
    return string(out)
}
```

Per una curva, le lettere $b^{\pm1}$ della parola ciclica ridotta contano le intersezioni con $a$, e le lettere $a^{\pm1}$ quelle con $b$. La parola $a$ diventa $ab$ con $T_b^{-1}$ e $aba$ con $T_aT_b^{-1}$. Il passo successivo dà $ababaaba$ con la classe $5a + 3b$.

::: check chk:mcgs-twists
1. Calcola $T_a^3(b)$ e $T_a^{-1}(b)$ sul toro, e verifica l'@eq:mcgs-twist-formula.
2. Sia $i(a, b) = 3$. Quante intersezioni hanno almeno $T_a^2(b)$ e $b$?
:::
