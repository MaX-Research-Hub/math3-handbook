---
title: Inseguimenti di diagrammi
source: content/F6-category-theory/09-abelian-categories/06-abc-chase.md
source_hash: "6c2ba419"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra il lemma dei cinque, il lemma del serpente e il lemma tre per tre per i moduli. Le dimostrazioni seguono gli elementi attorno a un diagramma commutativo, e il metodo si chiama inseguimento di diagrammi. La @sec:abc-embedding mostra che gli stessi lemmi valgono in ogni categoria abeliana.

## Inseguire gli elementi

Un **inseguimento di diagrammi** dimostra un enunciato su un diagramma commutativo di moduli con righe esatte seguendo gli elementi. Ogni passo usa una di tre mosse: applicare un'applicazione e usare un quadrato che commuta, usare l'esattezza per trovare una controimmagine, oppure usare che un'applicazione è mono o epi. Il lemma dei cinque è il primo esempio.

::: theorem thm:abc-five (Il lemma dei cinque)
Sia $R$ un anello e si consideri un diagramma commutativo di $R$-moduli
$$ \begin{array}{ccccccccc} A_1 & \xrightarrow{f_1} & A_2 & \xrightarrow{f_2} & A_3 & \xrightarrow{f_3} & A_4 & \xrightarrow{f_4} & A_5 \\ \downarrow a_1 & & \downarrow a_2 & & \downarrow a_3 & & \downarrow a_4 & & \downarrow a_5 \\ B_1 & \xrightarrow{g_1} & B_2 & \xrightarrow{g_2} & B_3 & \xrightarrow{g_3} & B_4 & \xrightarrow{g_4} & B_5 \end{array} $$
con righe esatte.

1. Se $a_2$ e $a_4$ sono mono e $a_1$ è epi, allora $a_3$ è mono.
2. Se $a_2$ e $a_4$ sono epi e $a_5$ è mono, allora $a_3$ è epi.
3. Se $a_1$ è epi, $a_2$ e $a_4$ sono isomorfismi e $a_5$ è mono, allora $a_3$ è un isomorfismo.
:::

