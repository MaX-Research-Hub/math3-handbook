---
title: Successori, limiti e il paradosso di Burali-Forti
source: content/F3-set-theory/03-well-orders-ordinals/06-wo-burali-forti.md
source_hash: "0af95dd5"
translator: agent
reviewed_by: ""
---

Ogni numero naturale ha un successivo. Anche ogni ordinale ne ha uno, quindi la fila degli ordinali non finisce mai. Ma la fila contiene anche punti come $\omega$, prima dei quali non c'è un ordinale immediatamente precedente. Questa sezione classifica gli ordinali in tre tipi e poi mostra che gli ordinali sono troppi per formare un insieme.

## Successori

::: definition def:wo-successor (Ordinale successore)
Il *successore* di un ordinale $\alpha$ è $\alpha + 1 = \alpha \cup \{\alpha\}$. Un ordinale $\beta$ è un **ordinale successore** se $\beta = \alpha + 1$ per qualche ordinale $\alpha$.
:::

::: lean def:wo-successor
:::

::: proposition prop:wo-successor-least (Il successore è l'ordinale successivo)
Per ogni ordinale $\alpha$, l'insieme $\alpha + 1$ è un ordinale, $\alpha < \alpha + 1$ e non esiste alcun ordinale $\beta$ con $\alpha < \beta < \alpha + 1$.
:::

::: proof
L'insieme $\alpha \cup \{\alpha\}$ è un insieme di ordinali. È transitivo: un elemento di $\alpha$ ha i suoi elementi in $\alpha$, e gli elementi di $\alpha$ stanno in $\alpha \cup \{\alpha\}$. Quindi è un ordinale per la @prop:wo-sup. Contiene $\alpha$, dunque $\alpha < \alpha + 1$. Se $\beta \in \alpha + 1$, allora $\beta \in \alpha$ oppure $\beta = \alpha$, cioè $\beta \le \alpha$. Quindi nessun $\beta$ sta strettamente in mezzo fra i due.
:::

::: lean prop:wo-successor-least
:::

Per un numero naturale $n$, il successore $n \cup \{n\}$ è $n + 1$, come nel Capitolo 2. Il successore di $\omega$ è $\omega + 1$, l'ordinale dell'@ex:wo-order-types. L'applicazione $\alpha \mapsto \alpha + 1$ è iniettiva: $\alpha$ è l'elemento massimo di $\alpha + 1$, quindi si può risalire da $\alpha + 1$.

## Limiti

::: definition def:wo-limit (Ordinale limite)
Un **ordinale limite** è un ordinale che non è né $0$ né un successore.
:::

::: lean def:wo-limit
:::

::: proposition prop:wo-three-kinds (Zero, successore o limite)
Ogni ordinale $\alpha$ è esattamente uno dei seguenti: $0$, un successore, un limite. Inoltre:

1. $\alpha$ è un successore esattamente quando $\alpha$ ha un elemento massimo $\beta$, e allora $\alpha = \beta + 1$;
2. $\alpha$ è un limite esattamente quando $\alpha \ne 0$ e $\alpha = \sup \alpha$, cioè per ogni $\beta < \alpha$ vale anche $\beta + 1 < \alpha$.
:::

::: proof
I tre tipi non si sovrappongono: $0$ non è un successore, perché $\alpha + 1$ contiene $\alpha$, e i limiti sono definiti come il resto.

1. L'elemento massimo di $\beta + 1$ è $\beta$. Viceversa, sia $\beta$ l'elemento massimo di $\alpha$. Allora ogni elemento di $\alpha$ è $\le \beta$, quindi $\alpha \subseteq \beta + 1$. Inoltre $\beta + 1 \subseteq \alpha$, perché $\beta \in \alpha$ e $\beta \subseteq \alpha$. Quindi $\alpha = \beta + 1$.
2. Sia $\alpha \ne 0$. L'unione $\sup \alpha = \bigcup \alpha$ è l'estremo superiore degli elementi di $\alpha$, per la @prop:wo-sup. Se $\alpha$ ha un elemento massimo $\beta$, allora $\sup \alpha = \beta \ne \alpha$. Altrimenti, ogni $\beta < \alpha$ ha qualche $\gamma$ con $\beta < \gamma < \alpha$, quindi $\beta + 1 \le \gamma < \alpha$; gli elementi di $\alpha$ non hanno maggiorante sotto $\alpha$, e $\sup \alpha = \alpha$.
:::

::: lean prop:wo-three-kinds
:::

::: example ex:wo-limits (Ordinali limite)
1. Il più piccolo ordinale limite è $\omega$. Ogni numero naturale è $0$ o un successore, e $\omega$ non ha un elemento massimo. Ecco perché serve l'assioma dell'infinito: senza di esso, non è detto che esista un ordinale limite.
2. L'ordinale $\omega \cdot 2$ dell'@ex:wo-order-types è un limite, ed è il limite successivo dopo $\omega$. Fra i due stanno i successori $\omega + 1, \omega + 2, \dots$
3. L'ordinale $\omega^2$ è un limite, e lo sono anche gli ordinali $\omega \cdot m$ per $m \ge 1$ sotto di esso. Sono i punti $(m, 0)$ della @fig:wo-lex-plane.
:::

La @fig:wo-successor-limit disegna i tre tipi. I tre casi tornano nel Capitolo 4: un'induzione o una ricorsione sugli ordinali tratta $0$, successori e limiti come casi distinti. In un limite $\lambda$, il valore si costruisce a partire da tutti i valori sotto $\lambda$, spesso come estremo superiore.

::: figure fig:wo-successor-limit {fig=f3-wo-successor-limit width=0.95}
Gli ordinali fino a $\omega \cdot 2 + 3$. I puntini sono $0$ e gli ordinali successore. Gli anelli sono gli ordinali limite $\omega$ e $\omega \cdot 2$: ogni copia di $\omega$ si stringe verso un anello, e nessun punto precede immediatamente l'anello.
:::

## Il paradosso di Burali-Forti

Ogni insieme $S$ di ordinali ha un estremo superiore $\sup S$ per la @prop:wo-sup, e allora $\sup S + 1$ è un ordinale maggiore di ogni elemento di $S$. Quindi nessun insieme di ordinali ha come elementi tutti gli ordinali.

::: theorem thm:wo-burali-forti (Burali-Forti)
Non esiste un insieme i cui elementi siano esattamente gli ordinali. Di più, nessun insieme contiene tutti gli ordinali.
:::

::: proof
Supponiamo che $\Omega$ sia un insieme che contiene tutti gli ordinali. Per separazione esiste l'insieme $\mathrm{On} = \{x \in \Omega : x \text{ è un ordinale}\}$, ed è l'insieme di tutti gli ordinali. È transitivo, perché ogni elemento di un ordinale è un ordinale (@prop:wo-ordinal-elements). Per la @prop:wo-sup è esso stesso un ordinale. Quindi $\mathrm{On} \in \mathrm{On}$, e nessun ordinale è un elemento di sé stesso.
:::

::: lean thm:wo-burali-forti
:::

Il ragionamento che porta a questa contraddizione è il **paradosso di Burali-Forti**: gli ordinali sono ben ordinati, quindi hanno un tipo d'ordine, che è un ordinale. Questo ordinale è il più grande, eppure ha un successore. Nella teoria degli insiemi ingenua, dove ogni proprietà definisce un insieme, il ragionamento è una contraddizione. In ZFC è un teorema: la proprietà «$x$ è un ordinale» non definisce un insieme. Definisce una classe (@def:zfc-class), la classe di tutti gli ordinali. La scriviamo $\mathbf{Ord}$, e la @fig:wo-burali-forti la disegna.

::: figure fig:wo-burali-forti {fig=f3-wo-burali-forti width=0.95}
La classe $\mathbf{Ord}$ di tutti gli ordinali come una retta senza estremità destra. Un insieme $S$ di ordinali, in colore, ha un estremo superiore $\sup S$, e l'ordinale $\sup S + 1$ sta sopra ogni elemento di $S$. La retta va avanti oltre ogni insieme.
:::

Il paradosso porta il nome di Cesare Burali-Forti, il cui articolo del 1897 contiene un ragionamento di questo tipo. Le note in fondo al capitolo raccontano che cosa dimostrò quell'articolo e come il ragionamento ha assunto la forma attuale.

::: proposition prop:wo-bounded (Gli insiemi di ordinali sono limitati)
Una classe di ordinali è un insieme esattamente quando ha un maggiorante fra gli ordinali.
:::

::: proof
Se una classe $C$ di ordinali è un insieme, allora $\sup C$ è un maggiorante per la @prop:wo-sup. Se $C$ ha un maggiorante $\beta$, allora ogni elemento di $C$ sta in $\beta + 1$, e $C = \{x \in \beta + 1 : x \in C\}$ è un insieme per separazione.
:::

::: lean prop:wo-bounded
:::

Nella @sec:wo-countable usiamo la proposizione per mostrare che gli ordinali numerabili formano un insieme. Il Capitolo 6 costruisce da essi il primo ordinale che non è numerabile.

::: check chk:wo-burali-forti
1. $\omega + 3$ è un successore o un limite? E $\omega \cdot 2$ e $0$?
2. Indica un ordinale che sta sopra ogni elemento di $S = \{\omega + n : n \in \omega\}$. $\sup S$ sta in $S$?
3. Dove la dimostrazione del @thm:wo-burali-forti usa la separazione?
:::
