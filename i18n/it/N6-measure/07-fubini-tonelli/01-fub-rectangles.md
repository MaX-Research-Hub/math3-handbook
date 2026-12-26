---
title: Rettangoli e sezioni
source: content/N6-measure/07-fubini-tonelli/01-fub-rectangles.md
source_hash: "a0f71be1"
translator: agent
reviewed_by: ""
---

In questo capitolo $(X, \mathcal{A}, \mu)$ e $(Y, \mathcal{B}, \nu)$ sono spazi di misura. Su $X \times Y$ gli insiemi più semplici sono i rettangoli $A \times B$, e l'area di un rettangolo dovrebbe essere $\mu(A) \nu(B)$.

## La σ-algebra prodotto

::: definition def:fub-product-sigma (σ-algebra prodotto)
Un **rettangolo misurabile** è un insieme $A \times B$ con $A \in \mathcal{A}$ e $B \in \mathcal{B}$. La **σ-algebra prodotto** $\mathcal{A} \otimes \mathcal{B}$ è la σ-algebra su $X \times Y$ generata dai rettangoli misurabili.
:::

I rettangoli sono facili da maneggiare, come mostra la @fig:fub-rectangles. L'intersezione di due rettangoli è un rettangolo,
$$ (A \times B) \cap (A' \times B') = (A \cap A') \times (B \cap B') , $$
quindi i rettangoli formano un π-sistema. Il complementare di un rettangolo è un'unione disgiunta di due rettangoli,
$$ (X \times Y) \setminus (A \times B) = \big((X \setminus A) \times Y\big) \cup \big(A \times (Y \setminus B)\big) . $$
Quindi le unioni disgiunte finite di rettangoli formano un'algebra (@exr:fub-rectangle-algebra).

::: figure fig:fub-rectangles {fig=n6-fub-rectangles width=0.95}
A sinistra: i rettangoli $[0, 2] \times [0, 1.2]$ e $[1.2, 3] \times [0.6, 1.8]$. La loro unione è suddivisa in tre rettangoli disgiunti, le cui aree $1.44 + 1.44 + 1.2$ danno $4.08 = 2.4 + 2.16 - 0.48$. A destra: nel quadrato $X \times Y = [0, 3]^2$, il complementare di $A \times B = [1, 2]^2$ è l'unione disgiunta di $(X \setminus A) \times Y$, in un colore, e $A \times (Y \setminus B)$, nell'altro.
:::

Per la retta e il piano la σ-algebra prodotto è quella che conosciamo.

::: proposition prop:fub-borel-plane
Gli insiemi di Borel di $\mathbb{R}^2$ sono gli insiemi di $\mathcal{B}(\mathbb{R}) \otimes \mathcal{B}(\mathbb{R})$. Allo stesso modo, $\mathcal{B}(\mathbb{R}^{j + k}) = \mathcal{B}(\mathbb{R}^j) \otimes \mathcal{B}(\mathbb{R}^k)$.
:::

::: proof
Ogni insieme aperto di $\mathbb{R}^2$ è un'unione numerabile di scatole aperte $(a, b) \times (c, d)$ con vertici razionali. Queste scatole sono rettangoli di insiemi di Borel, quindi ogni insieme aperto, e poi ogni insieme di Borel, appartiene alla σ-algebra prodotto. Viceversa, la proiezione $p(x, y) = x$ è continua, quindi $A \times \mathbb{R} = p^{-1}(A)$ è un insieme di Borel quando $A$ lo è (@prop:mfn-continuous-borel). Allo stesso modo $\mathbb{R} \times B$ è un insieme di Borel, e così pure $A \times B = (A \times \mathbb{R}) \cap (\mathbb{R} \times B)$. Quindi i generatori della σ-algebra prodotto sono insiemi di Borel. La dimostrazione per $\mathbb{R}^{j + k}$ è identica.
:::

## Sezioni

Per tagliare un insieme con una retta verticale si fissa $x$ e si considerano i punti $y$ tali che $(x, y) \in E$.

::: definition def:fub-section (Sezione)
Sia $E \subseteq X \times Y$, $x \in X$ e $y \in Y$. Le **sezioni di un insieme** $E$ in $x$ e in $y$ sono
$$ E_x = \{ y \in Y : (x, y) \in E \}, \qquad E^y = \{ x \in X : (x, y) \in E \} . $$
Per una funzione $f$ su $X \times Y$, le sezioni sono $f_x(y) = f(x, y)$ e $f^y(x) = f(x, y)$.
:::

Quindi $E_x$ è un sottoinsieme di $Y$ e $E^y$ è un sottoinsieme di $X$, come mostra la @fig:fub-sections. La sezione di un rettangolo è semplice: $(A \times B)_x$ è $B$ quando $x \in A$ e vuota quando $x \notin A$.

::: figure fig:fub-sections {fig=n6-fub-sections width=0.95}
A sinistra: una regione $E$ compresa tra due grafici. La sua sezione verticale $E_x$ in $x = 1.6$ è un intervallo, ridisegnato sull'asse $y$. La sua sezione orizzontale $E^y$ in $y = 0.8$ è formata da due intervalli, separati dalla gobba della curva inferiore, e ridisegnati sull'asse $x$. A destra: il rettangolo $A \times B$ con $A = [0.4, 1] \cup [1.4, 1.9]$ e $B = [0.5, 1.3]$. Ogni sezione verticale è $B$ o vuota, e ogni sezione orizzontale è $A$ o vuota.
:::

::: proposition prop:fub-sections
Se $E \in \mathcal{A} \otimes \mathcal{B}$, allora $E_x \in \mathcal{B}$ per ogni $x \in X$ e $E^y \in \mathcal{A}$ per ogni $y \in Y$. Se $f : X \times Y \to \overline{\mathbb{R}}$ è $\mathcal{A} \otimes \mathcal{B}$-misurabile, allora ogni $f_x$ è $\mathcal{B}$-misurabile e ogni $f^y$ è $\mathcal{A}$-misurabile.
:::

::: proof
Fissa $x$ e sia $\mathcal{G}$ la famiglia degli insiemi $E \subseteq X \times Y$ con $E_x \in \mathcal{B}$. Contiene ogni rettangolo. È una σ-algebra, perché le sezioni commutano con complementari e unioni:
$$ \big((X \times Y) \setminus E\big)_x = Y \setminus E_x, \qquad \Big(\bigcup_n E_n\Big)_x = \bigcup_n (E_n)_x . $$
Quindi $\mathcal{G}$ contiene $\mathcal{A} \otimes \mathcal{B}$. Per una funzione, $\{f_x > t\} = \{f > t\}_x$, che appartiene a $\mathcal{B}$. La dimostrazione per $E^y$ e $f^y$ è identica.
:::

Questa dimostrazione è un caso di un metodo comune: per dimostrare che ogni insieme di una σ-algebra ha una certa proprietà, si dimostra che gli insiemi con quella proprietà formano una σ-algebra che contiene i generatori.

::: check chk:fub-rectangles
1. Trova le sezioni $E_x$ ed $E^y$ del triangolo $E = \{(x, y) : 0 \le y \le x \le 1\}$.
2. Dimostra che la diagonale $\{(x, x) : x \in \mathbb{R}\}$ appartiene a $\mathcal{B}(\mathbb{R}) \otimes \mathcal{B}(\mathbb{R})$.
3. Sia $f(x, y) = \mathbf{1}_{\mathbb{Q}}(x - y)$. La funzione $f$ è misurabile secondo Borel su $\mathbb{R}^2$? Quali sono le sue sezioni $f_x$?
:::