::: proof
Per il punto 1, sia $x \in A_3$ con $a_3(x) = 0$. Allora $a_4(f_3(x)) = g_3(a_3(x)) = 0$, quindi $f_3(x) = 0$ poiché $a_4$ è mono. Per l'esattezza in $A_3$, $x = f_2(y)$ per un certo $y \in A_2$. Allora $g_2(a_2(y)) = a_3(f_2(y)) = 0$, quindi per l'esattezza in $B_2$, $a_2(y) = g_1(z')$ per un certo $z' \in B_1$. Poiché $a_1$ è epi, $z' = a_1(z)$ per un certo $z \in A_1$. Allora $a_2(f_1(z)) = g_1(a_1(z)) = a_2(y)$, quindi $f_1(z) = y$ poiché $a_2$ è mono. Quindi $x = f_2(f_1(z)) = 0$, e $a_3$ è mono.

Il punto 2 è l'inseguimento duale, e l'@exr:abc-prove-five lo svolge. Il punto 3 segue dai punti 1 e 2, poiché un omomorfismo biiettivo di moduli è un isomorfismo.
:::

::: lean thm:abc-five
:::

La @fig:abc-five mostra i sei passi dell'inseguimento nel punto 1.

::: figure fig:abc-five {fig=f6-abc-five width=0.95}
Il lemma dei cinque, e l'inseguimento di diagrammi che dimostra che l'applicazione centrale è un monomorfismo. A sinistra: due righe esatte di cinque oggetti e quattro quadrati che commutano. Se $a_1$ è un epimorfismo, $a_2$ e $a_4$ sono isomorfismi e $a_5$ è un monomorfismo, allora $a_3$ è un isomorfismo. A destra: l'inseguimento per $a_3$ mono, a partire da $x$ in $A_3$ con $a_3(x) = 0$. Il passo 1 è $a_3(x) = 0$. Passo 2: $a_4(f_3(x)) = g_3(a_3(x)) = 0$, quindi $f_3(x) = 0$ poiché $a_4$ è mono. Passo 3: $x = f_2(y)$ per l'esattezza in $A_3$. Passo 4: $g_2(a_2(y)) = a_3(x) = 0$, quindi $a_2(y) = g_1(z')$ per l'esattezza in $B_2$. Passo 5: $z' = a_1(z)$ poiché $a_1$ è epi. Passo 6: $a_2(f_1(z)) = g_1(z') = a_2(y)$, quindi $y = f_1(z)$ poiché $a_2$ è mono, e $x = f_2(f_1(z)) = 0$. Il programma verifica il lemma su tutti i $73728$ diagrammi che soddisfano le ipotesi quando ogni oggetto è $\mathbb{Z}/12$ e ogni applicazione è la moltiplicazione per un elemento di $\mathbb{Z}/12$.
:::

Seguono tre esempi.

1. *Il lemma dei cinque breve.* Prendi $A_1 = A_5 = B_1 = B_5 = 0$. Per un'applicazione tra successioni esatte brevi $0 \to A \to B \to C \to 0$ in cui le applicazioni esterne sono isomorfismi, l'applicazione centrale è un isomorfismo.
2. *Scissione.* Sia $0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ esatta breve, e sia $r \colon B \to A$ tale che $r f = 1_A$. Allora $(r, g) \colon B \to A \oplus C$ è un'applicazione nella successione scissa con le identità su $A$ e $C$. Per il lemma dei cinque breve è un isomorfismo, il che è parte del lemma di scissione (@thm:modh-split).
3. *Gruppi finiti.* Il test `TestFive` del pacchetto trova le $72$ righe esatte di quattro moltiplicazioni su $\mathbb{Z}/12$. Estrae $40000$ diagrammi con due di queste righe, con unità di $\mathbb{Z}/12$ come applicazioni verticali esterne e un'applicazione centrale casuale. I $182$ diagrammi che commutano soddisfano le ipotesi del punto 3, e in ciascuno di essi $a_3$ è una delle unità $1, 5, 7, 11$.

Il lemma mostra anche che alcune applicazioni non esistono. Le successioni $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ e $0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$ hanno gli stessi termini esterni. Un'applicazione commutativa tra loro con le identità a entrambi gli estremi sarebbe un isomorfismo per il lemma dei cinque breve. I gruppi centrali non sono isomorfi, quindi non esiste un'applicazione così.

## Il lemma del serpente

Un'applicazione tra due successioni esatte brevi induce applicazioni tra i nuclei e tra i conuclei delle tre applicazioni verticali. Il lemma del serpente unisce le due successioni brevi in un'unica successione esatta di sei termini. L'applicazione di connessione $\delta$ va dall'ultimo nucleo al primo conucleo e, in un disegno del diagramma, si avvolge come un serpente.

::: theorem thm:abc-snake (Il lemma del serpente)
Sia $R$ un anello e si consideri un diagramma commutativo di $R$-moduli
$$ \begin{array}{cccccccc} & & A & \xrightarrow{i} & B & \xrightarrow{p} & C & \to 0 \\ & & \downarrow a & & \downarrow b & & \downarrow c \\ 0 \to & & A' & \xrightarrow{i'} & B' & \xrightarrow{p'} & C' \end{array} $$
con righe esatte. Esiste allora un omomorfismo $\delta \colon \ker c \to \operatorname{coker} a$ tale che
$$ \ker a \to \ker b \to \ker c \xrightarrow{\delta} \operatorname{coker} a \to \operatorname{coker} b \to \operatorname{coker} c $$
sia esatta, dove le altre applicazioni derivano da $i$, $p$, $i'$ e $p'$. Se $i$ è mono, allora $\ker a \to \ker b$ è mono. Se $p'$ è epi, allora $\operatorname{coker} b \to \operatorname{coker} c$ è epi.
:::

::: proof
L'applicazione $i$ manda $\ker a$ in $\ker b$, poiché $b(i(x)) = i'(a(x))$. Allo stesso modo $p$ manda $\ker b$ in $\ker c$. L'applicazione $i'$ manda $\operatorname{im} a$ in $\operatorname{im} b$, quindi induce $\operatorname{coker} a \to \operatorname{coker} b$, e $p'$ induce $\operatorname{coker} b \to \operatorname{coker} c$.

Per definire $\delta$, sia $z \in \ker c$. Poiché $p$ è epi, $z = p(y)$ per un certo $y \in B$. Allora $p'(b(y)) = c(p(y)) = c(z) = 0$, quindi $b(y) = i'(x)$ per un certo $x \in A'$, per l'esattezza in $B'$. Questo $x$ è unico, poiché $i'$ è mono. Poniamo $\delta(z) = x + \operatorname{im} a$. Se $y_1$ è un altro sollevamento di $z$, allora $p(y - y_1) = 0$, quindi $y - y_1 = i(w)$ per un certo $w \in A$. Allora $b(y - y_1) = b(i(w)) = i'(a(w))$, quindi i due valori di $x$ differiscono di $a(w) \in \operatorname{im} a$. Quindi $\delta(z)$ non dipende dal sollevamento. Se $y$ solleva $z$ e $y_1$ solleva $z_1$, allora $y + y_1$ solleva $z + z_1$ e $r y$ solleva $r z$, quindi $\delta$ è un omomorfismo.

