---
title: Teorema di Cayley
source: content/A3-groups/04-group-actions/04-act-cayley.md
source_hash: "4cb715e4"
translator: agent
reviewed_by: ""
---

Facciamo agire $S_3$ su sé stesso per moltiplicazione a sinistra. Ogni elemento $g$ sposta i sei elementi $e, r, r^2, s, rs, r^2 s$ tramite $x \mapsto gx$, quindi è una permutazione di sei punti (@fig:act-regular-action). La rotazione $r$ sposta i punti in due cicli di lunghezza 3 e ogni riflessione li sposta in tre cicli di lunghezza 2. Elementi diversi danno permutazioni diverse, quindi $S_3$ è un gruppo di permutazioni di sei punti.

::: figure fig:act-regular-action {fig=a3-act-regular-action width=0.95}
L'azione di $S_3$ su sé stesso per moltiplicazione a sinistra, con $r = (1\ 2\ 3)$ e $s = (1\ 2)$. Ogni riquadro mostra la permutazione $x \mapsto gx$ dei sei elementi per un dato $g$. Solo $e$ fissa un punto.
:::

## Ogni gruppo è un gruppo di permutazioni

::: theorem thm:act-cayley (Teorema di Cayley)
Ogni gruppo $G$ è isomorfo a un sottogruppo del gruppo simmetrico $S_G$. Se $G$ è finito di ordine $n$, è isomorfo a un sottogruppo di $S_n$.
:::

::: proof
Facciamo agire $G$ su sé stesso per moltiplicazione a sinistra. Per la @prop:act-action-hom ciò dà un omomorfismo $\lambda : G \to S_G$ con $\lambda(g)(x) = gx$. Il suo nucleo è l'insieme dei $g$ tali che $gx = x$ per ogni $x$; ponendo $x = e$ si ottiene $g = e$. Quindi $\lambda$ è iniettiva (@prop:hom-injective-kernel) e $G$ è isomorfo alla sua immagine, un sottogruppo di $S_G$. Se $|G| = n$, numeriamo gli elementi di $G$ da 1 a $n$; questo identifica $S_G$ con $S_n$.
:::

::: example ex:act-cayley-examples (Gruppi come gruppi di permutazioni)
1. Numeriamo gli elementi di $\mathbb{Z}/4$ come $0 \mapsto 1$, $1 \mapsto 2$, $2 \mapsto 3$, $3 \mapsto 4$. Sommare 1 è la permutazione $(1\ 2\ 3\ 4)$, quindi $\mathbb{Z}/4$ è il sottogruppo $\langle (1\ 2\ 3\ 4) \rangle$ di $S_4$.
2. Numeriamo da 1 a 4 gli elementi $e, a, b, c$ del gruppo di Klein $V_4$ (@def:grp-klein-four). Allora $a$ agisce come $(1\ 2)(3\ 4)$, $b$ come $(1\ 3)(2\ 4)$ e $c$ come $(1\ 4)(2\ 3)$. Questi tre insieme a $e$ formano il sottogruppo normale $V$ di $S_4$ dell'@ex:hom-s4-mod-v.
3. $S_3$ è un sottogruppo di $S_6$ per la @fig:act-regular-action, benché agisca già su 3 punti. Il teorema di Cayley dà un'immersione, non la più piccola possibile.
:::

Il teorema di Cayley afferma che gli assiomi di un gruppo non perdono nulla: ogni gruppo, comunque sia dato, è un gruppo di permutazioni. È il motivo per cui i programmi per gruppi finiti lavorano spesso con permutazioni, come i pacchetti di questo libro.

## Azioni su classi laterali

La moltiplicazione a sinistra su $G$ è transitiva con stabilizzatori banali. Anche l'azione sulle classi laterali sinistre di un sottogruppo $H$ è transitiva, con stabilizzatori i coniugati di $H$ (@ex:act-orbit-examples, parte 6). Se $H$ ha indice $n$, ciò dà un omomorfismo in $S_n$ che può dire molto su $G$.

::: proposition prop:act-coset-action (L'azione sulle classi laterali)
Sia $H$ un sottogruppo di indice $n$ in $G$. L'azione di $G$ sulle $n$ classi laterali sinistre di $H$ dà un omomorfismo $\rho : G \to S_n$. Il suo nucleo è
$$ K = \bigcap_{a \in G} aHa^{-1} , $$
un sottogruppo normale di $G$ contenuto in $H$, e $[G : K]$ divide $n!$.
:::

::: proof
Il nucleo di un'azione è l'intersezione degli stabilizzatori, e lo stabilizzatore di $aH$ è $aHa^{-1}$. Ponendo $a = e$ si vede che $K \subseteq H$. Il nucleo di un omomorfismo è normale (@prop:hom-kernel-normal). Per il primo teorema di isomorfismo, $G/K$ è isomorfo a un sottogruppo di $S_n$, quindi $[G : K]$ divide $|S_n| = n!$ per il teorema di Lagrange.
:::

Per $n = 2$ ciò dà $[G : K] \leq 2 = [G : H]$, quindi $K = H$ e $H$ è normale, come afferma la @prop:hom-index-two. Lo stesso ragionamento funziona per il più piccolo primo che divide l'ordine del gruppo.

::: corollary cor:act-smallest-prime-index (Indice primo minimo)
Sia $G$ un gruppo finito e $p$ il più piccolo primo che divide $|G|$. Ogni sottogruppo di indice $p$ in $G$ è normale.
:::

La dimostrazione è nell'@exr:act-smallest-prime-proof: confronta i primi che dividono $[H : K]$ con i primi che dividono $(p - 1)!$. La condizione su $p$ è necessaria. In $S_4$ il sottogruppo $D_4$ delle simmetrie di un quadrato ha indice 3, ma non è normale. $S_4$ ha tre sottogruppi di questo tipo, uno per ciascun modo di accoppiare i quattro vertici in due diagonali. Qui 2 è il più piccolo primo che divide 24, non 3.

::: example ex:act-order-15 (Un sottogruppo di indice 3)
Sia $G$ di ordine 15 e sia $H$ un sottogruppo di ordine 5, quindi di indice 3. Il più piccolo primo che divide 15 è 3, quindi $H$ è normale. Il Capitolo 5 mostra che un tale $H$ esiste, e il Capitolo 12 che ogni gruppo di ordine 15 è ciclico.
:::

::: check chk:act-cayley
1. Scrivi l'elemento 2 di $\mathbb{Z}/4$ come permutazione di $\{1, 2, 3, 4\}$, con la numerazione dell'@ex:act-cayley-examples.
2. Sia $H = \langle (1\ 2) \rangle$ in $S_3$. Trova il nucleo dell'azione di $S_3$ sulle tre classi laterali sinistre di $H$.
3. Perché un sottogruppo di indice 2 in un gruppo di ordine 10 è normale? Un sottogruppo di indice 5 in un gruppo di ordine 10 è sempre normale?
:::
