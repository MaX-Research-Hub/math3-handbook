---
title: Morfismi étale e non ramificati
source: content/G13-schemes/10-smooth-morphisms/08-smo-etale.md
source_hash: "8601092b"
translator: agent
reviewed_by: ""
---

## Dimensione relativa zero

L'applicazione $z \mapsto z^2$ di $\mathbb{C}$ è un rivestimento fuori da $0$: ogni piccolo disco ha due copie sopra di esso. Nella topologia di Zariski queste copie non esistono, poiché gli aperti sono troppo grandi. La derivata vede comunque che nulla è piegato.

::: definition def:smo-etale (Étale e non ramificato)
Un morfismo $f : X \to S$ è *étale* in $x$ se è liscio in $x$ di dimensione relativa $0$. È *non ramificato* in $x$ se è localmente di tipo finito vicino a $x$ e $(\Omega_{X/S})_x = 0$. È un **morfismo étale** o un **morfismo non ramificato di schemi** se lo è in ogni punto.
:::

::: lean def:smo-etale
:::

Quindi étale significa che $X$ è localmente dato da $n$ equazioni in $n$ incognite, con un determinante jacobiano invertibile. Un morfismo étale è non ramificato, per la @prop:smo-locally-free. Per «non ramificato» lo Stacks project richiede «localmente di tipo finito» come noi [@stacksproject2026], mentre [@grothendieck1967] richiede «localmente di presentazione finita». Su una base localmente noetheriana queste condizioni coincidono.

::: proposition prop:smo-unramified (Non ramificato in un punto) {lean="none: the proof is long and is left to a later pass"}
Sia $f : X \to S$ localmente di tipo finito, $x \in X$ e $s = f(x)$. Allora $f$ è non ramificato in $x$ esattamente quando $\mathfrak{m}_x = \mathfrak{m}_s\mathcal{O}_{X,x}$ e $\kappa(x)$ è un'estensione finita separabile di $\kappa(s)$. Se $S$ è lo spettro di un campo, non ramificato in $x$ ed étale in $x$ sono la stessa cosa.
:::

::: proof
Sia $X_s$ la fibra. Il fascio $\Omega_{X/S}$ è di tipo finito. Quindi per la @prop:qcoh-nakayama e la @prop:smo-sheaf-rules il morfismo $f$ è non ramificato in $x$ esattamente quando $\operatorname{rk}_x\Omega_{X_s/\kappa(s)} = 0$. Inoltre $\mathcal{O}_{X_s,x} = \mathcal{O}_{X,x}/\mathfrak{m}_s\mathcal{O}_{X,x}$. Puoi quindi prendere $S = \operatorname{Spec} k$ per un campo $k$, e $X = X_s$.

Se $\operatorname{rk}_x\Omega_{X/k} = 0$, allora i due membri dell'@eq:smo-jacobian-criterion sono $0$. Quindi $X$ è liscio in $x$ di dimensione relativa $0$, e $\mathcal{O}_{X,x}$ è regolare di dimensione $0$, cioè un campo. Questo campo è $\kappa(x)$, e $\Omega_{\kappa(x)/k} = 0$. Per la @prop:smo-fields l'estensione $\kappa(x)/k$ è finita e separabile. Viceversa, se $\mathcal{O}_{X,x} = \kappa(x)$ è finito e separabile su $k$, allora $(\Omega_{X/k})_x = \Omega_{\kappa(x)/k} = 0$.
:::

La teoria dei numeri usa il termine «non ramificato» per la condizione su $\mathfrak{m}_x$ e $\kappa(x)$, ed è la stessa nozione.

::: example ex:smo-etale (Étale e ramificato)
1. *Campi.* Sia $K/k$ finita e separabile, $K = k[x]/(g)$. La derivata $g'$ è un'unità in $K$. Quindi $\operatorname{Spec} K \to \operatorname{Spec} k$ è étale.
2. *I numeri interi gaussiani.* $\mathbb{Z}[i] = \mathbb{Z}[x]/(x^2 + 1)$, e la derivata è $2i$. Quindi $\operatorname{Spec}\mathbb{Z}[i] \to \operatorname{Spec}\mathbb{Z}$ è étale fuori dal punto sopra $2$. Sopra $2$ l'ideale massimale è $(1 + i)$, e $2 = -i(1 + i)^2$. Quindi $\mathfrak{m}_x \neq 2\mathcal{O}$, e lì il morfismo è ramificato (@ex:smo-gaussian).
3. *Potenze.* Sia $n \ge 1$ e $f : \mathbb{G}_{m, A} \to \mathbb{G}_{m, A}$, $x \mapsto x^n$. Il dominio è lo spettro di $A[t, 1/t][x]/(x^n - t)$, con derivata $nx^{n - 1}$. Quindi $f$ è étale esattamente quando $n$ è un'unità in $A$. Su $\mathbb{A}^1_A$ il morfismo è ramificato lungo $x = 0$ per $n \ge 2$ e $A \neq 0$ (@fig:smo-etale).
:::