Esattezza in $\ker c$: per $y \in \ker b$ possiamo sollevare $p(y)$ con $y$, e allora $b(y) = 0$ dà $x = 0$, quindi $\delta(p(y)) = 0$. Viceversa, sia $\delta(z) = 0$, quindi $x = a(w)$ per un certo $w \in A$. Allora $b(y - i(w)) = i'(x) - i'(a(w)) = 0$, quindi $y - i(w) \in \ker b$, e $p(y - i(w)) = p(y) = z$.

Esattezza in $\operatorname{coker} a$: la classe di $\delta(z)$ va nella classe di $i'(x) = b(y)$ in $\operatorname{coker} b$, che è $0$. Viceversa, sia $x \in A'$ con $i'(x) = b(y)$ per un certo $y \in B$. Allora $c(p(y)) = p'(b(y)) = p'(i'(x)) = 0$, quindi $z = p(y) \in \ker c$, e $\delta(z) = x + \operatorname{im} a$ per definizione. L'esattezza in $\ker b$ e in $\operatorname{coker} b$, e le ultime due affermazioni, sono inseguimenti dello stesso tipo, e l'@exr:abc-prove-snake li svolge.
:::

::: lean thm:abc-snake
:::

La @fig:abc-snake mostra la costruzione di $\delta$, e un esempio in cui $\delta$ è un isomorfismo.

::: figure fig:abc-snake {fig=f6-abc-snake width=0.95}
Il lemma del serpente: un'applicazione tra righe esatte induce una successione esatta di sei termini attraverso i nuclei e i conuclei delle applicazioni verticali. A sinistra: le righe $A \to B \to C \to 0$ e $0 \to A' \to B' \to C'$ con applicazioni verticali $a$, $b$, $c$. L'applicazione di connessione $\delta \colon \ker c \to \operatorname{coker} a$ solleva $z$ a $y$ in $B$, manda $y$ con $b$ nell'immagine di $A'$, e prende la classe della controimmagine in $\operatorname{coker} a$. A destra: entrambe le righe sono $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$, e le applicazioni verticali sono $0$, $2$ e $0$. Ciascuno dei sei gruppi ha $2$ elementi, e $\delta$ è un isomorfismo. Il programma verifica che i quadrati commutano e che le righe sono esatte, verifica che $\delta$ non dipende dal sollevamento, e verifica l'esattezza nei quattro posti interni della successione.
:::

Seguono tre esempi.

1. *Moltiplicazione.* Siano entrambe le righe $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$, e sia ogni applicazione verticale la moltiplicazione per un intero dispari $n$. Su $\mathbb{Z}/2$ questa applicazione è $1$, e tutti e sei i gruppi tranne $\operatorname{coker} a = \operatorname{coker} b = \mathbb{Z}/n$ si annullano. La successione dice che $\mathbb{Z}/n \to \mathbb{Z}/n$ è un isomorfismo, ed è la moltiplicazione per $2$, che è invertibile modulo $n$.
2. *Interi modulo $6$.* In `TestSnakeZ6` entrambe le righe sono $0 \to \mathbb{Z}/2 \to \mathbb{Z}/6 \to \mathbb{Z}/3 \to 0$, e ogni applicazione verticale è la moltiplicazione per $k$. Per $k = 2$ i sei gruppi hanno ordini $2, 2, 1, 2, 2, 1$, e per $k = 3$ hanno ordini $1, 3, 3, 1, 3, 3$.
3. *Ordini.* In una successione esatta di gruppi finiti che inizia e finisce con $0$, il prodotto alternato degli ordini è $1$. Per righe esatte brevi di gruppi finiti, la successione a sei termini inizia e finisce con $0$. Quindi il rapporto $|\operatorname{coker} b| / |\ker b|$ è il prodotto degli stessi rapporti per $a$ e $c$.

Il pacchetto calcola $\delta$ su gruppi finiti provando ogni sollevamento.

