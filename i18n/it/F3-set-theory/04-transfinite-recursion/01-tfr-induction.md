---
title: Induzione transfinita
source: content/F3-set-theory/04-transfinite-recursion/01-tfr-induction.md
source_hash: "e8656d7e"
translator: agent
reviewed_by: ""
---

L'induzione forte su $\mathbb{N}$ (@thm:strong-induction) afferma: se una proprietà vale per $n$ ogni volta che vale per tutti i numeri minori di $n$, allora vale per ogni $n$. La dimostrazione usa solo il fatto che ogni insieme non vuoto di numeri naturali ha un elemento minimo. Ogni buon ordinamento ha questa proprietà, quindi la stessa dimostrazione funziona per ogni buon ordinamento e per la classe di tutti gli ordinali.

## Induzione su un buon ordinamento

Per un buon ordinamento $(W, <)$ e $a \in W$, il segmento $W_a = \{x \in W : x < a\}$ è l'insieme dei punti minori di $a$, come nella @def:wo-initial-segment.

::: theorem thm:tfr-induction (Induzione transfinita)
1. Sia $(W, <)$ un buon ordinamento e sia $A \subseteq W$. Supponiamo che per ogni $a \in W$, se $W_a \subseteq A$ allora $a \in A$. Allora $A = W$.
2. Sia $\varphi(x)$ una formula. Supponiamo che per ogni ordinale $\alpha$, se $\varphi(\beta)$ vale per ogni $\beta < \alpha$, allora vale $\varphi(\alpha)$. Allora $\varphi(\alpha)$ vale per ogni ordinale $\alpha$.
:::

::: proof
1. Supponiamo $A \ne W$. Allora $W \setminus A$ è un sottoinsieme non vuoto di $W$ e ha un elemento minimo $a$. Ogni $x < a$ appartiene ad $A$, poiché $a$ è minimo, quindi $W_a \subseteq A$. L'ipotesi dà $a \in A$, una contraddizione.
2. Supponiamo che $\varphi(\gamma)$ non valga per qualche ordinale $\gamma$. Per separazione, $S = \{\beta \in \gamma + 1 : \neg \varphi(\beta)\}$ è un insieme. È un insieme non vuoto di ordinali, poiché $\gamma \in S$, quindi ha un elemento minimo $\alpha$ per la @prop:wo-sup. Ogni $\beta < \alpha$ appartiene a $\gamma + 1$ e non a $S$, quindi $\varphi(\beta)$ vale. L'ipotesi dà $\varphi(\alpha)$, una contraddizione.
:::

::: lean thm:tfr-induction
:::

Il principio del teorema è l'**induzione transfinita**. L'ipotesi è il passo induttivo e non esiste un caso base separato. Per il punto minimo $a$ di $W$, il segmento $W_a$ è vuoto, quindi il passo per $a$ ti chiede di dimostrare $a \in A$ senza alcun aiuto.

Il punto 2 è un enunciato sulla classe di tutti gli ordinali, che non è un insieme (@thm:wo-burali-forti). Si tratta quindi di uno schema: un teorema per ogni formula $\varphi$. La dimostrazione si sposta nell'insieme $\gamma + 1$ per trovare un controesempio minimo, poiché la classe di tutti i controesempi può non essere un insieme.

## Tre casi

Nella pratica il passo per $\alpha$ si divide in tre casi, poiché ogni ordinale è $0$, un successore o un limite (@prop:wo-three-kinds).

::: proposition prop:tfr-induction-three (Induzione con tre casi)
Sia $\varphi(x)$ una formula. Supponiamo che
1. $\varphi(0)$ valga;
2. per ogni ordinale $\alpha$, $\varphi(\alpha)$ implichi $\varphi(\alpha + 1)$;
3. per ogni ordinale limite $\lambda$, se $\varphi(\beta)$ vale per ogni $\beta < \lambda$, allora valga $\varphi(\lambda)$.

Allora $\varphi(\alpha)$ vale per ogni ordinale $\alpha$.
:::

::: proof
Verifichiamo l'ipotesi del @thm:tfr-induction. Sia $\alpha$ un ordinale tale che $\varphi(\beta)$ valga per ogni $\beta < \alpha$. Se $\alpha = 0$, allora $\varphi(\alpha)$ vale per il punto 1. Se $\alpha = \beta + 1$, allora $\beta < \alpha$, quindi $\varphi(\beta)$ vale e il punto 2 dà $\varphi(\alpha)$. Se $\alpha$ è un limite, il punto 3 dà $\varphi(\alpha)$.
:::

::: lean prop:tfr-induction-three
:::

::: example ex:tfr-increasing (Le applicazioni crescenti crescono)
Sia $f$ una funzione di classe dagli ordinali agli ordinali strettamente crescente: $\alpha < \beta$ implica $f(\alpha) < f(\beta)$. Allora $\alpha \le f(\alpha)$ per ogni ordinale $\alpha$. Lo dimostriamo con il @thm:tfr-induction. Supponi $\beta \le f(\beta)$ per ogni $\beta < \alpha$. Per $\beta < \alpha$ si ha $\beta \le f(\beta) < f(\alpha)$. Quindi ogni elemento di $\alpha$ è minore di $f(\alpha)$, cioè $\alpha \subseteq f(\alpha)$, e $\alpha \le f(\alpha)$. Questo è il @lem:wo-increasing per la classe di tutti gli ordinali, e la Sezione 4.5 lo usa.
:::

::: pitfall
Non dimenticare il caso limite. Sia $\varphi(\alpha)$ l'enunciato «$\alpha$ è finito». Allora $\varphi(0)$ vale e $\varphi(\alpha)$ implica $\varphi(\alpha + 1)$. Ma $\varphi(\omega)$ non vale. I casi 1 e 2 raggiungono ogni numero naturale, e solo il caso 3 porta un enunciato oltre $\omega$.
:::

## L'induzione richiede un buon ordinamento

La dimostrazione del punto 1 usa un fatto: ogni sottoinsieme non vuoto di $W$ ha un elemento minimo. Senza di esso il principio non vale. Su $\mathbb{Z}$ con il suo ordine, sia $A = \emptyset$. Per ogni $a \in \mathbb{Z}$, l'insieme degli interi minori di $a$ non è un sottoinsieme di $A$, quindi l'ipotesi vale per ogni $a$. Ma $A \ne \mathbb{Z}$. La sezione successiva mostra che non serve un ordine lineare: basta un elemento minimo in ogni sottoinsieme non vuoto.

::: check chk:tfr-induction
1. Sia $W = \omega + 1$. Quali elementi $a$ di $W$ soddisfano $W_a = \emptyset$? Quali soddisfano $W_a = \omega$?
2. Sia $F$ una funzione di classe sugli ordinali con $F(\alpha) = \bigcup \{F(\beta) + 1 : \beta < \alpha\}$. Dimostra per induzione che $F(\alpha) = \alpha$.
3. Dove la dimostrazione del punto 2 del @thm:tfr-induction usa la separazione? Perché non prende la classe di tutti i controesempi?
:::
