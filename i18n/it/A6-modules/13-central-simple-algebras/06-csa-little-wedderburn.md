---
title: Il piccolo teorema di Wedderburn
source: content/A6-modules/13-central-simple-algebras/06-csa-little-wedderburn.md
source_hash: "78cc5704"
translator: agent
reviewed_by: ""
---

Su $\mathbb{R}$ esiste un'algebra a divisione non commutativa, i quaternioni. Su un campo finito non ne esiste nessuna. Questa sezione lo dimostra due volte, con l'equazione delle classi e con i sottocampi massimali, e poi spezza ogni algebra di quaternioni su $\mathbb{F}_p$ con un algoritmo.

::: theorem thm:csa-little-wedderburn (Il piccolo teorema di Wedderburn)
Ogni anello a divisione finito è commutativo, quindi è un campo.
:::

::: lean thm:csa-little-wedderburn
:::

Questo è il **piccolo teorema di Wedderburn** [@wedderburn1905]. In A4 l'@exr:rng-wedderburn ne dà una dimostrazione guidata, e quella che segue fa lo stesso percorso.

## Una dimostrazione per conteggio

Sia $D$ un anello a divisione finito con centro $Z$. Allora $Z$ è un campo con $q \geq 2$ elementi, e $D$ è uno spazio vettoriale su $Z$ di una certa dimensione $n$, quindi $|D| = q^n$. Per $x \in D$, il centralizzatore $C_D(x) = \{ y \in D : xy = yx \}$ è un anello a divisione che contiene $Z$, quindi $|C_D(x)| = q^{d}$ per un certo $d = d(x)$. Se $x \notin Z$, allora $C_D(x)$ contiene $Z$ e $x$, quindi $d > 1$. Inoltre $d < n$, poiché $x$ non è centrale.

**Passo 1: $d$ divide $n$.** L'anello $D$ è uno spazio vettoriale sinistro sull'anello a divisione $C_D(x)$, di una certa dimensione $e$. Quindi $q^n = (q^d)^e$, e $n = de$.

