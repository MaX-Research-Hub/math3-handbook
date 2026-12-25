---
title: La proprietà archimedea e la densità dei razionali
source: content/N1-calculus/01-real-numbers/04-archimedean.md
source_hash: "51115b75"
translator: agent
reviewed_by: ""
---

La prima conseguenza della completezza sembra troppo ovvia per richiedere una dimostrazione: i numeri naturali non sono limitati superiormente in $\mathbb{R}$. Tuttavia gli assiomi di un campo ordinato non la danno da soli. Esistono campi ordinati con un elemento maggiore di ogni numero naturale (@rem:reals-non-archimedean), e in un tale campo la successione $1, \tfrac12, \tfrac13, \dots$ non tende a 0. La dimostrazione in $\mathbb{R}$ usa l'estremo superiore.

::: theorem thm:reals-archimedean (Proprietà archimedea)
Per ogni numero reale $x$ esiste un numero naturale $n$ tale che $n > x$.
:::

::: proof
Supponiamo che nessun numero naturale superi $x$, cioè che $n \le x$ per ogni $n \in \mathbb{N}$. Allora $\mathbb{N}$ è non vuoto e limitato superiormente, e per la completezza ha un estremo superiore $s$. Il numero $s - 1$ è minore di $s$, quindi non è un maggiorante di $\mathbb{N}$, e qualche $n \in \mathbb{N}$ soddisfa $n > s - 1$. Allora $n + 1 > s$, e $n + 1$ è un numero naturale. Ciò contraddice la scelta di $s$ come maggiorante di $\mathbb{N}$.
:::

::: lean thm:reals-archimedean
:::

Questa è la **proprietà archimedea** di $\mathbb{R}$. Nella forma più comune confronta due lunghezze. Siano $a > 0$ e $b$ reali. Applicando il teorema a $x = b / a$ si ottiene un $n$ con $n > b/a$, quindi $na > b$. Per quanto corto sia il passo $a$ e per quanto lontano sia $b$, un numero abbastanza grande di passi di lunghezza $a$ supera $b$. Archimede usava questa regola per lunghezze e aree, e la @fig:reals-archimedes la illustra.

::: figure fig:reals-archimedes {fig=n1-archimedes width=1}
La proprietà archimedea. Passi di lunghezza $a = 0.7$ messi in fila a partire da 0 superano il punto $b = 4.5$: sei passi arrivano a $4.2 < b$, e il settimo arriva a $4.9 > b$.
:::

La forma che l'analisi usa più spesso è quella con $a = \varepsilon$ e $b = 1$.

::: corollary cor:reals-one-over-n (Reciproci piccoli)
Per ogni $\varepsilon > 0$ esiste un numero naturale $n \ge 1$ tale che $1/n < \varepsilon$. Allora $1/m < \varepsilon$ per ogni $m \ge n$.
:::

::: proof
Il @thm:reals-archimedean fornisce un $n$ con $n > 1/\varepsilon$, e $n \ge 1$ perché $1/\varepsilon > 0$. Il punto 5 della @prop:reals-order-rules trasforma $n > 1/\varepsilon$ in $1/n < \varepsilon$. Per $m \ge n$ si ha $1/m \le 1/n < \varepsilon$.
:::

Per $\varepsilon = 0.003$ serve $n > 1/0.003 = 333.3$, quindi $n = 334$ va bene, così come ogni $n$ più grande. Questo corollario completa il punto 2 dell'@ex:reals-sup-examples: $\sup \{1 - 1/n\} = 1$.

## Parte intera

::: definition def:reals-integer-part (Parte intera)
La **parte intera** di un numero reale $x$ è il più grande intero $k$ tale che $k \le x$. Si scrive $\lfloor x \rfloor$. È l'unico intero tale che
$$ \lfloor x \rfloor \le x < \lfloor x \rfloor + 1 . $$
:::

Per esempio $\lfloor 2.7 \rfloor = 2$, $\lfloor 5 \rfloor = 5$ e $\lfloor -2.7 \rfloor = -3$. Sulla retta, $\lfloor x \rfloor$ è l'intero all'estremo sinistro dell'intervallo di lunghezza 1 che contiene $x$.

