---
title: Il lemma del serpente
source: content/A6-modules/02-exact-sequences/03-exsq-snake.md
source_hash: "3e1bd946"
translator: agent
reviewed_by: ""
---

## L'enunciato

Prendiamo un'applicazione tra righe esatte come nell'@eq:exsq-ses-map. Le applicazioni $a$, $b$ e $c$ hanno nuclei e conuclei, e le applicazioni delle righe inducono applicazioni tra di essi. Se $a(x) = 0$, allora $b(f(x)) = f'(a(x)) = 0$, quindi $f$ manda $\ker a$ in $\ker b$, e analogamente $g$ manda $\ker b$ in $\ker c$. Sui conuclei, $f'$ manda $\operatorname{im} a$ in $\operatorname{im} b$, quindi induce $\bar f': \operatorname{coker} a \to \operatorname{coker} b$, e $g'$ induce $\bar g': \operatorname{coker} b \to \operatorname{coker} c$. Il **lemma del serpente** unisce le due righe di tre termini con un'applicazione in più.

::: theorem thm:exsq-snake (Il lemma del serpente)
Sia
$$ \begin{array}{ccccccccc} & & A & \xrightarrow{f} & B & \xrightarrow{g} & C & \to & 0 \\ & & \downarrow a & & \downarrow b & & \downarrow c & & \\ 0 & \to & A' & \xrightarrow{f'} & B' & \xrightarrow{g'} & C' & & \end{array} $$
un diagramma commutativo di $R$-moduli sinistri con righe esatte. Esiste un omomorfismo $\delta: \ker c \to \operatorname{coker} a$ tale che
$$ \ker a \xrightarrow{\ f\ } \ker b \xrightarrow{\ g\ } \ker c \xrightarrow{\ \delta\ } \operatorname{coker} a \xrightarrow{\ \bar f'\ } \operatorname{coker} b \xrightarrow{\ \bar g'\ } \operatorname{coker} c $$ {#eq:exsq-snake}
è esatta. Se $f$ è iniettiva, lo è anche $\ker a \to \ker b$. Se $g'$ è suriettiva, lo è anche $\operatorname{coker} b \to \operatorname{coker} c$.
:::

::: lean thm:exsq-snake
:::

Per righe esatte brevi valgono entrambe le condizioni aggiuntive, e l'@eq:exsq-snake diventa una successione esatta di sei termini con $0$ a ogni estremità. La @fig:exsq-opening disegna la successione come un serpente che percorre i nuclei, scende attraverso il diagramma e percorre i conuclei.

## L'omomorfismo di connessione

L'applicazione $\delta$ è costruita in quattro passi, illustrati nella @fig:exsq-snake-chase. Sia $z \in \ker c$.

1. Poiché $g$ è suriettiva, scegliamo $y \in B$ tale che $g(y) = z$.
2. Allora $g'(b(y)) = c(g(y)) = c(z) = 0$.
3. Per l'esattezza della riga inferiore, $b(y) = f'(x)$ per un $x \in A'$, unico poiché $f'$ è iniettiva.
4. Poniamo $\delta(z) = x + \operatorname{im} a$, la classe di $x$ in $\operatorname{coker} a$.

L'applicazione $\delta$ è l'**omomorfismo di connessione** del diagramma.

::: figure fig:exsq-snake-chase {fig=a6-exsq-snake-chase width=0.9}
L'applicazione di connessione in quattro passi. 1: prendiamo $z$ in $\ker c$. 2: solleva $z$ a un $y$ in $B$ con $g(y) = z$. 3: $b(y)$ va in $g'(b(y)) = 0$ in $C'$, quindi $b(y) = f'(x)$ per un certo $x$ in $A'$. 4: $\delta(z)$ è la classe di $x$ in $\operatorname{coker} a$.
:::

La scelta nel passo 1 non cambia la classe. Un altro sollevamento è $y_1 = y + f(u)$ per un qualche $u \in A$, poiché $y_1 - y \in \ker g = \operatorname{im} f$. Allora $b(y_1) = f'(x) + b(f(u)) = f'(x + a(u))$, quindi $y_1$ dà $x + a(u)$, che ha la stessa classe di $x$. L'applicazione $\delta$ è un omomorfismo: se $y_1$ e $y_2$ sollevano $z_1$ e $z_2$, allora $y_1 + y_2$ solleva $z_1 + z_2$ e $ry_1$ solleva $rz_1$, e il passo 3 è lineare.

::: proof
Dimostriamo l'esattezza in $\ker c$ e in $\operatorname{coker} a$, i due punti in cui interviene $\delta$. Gli altri punti sono lasciati all'@exr:exsq-snake-ends.

In $\ker c$. Se $z = g(y)$ con $y \in \ker b$, usa questo $y$ nel passo 1: allora $b(y) = 0$, quindi $x = 0$ e $\delta(z) = 0$. Viceversa, sia $\delta(z) = 0$. Allora l'$x$ del passo 3 è $a(u)$ per un qualche $u \in A$. L'elemento $y - f(u)$ solleva anch'esso $z$, e $b(y - f(u)) = f'(x) - f'(a(u)) = 0$. Quindi $z$ è l'immagine di $y - f(u) \in \ker b$.

In $\operatorname{coker} a$. Se $\delta(z)$ è la classe di $x$, allora $f'(x) = b(y)$ appartiene a $\operatorname{im} b$, quindi $\bar f'$ manda la classe di $x$ in $0$. Viceversa, supponiamo che $\bar f'$ mandi la classe di $x \in A'$ in $0$, cioè $f'(x) = b(y)$ per un qualche $y \in B$. Allora $c(g(y)) = g'(b(y)) = g'(f'(x)) = 0$, quindi $z = g(y)$ appartiene a $\ker c$, e i passi da 1 a 4 con questo $y$ danno la classe di $x$ come $\delta(z)$.
:::

