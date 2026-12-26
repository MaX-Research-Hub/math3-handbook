---
title: Lying over e going up
source: content/A7-commutative-algebra/05-integral-extensions/04-intx-going-up.md
source_hash: "e6f9dec2"
translator: agent
reviewed_by: ""
---

Sia $A \subseteq B$. Ogni primo $\mathfrak{q}$ di $B$ si contrae al primo $\mathfrak{q} \cap A$ di $A$, immagine di $\mathfrak{q}$ tramite l'applicazione $\operatorname{Spec} B \to \operatorname{Spec} A$ della @prop:prsp-functorial. In questa sezione ci chiediamo quali primi di $A$ vengono raggiunti e come si confrontano le catene di primi dei due anelli.

::: definition def:intx-lying-over (Lying over, going up, going down e incomparabilità)
Sia $A \subseteq B$. Un primo $\mathfrak{q}$ di $B$ sta sopra un primo $\mathfrak{p}$ di $A$ quando $\mathfrak{q} \cap A = \mathfrak{p}$. L'estensione ha la proprietà di

1. **lying over** («stare sopra») quando ogni primo di $A$ ha un primo di $B$ che gli sta sopra;
2. **going up** («salire») quando per primi $\mathfrak{p} \subseteq \mathfrak{p}'$ di $A$ e $\mathfrak{q}$ sopra $\mathfrak{p}$ esiste un primo $\mathfrak{q}' \supseteq \mathfrak{q}$ sopra $\mathfrak{p}'$;
3. **going down** («scendere») quando per primi $\mathfrak{p}' \subseteq \mathfrak{p}$ di $A$ e $\mathfrak{q}$ sopra $\mathfrak{p}$ esiste un primo $\mathfrak{q}' \subseteq \mathfrak{q}$ sopra $\mathfrak{p}'$;
4. **incomparabilità** quando due primi $\mathfrak{q} \subseteq \mathfrak{q}'$ di $B$ sopra lo stesso primo di $A$ sono uguali.
:::

::: lean def:intx-lying-over
:::

I primi sopra $\mathfrak{p}$ formano la fibra della @def:lclz-fibre. Il lying over dice che nessuna fibra è vuota, e l'incomparabilità dice che nessuna fibra contiene due primi uno dentro l'altro (@fig:intx-lying-over). L'estensione $k[x] \subseteq k[x, 1/x]$ non ha nessun primo sopra $(x)$, poiché $x$ diventa invertibile. Quindi il lying over non vale, e questa estensione non è intera.

::: figure fig:intx-lying-over {fig=a7-intx-lying-over width=0.9}
Lying over e incomparabilità per $\mathbb{Z} \subseteq \mathbb{Z}[\sqrt{-5}]$. Lo spettro di $\mathbb{Z}[\sqrt{-5}]$ è disegnato sopra quello di $\mathbb{Z}$, e ogni colonna è la fibra sopra un primo, letta da $x^2 + 5$ modulo $p$. Nessuna colonna è vuota, e in una colonna non ci sono mai due primi uno dentro l'altro. I puntini vuoti sono i punti generici $(0)$, e il punto grande vuoto è il primo inerte $(11)$.
:::

## Estensioni intere di domini

