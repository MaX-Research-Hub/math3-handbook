---
title: Esercizi
source: content/G13-schemes/05-properties-of-morphisms/exercises.md
source_hash: "06767952"
translator: agent
reviewed_by: ""
---

::: exercise exr:mph-three-algebras {level=1}
Quali degli omomorfismi di anelli $\mathbb{Z} \to \mathbb{Q}$, $\mathbb{Z} \to \mathbb{Z}[1/2]$ e $\mathbb{Z} \to \mathbb{Z}[x]/(2x)$ danno un morfismo di tipo finito? Quali danno un morfismo finito, e quali uno quasifinito?
:::

::: exercise exr:mph-degree-two {level=1}
Trova i punti chiusi di grado $2$ di $\mathbb{A}^1$ su $\mathbb{F}_3$. Per ciascuno di essi trova i due elementi coniugati di $\mathbb{F}_9 = \mathbb{F}_3(i)$ con $i^2 = -1$.
:::

::: exercise exr:mph-image-localization {level=1}
Sia $T$ un sottoinsieme moltiplicativo di un anello $A$. Trova l'immagine di $\operatorname{Spec} T^{-1}A \to \operatorname{Spec} A$. Poi sia $A = \mathbb{Z}$ e sia $T$ l'insieme degli interi primi rispetto a $10$. L'immagine è costruibile?
:::

::: exercise exr:mph-affine-source {level=1}
1. Sia $f : X \to Y$ un morfismo affine e $Y$ affine. Dimostra che $X$ è affine.
2. Sia $X$ uno schema affine e $U$ un aperto di $X$. Dimostra che $U$ è affine esattamente quando l'inclusione $U \to X$ è un morfismo affine.
3. Siano $U$ e $V$ aperti affini di uno schema affine. Dimostra che $U \cap V$ è affine.
:::

::: exercise exr:mph-generic-open {level=1}
Sia $X$ uno schema irriducibile con punto generico $\eta$. Dimostra che $\eta$ appartiene a ogni aperto non vuoto di $X$. Sia $f : X' \to X$ un morfismo con $\eta \in f(X')$. Dimostra che $f(X')$ è denso in $X$. Vale il viceversa?
:::

::: exercise exr:mph-closed-immersion-finite {level=2}
1. Dimostra che un'immersione chiusa è finita.
2. Sia $f : X \to Y$ finito e $Z$ un sottoschema chiuso di $X$. Dimostra che $Z \to Y$ è finito.
3. Sia $Y$ connesso e $U$ un sottoinsieme aperto, non vuoto e diverso da $Y$. Dimostra che l'inclusione $U \to Y$ non è finita.
:::

::: exercise exr:mph-bijective {level=2}
Dimostra che questi morfismi sono finiti e biiettivi ma non omeomorfismi.

1. $\mathbb{A}^1_k \to \operatorname{Spec} k[x, y]/(y^2 - x^3)$ con $t \mapsto (t^2, t^3)$, per ogni campo $k$.
2. $\mathbb{A}^1_k \to \mathbb{A}^1_k$ con $t \mapsto t^p$, per un campo $k$ di caratteristica $p$.
:::

::: exercise exr:mph-quasi-compact-base-change {level=2}
1. Sia $f : X \to S$ quasicompatto e $S' \to S$ un morfismo. Dimostra che $X_{S'} \to S'$ è quasicompatto.
2. Dimostra che i morfismi quasiseparati sono stabili per cambio di base e per composizione.
:::

::: exercise exr:mph-pairwise-products {level=2}
Sia $k$ un campo. Trova l'immagine di $\mathbb{A}^3_k \to \mathbb{A}^3_k$, $(x, y, z) \mapsto (xy, xz, yz)$. È localmente chiusa?
:::

::: exercise exr:mph-integral-not-finite-type {level=2}
1. Sia $L$ il campo generato su $\mathbb{Q}$ dalle radici quadrate di tutti i primi. Dimostra che $\operatorname{Spec} L \to \operatorname{Spec}\mathbb{Q}$ è intero ma non di tipo finito.
2. Sia $k$ un campo e $R$ l'unione degli anelli $k[x^{1/2^n}]$ per $n \ge 0$. Dimostra che $\operatorname{Spec} R \to \operatorname{Spec} k[x]$ è intero. Dimostra che la sua fibra sopra $x = 0$ è formata da un solo punto, e che l'anello di questa fibra non è noetheriano.
:::

::: exercise exr:mph-normal-double-cover {level=2}
Sia $k$ un campo con $2 \ne 0$, sia $g \in k[x]$ un polinomio che non è un quadrato in $k[x]$, e sia $A = k[x, y]/(y^2 - g)$.

1. Dimostra che $A$ è un dominio, e che il suo campo delle frazioni ha base $1, y$ su $k(x)$.
2. Dimostra che $A$ è integralmente chiuso esattamente quando nessun quadrato $q^2$ di un polinomio non costante $q$ divide $g$.
3. Deduci che la cuspide $y^2 = x^3$ non è normale, e che il suo anello non ha fattorizzazione unica. La circonferenza $x^2 + y^2 = 1$ è normale?
:::

::: exercise exr:mph-count-images {level=2 compute=true}
Sia $h : \mathbb{A}^2 \to \mathbb{A}^2$ l'applicazione $(x, y) \mapsto (xy, x^2y + x)$ con coordinate $u, v$ sul codominio.

