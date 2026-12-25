---
title: Ricorsione con tre casi
source: content/F3-set-theory/04-transfinite-recursion/04-tfr-three-cases.md
source_hash: "acbd9aff"
translator: agent
reviewed_by: ""
---

La maggior parte delle definizioni per ricorsione transfinita non usa l'intero $F \restriction \alpha$ a ogni passo. Assegnano $F(0)$, ricavano $F(\alpha + 1)$ da $F(\alpha)$, e assegnano $F(\lambda)$ in un limite $\lambda$ a partire da tutti i valori precedenti, spesso come loro estremo superiore. Questa sezione mostra che una tale definizione è un caso del @thm:tfr-recursion.

## I tre casi

::: proposition prop:tfr-three-cases (Ricorsione con tre casi)
Sia $a$ un insieme e siano $G_1$ e $G_2$ funzioni di classe su tutti gli insiemi. Esiste esattamente una funzione di classe $F$ sugli ordinali tale che
1. $F(0) = a$;
2. $F(\alpha + 1) = G_1(F(\alpha))$ per ogni ordinale $\alpha$;
3. $F(\lambda) = G_2(F \restriction \lambda)$ per ogni ordinale limite $\lambda$.
:::

::: proof
Definiamo una funzione di classe $G$ per casi su un insieme $g$:
$$ G(g) = \begin{cases} a & \text{se } g = \emptyset , \\ G_1(g(\beta)) & \text{se } g \text{ è una funzione con dominio } \beta + 1 , \\ G_2(g) & \text{se } g \text{ è una funzione il cui dominio è un ordinale limite} , \\ \emptyset & \text{altrimenti} . \end{cases} $$
I casi non si sovrappongono, per la @prop:wo-three-kinds, quindi una formula della teoria degli insiemi definisce $G$. Sia $F$ la funzione del @thm:tfr-recursion per $G$. Allora $F \restriction 0 = \emptyset$, quindi $F(0) = a$. La funzione $F \restriction (\alpha + 1)$ ha dominio $\alpha + 1$, quindi $F(\alpha + 1) = G_1(F(\alpha))$. Per un limite $\lambda$, $F(\lambda) = G_2(F \restriction \lambda)$. L'unicità segue dalla @prop:tfr-induction-three, come nella @prop:tfr-recursion-unique.
:::

::: lean prop:tfr-three-cases
:::

La @fig:tfr-three-cases mostra la regola limite più comune, $G_2(g) = \sup \operatorname{ran} g$, per una funzione i cui valori sono ordinali. Allora $F(\lambda) = \sup_{\beta < \lambda} F(\beta)$, il minimo ordinale maggiore o uguale a tutti i valori precedenti.

::: figure fig:tfr-three-cases {fig=f3-tfr-three-cases width=0.7}
Una funzione $F$ definita con tre casi, sugli ordinali fino a $\omega + 2$. I valori $F(0), F(1), F(2), \dots$ crescono. Al limite $\omega$ il valore è il loro estremo superiore, in colore, e usa tutti i valori precedenti in una volta. Dopo il limite, ogni valore dipende di nuovo dal precedente.
:::

## Esempi

::: example ex:tfr-iterates (Iterate di una funzione)
Sia $f$ una funzione di classe dagli ordinali agli ordinali e sia $\alpha_0$ un ordinale. Per la @prop:tfr-three-cases esiste esattamente una $F$ tale che
$$ F(0) = \alpha_0 , \qquad F(\beta + 1) = f(F(\beta)) , \qquad F(\lambda) = \sup_{\beta < \lambda} F(\beta) . $$
Per un numero naturale $n$, $F(n) = f^n(\alpha_0)$, il risultato che si ottiene applicando $n$ volte $f$ ad $\alpha_0$. Il valore $F(\omega)$ è l'estremo superiore di tutti questi. L'iterazione continua oltre $\omega$: $F(\omega + 1) = f(F(\omega))$, e così via. La Sezione 4.5 usa i primi $\omega$ passi.
:::

::: example ex:tfr-ordinal-sum (La somma degli ordinali)
Fissa un ordinale $\alpha$. Con $a = \alpha$, $G_1(\gamma) = \gamma + 1$ e $G_2$ l'estremo superiore dell'immagine, la @prop:tfr-three-cases dà la funzione $\beta \mapsto \alpha + \beta$:
$$ \alpha + 0 = \alpha , \qquad \alpha + (\beta + 1) = (\alpha + \beta) + 1 , \qquad \alpha + \lambda = \sup_{\beta < \lambda} (\alpha + \beta) . $$
La seconda regola coincide con il successore della @def:wo-successor per $\beta = 0$, poiché $\alpha + 1 = (\alpha + 0) + 1$. Ecco due somme. La prima: $1 + n = n + 1$ per ogni numero naturale $n$, per induzione, quindi $1 + \omega = \sup_{n < \omega} (n + 1) = \omega$. La seconda: $\omega + 1$ è il successore di $\omega$, quindi $\omega + 1 > \omega$. Quindi $1 + \omega \ne \omega + 1$, e la somma degli ordinali non è commutativa. Il Capitolo 5 studia questa somma e dimostra che è il tipo d'ordine di un buon ordinamento posto dopo un altro.
:::

::: example ex:tfr-stages (Gli stadi dell'universo)
Con $a = \emptyset$, $G_1(x) = \mathcal{P}(x)$ e $G_2(g) = \bigcup \operatorname{ran} g$, la proposizione dà gli insiemi
$$ V_0 = \emptyset , \qquad V_{\alpha + 1} = \mathcal{P}(V_\alpha) , \qquad V_\lambda = \bigcup_{\beta < \lambda} V_\beta . $$
Per un numero naturale $n$, $V_n$ è l'insieme $H_n$ della @sec:zfc-hereditarily-finite, e $V_\omega$ è l'insieme $\mathrm{HF}$ degli insiemi ereditariamente finiti. Il Capitolo 10 dimostra che ogni insieme appartiene a qualche $V_\alpha$.
:::

::: pitfall
La regola limite deve essere data. Le regole $F(0) = 0$ e $F(\alpha + 1) = F(\alpha) + 1$ definiscono $F$ solo su $\omega$, poiché nessuna regola raggiunge $\omega$. Due scelte della regola limite danno due funzioni diverse: con l'estremo superiore, $F(\omega) = \omega$; con $F(\lambda) = 0$ a ogni limite, $F(\omega) = 0$ e $F(\omega + 1) = 1$.
:::

::: check chk:tfr-three-cases
1. Sia $F(0) = 0$, $F(\alpha + 1) = F(\alpha) + 1$ e $F(\lambda) = \sup_{\beta < \lambda} F(\beta)$. Dimostra che $F(\alpha) = \alpha$ per ogni $\alpha$.
2. Calcola $2 + \omega$ e $\omega + 2$ con le regole dell'@ex:tfr-ordinal-sum. Sono uguali?
3. Nella dimostrazione della @prop:tfr-three-cases, quanto vale $G(g)$ per $g = \{(0, 5)\}$, la funzione con dominio $1$ e valore $5$?
:::