::: proposition prop:intx-field (Campi in un'estensione intera)
Sia $A \subseteq B$ un'estensione intera.

1. Se $A$ e $B$ sono domini, allora $A$ è un campo esattamente quando $B$ è un campo.
2. Sia $\mathfrak{q}$ un primo di $B$ e $\mathfrak{p} = \mathfrak{q} \cap A$. Allora $\mathfrak{q}$ è massimale esattamente quando $\mathfrak{p}$ è massimale.
:::

::: proof
1. Sia $A$ un campo e $b \in B$ non nullo. Prendiamo un'equazione come l'@eq:intx-integral-equation per $b$ di grado minimo $n$. Se $a_n = 0$, allora possiamo raccogliere $b$ a primo membro, e poiché $B$ è un dominio otteniamo un'equazione più corta. Quindi $a_n \neq 0$, e
$$ b \cdot (b^{n-1} + a_1 b^{n-2} + \dots + a_{n-1}) = -a_n $$
mostra che $b$ ha l'inverso $-a_n^{-1}(b^{n-1} + \dots + a_{n-1}) \in B$. Ora sia $B$ un campo e $a \in A$ non nullo. Allora $a^{-1} \in B$ è intero su $A$, con $a^{-n} + a_1 a^{-n+1} + \dots + a_n = 0$. Moltiplicando per $a^{n-1}$ si ottiene $a^{-1} = -(a_1 + a_2 a + \dots + a_n a^{n-1}) \in A$.
2. L'applicazione $A/\mathfrak{p} \to B/\mathfrak{q}$ è iniettiva, con nucleo $(\mathfrak{q} \cap A)/\mathfrak{p} = 0$. Riducendo un'equazione di dipendenza integrale modulo $\mathfrak{q}$ si vede che $B/\mathfrak{q}$ è intero su $A/\mathfrak{p}$. Entrambi sono domini, quindi si applica il punto 1: $B/\mathfrak{q}$ è un campo esattamente quando $A/\mathfrak{p}$ lo è.
:::

::: lean prop:intx-field
:::

## Lying over

::: theorem thm:intx-lying-over (Lying over)
Sia $A \subseteq B$ un'estensione intera. Per ogni primo $\mathfrak{p}$ di $A$ esiste un primo $\mathfrak{q}$ di $B$ con $\mathfrak{q} \cap A = \mathfrak{p}$.
:::

::: proof
Sia $S = A \setminus \mathfrak{p}$, e poniamo $B_{\mathfrak{p}} = S^{-1}B$. Per la prima metà della dimostrazione della @prop:intx-normal-local, $A_{\mathfrak{p}} \subseteq B_{\mathfrak{p}}$ è un'estensione intera. L'anello $B_{\mathfrak{p}}$ non è nullo, poiché contiene $A_{\mathfrak{p}}$, quindi ha un ideale massimale $\mathfrak{n}$. Per il punto 2 della @prop:intx-field, $\mathfrak{n} \cap A_{\mathfrak{p}}$ è un ideale massimale di $A_{\mathfrak{p}}$. Questo anello locale ha come unico ideale massimale $\mathfrak{p}A_{\mathfrak{p}}$ (@prop:lclz-local), quindi $\mathfrak{n} \cap A_{\mathfrak{p}} = \mathfrak{p}A_{\mathfrak{p}}$. Sia $\mathfrak{q}$ la controimmagine di $\mathfrak{n}$ in $B$, un primo di $B$. Le due applicazioni $A \to B \to B_{\mathfrak{p}}$ e $A \to A_{\mathfrak{p}} \to B_{\mathfrak{p}}$ coincidono. Quindi $\mathfrak{q} \cap A$ è la controimmagine di $\mathfrak{p}A_{\mathfrak{p}}$ in $A$, che è $\mathfrak{p}$ per il @thm:lclz-prime-correspondence.
:::

::: lean thm:intx-lying-over
:::

L'inclusione $A \subseteq B$ è essenziale. L'applicazione $\mathbb{Z} \to \mathbb{Z}/2$ è suriettiva, quindi è intera, ma nessun primo di $\mathbb{Z}/2$ sta sopra $(3)$. Per un'applicazione intera $\varphi : A \to B$ il teorema si applica a $\varphi(A) \cong A/\ker\varphi$. Quindi l'immagine di $\operatorname{Spec} B \to \operatorname{Spec} A$ è l'insieme chiuso $V(\ker\varphi)$.

::: proposition prop:intx-incomparability (Incomparabilità)
Sia $A \subseteq B$ un'estensione intera, e siano $\mathfrak{q} \subseteq \mathfrak{q}'$ primi di $B$ con $\mathfrak{q} \cap A = \mathfrak{q}' \cap A$. Allora $\mathfrak{q} = \mathfrak{q}'$.
:::

::: proof
Poniamo $\mathfrak{p} = \mathfrak{q} \cap A$. Come nel punto 2 della @prop:intx-field, $A/\mathfrak{p} \subseteq B/\mathfrak{q}$ è un'estensione intera di domini. Il primo $\bar{\mathfrak{q}}' = \mathfrak{q}'/\mathfrak{q}$ di $B/\mathfrak{q}$ interseca $A/\mathfrak{p}$ in zero, poiché un $a \in A$ la cui classe sta in $\bar{\mathfrak{q}}'$ sta in $\mathfrak{q}' \cap A = \mathfrak{p}$. Supponiamo che $\bar{\mathfrak{q}}'$ contenga un elemento non nullo $b$, e prendiamo un'equazione come l'@eq:intx-integral-equation per $b$ su $A/\mathfrak{p}$ di grado minimo. Come nella dimostrazione della @prop:intx-field, $a_n \neq 0$. Ma $a_n = -b(b^{n-1} + \dots + a_{n-1})$ sta in $\bar{\mathfrak{q}}' \cap (A/\mathfrak{p}) = 0$, una contraddizione. Quindi $\bar{\mathfrak{q}}' = 0$ e $\mathfrak{q}' = \mathfrak{q}$.
:::

::: lean prop:intx-incomparability
:::

## Going up

::: theorem thm:intx-going-up (Going up)
Sia $A \subseteq B$ un'estensione intera. Siano $\mathfrak{p} \subseteq \mathfrak{p}'$ primi di $A$ e $\mathfrak{q}$ un primo di $B$ sopra $\mathfrak{p}$. Allora esiste un primo $\mathfrak{q}' \supseteq \mathfrak{q}$ di $B$ sopra $\mathfrak{p}'$.
:::

::: proof
Come nel punto 2 della @prop:intx-field, $A/\mathfrak{p} \subseteq B/\mathfrak{q}$ è un'estensione intera. Per il @thm:intx-lying-over ha un primo $\bar{\mathfrak{q}}'$ sopra il primo $\mathfrak{p}'/\mathfrak{p}$. La sua controimmagine $\mathfrak{q}'$ in $B$ è un primo che contiene $\mathfrak{q}$. Un $a \in A$ sta in $\mathfrak{q}'$ esattamente quando la sua classe sta in $\bar{\mathfrak{q}}' \cap (A/\mathfrak{p}) = \mathfrak{p}'/\mathfrak{p}$, cioè quando $a \in \mathfrak{p}'$.
:::

::: lean thm:intx-going-up
:::

Ripetendo il teorema si solleva un'intera catena, un passo alla volta (@fig:intx-going-up). In $\mathbb{Z}[x] \subseteq \mathbb{Z}[i][x]$, che è intera poiché $i$ è radice di $T^2 + 1$, la catena $(0) \subset (x) \subset (x, 5)$ si solleva in $(0) \subset (x) \subset (x, 2 + i)$. Infatti $\mathbb{Z}[i][x]/(x, 2 + i) \cong \mathbb{Z}[i]/(2 + i) \cong \mathbb{F}_5$, quindi $(x, 2 + i)$ si contrae al nucleo $(x, 5)$ di $\mathbb{Z}[x] \to \mathbb{F}_5$. Il primo $(x, 2 - i)$ è un secondo sollevamento dell'ultimo passo.

::: figure fig:intx-going-up {fig=a7-intx-going-up width=0.8}
Going up in $\mathbb{Z}[x] \subseteq \mathbb{Z}[i][x]$. La catena $(0) \subset (x) \subset (x, 5)$ di $\mathbb{Z}[x]$ è a sinistra, la catena sollevata a destra. Ogni passo parte dal primo già scelto e sale. L'ultimo passo ha due scelte, $(x, 2 + i)$ e $(x, 2 - i)$.
:::

::: corollary cor:intx-dimension (Le estensioni intere conservano la dimensione)
Sia $A \subseteq B$ un'estensione intera con $A \neq 0$. Allora $\dim B = \dim A$.
:::

::: proof
Sia $\mathfrak{q}_0 \subsetneq \dots \subsetneq \mathfrak{q}_n$ una catena di primi di $B$, nel senso della @def:prsp-chain. I primi $\mathfrak{q}_i \cap A$ formano una catena di $A$, e per la @prop:intx-incomparability due vicini non hanno mai la stessa contrazione. Quindi $\dim A \ge n$. Viceversa, sia $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_n$ una catena di $A$. Il @thm:intx-lying-over dà $\mathfrak{q}_0$ sopra $\mathfrak{p}_0$, e il @thm:intx-going-up dà $\mathfrak{q}_0 \subseteq \mathfrak{q}_1 \subseteq \dots \subseteq \mathfrak{q}_n$ con $\mathfrak{q}_i$ sopra $\mathfrak{p}_i$. Questi primi sono distinti, poiché lo sono le loro contrazioni. Quindi $\dim B \ge n$. Prendendo gli estremi superiori nella @def:prsp-krull-dimension si ottiene $\dim B = \dim A$.
:::

::: lean cor:intx-dimension
:::

Ad esempio, $\dim \mathbb{Z}[\omega] = \dim \mathbb{Z} = 1$, e $\dim k[x, y]/(y^2 - x^3) = \dim k[x] = 1$, poiché l'anello della cuspide è un'algebra finita su $k[x]$ con base $1, y$.

::: check chk:intx-going-up
1. Trova tutti i primi di $\mathbb{Z}[\sqrt{-5}]$ sopra $(2)$, e verifica per loro l'incomparabilità.
2. Trova due primi di $k[x, y]/(y^2 - x)$ sopra $(x - 1)$ in $k[x]$, con $k$ di caratteristica diversa da $2$.
3. Perché il @cor:intx-dimension non vale per $\mathbb{Z} \subseteq \mathbb{Q}$?
:::
