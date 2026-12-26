---
title: Il centro dell'algebra di gruppo
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/06-chor-centre.md
source_hash: "77711d2f"
translator: agent
reviewed_by: ""
---

Le funzioni di classe su $G$ hanno una controparte all'interno dell'algebra di gruppo: gli elementi $\sum_g a_g g$ i cui coefficienti sono costanti sulle classi. Questa sezione mostra che essi formano il centro di $\mathbb{C}[G]$, e che i caratteri irriducibili forniscono una base del centro formata da idempotenti.

::: proposition prop:chor-class-sums (Somme di classe) {lean="none: the proof needs the centre of the group algebra and its basis of class sums, which Mathlib does not describe, and is left to a later pass"}
Per una classe $C$ di $G$, la **somma di classe** è $z_C = \sum_{g \in C}g \in \mathbb{C}[G]$. Le somme di classe formano una base del centro $Z(\mathbb{C}[G])$. Un prodotto $z_Cz_D$ è una somma $\sum_E a_{CDE}z_E$ con interi $a_{CDE} \ge 0$.
:::

::: proof
La prima affermazione fa parte del @thm:artw-sum-of-squares. Ricordiamo la dimostrazione. Un elemento $x = \sum_g a_g g$ è centrale esattamente quando $hxh^{-1} = x$ per ogni $h \in G$, poiché $G$ genera $\mathbb{C}[G]$. Ora $hxh^{-1} = \sum_g a_g\,hgh^{-1}$, quindi $x$ è centrale esattamente quando $a_{hgh^{-1}} = a_g$ per ogni $g, h$. Questi $x$ sono le combinazioni delle somme di classe, e le somme di classe sono indipendenti, poiché le classi sono disgiunte. Per la seconda affermazione, $z_Cz_D = \sum_{x \in C, y \in D}xy$ è centrale e ha coefficienti in $\mathbb{Z}_{\ge 0}$. Quindi il suo coefficiente $a_{CDE}$ è costante su ogni classe $E$.
:::

Quindi $Z(\mathbb{C}[G])$ ha dimensione $r$, il numero delle classi, come $\mathcal{C}(G)$. In $S_3$, con $z_1 = 1$, $z_2$ la somma delle tre riflessioni e $z_3 = r + r^2$, si ottiene $z_3^2 = 2z_1 + z_3$, poiché $r^2 \cdot r^2 = r$ e $r \cdot r = r^2$.

## Idempotenti centrali

::: theorem thm:chor-central-idempotents (Idempotenti centrali) {lean="none: the proof needs the centre of the group algebra and its basis of class sums, which Mathlib does not describe, and is left to a later pass"}
Per $\chi \in \operatorname{Irr}(G)$ poni
$$ e_\chi = \frac{\chi(1)}{|G|}\sum_{g \in G}\overline{\chi(g)}\,g. $$
1. $e_\chi$ è centrale in $\mathbb{C}[G]$.
2. Su ogni rappresentazione $V$, $e_\chi$ agisce come la proiezione sulla componente isotipica $V_\chi$, somma delle sottorappresentazioni irriducibili di carattere $\chi$, lungo la somma delle altre componenti isotipiche.
3. $e_\chi e_\psi = 0$ per $\chi \ne \psi$, $e_\chi^2 = e_\chi$, e $\sum_{\chi \in \operatorname{Irr}(G)}e_\chi = 1$.
:::

::: proof
1. Il coefficiente $\overline{\chi(g)}$ è costante sulle classi, quindi $e_\chi$ è una combinazione di somme di classe, ed è centrale per la @prop:chor-class-sums.
2. Sia $W$ irriducibile di carattere $\psi$ e con matrici $\sigma$. L'elemento $e_\chi$ commuta con ogni $h \in G$, quindi $\sigma(e_\chi)$ commuta con ogni $\sigma(h)$. Per la @prop:ssm-schur-closed, $\sigma(e_\chi) = cI$. La sua traccia è $c\psi(1) = \frac{\chi(1)}{|G|}\sum_g \overline{\chi(g)}\psi(g) = \chi(1)\langle \psi, \chi \rangle$. Per il @thm:chor-orthogonality, $c = 1$ quando $\psi = \chi$ e $c = 0$ altrimenti. Per il teorema di Maschke (Capitolo 2), $V$ è una somma diretta di sottorappresentazioni irriducibili, e $e_\chi$ è l'identità su quelle di carattere $\chi$ e $0$ sulle altre. La loro somma è $V_\chi$, e per la @prop:ssm-isotypic, essa non dipende dalla decomposizione.
3. Per il punto 2, su ogni rappresentazione irriducibile gli elementi $e_\chi e_\psi$, $e_\chi^2 - e_\chi$ e $\sum_\chi e_\chi - 1$ agiscono come $0$. Quindi agiscono come $0$ sulla rappresentazione regolare $\mathbb{C}[G]$, che è una somma diretta di rappresentazioni irriducibili. Un elemento $x$ agisce su $\mathbb{C}[G]$ come moltiplicazione a sinistra, e $x \cdot 1 = x$. Quindi un elemento che agisce come $0$ è $0$.
:::