La definizione richiede di dimostrare che un tale intero massimo esiste. L'insieme $K = \{ k \in \mathbb{Z} : k \le x \}$ è limitato superiormente da $x$. È non vuoto: per il @thm:reals-archimedean qualche $m \in \mathbb{N}$ soddisfa $m > -x$, e allora $-m \in K$. Un insieme non vuoto di interi limitato superiormente ha un elemento massimo; ciò segue dal principio del buon ordinamento di $\mathbb{N}$ (F1, Capitolo 7). Sia $k$ il massimo di $K$. Allora $k \le x$, e $k + 1 \notin K$, quindi $x < k + 1$. Due interi $k$ e $k'$ con questa proprietà soddisfano $\lvert k - k' \rvert < 1$, quindi sono uguali.

## Razionali tra due reali

I razionali hanno buchi, ma sono ovunque in $\mathbb{R}$: ogni intervallo di lunghezza positiva, per quanto corto, contiene un razionale.

::: definition def:reals-dense (Insieme denso)
Un sottoinsieme $D$ di $\mathbb{R}$ è **denso** in $\mathbb{R}$ se per ogni coppia di reali $x < y$ esiste un $d \in D$ con $x < d < y$.
:::

::: theorem thm:reals-rationals-dense (Densità dei razionali)
L'insieme $\mathbb{Q}$ è denso in $\mathbb{R}$: per ogni coppia di reali $x < y$ esiste un razionale $q$ con $x < q < y$.
:::

::: proof
L'idea è una griglia di passo $1/n$, più fine della distanza $y - x$. Per il @cor:reals-one-over-n esiste un $n \ge 1$ con $1/n < y - x$, cioè $nx + 1 < ny$. Sia $m = \lfloor nx \rfloor + 1$. Allora $m - 1 \le nx < m$, quindi
$$ nx < m \le nx + 1 < ny . $$
Dividiamo per $n$: $x < m/n < y$. Quindi $q = m/n$ va bene.
:::

La @fig:reals-rational-between illustra la dimostrazione. I punti della griglia $m/n$ distano $1/n$ l'uno dall'altro, e il tratto da $x$ a $y$ è più lungo di $1/n$, quindi la griglia non può scavalcarlo.

::: figure fig:reals-rational-between {fig=n1-rational-between width=1}
Un razionale tra $x = 0.41$ e $y = 0.58$. La distanza è $0.17 > 1/6$, quindi la griglia di passo $1/6$ ha un punto al suo interno. Il primo punto della griglia a destra di $x$ è $m/n = 3/6 = 1/2$.
:::

::: example ex:reals-rational-between (Un razionale in un intervallo corto)
Siano $x = 0.71$ e $y = 0.74$. La distanza è $0.03$, e $1/34 \approx 0.0294 < 0.03$, quindi $n = 34$ va bene. Allora $nx = 24.14$, $m = \lfloor 24.14 \rfloor + 1 = 25$, e $q = 25/34 \approx 0.7353$, che sta tra $0.71$ e $0.74$. Anche un denominatore più piccolo potrebbe funzionare (qui $3/4$ no, ma $5/7 \approx 0.714$ sì); la dimostrazione fornisce un razionale, non necessariamente il più semplice.
:::

Applica di nuovo il teorema a $x < q$ e a $q < y$. Così trovi altri due razionali, e così via, quindi ogni intervallo di lunghezza positiva contiene infiniti razionali. L'@exr:reals-irrationals-dense mostra che anche gli irrazionali sono densi.

::: remark rem:reals-non-archimedean (Un campo ordinato non archimedeo)
Sia $F$ l'insieme delle frazioni $p(t)/q(t)$ di polinomi a coefficienti reali, con $q \neq 0$. Chiama positiva una tale frazione quando i coefficienti direttori di $p$ e $q$ hanno lo stesso segno. Con questo ordine, $F$ è un campo ordinato, e $t - n$ è positivo per ogni $n \in \mathbb{N}$, quindi $t > n$ per ogni $n$. In $F$ i numeri naturali sono limitati superiormente da $t$, e $1/t$ è un elemento positivo minore di ogni $1/n$. Quindi $F$ è un campo ordinato in cui il @thm:reals-archimedean non vale, e per la dimostrazione qui sopra non è completo. L'@exr:reals-rational-functions verifica i dettagli.
:::

::: check chk:archimedean
1. Trova il minimo $n$ tale che $1/n < 0.0007$.
2. Calcola $\lfloor -0.5 \rfloor$, $\lfloor 7 \rfloor$ e $\lfloor 10/3 \rfloor$.
3. Segui la dimostrazione del @thm:reals-rationals-dense per $x = 0.2$ e $y = 0.25$. Quali $n$ e $m$ ottieni?
:::
