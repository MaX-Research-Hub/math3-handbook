---
title: Il lemma di Schur
source: content/A6-modules/10-semisimple-modules/02-ssm-schur.md
source_hash: "697a3fbb"
translator: agent
reviewed_by: ""
---

## Applicazioni tra moduli semplici

Il nucleo e l'immagine di un omomorfismo sono sottomoduli. Quando il dominio e il codominio sono semplici, ciascuno ha solo due possibilità, e resta pochissima scelta (@fig:ssm-schur).

::: theorem thm:ssm-schur (Il lemma di Schur)
Siano $S$ e $T$ moduli sinistri semplici su $R$ e sia $f : S \to T$ un'applicazione $R$-lineare. Allora $f = 0$ oppure $f$ è un isomorfismo. Quindi $\operatorname{Hom}_R(S, T) = 0$ quando $S \not\cong T$, e $\operatorname{End}_R(S)$ è un anello a divisione.
:::

::: proof
Il nucleo $\ker f$ è un sottomodulo di $S$, quindi è $0$ oppure $S$. L'immagine $f(S)$ è un sottomodulo di $T$, quindi è $0$ oppure $T$. Se $\ker f = S$, allora $f = 0$. Altrimenti $\ker f = 0$, quindi $f(S) \neq 0$ poiché $S \neq 0$. Allora $f(S) = T$, e $f$ è iniettiva e suriettiva.

Per $S = T$, ogni $f \in \operatorname{End}_R(S)$ non nullo è biiettiva, e la sua applicazione inversa è $R$-lineare. Quindi ogni elemento non nullo dell'anello $\operatorname{End}_R(S)$ ha un inverso. L'anello non è $0$, poiché l'identità di $S \neq 0$ non è $0$. Quindi è un anello a divisione.
:::

::: lean thm:ssm-schur
:::

Questo risultato è il **lemma di Schur**. È il motivo per cui gli anelli a divisione compaiono nella teoria dei moduli. Si presentano come anelli degli endomorfismi dei moduli semplici.

::: figure fig:ssm-schur {fig=a6-ssm-schur width=0.85}
Un'applicazione $f : S \to T$ tra moduli semplici. Il nucleo è uno dei due sottomoduli $0$ e $S$, e l'immagine è uno tra $0$ e $T$. O $f$ manda tutto $S$ in $0$ (sinistra), oppure è iniettiva e suriettiva (destra).
:::