::: figure fig:smo-etale {fig=g13-smo-etale width=0.8}
Il rivestimento doppio $x \mapsto x^2 = t$ della retta, con punti reali per $t > 0$. In (a) il punto $0$ è stato rimosso, e il rivestimento è étale. In (b) c'è di nuovo. I due fogli si incontrano sopra $t = 0$, e lì la tangente è verticale.
:::

Un'immersione chiusa è non ramificata, perché $\Omega = 0$. È étale solo se è anche un'immersione aperta vicino a ogni punto (@exr:smo-open-diagonal). Quindi per schemi su una base che non è un campo, «non ramificato» è più debole di «étale».

## Coordinate étale

Una varietà liscia ha coordinate locali. Su uno schema liscio abbiamo funzioni con questa proprietà, ma l'applicazione che definiscono è étale e non necessariamente iniettiva.

::: theorem thm:smo-etale-local (Coordinate étale) {lean="none: the proof is long and is left to a later pass"}
Sia $f : X \to S$ un morfismo e $x \in X$.

1. Sia $f$ liscio in $x$ di dimensione relativa $d$, e siano $g_1, \dots, g_d$ funzioni su un intorno di $x$ tali che $dg_1, \dots, dg_d$ siano una base di $\Omega_{X/S} \otimes \kappa(x)$. Allora esiste un intorno aperto $U$ di $x$ su cui $g = (g_1, \dots, g_d) : U \to \mathbb{A}^d_S$ è étale.
2. Il morfismo $f$ è liscio in $x$ di dimensione relativa $d$ esattamente quando un intorno $U$ di $x$ ha un morfismo étale $U \to \mathbb{A}^d_S$ su $S$.
:::

::: proof
1. Puoi prendere $S = \operatorname{Spec} A$ e $X = \operatorname{Spec} B$ con $B$ come nell'@eq:smo-standard, $n - r = d$, e $g_i \in B$. Sia $G_i \in A[x_1, \dots, x_n]$ un sollevamento di $g_i$. Il morfismo $g$ rende $B$ un'algebra su $A' = A[t_1, \dots, t_d]$, e
$$ B = A'[x_1, \dots, x_n]/(f_1, \dots, f_r,\ G_1 - t_1, \dots, G_d - t_d) . $$
Ci sono $r + d = n$ equazioni in $n$ incognite. Le righe della matrice jacobiana sono i vettori $df_1, \dots, df_r, dG_1, \dots, dG_d$. In $\kappa(x)^n$ i vettori $df_i$ sono indipendenti, e il quoziente per lo spazio che generano è $\Omega_{X/S} \otimes \kappa(x)$. I $dG_i$ danno una base del quoziente. Quindi il determinante non è $0$ in $x$, e $g$ è étale vicino a $x$ per il @lem:smo-minor.
2. Sia $f$ liscio in $x$. Tra i $dx_i$ c'è una base di $\Omega_{X/S} \otimes \kappa(x)$, quindi la parte 1 si applica alle funzioni coordinate. Viceversa, una composizione di un morfismo étale e di $\mathbb{A}^d_S \to S$ è liscia di dimensione relativa $0 + d$, per la @prop:smo-permanence.
:::

Le funzioni $g_i$ si chiamano *coordinate étale* in $x$. In un punto razionale $x$ di uno schema liscio su un campo puoi prendere come $g_i$ un sistema regolare di parametri, poiché $\mathfrak{m}_x/\mathfrak{m}_x^2 \to \Omega_{X/k} \otimes \kappa(x)$ è allora biiettiva.

::: example ex:smo-cubic-coordinates (Coordinate su una cubica)
Sia $k$ di caratteristica diversa da $2$, e sia $X$ la curva $y^2 = x^3 - x$. La relazione è $2y\,dy = (3x^2 - 1)\,dx$. Dove $y \neq 0$ il differenziale $dx$ è una base di $\Omega_{X/k}$, e $x$ è una coordinata étale. Dove $3x^2 - 1 \neq 0$ la funzione $y$ è una coordinata étale. La forma
$$ \omega = \frac{dx}{2y} = \frac{dy}{3x^2 - 1} $$
è una base di $\Omega_{X/k}$ su tutti e due gli insiemi, quindi $\Omega_{X/k}$ è libero di rango $1$. L'applicazione étale $x$ non è iniettiva: i punti $(x, y)$ e $(x, -y)$ hanno la stessa immagine.
:::

::: check chk:smo-etale
1. In quali punti $x \mapsto x^3 - 3x$ è étale come morfismo $\mathbb{A}^1_{\mathbb{C}} \to \mathbb{A}^1_{\mathbb{C}}$? Trova le immagini degli altri punti.
2. $\operatorname{Spec}\mathbb{F}_p[x]/(x^p - x) \to \operatorname{Spec}\mathbb{F}_p$ è étale? E $\mathbb{F}_p[x]/(x^p - 1)$?
3. Trova tutti i primi $p$ per cui $x^2 - x + 5$ dà un morfismo étale su $\mathbb{F}_p$.
4. Trova coordinate étale su $xy = 1$ e sul piano privato dell'origine su $k$.
:::
