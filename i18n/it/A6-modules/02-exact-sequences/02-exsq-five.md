---
title: Il lemma dei cinque
source: content/A6-modules/02-exact-sequences/02-exsq-five.md
source_hash: "faa619e8"
translator: agent
reviewed_by: ""
---

## Inseguire un elemento

Un inseguimento nel diagramma dimostra un enunciato sulle applicazioni di un diagramma seguendo un elemento. Ogni passo usa un fatto: un quadrato commuta, una riga è esatta in un punto, oppure un'applicazione è iniettiva o suriettiva. Il primo risultato di questo tipo confronta i termini centrali di due successioni esatte brevi.

::: proposition prop:exsq-short-five (Il lemma dei cinque breve)
In un'applicazione tra successioni esatte brevi, come nell'@eq:exsq-ses-map, se $a$ e $c$ sono isomorfismi, allora anche $b$ lo è.
:::

::: proof
Iniettiva: sia $b(y) = 0$. Allora $c(g(y)) = g'(b(y)) = 0$, quindi $g(y) = 0$, poiché $c$ è iniettiva. Per l'esattezza $y = f(x)$ per un certo $x \in A$. Allora $f'(a(x)) = b(f(x)) = 0$, e $f'$ e $a$ sono iniettive, quindi $x = 0$ e $y = 0$.

Suriettiva: sia $y' \in B'$. Poiché $c$ e $g$ sono suriettive, $g'(y') = c(g(y))$ per un certo $y \in B$. Allora $g'(y' - b(y)) = g'(y') - c(g(y)) = 0$, quindi $y' - b(y) = f'(x')$ per un certo $x' \in A'$, e $x' = a(x)$ poiché $a$ è suriettiva. Dunque $y' = b(y) + f'(a(x)) = b(y + f(x))$.
:::

::: lean prop:exsq-short-five
:::

Il lemma richiede l'applicazione $b$. Due successioni esatte brevi con gli stessi estremi possono avere termini centrali non isomorfi: $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ e $0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$ (@ex:modh-split). Nessuna $b$ rende commutativo il diagramma con le applicazioni identità agli estremi.

## Il lemma dei cinque

La forma generale, il **lemma dei cinque**, ha due righe di cinque moduli.

::: theorem thm:exsq-five (Il lemma dei cinque)
Sia
$$ \begin{array}{ccccccccc} A_1 & \xrightarrow{f_1} & A_2 & \xrightarrow{f_2} & A_3 & \xrightarrow{f_3} & A_4 & \xrightarrow{f_4} & A_5 \\ \downarrow \alpha & & \downarrow \beta & & \downarrow \gamma & & \downarrow \delta & & \downarrow \varepsilon \\ B_1 & \xrightarrow{g_1} & B_2 & \xrightarrow{g_2} & B_3 & \xrightarrow{g_3} & B_4 & \xrightarrow{g_4} & B_5 \end{array} $$
un diagramma commutativo di $R$-moduli sinistri con righe esatte.

1. Se $\beta$ e $\delta$ sono iniettive e $\alpha$ è suriettiva, allora $\gamma$ è iniettiva.
2. Se $\beta$ e $\delta$ sono suriettive e $\varepsilon$ è iniettiva, allora $\gamma$ è suriettiva.

Quindi se $\alpha$, $\beta$, $\delta$ e $\varepsilon$ sono isomorfismi, allora $\gamma$ è un isomorfismo.
:::

::: proof
Il punto 1 è l'inseguimento nel diagramma della @fig:exsq-five-chase. Sia $x \in A_3$ con $\gamma(x) = 0$.

1. $\delta(f_3(x)) = g_3(\gamma(x)) = 0$, e $\delta$ è iniettiva, quindi $f_3(x) = 0$.
2. La riga superiore è esatta in $A_3$, quindi $x = f_2(y)$ per un certo $y \in A_2$.
3. $g_2(\beta(y)) = \gamma(f_2(y)) = 0$, e la riga inferiore è esatta in $B_2$, quindi $\beta(y) = g_1(z)$ per un certo $z \in B_1$. Poiché $\alpha$ è suriettiva, $z = \alpha(w)$ per un certo $w \in A_1$.
4. $\beta(f_1(w)) = g_1(\alpha(w)) = \beta(y)$, e $\beta$ è iniettiva, quindi $y = f_1(w)$. Allora $x = f_2(f_1(w)) = 0$, poiché la riga superiore è esatta in $A_2$.

Il punto 2 è un inseguimento nel diagramma della stessa lunghezza nella direzione opposta (@exr:exsq-five-onto).
:::

::: lean thm:exsq-five
:::

::: figure fig:exsq-five-chase {fig=a6-exsq-five-chase width=0.95}
L'inseguimento nel diagramma che mostra che $\gamma$ è iniettiva nel lemma dei cinque. Prendiamo $x$ in $A_3$ con $\gamma x = 0$. Passo 1: $\delta(f_3 x) = 0$, quindi $f_3 x = 0$. Passo 2: $x = f_2 y$. Passo 3: $\beta y = g_1 z$ con $z = \alpha w$. Passo 4: $\beta(f_1 w) = \beta y$, quindi $y = f_1 w$ e $x = f_2 f_1 w = 0$.
:::

Il lemma dei cinque breve è il caso $A_1 = A_5 = B_1 = B_5 = 0$, con $\beta = a$, $\gamma = b$ e $\delta = c$. Ogni punto usa solo metà delle condizioni, e le due metà sono i due punti del lemma dei quattro (@exr:exsq-four-lemma).

::: pitfall pit:exsq-five-hypotheses (Applicazioni esterne che non sono isomorfismi)
Le condizioni sulle applicazioni esterne non possono essere omesse. Prendi le righe $0 \to \mathbb{Z} \xrightarrow{1} \mathbb{Z} \to 0 \to 0$ e $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ con $a = 1$, $b = 2$ e $c = 0$. Entrambi i quadrati commutano: $b \cdot 1 = 2 = 2 \cdot a$, ed entrambi i cammini verso $\mathbb{Z}/2$ sono nulli. Qui $a$ è un isomorfismo e $c$ è iniettiva ma non suriettiva, e $b$ non è suriettiva.
:::

::: check chk:exsq-five
1. Nel lemma dei cinque breve, quali condizioni su $a$ e $c$ usa la dimostrazione che $b$ è suriettiva?
2. Un'applicazione tra successioni esatte brevi ha $a$ e $b$ isomorfismi. Anche $c$ è per forza un isomorfismo?
3. Nell'avvertenza qui sopra, trova il nucleo e il conucleo di ciascuna tra $a$, $b$ e $c$.
:::