::: example ex:ssm-end-column (Gli endomorfismi delle colonne)
Sia $D$ un anello a divisione, $R = M_n(D)$ e $S = D^n$. Per $d \in D$ sia $\rho_d(v) = vd$. Questa applicazione è $R$-lineare, poiché $A(vd) = (Av)d$. Viceversa, sia $f \in \operatorname{End}_R(S)$ e $f(e_1) = w$. Poiché $E_{11} e_1 = e_1$, si ottiene $w = f(E_{11} e_1) = E_{11} w$. Quindi $w = e_1 d$ per un certo $d \in D$. Ogni $v$ è della forma $A e_1$, con $A$ la matrice la cui prima colonna è $v$ e le altre sono $0$. Quindi $f(v) = A f(e_1) = A e_1 d = vd$, e $f = \rho_d$. Inoltre $\rho_d \rho_{d'}(v) = v d' d$, quindi l'applicazione $d \mapsto \rho_d$ inverte i prodotti. Quindi $\operatorname{End}_R(D^n) \cong D^{\mathrm{op}}$, l'anello opposto (@def:lmod-opposite-ring).
:::

## Gli endomorfismi su un campo algebricamente chiuso

Sia $k$ un campo. Una $k$-algebra $R$ è un anello dotato di un omomorfismo di anelli $k \to R$ nel centro di $R$. Allora un $R$-modulo è uno spazio vettoriale su $k$, e ogni $c \in k$ vi agisce come un'applicazione $R$-lineare, poiché $c$ commuta con $R$. Quindi $k$ è contenuto in $\operatorname{End}_R(S)$ come insieme delle moltiplicazioni per uno scalare.

::: proposition prop:ssm-schur-closed (Il lemma di Schur su un campo algebricamente chiuso)
Sia $k$ un campo algebricamente chiuso, $R$ una $k$-algebra e $S$ un $R$-modulo semplice con $\dim_k S$ finita. Allora ogni applicazione $R$-lineare $f : S \to S$ è $c \cdot \mathrm{id}$ per un certo $c \in k$. Quindi $\operatorname{End}_R(S) = k$.
:::

::: proof
L'applicazione $f$ è $k$-lineare sullo spazio $S \neq 0$ di dimensione finita. Il suo polinomio caratteristico ha una radice $c \in k$, poiché $k$ è algebricamente chiuso. Quindi $f - c \cdot \mathrm{id}$ non è iniettiva. È $R$-lineare, quindi è $0$ per il @thm:ssm-schur.
:::

::: lean prop:ssm-schur-closed
:::

La condizione su $k$ è necessaria. Su $\mathbb{R}$, il modulo $S = \mathbb{R}[x]/(x^2 + 1)$ è semplice su $A = \mathbb{R}[x]$, poiché $x^2 + 1$ è irriducibile. Le sue applicazioni $A$-lineari sono le applicazioni $s \mapsto as$ con $a$ nell'anello commutativo $S$ (@thm:lmod-end-of-r, con $R = S$, poiché $A$ agisce attraverso $S$). Quindi $\operatorname{End}_A(S) \cong \mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$. Questo è un anello a divisione più grande di $\mathbb{R}$. Nella base $1, x$, la classe di $x$ agisce come la rotazione $J$ di un angolo retto. Le applicazioni che commutano con $J$ sono le $a I + b J$, la copia di $\mathbb{C}$ in $M_2(\mathbb{R})$.

Lo stesso accade per un'algebra di gruppo. Il gruppo ciclico $C_3 = \langle g \rangle$ agisce su $S = \mathbb{Q}[x]/(x^2 + x + 1)$ con $g s = u s$, con $u$ la classe di $x$. Un sottospazio di $S$ invariante per $u$ è $0$, una retta o $S$. Una retta $\mathbb{Q}s$ renderebbe $s$ un autovettore, e $u$ non ha autovalori razionali. Quindi $S$ è un $\mathbb{Q}[C_3]$-modulo semplice, e $\operatorname{End}(S) \cong S \cong \mathbb{Q}(\omega)$ ha dimensione $2$ su $\mathbb{Q}$, con $\omega = e^{2\pi i/3}$. Su $\mathbb{C}$ l'operatore $u$ ha i due autovalori $\omega$ e $\omega^2$, e $\mathbb{C} \otimes_{\mathbb{Q}} S$ si spezza in due rette, ciascuna con anello degli endomorfismi $\mathbb{C}$.

Anche la dimensione finita è necessaria. Il campo $k(t)$ delle funzioni razionali è un modulo semplice su se stesso, come ogni campo. I suoi endomorfismi su $k(t)$ sono le moltiplicazioni per elementi di $k(t)$, che è più grande di $k$ (@exr:ssm-which-simple).

::: pitfall pit:ssm-schur-converse (Il viceversa non vale)
Un modulo il cui anello degli endomorfismi è un anello a divisione non è necessariamente semplice. Sia $R = T_2(k)$ l'anello delle matrici triangolari superiori su un campo $k$, e $M = k^2$ il modulo delle colonne. Un'applicazione $R$-lineare è una matrice $B$ che commuta con $E_{11}$, $E_{12}$ e $E_{22}$. La prima condizione rende $B$ diagonale, $B = \operatorname{diag}(a, b)$, e la seconda dà $a = b$. Quindi $\operatorname{End}_R(M) = k$, un campo. Ma $k e_1$ è un sottomodulo, quindi $M$ non è semplice.
:::

::: check chk:ssm-schur
1. Calcola $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/p, \mathbb{Z}/q)$ per primi $p \neq q$, e $\operatorname{End}_{\mathbb{Z}}(\mathbb{Z}/p)$.
2. Calcola $\operatorname{End}_{\mathbb{Q}[x]}(\mathbb{Q}[x]/(x^2 - 2))$.
3. Sia $S$ un $\mathbb{C}[x]$-modulo semplice. Perché $x$ agisce su $S$ come uno scalare?
:::