## Un esempio sugli interi

Siano $m, n \geq 1$ e sia $d = \gcd(m, n)$. La moltiplicazione per $n$ sulla successione $0 \to \mathbb{Z} \xrightarrow{m} \mathbb{Z} \to \mathbb{Z}/m \to 0$ è un'applicazione tra successioni esatte brevi (@ex:exsq-multiplication). Su $\mathbb{Z}$ ha nucleo $0$ e conucleo $\mathbb{Z}/n$. Su $\mathbb{Z}/m$ il nucleo è l'insieme degli $x$ con $m \mid nx$, che ha $d$ elementi, e la sua immagine $(n\mathbb{Z} + m\mathbb{Z})/m\mathbb{Z} = d\mathbb{Z}/m\mathbb{Z}$ ha $m/d$ elementi, quindi il suo conucleo è $\mathbb{Z}/d$. La successione del serpente è
$$ 0 \to 0 \to 0 \to \mathbb{Z}/d \xrightarrow{\ \delta\ } \mathbb{Z}/n \xrightarrow{\ m\ } \mathbb{Z}/n \to \mathbb{Z}/d \to 0 . $$
L'applicazione centrale è la moltiplicazione per $m$, poiché $\bar f'$ è indotta dalla prima applicazione della riga. Quindi il lemma del serpente dice che $\delta$ è iniettiva, con immagine il nucleo della moltiplicazione per $m$ su $\mathbb{Z}/n$. La @fig:exsq-snake-example disegna il caso $m = 4$, $n = 2$.

::: figure fig:exsq-snake-example {fig=a6-exsq-snake-example width=0.95}
Il lemma del serpente per la moltiplicazione per $2$ su $0 \to \mathbb{Z} \xrightarrow{4} \mathbb{Z} \to \mathbb{Z}/4 \to 0$. I nuclei sono $0$, $0$ e $\{0, 2\}$, e i tre conuclei hanno ordine $2$. L'applicazione di connessione manda $2$ in $1$, l'applicazione tra i primi due conuclei è $0$, e l'ultima applicazione è un isomorfismo. Quindi i sei termini sono $0 \to 0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$.
:::

Nel diagramma, $z = 2$ si solleva in $y = 2$, poi $b(y) = 4 = f'(1)$, e $\delta(2)$ è la classe di $1$ in $\mathbb{Z}/2$.

## Calcolo del serpente

Per gruppi abeliani finiti ogni passo si può eseguire per ricerca, e il risultato si può verificare.

::: algorithm alg:exsq-snake (Il serpente di gruppi abeliani finiti)
Ingressi: gruppi abeliani finiti $A, B, C, A', B', C'$, scritti come somme di gruppi ciclici, e gli omomorfismi di un'applicazione tra successioni esatte brevi, ciascuno dato dalle immagini dei generatori. Uscita: i sei termini dell'@eq:exsq-snake e l'applicazione $\delta$.

1. Verifica che le righe siano esatte brevi e che i quadrati commutino.
2. Elenca i nuclei di $a$, $b$, $c$ testando ogni elemento, ed elenca i conuclei tramite l'elemento minore di ogni classe laterale dell'immagine.
3. Per ogni $z \in \ker c$, cerca in $B$ un $y$ con $g(y) = z$, e cerca in $A'$ un $x$ con $f'(x) = b(y)$. Sia $\delta(z)$ l'elemento minore di $x + \operatorname{im} a$.
4. Verifica l'esattezza in ciascuno dei sei termini.
:::

::: lean alg:exsq-snake
:::

Il ciclo del passo 3 in `examples/A6/exact`:

```go file=examples/A6/exact/exact.go region=snake
imA := a.Image()
for _, z := range s.KerC {
    var y int // 1. lift z to y in B, with g(y) = z
    for y = 0; g.Apply(y) != z; y++ {
    }
    w := b.Apply(y) // 2. g2(b(y)) = c(z) = 0, so w lies in f2(A')
    var x int       // 3. find x in A' with f2(x) = w
    for x = 0; f2.Apply(x) != w; x++ {
    }
    s.Delta[z] = rep(a.To, imA, x) // 4. delta(z) is the class of x
}
```

I test verificano tre diagrammi, ciascuno con la moltiplicazione per $2$ come applicazione verticale. Su $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ i sei termini hanno ordine $2$ e $\delta(1) = 1$. Su $0 \to \mathbb{Z}/3 \to \mathbb{Z}/9 \to \mathbb{Z}/3 \to 0$ la moltiplicazione è un isomorfismo e i sei termini sono nulli. Il terzo diagramma è la moltiplicazione per $2$ sulla successione spezzata con termine centrale $\mathbb{Z}/2 \oplus \mathbb{Z}/2$, con ordini $2, 4, 2, 2, 4, 2$ e $\delta = 0$. In ogni caso gli ordini soddisfano $|\ker a| \, |\ker c| \, |\operatorname{coker} b| = |\ker b| \, |\operatorname{coker} a| \, |\operatorname{coker} c|$, come dimostra la @sec:exsq-index per ogni successione esatta di gruppi finiti.

::: check chk:exsq-snake
1. Nel passo 3, perché $x$ è unico?
2. Per la successione spezzata $0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$ e la moltiplicazione per $2$, perché $\delta = 0$?
3. Usa l'esempio con $m = 6$, $n = 4$ per trovare $d$ e i sei termini.
:::