Quindi $\mathbb{C}[G] = \bigoplus_\chi e_\chi\mathbb{C}[G]$, una somma diretta di ideali bilateri. Questi sono i fattori $M_{n_i}(\mathbb{C})$ del @thm:artw-sum-of-squares, e gli $e_\chi$ sono i loro elementi identità. Per il @cor:chor-regular, la componente isotipica di $\chi$ in $\mathbb{C}[G]$ ha dimensione $\chi(1)^2$. La traccia di $e_\chi$ su $\mathbb{C}[G]$ conferma ciò: solo il coefficiente di $1$ contribuisce, e dà $\frac{\chi(1)}{|G|}\chi(1) \cdot |G| = \chi(1)^2$.

Per $S_3$,
$$ e_1 = \tfrac{1}{6}\textstyle\sum_g g, \qquad e_{\operatorname{sgn}} = \tfrac{1}{6}\textstyle\sum_g \operatorname{sgn}(g)\,g, \qquad e_\chi = \tfrac{1}{3}(2 - r - r^2). $$
Poiché $r^3 = 1$, $(2 - r - r^2)^2 = 6 - 3r - 3r^2$, quindi $e_\chi^2 = e_\chi$. Sul piano, $I + \rho(r) + \rho(r)^2 = 0$, poiché gli autovalori di $\rho(r)$ sono $\omega$ e $\bar\omega$, radici di $x^2 + x + 1$. Quindi $e_\chi$ agisce lì come $\frac{1}{3}(2I + I) = I$. Sulla rappresentazione banale agisce come $\frac{1}{3}(2 - 1 - 1) = 0$. La @fig:chor-idempotent mostra i tre elementi sulla rappresentazione regolare.

::: figure fig:chor-idempotent {fig=a8-chor-idempotent width=0.95}
I tre idempotenti centrali di $\mathbb{C}[S_3]$ come matrici $6 \times 6$ sulla rappresentazione regolare, in una base che segue le componenti isotipiche di dimensioni $1$, $1$ e $4$. Ognuno agisce come identità su un blocco e come $0$ sugli altri, quindi i ranghi sono $1$, $1$ e $4$, e la somma delle tre matrici è $I$.
:::

## Caratteri centrali

Sia $\chi \in \operatorname{Irr}(G)$ con la rappresentazione $\rho$ su $V$. Per il ragionamento del punto 2, ogni elemento centrale $z$ agisce su $V$ come uno scalare.

::: definition def:chor-central-character (Carattere centrale)
Il **carattere centrale** di $\chi \in \operatorname{Irr}(G)$ è l'applicazione $\omega_\chi: Z(\mathbb{C}[G]) \to \mathbb{C}$ con $\rho(z) = \omega_\chi(z)I$.
:::

::: lean def:chor-central-character
:::

È un omomorfismo di algebre, poiché lo è $\rho$. Prendendo le tracce in $\rho(z_C) = \omega_\chi(z_C)I$ si ottiene $|C|\chi(g) = \chi(1)\omega_\chi(z_C)$ per $g \in C$, quindi
$$ \omega_\chi(z_C) = \frac{|C|\,\chi(g)}{\chi(1)}. $$
Per $S_3$, su $z_1, z_2, z_3$, il carattere banale dà $1, 3, 2$, il segno dà $1, -3, 2$, e quello del piano dà $1, 0, -1$. Ciascuno dei tre elenchi soddisfa $z_3^2 = 2z_1 + z_3$: per il piano, $(-1)^2 = 2 - 1$. Il Capitolo 7 mostra che questi valori sono interi algebrici, e che $\chi(1)$ divide $|G|$.

::: check chk:chor-centre
1. Calcola $e_\chi$ per un carattere lineare $\chi$ di $C_n$, e lo scalare con cui agisce sulla rappresentazione di carattere $\psi$.
2. Qual è la traccia di $e_\chi$ sulla rappresentazione regolare di $S_4$ per $\chi = \chi_3$?
3. Trova il carattere centrale di $\chi_2$ di $S_4$ sulla somma di classe delle trasposizioni.
:::
