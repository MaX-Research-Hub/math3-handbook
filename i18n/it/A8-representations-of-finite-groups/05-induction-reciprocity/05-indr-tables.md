---
title: Tabelle dei caratteri per induzione
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/05-indr-tables.md
source_hash: "9a8b26d5"
translator: agent
reviewed_by: ""
---

I caratteri lineari sono facili da trovare: provengono dal quoziente abeliano $G/[G, G]$ (@prop:rgal-linear-abelianization). I caratteri di grado maggiore sono più difficili. L'induzione da un sottogruppo dà caratteri di grado $[G : H]\psi(1)$, e le loro norme indicano quanto sono lontani dall'irriducibilità. Questa sezione costruisce quattro tabelle in questo modo.

## Il gruppo alternato $A_4$

Il gruppo $A_4$ ha le quattro classi $1$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$ e $(1\ 3\ 2)$, di dimensioni $1, 3, 4, 4$. I $3$-cicli $(1\ 2\ 3)$ e $(1\ 3\ 2)$ non sono coniugati in $A_4$: il centralizzatore di $(1\ 2\ 3)$ in $A_4$ è il sottogruppo che esso genera, quindi la sua classe ha $12/3 = 4$ elementi. Il sottogruppo $V_4$ delle doppie trasposizioni è normale, e $A_4/V_4 \cong C_3$ è generato dall'immagine di $(1\ 2\ 3)$. Quindi $A_4$ ha i tre caratteri lineari $1$, $\lambda$ e $\bar\lambda$, con $\lambda(1\ 2\ 3) = \omega$ e $\lambda = 1$ su $V_4$.

Per il @thm:chor-basis, $A_4$ ha quattro caratteri irriducibili, e per il @cor:chor-sum-squares il quarto ha grado $d$ con $12 = 3 + d^2$, quindi $d = 3$. L'induzione lo trova. Sia $\mu$ il carattere lineare di $V_4$ con $\mu = 1$ in $(1\ 2)(3\ 4)$ e $\mu = -1$ in $(1\ 3)(2\ 4)$ e $(1\ 4)(2\ 3)$. Sia $\psi = \operatorname{Ind}_{V_4}^{A_4}\mu$. La classe di $(1\ 2)(3\ 4)$ è l'insieme delle tre doppie trasposizioni, ed essa sta in $V_4$. Per il @thm:indr-induced-character,
$$ \psi(1) = 3, \qquad \psi((1\ 2)(3\ 4)) = \tfrac{12}{4 \cdot 3}(1 - 1 - 1) = -1, $$
e $\psi = 0$ nei $3$-cicli. Allora $\langle \psi, \psi \rangle = \frac{1}{12}(9 + 3) = 1$, quindi $\psi$ è irriducibile.

| classe | $1$ | $(1\ 2)(3\ 4)$ | $(1\ 2\ 3)$ | $(1\ 3\ 2)$ |
|---|---|---|---|---|
| dimensione | $1$ | $3$ | $4$ | $4$ |
| $1$ | $1$ | $1$ | $1$ | $1$ |
| $\lambda$ | $1$ | $1$ | $\omega$ | $\omega^2$ |
| $\bar\lambda$ | $1$ | $1$ | $\omega^2$ | $\omega$ |
| $\psi$ | $3$ | $-1$ | $0$ | $0$ |

Il gruppo $A_4$ è doppiamente transitivo su $\{1, 2, 3, 4\}$, poiché lo stabilizzatore $A_3$ di $4$ è transitivo su $\{1, 2, 3\}$. Il suo carattere di permutazione è $4, 0, 1, 1$, e $\pi - 1 = \psi$ per il @thm:indr-doubly-transitive. Lo stesso carattere nasce in due modi.

## Da $A_4$ a $S_4$

Restringiamo ad $A_4$ i cinque caratteri irriducibili di $S_4$. I due caratteri lineari si restringono a $1$. Il carattere $\chi_2 = 2, 0, 2, -1, 0$ si restringe a $2, 2, -1, -1$, che è $\lambda + \bar\lambda$. I caratteri $\chi_3$ e $\chi_3' = \operatorname{sgn} \cdot \chi_3$ coincidono sulle permutazioni pari, ed entrambi si restringono a $\psi$. La @fig:indr-s4-a4 disegna queste restrizioni. La reciprocità le legge dal basso:
$$ \operatorname{Ind}1 = 1 + \operatorname{sgn}, \qquad \operatorname{Ind}\lambda = \operatorname{Ind}\bar\lambda = \chi_2, \qquad \operatorname{Ind}\psi = \chi_3 + \chi_3'. $$