**Passo 2: l'equazione delle classi.** Applichiamo il @thm:act-class-equation al gruppo $G = D^\times$. Il suo centro è $Z^\times$, con $q - 1$ elementi, e il centralizzatore di $x$ in $G$ è $C_D(x)^\times$. Quindi
$$ q^n - 1 = (q - 1) + \sum_{i=1}^{m} \frac{q^n - 1}{q^{d_i} - 1} , $$ {#eq:csa-class-equation}
dove ogni $d_i$ divide $n$ e $1 < d_i < n$.

**Passo 3: un polinomio che divide ogni termine.** Per $n \geq 1$ sia
$$ \Phi_n(t) = \prod_{\zeta} (t - \zeta) , $$
il prodotto sui numeri complessi $\zeta$ di ordine esattamente $n$ rispetto al prodotto. Ogni radice di $t^n - 1$ ha un ordine che divide $n$, quindi $t^n - 1 = \prod_{e \mid n} \Phi_e(t)$. Per induzione su $n$, $\Phi_n$ ha coefficienti interi: è $t^n - 1$ diviso per il polinomio monico a coefficienti interi $\prod_{e \mid n,\, e < n} \Phi_e$, e la divisione per un polinomio monico resta in $\mathbb{Z}[t]$. Per un primo $p$, $\Phi_p(t) = t^{p-1} + \dots + t + 1$, come nella @prop:irrt-cyclotomic-prime.

Sia $d \mid n$ con $d < n$. I fattori $\Phi_e$ di $t^d - 1$ hanno $e \mid d$, quindi compaiono tra i fattori di $t^n - 1$ diversi da $\Phi_n$. Dunque
$$ \frac{t^n - 1}{t^d - 1} = \Phi_n(t) \cdot \prod_{e \mid n,\ e \nmid d,\ e < n} \Phi_e(t) , $$
e $\Phi_n(q)$ divide l'intero $(q^n - 1)/(q^d - 1)$. Divide anche $q^n - 1$. Per l'@eq:csa-class-equation, l'intero $\Phi_n(q)$ divide $q - 1$.

**Passo 4: la limitazione.** Sia $n \geq 2$, e sia $\zeta \neq 1$ con $|\zeta| = 1$. Allora $\operatorname{Re} \zeta < 1$, e $|q - \zeta|^2 = q^2 - 2q \operatorname{Re}\zeta + 1 > (q - 1)^2$. Quindi $|\Phi_n(q)|$ è un prodotto di fattori maggiori di $q - 1 \geq 1$, e $|\Phi_n(q)| > q - 1$. Questo contraddice il Passo 3. Quindi $n = 1$ e $D = Z$.

::: example ex:csa-class-equation (Un'equazione delle classi che non può valere)
Supponiamo che un anello a divisione abbia centro $\mathbb{F}_2$ e $2^6 = 64$ elementi. I possibili $d_i$ sono $2$ e $3$, quindi l'@eq:csa-class-equation diventerebbe $63 = 1 + 21a + 9b$ con interi $a, b \geq 0$. Qui $\Phi_6(t) = t^2 - t + 1$ e $\Phi_6(2) = 3$. Il numero $3$ divide $63$, $21$ e $9$, quindi dovrebbe dividere $1$. Un anello di questo tipo non esiste.
:::

La @fig:csa-class-equation confronta $|\Phi_n(q)|$ con $q - 1$ per $q = 2, 3$ e $n$ piccolo.

::: figure fig:csa-class-equation {fig=a6-csa-class-equation width=0.95}
I valori $\Phi_n(q)$ per $n = 2, \dots, 6$, con $q = 2$ a sinistra e $q = 3$ a destra, su scala logaritmica. La linea tratteggiata è $q - 1$. Ogni valore sta sopra la linea: per $q = 2$ i valori sono $3, 7, 5, 31, 3$, e per $q = 3$ sono $4, 13, 10, 121, 7$.
:::

## Una dimostrazione con i sottocampi massimali

Siano $D$ e $Z = \mathbb{F}_q$ come sopra. Per la @prop:csa-dimension-square, $\dim_Z D = n^2$. Ogni $x \in D$ appartiene a un sottocampo massimale, poiché $Z[x]$ è un campo (come nella dimostrazione della @prop:csa-maximal-subfield) e un sottocampo di dimensione massima che lo contiene è massimale. Ogni sottocampo massimale $K$ ha $[K : Z] = n$ per la @prop:csa-maximal-subfield. Quindi due di essi, $K$ e $K'$, sono campi di spezzamento di $t^{q^n} - t$ su $Z$, e sono isomorfi su $Z$. Per il @thm:csa-skolem-noether, $K' = uKu^{-1}$ per un elemento invertibile $u$. Quindi il gruppo $G = D^\times$ è l'unione dei coniugati del suo sottogruppo $H = K^\times$.

Se $n \geq 2$, allora $H$ ha un indice $m \geq 2$ in $G$. Il coniugato $uHu^{-1}$ dipende solo dalla classe laterale $uH$, quindi ci sono al più $m$ coniugati, ciascuno con $|H|$ elementi, tutti contenenti $1$. La loro unione ha al più $m(|H| - 1) + 1 = |G| - m + 1 < |G|$ elementi, e questo è assurdo. Quindi $n = 1$ e $D = Z$.

## Il gruppo di Brauer di un campo finito

Un'algebra a divisione centrale su $\mathbb{F}_q$ è un anello a divisione finito, quindi è un campo per il @thm:csa-little-wedderburn, e coincide con il suo centro $\mathbb{F}_q$. Dunque
$$ \operatorname{Br}(\mathbb{F}_q) = 0 , $$
e ogni algebra centrale semplice su $\mathbb{F}_q$ è un anello di matrici $M_n(\mathbb{F}_q)$. Per $q = p$ dispari, ogni $(a, b)_{\mathbb{F}_p}$ è $M_2(\mathbb{F}_p)$. La norma di $x + yi + j$ è $x^2 - ay^2 - b$ per l'@eq:csa-norm. I quadrati $x^2$ con $x \in \mathbb{F}_p$ assumono $(p + 1)/2$ valori, e allo stesso modo gli elementi $b + ay^2$. Poiché $(p + 1)/2 + (p + 1)/2 > p$, i due insiemi si intersecano, e la norma ha uno zero. L'algoritmo che segue trasforma questo zero in matrici.

::: algorithm alg:csa-split (Spezzare un'algebra di quaternioni su un campo primo) {lean="none: the method needs a solution of a quadratic equation over a prime field and explicit matrices with the quaternion relations, a long computation that is not in Lean yet"}
Ingressi: un primo dispari $p$ e $a, b \in \mathbb{F}_p$ con $a, b \neq 0$. Uscita: $x, y \in \mathbb{F}_p$ con $x^2 - ay^2 = b$, e matrici $I, J \in M_2(\mathbb{F}_p)$ che danno un isomorfismo $(a, b)_{\mathbb{F}_p} \to M_2(\mathbb{F}_p)$ con $i \mapsto I$, $j \mapsto J$.

1. per $x = 0, 1, \dots, p - 1$ e $y = 0, 1, \dots, p - 1$: fermati alla prima coppia con $x^2 - ay^2 = b$
2. poni $I =  \begin{bmatrix} 0 & a \\ 1 & 0 \end{bmatrix}$ e $J = \begin{bmatrix} x & -ay \\ y & -x \end{bmatrix}$
3. verifica $I^2 = a$, $J^2 = b$ e $IJ = -JI$; restituisci $x, y, I, J$
:::

Il passo 1 termina per il conteggio appena fatto, dopo al più $p^2$ tentativi. Nel passo 2, $J^2 = (x^2 - ay^2) \cdot 1 = b$, e $IJ = \begin{bmatrix} ay & -ax \\ x & -ay \end{bmatrix} = -JI$. Quindi il @lem:csa-quaternion-maps dà l'applicazione, che è iniettiva per la @prop:csa-quaternion-simple. Per $a = b = -1$ le matrici sono quelle dell'@eq:csa-fp-matrices. La funzione `Split` di `examples/A6/quaternion` segue l'algoritmo.

I suoi test lo eseguono per ogni primo dispari $p < 60$ e molte coppie $a, b$. Danno anche una $I$ sbagliata, una $J$ sbagliata e uno zero sbagliato, per controllare che ogni verifica li rifiuti. L'@exr:csa-compute-split chiede la tabella degli zeri per $p < 50$.

::: check chk:csa-little-wedderburn
1. Calcola $\Phi_4(t)$ e $\Phi_4(3)$.
2. Scrivi l'@eq:csa-class-equation che avrebbe un anello a divisione con centro $\mathbb{F}_3$ e dimensione $4$, e dimostra che non vale.
3. Trova $x, y \in \mathbb{F}_5$ con $x^2 - 2y^2 = 3$.
:::
