---
title: Immagine e controimmagine
source: content/F1-proofs/05-functions/02-image-preimage.md
source_hash: "aec5ac56"
translator: agent
reviewed_by: ""
---

Una funzione manda elementi in elementi. Manda anche insiemi in insiemi: possiamo applicare $f$ a ogni elemento di un sottoinsieme del dominio e raccogliere i valori. E possiamo procedere all'indietro, da un sottoinsieme del codominio agli elementi del dominio che vi finiscono dentro. Questa sezione definisce le due operazioni e trova quali leggi degli insiemi conservano.

## L'immagine di un insieme

::: definition def:fun-image (Immagine)
Sia $f \colon A \to B$ e sia $S \subseteq A$. L'**immagine** di $S$ tramite $f$ è l'insieme
$$ f(S) = \{f(s) \mid s \in S\} = \{b \in B \mid b = f(s) \text{ per un certo } s \in S\} . $$
:::

Quindi l'immagine della @def:fun-range è l'immagine $f(A)$ di tutto il dominio. A parole, $b \in f(S)$ significa che qualche elemento di $S$ viene mandato in $b$. Per dimostrare che $b \in f(S)$, indica un tale elemento.

::: example ex:fun-image-square (Immagini con l'elevamento al quadrato)
Sia $f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = x^2$.

1. $f(\{-1, 1, 2\}) = \{1, 4\}$. I due elementi $-1$ e $1$ danno lo stesso valore, e l'immagine lo elenca una sola volta.
2. $f([-1, 2]) = [0, 4]$. Ogni valore $x^2$ con $-1 \leq x \leq 2$ appartiene a $[0, 4]$. Viceversa, ogni $y \in [0, 4]$ è $f(\sqrt{y})$, e $\sqrt{y} \in [0, 2] \subseteq [-1, 2]$.
3. $f([1, 3]) = [1, 9]$, ma anche $f([-3, -1] \cup [1, 3])$ è $[1, 9]$.
:::

Il punto 2 è il pannello sinistro della @fig:image-preimage. L'immagine di un intervallo non ha sempre gli estremi che potresti immaginare: gli estremi di $[-1, 2]$ vanno in $1$ e $4$, ma l'immagine comincia da 0, il valore in $x = 0$.

## La controimmagine di un insieme

::: definition def:preimage (Controimmagine)
Sia $f \colon A \to B$ e sia $T \subseteq B$. La **controimmagine** di $T$ tramite $f$ è l'insieme
$$ f^{-1}(T) = \{a \in A \mid f(a) \in T\} . $$
:::

A parole, $a \in f^{-1}(T)$ significa $f(a) \in T$. Questa riga è tutto ciò che ti serve per lavorare con le controimmagini. Essa trasforma un enunciato su $a$ e $f^{-1}(T)$ in un enunciato su $f(a)$ e $T$.

::: example ex:fun-preimage-square (Controimmagini con l'elevamento al quadrato)
Sia di nuovo $f(x) = x^2$ su $\mathbb{R}$.

1. $f^{-1}(\{4\}) = \{-2, 2\}$ e $f^{-1}(\{0\}) = \{0\}$.
2. $f^{-1}(\{-1\}) = \varnothing$, poiché nessun quadrato reale è negativo.
3. $f^{-1}([1, 4]) = [-2, -1] \cup [1, 2]$, perché $1 \leq x^2 \leq 4$ vale esattamente quando $1 \leq \lvert x \rvert \leq 2$.
:::

La @fig:image-preimage mostra le due operazioni affiancate. L'immagine va dall'asse orizzontale verso l'alto fino alla curva e poi lateralmente verso l'asse verticale. La controimmagine va nella direzione opposta.

::: figure fig:image-preimage {fig=f1-image-preimage width=0.95}
La funzione $f(x) = x^2$. (a) L'immagine di $[-1, 2]$ sull'asse $x$ è $[0, 4]$ sull'asse $y$. (b) La controimmagine di $[1, 4]$ sull'asse $y$ è costituita da due intervalli dell'asse $x$.
:::

::: pitfall pit:fun-preimage-notation
Il simbolo $f^{-1}(T)$ non dice che $f$ abbia una funzione inversa. La funzione quadrato non ha inversa su $\mathbb{R}$, poiché $-2$ e $2$ hanno lo stesso quadrato, ma ogni sottoinsieme di $\mathbb{R}$ ha una controimmagine. Leggi $f^{-1}(T)$ come un simbolo unico: «l'insieme degli elementi che $f$ manda dentro $T$». L'argomento tra parentesi è un insieme, non un elemento. Quando $f$ ha un'inversa, la @sec:inverse-functions mostra che le due letture danno lo stesso insieme.
:::

## Le controimmagini conservano le operazioni sugli insiemi

Le controimmagini si comportano meglio delle immagini. Il motivo è la riga «$a \in f^{-1}(T)$ significa $f(a) \in T$»: essa traduce ogni «e», «o» e «non» di un enunciato su $f(a)$ nella stessa parola di un enunciato su $a$.

::: proposition prop:preimage-laws (Leggi delle controimmagini)
Sia $f \colon A \to B$ e siano $T$ e $U$ sottoinsiemi di $B$. Allora

1. $f^{-1}(T \cup U) = f^{-1}(T) \cup f^{-1}(U)$;
2. $f^{-1}(T \cap U) = f^{-1}(T) \cap f^{-1}(U)$;
3. $f^{-1}(B \setminus T) = A \setminus f^{-1}(T)$;
4. se $T \subseteq U$, allora $f^{-1}(T) \subseteq f^{-1}(U)$.
:::

::: proof
Dimostriamo il punto 1 con una catena di bicondizionali, come nella @sec:set-algebra. Per ogni $a \in A$,
$$ \begin{aligned} a \in f^{-1}(T \cup U) &\iff f(a) \in T \cup U \iff f(a) \in T \text{ oppure } f(a) \in U \\ &\iff a \in f^{-1}(T) \text{ oppure } a \in f^{-1}(U) . \end{aligned} $$
L'ultimo enunciato dice $a \in f^{-1}(T) \cup f^{-1}(U)$. Quindi i due insiemi hanno gli stessi elementi. Il punto 2 è identica, con «e» al posto di «o». Per il punto 3, $a \in f^{-1}(B \setminus T)$ significa $f(a) \notin T$, il che significa $a \notin f^{-1}(T)$. Per il punto 4, sia $a \in f^{-1}(T)$. Allora $f(a) \in T \subseteq U$, quindi $a \in f^{-1}(U)$.
:::

::: lean prop:preimage-laws
:::

La stessa dimostrazione funziona per una famiglia qualunque di insiemi: la controimmagine di $\bigcup_{i} T_i$ è $\bigcup_{i} f^{-1}(T_i)$, e lo stesso vale per le intersezioni (@exr:fun-preimage-operations).

## Le immagini non conservano le intersezioni

Le immagini conservano le unioni, con lo stesso ragionamento: $f(S \cup S') = f(S) \cup f(S')$. Ma non conservano le intersezioni.

::: example ex:fun-image-intersection (L'immagine di un'intersezione)
Sia $f(x) = x^2$ su $\mathbb{R}$, $S = \{-1\}$ e $S' = \{1\}$. Allora $S \cap S' = \varnothing$, quindi $f(S \cap S') = \varnothing$. Ma $f(S) = f(S') = \{1\}$, quindi $f(S) \cap f(S') = \{1\}$.
:::

Il problema nasce da due elementi con lo stesso valore. In generale vale solo un'inclusione, $f(S \cap S') \subseteq f(S) \cap f(S')$, e l'@exr:fun-image-intersection mostra che l'uguaglianza per tutti gli insiemi vale esattamente per le funzioni iniettive della @sec:injective-surjective.

## Andare e tornare

Che cosa succede se prendiamo una controimmagine e poi un'immagine, o viceversa?

::: proposition prop:fun-image-preimage (Immagine di una controimmagine, controimmagine di un'immagine)
Sia $f \colon A \to B$, $S \subseteq A$ e $T \subseteq B$. Allora
$$ f(f^{-1}(T)) \subseteq T \qquad\text{e}\qquad S \subseteq f^{-1}(f(S)) . $$
:::

::: proof
Sia $b \in f(f^{-1}(T))$. Allora $b = f(a)$ per un certo $a \in f^{-1}(T)$. Ciò significa $f(a) \in T$, quindi $b \in T$. Per la seconda inclusione, sia $s \in S$. Allora $f(s) \in f(S)$, il che significa $s \in f^{-1}(f(S))$.
:::

Entrambe le inclusioni possono essere proprie. Per $f(x) = x^2$ su $\mathbb{R}$, prendi $T = [-1, 1]$. Allora $f^{-1}(T) = [-1, 1]$, e $f(f^{-1}(T)) = [0, 1] \neq T$: la parte negativa di $T$ non sta nell'immagine. Prendi $S = [0, 1]$. Allora $f(S) = [0, 1]$, e $f^{-1}(f(S)) = [-1, 1] \neq S$: la controimmagine riporta i numeri negativi con gli stessi quadrati.

::: check chk:fun-images
1. Sia $f \colon \{1, 2, 3, 4\} \to \{a, b, c\}$ con $f(1) = a$, $f(2) = b$, $f(3) = a$ e $f(4) = a$. Trova $f(\{1, 2\})$, $f^{-1}(\{a\})$, $f^{-1}(\{c\})$ e $f^{-1}(\{b, c\})$.
2. Per $g(x) = 2x + 1$ su $\mathbb{R}$, trova $g([0, 1])$ e $g^{-1}([0, 1])$.
3. Dimostra che $f^{-1}(B) = A$ per ogni funzione $f \colon A \to B$.
:::