::: figure fig:indr-s4-a4 {fig=a8-indr-s4-a4 width=0.9}
I caratteri irriducibili di $S_4$ (sopra) e di $A_4$ (sotto), con un arco per ogni componente di una restrizione. Ogni molteplicità è $1$. I due caratteri $\lambda$ e $\bar\lambda$ incontrano solo $\chi_2$, e $\psi$ incontra entrambi i caratteri di grado $3$.
:::

Il ragionamento funziona anche al contrario. Supponiamo di conoscere la tabella di $A_4$, ma non quella di $S_4$. La formula delle classi dà $\operatorname{Ind}\lambda$ sulle classi di $S_4$. La classe di $(1\ 2\ 3)$ in $S_4$ ha $8$ elementi, tutti in $A_4$: quattro con $\lambda = \omega$ e quattro con $\lambda = \omega^2$. Quindi
$$ \operatorname{Ind}\lambda((1\ 2\ 3)) = \tfrac{24}{12 \cdot 8}(4\omega + 4\omega^2) = -1, \qquad \operatorname{Ind}\lambda = 2, 0, 2, -1, 0. $$
La sua norma è $\frac{1}{24}(4 + 3 \cdot 4 + 8) = 1$, quindi è irriducibile. Allo stesso modo, $\operatorname{Ind}\psi = 6, 0, -2, 0, 0$ ha norma $\frac{1}{24}(36 + 3 \cdot 4) = 2$. È la somma di due caratteri irriducibili, e la somma dei quadrati di tutti i gradi costringe entrambi ad avere grado $3$. Uno di essi è $\pi - 1 = \chi_3$ per l'azione sui punti, e l'altro è $\operatorname{Ind}\psi - \chi_3$. Con $\operatorname{Ind}1 = 1 + \operatorname{sgn}$, l'induzione da $A_4$ dà l'intera tabella di $S_4$.

## Sottogruppi abeliani

::: proposition prop:indr-abelian-subgroup (Gradi e sottogruppi abeliani) {lean="none: the proof needs Frobenius reciprocity for representations and a linear constituent of the restriction to A, which is left to a later pass"}
Sia $A$ un sottogruppo abeliano di $G$. Allora $\chi(1) \le [G : A]$ per ogni $\chi \in \operatorname{Irr}(G)$.
:::

::: proof
Per il @cor:indr-constituent, $\chi$ è una componente di $\operatorname{Ind}_A^G\lambda$ per un certo $\lambda \in \operatorname{Irr}(A)$. Per il @thm:rgal-abelian-degree-one, $\lambda(1) = 1$. Quindi $\chi(1) \le [G : A]$.
:::

Quindi un gruppo con un sottogruppo abeliano di indice $2$ ha caratteri irriducibili di grado $1$ e $2$ soltanto. Questo copre i gruppi diedrali e $Q_8$. La limitazione è spesso lontana dal valore vero: in $A_5$, i più grandi sottogruppi abeliani hanno ordine $5$, e il valore $12$ è molto maggiore del grado massimo $5$.

## Gruppi diedrali

Sia $D_n = \langle r, s \rangle$ con $r^n = s^2 = 1$ e $srs^{-1} = r^{-1}$, di ordine $2n$, e sia $\zeta = e^{2\pi i/n}$. Le rotazioni formano il sottogruppo ciclico $C_n = \langle r \rangle$ di indice $2$, con i caratteri lineari $\lambda_k(r^j) = \zeta^{jk}$ per $k = 0, \dots, n - 1$. La classe di $r^j$ in $D_n$ è $\{r^j, r^{-j}\}$, e la formula delle classi dà $\operatorname{Ind}\lambda_k(r^j) = \zeta^{jk} + \zeta^{-jk}$, anche quando $r^j = r^{-j}$. Nelle riflessioni, $\operatorname{Ind}\lambda_k = 0$. Quindi $\operatorname{Res}\operatorname{Ind}\lambda_k = \lambda_k + \lambda_{-k}$, e per reciprocità $\langle \operatorname{Ind}\lambda_k, \operatorname{Ind}\lambda_k \rangle = \langle \lambda_k, \lambda_k + \lambda_{-k} \rangle$. Questo vale $1$ quando $2k \not\equiv 0 \pmod n$, e $2$ altrimenti. I valori mostrano inoltre che $\operatorname{Ind}\lambda_k = \operatorname{Ind}\lambda_{-k}$. Per $n$ dispari, i valori $k = 1, \dots, (n - 1)/2$ danno $(n - 1)/2$ caratteri irriducibili di grado $2$. Per reciprocità, $\langle \operatorname{Ind}\lambda_k, \operatorname{Ind}\lambda_l \rangle = \langle \lambda_k, \lambda_l + \lambda_{-l} \rangle = 0$ per $1 \le k < l \le (n - 1)/2$, quindi questi caratteri sono distinti. Con i due caratteri lineari, $2 + 4 \cdot \frac{n - 1}{2} = 2n$. Quindi questo è l'intero elenco. L'@exr:indr-dihedral tratta il caso $n$ pari.