::: algorithm alg:abc-snake (L'applicazione di connessione su gruppi finiti)
1. sia $z \in \ker c$, e poni $d$ uguale a «nessuno»
2. per ogni $y \in B$ con $p(y) = z$
3. | trova l'$x \in A'$ con $i'(x) = b(y)$; se non esiste, fallisci
4. | sia $e$ la classe di $x$ in $A' / \operatorname{im} a$
5. | se $d$ non è «nessuno» e $d \ne e$, fallisci; altrimenti poni $d = e$
6. restituisci $d$
:::

::: lean alg:abc-snake
:::

Il passo 3 cerca in $A'$, quindi il costo è di $O(|B| \, |A'|)$ valutazioni, più $O(|\operatorname{im} a|)$ addizioni per ogni classe nel passo 4. Un'esecuzione che non fallisce verifica che $\delta(z)$ non dipende dal sollevamento. Ecco il corpo del ciclo.

```go file=examples/F6/abelian/abelian.go region=snake
y := s.B.Src.Element(i)
if s.C.Src.Index(s.P.Apply(y)) != s.C.Src.Index(z) {
    continue // y is not a lift of z
}
by := s.B.Apply(y) // P2(b(y)) = c(P(y)) = c(z) = 0
x := -1            // the unique x in A2 with I2(x) = b(y)
for j := 0; j < s.I2.Src.Order(); j++ {
    if s.I2.Dst.Index(s.I2.Apply(s.I2.Src.Element(j))) == s.B.Dst.Index(by) {
        x = j
    }
}
if x < 0 {
    return 0, fmt.Errorf("abelian: b(y) is not in the image of I2")
}
cls := coset(s.A.Dst, imA, s.A.Dst.Element(x)) // δ(z) = x + im a
```

## Il lemma tre per tre

::: lemma lem:abc-three-by-three (Il lemma tre per tre) {lean="none: the proof is three diagram chases on modules with nine objects and twelve maps, or the snake lemma moved over from modules, over 150 lines in all"}
Si consideri un diagramma commutativo di $R$-moduli con tre righe $0 \to A_1 \to A_2 \to A_3 \to 0$, $0 \to B_1 \to B_2 \to B_3 \to 0$ e $0 \to C_1 \to C_2 \to C_3 \to 0$, e con colonne esatte $0 \to A_j \to B_j \to C_j \to 0$ per $j = 1, 2, 3$. Se le prime due righe sono esatte, allora la terza riga è esatta.
:::

::: proof
Applichiamo il @thm:abc-snake all'applicazione dalla prima riga alla seconda, con le applicazioni verticali $\alpha_j \colon A_j \to B_j$. Ciascun $\alpha_j$ è mono, quindi il suo nucleo è $0$, e il suo conucleo è $B_j \to C_j$. Le applicazioni tra i conuclei sono le applicazioni $C_1 \to C_2 \to C_3$ della terza riga, poiché il diagramma commuta e $B_j \to C_j$ è epi. La successione a sei termini è $0 \to 0 \to 0 \to C_1 \to C_2 \to C_3$, ed è esatta in $C_2$. L'esattezza in $C_1$ dice che $C_1 \to C_2$ è mono, poiché il suo nucleo è l'immagine di $\ker \alpha_3 = 0$. L'applicazione $B_2 \to B_3$ è epi, quindi $C_2 \to C_3$ è epi. Quindi $0 \to C_1 \to C_2 \to C_3 \to 0$ è esatta.
:::

Per esempio, siano le prime due righe entrambe $0 \to \mathbb{Z} \xrightarrow{i_1} \mathbb{Z}^2 \xrightarrow{p_2} \mathbb{Z} \to 0$, e sia ogni applicazione $\alpha_j$ la moltiplicazione per $2$. Le colonne sono $0 \to \mathbb{Z}^{n} \xrightarrow{2} \mathbb{Z}^{n} \to (\mathbb{Z}/2)^{n} \to 0$ per $n = 1, 2, 1$, e il lemma mostra che $0 \to \mathbb{Z}/2 \to (\mathbb{Z}/2)^2 \to \mathbb{Z}/2 \to 0$ è esatta.

::: check chk:abc-chase
1. Nel lemma dei cinque, quale ipotesi il punto 1 non usa?
2. Calcola $\delta$ per il diagramma del serpente con entrambe le righe $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ e le applicazioni verticali $0$, $0$, $0$.
3. Per le righe $0 \to \mathbb{Z} \xrightarrow{1} \mathbb{Z} \to 0 \to 0$ e le applicazioni verticali $3$, $3$, $0$, scrivi la successione a sei termini.
:::