1. Scrivi un programma che trova l'insieme delle coppie $h(x, y)$ con $x, y \in \mathbb{F}_p$, per $p \le 13$.
2. Trova l'immagine come unione finita di insiemi localmente chiusi con l'@alg:mph-image. Confrontala con le coppie della parte 1, e trova una formula per il numero delle coppie.
3. Fai lo stesso per $(x, y) \mapsto (x^2, xy)$ e $p$ dispari. Perché i numeri non coincidono?
:::

::: exercise exr:mph-lean {level=2 lean=true}
Enuncia e dimostra in Lean la parte 3 della @prop:mph-finite-local: un morfismo di schemi è finito esattamente quando è intero e localmente di tipo finito. L'aggettivo «localmente» non fa differenza, perché un morfismo intero è affine e quindi quasicompatto.
:::

::: lean exr:mph-lean
:::

::: exercise exr:mph-normal-not-geometric {level=3}
Sia $k$ un campo di caratteristica $p$ e $a \in k$ un elemento che non è una $p$-esima potenza. Sia $K = k(\alpha)$ con $\alpha^p = a$.

1. Sia $p$ dispari e $X = \operatorname{Spec} k[x, y]/(y^2 - x^p + a)$. Dimostra che $X$ è normale, e che $X_K$ è integro ma non normale.
2. Sia $p = 2$ e $X = \operatorname{Spec} k[x, y]/(x^2 - y^3 - a)$. Dimostra le stesse cose.
:::

::: exercise exr:mph-specialization {level=3}
Un sottoinsieme $C$ di uno schema $X$ è *stabile per specializzazione* se $\overline{\{x\}} \subseteq C$ per ogni $x \in C$.

1. Sia $X$ uno schema noetheriano e $C$ costruibile e stabile per specializzazione. Dimostra che $C$ è chiuso.
2. Sia $f : X \to Y$ un morfismo di tipo finito con $Y$ noetheriano. Dimostra che $f(X)$ è chiuso esattamente quando è stabile per specializzazione.
3. Trova un sottoinsieme di $\mathbb{A}^1_k$ che è stabile per specializzazione ma non chiuso, per ogni campo $k$.
:::

::: exercise exr:mph-dimension-closed-point {level=3}
Sia $X = \operatorname{Spec}\mathbb{Z}_{(p)}[x]$.

1. Dimostra che $\dim X = 2$, e che $x_0 = (px - 1)$ è un punto chiuso di $X$ con $\dim\mathcal{O}_{X,x_0} = 1$.
2. Trova un punto chiuso $x_1$ con $\dim\mathcal{O}_{X,x_1} = 2$.
3. Dimostra che i sottoinsiemi chiusi $Z = \{x_0\}$ e $Z = \{x_1\}$ danno valori diversi di $\dim Z + \operatorname{codim}(Z, X)$. Quale ipotesi della @prop:mph-dimension non è soddisfatta?
:::

::: exercise exr:mph-finitely-many-points {level=3}
Sia $X$ uno schema di tipo finito su $\mathbb{Z}$ e $q$ una potenza di un primo.

1. Dimostra che $X$ ha solo un numero finito di punti chiusi il cui campo residuo ha $q$ elementi.
2. Sia $X$ uno sottoschema chiuso di $\mathbb{A}^m_{\mathbb{Z}}$ e $q = p^n$. Dimostra che ce ne sono al più $q^m/n$.
3. Per $X = \mathbb{A}^1_{\mathbb{Z}}$ trova i numeri per $q = 2, 3, 4, 5, 7, 8, 9$.
:::

::: exercise exr:mph-ax {level=4 source=ax1969}
Sia $k$ un campo algebricamente chiuso, $X$ uno schema di tipo finito su $k$ e $f : X \to X$ un $k$-morfismo iniettivo. Dimostra che $f$ è suriettivo.

1. Dimostra che $X$ e $f$ provengono da un anello finitamente generato. Esiste un sottoanello $A \subseteq k$ che è finitamente generato su $\mathbb{Z}$, uno schema $X_0$ di tipo finito su $A$ e un $A$-morfismo $f_0 : X_0 \to X_0$. Il cambio di base a $k$ dà $X$ e $f$.
2. Sia $k$ la chiusura algebrica di $\mathbb{F}_p$. Usa gli insiemi finiti di punti a valori in $\mathbb{F}_{q^n}$.
3. In generale sia $E$ il prodotto fibrato di $f_0$ con se stesso, e $C \subseteq E$ il complementare dell'immagine della diagonale $X_0 \to E$. Dimostra che $C$ è costruibile e non ha punti sopra il punto generico di $\operatorname{Spec} A$.
4. Supponi che $f$ non sia suriettivo. Trova un punto chiuso $s$ di $\operatorname{Spec} A$ tale che la fibra di $f_0$ sopra $s$ contraddica la parte 2.

Ogni $k$-morfismo suriettivo $X \to X$ è iniettivo?
:::

## Approfondimenti

1. «L'immagine di un'applicazione polinomiale è data da equazioni e disequazioni.» Spiega questa frase a un amico con l'applicazione $(x, y) \mapsto (x, xy)$. Dove non vale per i numeri reali?
2. Un morfismo finito, un morfismo quasifinito e un morfismo con fibre infinite: descrivi cosa può accadere a un punto della fibra quando il punto della base si muove.
3. Che cosa impari su un'equazione su $\mathbb{Z}$ dalle sue soluzioni in caratteristica $0$? Che cosa non impari?

Progetto: scegli tre polinomi in $\mathbb{Z}[x, y]$. Conta i punti chiusi di grado $1$, $2$ e $3$ sopra i primi minori di $20$. Confronta i numeri con quelli della retta, e descrivi la differenza.