## Il gruppo di ordine 20

Sia $F_{20}$ il gruppo delle applicazioni $x \mapsto ax + b$ su $\mathbb{Z}/5$, con $a \ne 0$. Le traslazioni $x \mapsto x + b$ formano un sottogruppo normale $T \cong C_5$, e $a$ induce un isomorfismo $F_{20}/T \cong (\mathbb{Z}/5)^{\times}$, un gruppo ciclico di ordine $4$ generato da $2$. La @fig:indr-f20 mostra due elementi che agiscono sui cinque punti.

::: figure fig:indr-f20 {fig=a8-indr-f20 width=0.85}
Il gruppo $F_{20}$ che agisce sui punti di $\mathbb{Z}/5$, disegnato come un pentagono. A sinistra: la traslazione $x \mapsto x + 1$ ruota il pentagono e non fissa alcun punto. A destra: l'applicazione $x \mapsto 2x$ fissa $0$ e sposta gli altri punti nel ciclo $1 \to 2 \to 4 \to 3 \to 1$.
:::

Le classi si trovano per coniugio. Coniugare $x \mapsto x + b$ con $x \mapsto cx$ dà $x \mapsto x + cb$, quindi le quattro traslazioni non banali formano una sola classe. Un'applicazione $x \mapsto ax + b$ con $a \ne 1$ fissa il punto $b/(1 - a)$, ed è coniugata per una traslazione a $x \mapsto ax$. Quindi per ogni $a \ne 1$, le cinque applicazioni $x \mapsto ax + b$ formano una classe. Questo dà cinque classi: $\{1\}$, le $4$ traslazioni, e le classi di $x \mapsto 4x$, $x \mapsto 2x$ e $x \mapsto 3x$, ciascuna di dimensione $5$.

Ci sono quattro caratteri lineari, da $F_{20}/T \cong C_4$. Scriviamo $a = 2^{\ell}$. Allora $\chi_k(x \mapsto ax + b) = i^{k\ell}$ per $k = 0, 1, 2, 3$. Il quinto carattere ha grado $4$, poiché $20 = 4 \cdot 1 + 16$. Sia $\theta$ il carattere di $T$ con $\theta(x \mapsto x + b) = \zeta^b$, dove $\zeta = e^{2\pi i/5}$. La formula delle classi dà $\operatorname{Ind}_T^{F_{20}}\theta(1) = 4$, e sulle traslazioni
$$ \operatorname{Ind}\theta(x \mapsto x + 1) = \tfrac{20}{5 \cdot 4}(\zeta + \zeta^2 + \zeta^3 + \zeta^4) = -1. $$
Le altre classi non incontrano $T$, quindi $\operatorname{Ind}\theta = 4, -1, 0, 0, 0$. La sua norma è $\frac{1}{20}(16 + 4) = 1$, e la tabella è completa (@fig:indr-f20-table).

::: figure fig:indr-f20-table {fig=a8-indr-f20-table width=0.95}
La tabella dei caratteri di $F_{20}$, sulle classi di $1$, $x + 1$, $4x$, $2x$ e $3x$, con le dimensioni delle classi in cima. I quattro caratteri lineari provengono dal quoziente $C_4$ e sono costanti su $T$. L'ultima riga è indotta da $T$ ed è $0$ fuori da $T$, nelle caselle colorate.
:::

Il gruppo $F_{20}$ è anche doppiamente transitivo su $\mathbb{Z}/5$. È transitivo per le traslazioni, e lo stabilizzatore $\{x \mapsto ax\}$ di $0$ è transitivo sugli altri quattro punti. Una traslazione non fissa alcun punto, e ogni altro elemento ne fissa uno. Quindi $\pi = 5, 0, 1, 1, 1$, e $\pi - 1 = 4, -1, 0, 0, 0$ è di nuovo il carattere indotto. L'@exr:indr-affine-p fa lo stesso per $\mathbb{Z}/p$ con $p$ primo.

::: check chk:indr-tables
1. Calcola $\operatorname{Ind}_{C_3}^{A_4}1$, dove $C_3 = \langle (1\ 2\ 3) \rangle$, e decomponilo.
2. Usa la @prop:indr-abelian-subgroup per limitare i gradi dei caratteri irriducibili di $Q_8$.
3. Dimostra che $\operatorname{Ind}_T^{F_{20}}\theta^2 = \operatorname{Ind}_T^{F_{20}}\theta$.
:::
