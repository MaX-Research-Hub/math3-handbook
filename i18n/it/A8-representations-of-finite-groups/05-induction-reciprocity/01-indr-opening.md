---
title: Da un sottogruppo al gruppo
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/01-indr-opening.md
source_hash: "0d27d83e"
translator: agent
reviewed_by: ""
---

Un sottogruppo $H$ di $G$ e il gruppo $G$ si passano rappresentazioni l'uno all'altro in due direzioni. Da $G$ a $H$ il passo è facile: si tengono le matrici degli elementi di $H$ e si dimenticano le altre. Da $H$ a $G$ il passo richiede una costruzione, come nella @fig:indr-opening, dove una riga per ogni classe laterale dava uno spazio di dimensione $3$. Questa sezione tratta la direzione facile. Il resto del capitolo tratta l'altra.

In tutto il capitolo, $G$ è un gruppo finito, $H$ è un sottogruppo e le rappresentazioni sono su $\mathbb{C}$ e di dimensione finita.

## Restrizione

::: definition def:indr-restriction (Restrizione)
Sia $\rho: G \to \mathrm{GL}(V)$ una rappresentazione. La **restrizione della rappresentazione** $\rho$ a $H$ è la rappresentazione $\operatorname{Res}^G_H \rho = \rho|_H$ di $H$ sullo stesso spazio $V$. Se $\rho$ ha carattere $\chi$, allora la rappresentazione ristretta ha carattere ristretto $\operatorname{Res}^G_H \chi = \chi|_H$. Per una funzione di classe $\varphi$ su $G$, $\operatorname{Res}^G_H \varphi = \varphi|_H$ nello stesso modo.
:::

::: lean def:indr-restriction
:::

Nel linguaggio di A6, $\operatorname{Res}^G_H V$ è il $\mathbb{C}[G]$-modulo $V$ con gli scalari ristretti a $\mathbb{C}[H]$, il modulo che A6 scrive come $\operatorname{Res} V$. Omettiamo $G$ e $H$ dalla notazione quando sono chiari.

La restrizione conserva il grado e rispetta somme dirette, duali e prodotti tensoriali. Quindi $\operatorname{Res}$ manda caratteri in caratteri, ed è additiva e moltiplicativa sulle funzioni di classe. Se $K \le H \le G$, allora $\operatorname{Res}^H_K \operatorname{Res}^G_H = \operatorname{Res}^G_K$. Una funzione di classe di $G$ si ristringe a una funzione di classe di $H$, poiché elementi coniugati in $H$ sono coniugati in $G$. Il viceversa non vale: due elementi di $H$ possono essere coniugati in $G$ e non in $H$. Per esempio, i $3$-cicli $(1\ 2\ 3)$ e $(1\ 3\ 2)$ sono coniugati in $S_4$, ma non in $A_4$, come mostra la Sezione 5.5.

## Irriducibile, poi riducibile

Una rappresentazione irriducibile può restringersi a una riducibile. Sia $V$ il piano del triangolo, con carattere $\chi = 2, 0, -1$ di $S_3$ sulle classi di $1$, $(1\ 2)$ e $(1\ 2\ 3)$. È irriducibile per il @thm:chor-irreducibility, poiché $\langle \chi, \chi \rangle = \frac{1}{6}(4 + 0 + 2) = 1$.

Restringiamo $V$ a $C_3 = \langle r \rangle$ con $r = (1\ 2\ 3)$. La rotazione $r$ ha autovalori $\omega$ e $\omega^2$, con $\omega = e^{2\pi i/3}$. Sia $\lambda$ il carattere lineare di $C_3$ con $\lambda(r) = \omega$. Allora $\operatorname{Res}\chi$ ha valori $2, -1, -1$ in $1, r, r^2$, e questi sono i valori di $\lambda + \bar\lambda$, poiché $\omega + \omega^2 = -1$. Quindi $\operatorname{Res}^{S_3}_{C_3} V$ è la somma di due rette, le autorette di $r$.

Restringiamo ora $V$ a $C_2 = \langle (1\ 2) \rangle$. La riflessione $(1\ 2)$ ha autovalori $1$ e $-1$. Quindi $\operatorname{Res}\chi = 1 + \varepsilon$, dove $\varepsilon$ è il carattere non banale di $C_2$.

In entrambi i casi il grado $2$ di $\chi$ si divide tra caratteri di grado $1$. I caratteri irriducibili di un gruppo abeliano hanno tutti grado $1$ (@thm:rgal-abelian-degree-one), quindi la restrizione di qualsiasi rappresentazione a un sottogruppo abeliano è una somma di rette. La Sezione 5.5 usa questo fatto nell'altro verso: le restrizioni a un sottogruppo limitano i gradi dei caratteri irriducibili di $G$.

## Prodotti scalari su due gruppi

Ora i prodotti scalari di funzioni di classe riguardano due gruppi. Scriviamo il gruppo come pedice: $\langle \varphi, \psi \rangle_G$ per funzioni di classe su $G$, e $\langle \varphi, \psi \rangle_H$ per funzioni di classe su $H$, entrambi come nella @def:chor-inner-product. La molteplicità di un carattere irriducibile $\psi$ di $H$ in $\operatorname{Res}\chi$ è $\langle \operatorname{Res}\chi, \psi \rangle_H$ per il @cor:chor-multiplicity. Nell'esempio, $\langle \operatorname{Res}\chi, \lambda \rangle_{C_3} = \frac{1}{3}(2 \cdot 1 + (-1)\bar\omega + (-1)\omega) = \frac{1}{3}(2 + 1) = 1$.

La stessa formula dà la norma di una restrizione. Per un $\chi$ irriducibile,
$$ \langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_H = \frac{1}{|H|}\sum_{h \in H}|\chi(h)|^2 \le \frac{1}{|H|}\sum_{g \in G}|\chi(g)|^2 = [G : H]. $$
Quindi la restrizione di un carattere irriducibile a un sottogruppo di indice $2$ ha norma $1$ oppure $2$. È irriducibile, oppure è la somma di due caratteri irriducibili distinti. Per il piano di $S_3$ e $C_3$, la norma è $2$.

::: check chk:indr-opening
1. Restringi il carattere $\chi_3 = 3, 1, -1, 0, -1$ di $S_4$ a $S_3$, lo stabilizzatore del punto $4$. Qual è il risultato?
2. Dimostra che un carattere lineare si restringe a un carattere lineare.
3. Sia $\chi$ irriducibile e sia $[G : H] = 2$. Dimostra che $\operatorname{Res}\chi$ è irriducibile quando $\chi$ è diverso da $0$ in almeno un elemento fuori da $H$.
:::
