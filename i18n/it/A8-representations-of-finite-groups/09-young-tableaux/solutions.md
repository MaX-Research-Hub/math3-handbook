---
title: Soluzioni
source: content/A8-representations-of-finite-groups/09-young-tableaux/solutions.md
source_hash: "0d575d03"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ytab-opening
1. La prima colonna contiene $1$ e altri due numeri, e i tableaux sono $12|34|5$, $12|35|4$, $13|24|5$, $13|25|4$ e $14|25|3$. Sono $5$.
2. Le righe sono $\{1, 3\}$ e $\{2, 4\}$, quindi $R_t = \{1, (1\ 3), (2\ 4), (1\ 3)(2\ 4)\}$. Le colonne sono $\{1, 2\}$ e $\{3, 4\}$, quindi $C_t = \{1, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$.
3. La riflessione manda la colonna $j$ di $t$ nella riga $j$ di $t'$, con gli stessi numeri. Quindi le permutazioni che fissano ogni colonna di $t$ sono quelle che fissano ogni riga di $t'$.
:::

::: answer chk:ytab-specht
1. Qui $C_t = \{1, (1\ 2)\}$, e $(1\ 2)t = 23|1$. Quindi $e_t = \{13|2\} - \{23|1\}$.
2. Se $\{qt\} = \{q't\}$ per $q, q' \in C_t$, allora $q^{-1}q' \in R_t \cap C_t = 1$. Quindi $e_t$ ha $|C_t|$ tabloidi. Le colonne di $(3, 2)$ hanno lunghezze $2, 2, 1$, da cui $2! \cdot 2! = 4$. Per $(2, 2, 1)$ le lunghezze sono $3, 2$, da cui $3! \cdot 2! = 12$.
3. Abbiamo $e_{12|3} = \{12|3\} - \{23|1\}$, $e_{23|1} = \{23|1\} - \{13|2\}$ e $e_{31|2} = \{13|2\} - \{12|3\}$. La somma è $0$.
:::

::: answer chk:ytab-submodule
1. Qui $\kappa_t = 1 - (1\ 3)$, e $(1\ 3)$ fissa $\{13|2\}$. Quindi $\kappa_t\{s\} = \{13|2\} - \{13|2\} = 0$. I numeri $1$ e $3$ stanno in una riga di $s$ e in una colonna di $t$, come prevede il punto 1.
2. Un sottomodulo di $M^{(2, 2)}$ isomorfo a $S^{(2, 1, 1)}$ darebbe un omomorfismo non nullo $S^{(2, 1, 1)} \to M^{(2, 2)}$. Allora $(2, 1, 1) \trianglerighteq (2, 2)$. Ma le somme parziali sono $2, 3$ contro $2, 4$, quindi ciò non vale.
3. $M^{(n - 1, 1)} = \mathbb{C}^n$, e $S^{(n - 1, 1)}$ è lo spazio dei vettori con somma delle coordinate pari a $0$. Il suo complemento ortogonale è la retta di $(1, 1, \dots, 1)$.
:::

::: answer chk:ytab-basis
1. I numeri $m_{1k}$ per $k = 1, 2, 3, 4$ sono $1, 1, 2, 2$ per $\{13|24\}$, $1, 1, 1, 2$ per $\{14|23\}$ e $0, 1, 2, 2$ per $\{23|14\}$. Quindi $\{13|24\} \trianglerighteq \{14|23\}$. I tabloidi $\{14|23\}$ e $\{23|14\}$ non sono confrontabili, poiché $1 > 0$ in $k = 1$ e $1 < 2$ in $k = 3$.
2. La colonna di $21|3$ è $\{2, 3\}$, quindi $e_{21|3} = \{12|3\} - \{13|2\}$. Poiché $e_{12|3} = \{12|3\} - \{23|1\}$ e $e_{13|2} = \{13|2\} - \{23|1\}$, si ottiene $e_{21|3} = e_{12|3} - e_{13|2}$.
3. Il prodotto è $\begin{pmatrix} 0 & 1 \\ -1 & -1 \end{pmatrix}$, la matrice di $(1\ 2)(2\ 3) = (1\ 2\ 3)$. La sua traccia è $-1$, e $\chi^{(2, 1)}$ in un $3$-ciclo vale $-1$.
:::

::: answer chk:ytab-rules
1. Gli angoli di $(3, 2)$ stanno nelle righe $1$ e $2$. Rimuovendoli si ottengono $(2, 2)$ e $(3, 1)$. Quindi la restrizione è $\chi^{(2, 2)} + \chi^{(3, 1)}$, con gradi $5 = 2 + 3$.
2. I due $1$ iniziano la prima riga. I riempimenti sono $112|23$ e $113|22$, quindi $K_{(3, 2)(2, 2, 1)} = 2$.
3. $K_{\lambda(2, 2)} \ne 0$ richiede $\lambda \trianglerighteq (2, 2)$, quindi $\lambda = (4), (3, 1), (2, 2)$. I riempimenti $1122$, $112|2$ e $11|22$ danno $\xi^{(2, 2)} = \chi^{(4)} + \chi^{(3, 1)} + \chi^{(2, 2)}$.
:::

::: answer chk:ytab-hooks
1. Le lunghezze degli uncini sono $4, 2$ nella prima riga, $3, 1$ nella seconda e $1$ nella terza. Quindi $f^{(2, 2, 1)} = 120/24 = 5$.
2. La casella $(1, 1)$ ha lunghezza dell'uncino $n$, le altre caselle della prima riga hanno $n - 2, n - 3, \dots, 1$, e la casella $(2, 1)$ ha $1$. Quindi $f^{(n - 1, 1)} = n!/(n \cdot (n - 2)!) = n - 1$.
3. L'uncino di $(1, 1)$ ha $7$ caselle, quindi la passeggiata si sposta in ciascuna delle altre $6$ con probabilità $1/6$.
:::

::: answer chk:ytab-mn
1. L'unica è la seconda riga, che lascia $(3)$, con altezza $0$. Le caselle $(1, 3)$ e $(2, 2)$ non sono adiacenti, e le altre coppie non lasciano un diagramma.
2. Per il punto 1, $\chi^{(3, 2)}$ in $(2, 2, 1)$ è uguale a $\chi^{(3)}$ in $(2, 1)$, che vale $1$.
3. $(2, 1, 1) = (4 - 2, 1^2)$, quindi $\chi^{(2, 1, 1)}$ vale $(-1)^2 = 1$ in un $4$-ciclo. $(2, 2)$ non è un uncino, quindi lì $\chi^{(2, 2)}$ vale $0$.
:::

## Esercizi

::: solution exr:ytab-small-shapes
Per $(2, 2)$ i tableaux sono $12|34$ e $13|24$. Per $(3, 1, 1)$ la prima colonna è $1, a, b$ con $2 \le a < b \le 5$, e gli altri numeri riempiono la prima riga: $123|4|5$, $124|3|5$, $125|3|4$, $134|2|5$, $135|2|4$ e $145|2|3$. Le lunghezze degli uncini sono $3, 2, 2, 1$ e $5, 2, 1, 2, 1$, quindi la formula dà $24/12 = 2$ e $120/20 = 6$.
:::

::: solution exr:ytab-hook-lengths
Per $(3, 3)$ le lunghezze degli uncini sono $4, 3, 2$ e $3, 2, 1$, con prodotto $144$, quindi $f^{(3, 3)} = 720/144 = 5$. Per $(4, 2, 1)$ sono $6, 4, 2, 1$, poi $3, 1$, poi $1$, con prodotto $144$, quindi $f^{(4, 2, 1)} = 5040/144 = 35$.
:::

::: solution exr:ytab-polytabloid-21
La colonna di $t = 31|2$ è $\{3, 2\}$, e $(2\ 3)t = 21|3$. Quindi $e_t = \{13|2\} - \{12|3\}$. Con $e_{12|3} = \{12|3\} - \{23|1\}$ e $e_{13|2} = \{13|2\} - \{23|1\}$, si ha $e_t = e_{13|2} - e_{12|3}$.
:::

::: solution exr:ytab-kostka-four
Elenchiamo le partizioni come $(4), (3, 1), (2, 2), (2, 1, 1), (1^4)$. Le righe della matrice $(K_{\lambda\mu})$, con $\lambda$ in quest'ordine e $\mu$ in quest'ordine, sono $1, 1, 1, 1, 1$; poi $0, 1, 1, 2, 3$; poi $0, 0, 1, 1, 2$; poi $0, 0, 0, 1, 3$; poi $0, 0, 0, 0, 1$. Per esempio, $K_{(3, 1)(1^4)} = 3$ conta $123|4$, $124|3$ e $134|2$. Leggendo le colonne, $\xi^{(3, 1)} = \chi^{(4)} + \chi^{(3, 1)}$, $\xi^{(2, 2)} = \chi^{(4)} + \chi^{(3, 1)} + \chi^{(2, 2)}$ e $\xi^{(2, 1, 1)} = \chi^{(4)} + 2\chi^{(3, 1)} + \chi^{(2, 2)} + \chi^{(2, 1, 1)}$, come nella @sec:symr-tables. L'ultima colonna dà il carattere regolare $\chi^{(4)} + 3\chi^{(3, 1)} + 2\chi^{(2, 2)} + 3\chi^{(2, 1, 1)} + \chi^{(1^4)}$.
:::

::: solution exr:ytab-lean-transpose
```lean
import Mathlib.Combinatorics.Young.YoungDiagram

example (μ ν : YoungDiagram) (h : μ.transpose = ν.transpose) : μ = ν := by
  rw [← YoungDiagram.transpose_transpose μ, h, YoungDiagram.transpose_transpose]
```
La prima riscrittura trasforma l'obiettivo in `μ.transpose.transpose = ν`. L'ipotesi lo trasforma in `ν.transpose.transpose = ν`, e il lemma lo chiude.
:::

::: solution exr:ytab-n-cycle-mn
Una striscia di bordo di dimensione $n$ di $\lambda \vdash n$ è $\lambda/\emptyset$, l'intero diagramma. È connessa, quindi è una striscia di bordo esattamente quando non contiene un quadrato $2 \times 2$, cioè quando $\lambda_2 \le 1$ e $\lambda = (n - k, 1^k)$. Copre $k + 1$ righe, quindi la sua altezza è $k$. La regola con $\rho = (n)$ dà $\chi^\lambda(c) = (-1)^k\chi^\emptyset = (-1)^k$ per questa $\lambda$, e la somma vuota $0$ per le altre $\lambda$.
:::

::: solution exr:ytab-sum-squares-lattice
Per $\lambda \vdash n + 1$, la reciprocità e la regola di ramificazione danno $\langle \operatorname{Ind}\chi^\mu, \chi^\lambda \rangle = \langle \chi^\mu, \operatorname{Res}\chi^\lambda \rangle$, che vale $1$ se $\lambda$ copre $\mu$ e $0$ altrimenti. Il grado di $\operatorname{Ind}\chi^\mu$ è $[S_{n + 1} : S_n]f^\mu = (n + 1)f^\mu$, quindi $\sum_{\lambda \text{ copre } \mu} f^\lambda = (n + 1)f^\mu$. Allora
$$ \sum_{\lambda \vdash n + 1}(f^\lambda)^2 = \sum_\lambda f^\lambda\sum_{\lambda \text{ copre } \mu} f^\mu = \sum_{\mu \vdash n} f^\mu\sum_{\lambda \text{ copre } \mu} f^\lambda = (n + 1)\sum_\mu (f^\mu)^2 , $$
e l'induzione da $(f^{(1)})^2 = 1$ dà $n!$.
:::

::: solution exr:ytab-standard-rep
Un tableau standard di forma $(n - 1, 1)$ ha prima colonna $1, k$ con $2 \le k \le n$, quindi $e_t = v_k - v_1 = b_k$ per la @sec:ytab-specht. Sia $c = (1\ 2\ \cdots\ n)$. Allora $cv_k = v_{k + 1}$ con $v_{n + 1} = v_1$. Quindi $cb_k = v_{k + 1} - v_2 = b_{k + 1} - b_2$ per $k < n$, e $cb_n = v_1 - v_2 = -b_2$. La colonna di $b_k$ ha $-1$ nella riga di $b_2$ e, per $k < n$, $1$ nella riga di $b_{k + 1}$. L'unico elemento diagonale diverso da $0$ è il $-1$ in $b_2$. Quindi la traccia è $-1$, che è $\chi^{(n - 1, 1)}(c)$ per la @prop:ytab-n-cycle con $k = 1$.
:::

::: solution exr:ytab-straighten
Sia $t = 123|54$. La sua seconda riga ha una discesa nella colonna $1$, quindi prendiamo $A = \{5\}$ e $B = \{2, 4\}$. La relazione di Garnir è $e_t = e_{(2\ 5)t} + e_{(4\ 5)t} = e_{153|24} + e_{123|45}$. Ordinando la seconda colonna, $e_{153|24} = -e_{143|25}$. Ora $143|25$ ha la discesa $4 > 3$ nella sua prima riga, nella colonna $2$. Prendiamo $A = \{4, 5\}$ e $B = \{3\}$: $e_{143|25} = e_{134|25} + e_{145|23}$, e $e_{145|23} = -e_{135|24}$. Insieme,
$$ e_{123|54} = e_{123|45} - e_{134|25} + e_{135|24} . $$
:::

::: solution exr:ytab-conjugate
Riflettendo rispetto alla diagonale un tableau standard di forma $\lambda$ si ottiene un riempimento di $\lambda'$ le cui righe sono le vecchie colonne e le cui colonne sono le vecchie righe, quindi è standard. Riflettendo due volte si ritrova il tableau, quindi si tratta di una biiezione. Per la formula, l'uncino di $(i, j)$ in $\lambda$ si riflette nell'uncino di $(j, i)$ in $\lambda'$, quindi i prodotti delle lunghezze degli uncini coincidono. Per la @prop:symr-conjugate, $\chi^{\lambda'}(1) = \varepsilon(1)\chi^\lambda(1) = \chi^\lambda(1)$, che è lo stesso fatto.
:::

::: solution exr:ytab-dominance-tabloids
1. Il tabloide $\{t\}$ ha righe $\{1, 3\}$ e $\{2\}$, e $s = (2\ 3)t$ dà $\{s\}$ con righe $\{1, 2\}$ e $\{3\}$. Per $r = 1, 2, 3$, la prima riga contiene $m_{1r}(t) = 1, 1, 2$ e $m_{1r}(s) = 1, 2, 2$ numeri al più $r$. Entrambi i tableaux hanno $m_{2r} = r$. Quindi $m_{ir}(s) \ge m_{ir}(t)$ per ogni $i$ e $r$, con disuguaglianza stretta solo per $i = 1$, $r = 2$. Questo è il caso $a = 1$, $b = 2$ e $k \le r < l$ della dimostrazione, quindi $\{s\} \triangleright \{t\}$.
2. Sia $t$ con righe $3\ 1$ e $2$. La sua prima colonna contiene $3$ sopra $2$, quindi $t$ non è standard. Allora $q = (2\ 3)$ appartiene a $C_t$, e $qt$ ha righe $2\ 1$ e $3$. Quindi $\{t\}$ ha righe $\{1, 3\}$ e $\{2\}$, mentre $\{qt\}$ ha righe $\{1, 2\}$ e $\{3\}$. Questi sono i tabloidi del punto 1, quindi $\{qt\} \triangleright \{t\}$. Nella dimostrazione del lemma, togliendo le inversioni di $qt$ si arriva al tableau con colonne crescenti, che è $t$ solo quando $t$ è standard.
:::

::: solution exr:ytab-hooks-ten
Il test `TestHooks` in `examples/A8/young/young_test.go` elenca le $42$ partizioni di $10$ con `symmetric.Partitions(10)`, somma i quadrati di `Dim` e confronta con $10! = 3628800$. Il valore massimo è $f^{(4, 3, 2, 1)} = 768$, e nessuna altra partizione di $10$ lo raggiunge. Il test verifica solo la somma dei quadrati; i due valori più grandi si ottengono ordinando lo stesso elenco. Il valore successivo è $567$, in $(5, 3, 1, 1)$ e nella sua coniugata $(4, 2, 2, 1, 1)$.
:::

::: solution exr:ytab-submodule-field
Sia $u = \{1|2\}$ e $w = \{2|1\}$, quindi $M^{(1, 1)} = \mathbb{F}_2u \oplus \mathbb{F}_2w$, e $(1\ 2)$ scambia $u$ e $w$.

1. Per $t = 1|2$, $e_t = u - w = u + w$, e $S^{(1, 1)}$ è la retta di $u + w$. Allora $\langle u + w, u + w \rangle = 1 + 1 = 0$.
2. Un sottomodulo di dimensione $1$ è generato da un vettore $au + bw$ fissato da $(1\ 2)$, quindi $a = b$, e l'unica retta di questo tipo è $S^{(1, 1)}$. Quindi non esiste un complemento.
3. Il punto 1 usa $S^\lambda \cap (S^\lambda)^\perp = 0$, e il punto 2 usa $M^\lambda = S^\lambda \oplus (S^\lambda)^\perp$. Entrambe le proprietà vengono meno, poiché la forma non è definita positiva. Qui $S^{(1, 1)}$ è ancora irriducibile, ma è il modulo banale, come $S^{(2)}$.
:::

::: solution exr:ytab-branching-young
1. In un riempimento di $\lambda$ con contenuto $(\mu, 1)$, l'elemento massimo $l + 1$ compare una sola volta. Chiude la sua riga, poiché le righe crescono debolmente, e chiude la sua colonna, poiché le colonne crescono strettamente. Dunque si trova in un angolo e rimuovendolo si ottiene un riempimento di un certo $\nu$ coperto da $\lambda$, con contenuto $\mu$. Questa è una biiezione.
2. Il sottogruppo di Young $S_{(\mu, 1)} = S_\mu \times S_1$ è contenuto in $S_{n - 1}$. Per la @prop:indr-transitivity, $\operatorname{Ind}_{S_\mu \times 1}^{S_n}1 = \operatorname{Ind}_{S_{n - 1}}^{S_n}\operatorname{Ind}_{S_\mu}^{S_{n - 1}}1$.
3. Per la regola di Young e il punto 1, $\sum_\nu K_{\nu\mu}\operatorname{Ind}\chi^\nu = \xi^{(\mu, 1)} = \sum_\nu K_{\nu\mu}\sum_{\lambda \text{ copre } \nu}\chi^\lambda$. La matrice di Kostka di $S_{n - 1}$ è invertibile, quindi $\operatorname{Ind}\chi^\nu = \sum_{\lambda \text{ copre } \nu}\chi^\lambda$. Per la reciprocità, $\langle \operatorname{Res}\chi^\lambda, \chi^\nu \rangle$ vale $1$ se $\lambda$ copre $\nu$ e $0$ altrimenti, il che è il @thm:ytab-branching per i caratteri.
:::

::: solution exr:ytab-hook-frobenius
Nella riga $i$, le lunghezze degli uncini $h(i, c)$ decrescono strettamente in $c$, e $h(i, 1) = \lambda_i + k - i = l_i$. I numeri $l_i - l_j$ per $j > i$ sono distinti e appartengono a $1, \dots, l_i$. In totale ci sono $\lambda_i + (k - i) = l_i$ numeri. Supponiamo $h(i, c) = l_i - l_j$ con $j > i$. Allora $\lambda'_c - j = c - 1 - \lambda_j$. Se $\lambda_j \ge c$, la casella $(j, c)$ appartiene a $\lambda$, quindi il primo membro è $\ge 0$ e il secondo è $< 0$. Se $\lambda_j < c$, il primo membro è $< 0$ e il secondo è $\ge 0$. Quindi gli $l_i$ numeri sono distinti, e sono $1, \dots, l_i$. Il prodotto delle lunghezze degli uncini della riga $i$ è $l_i!/\prod_{j > i}(l_i - l_j)$, e il @thm:ytab-hook-length dà la formula.
:::

::: solution exr:ytab-basis-count
1. Sia $\mu$ con $d$ parti distinte. L'ultima riga di ogni lunghezza termina con una casella che si può togliere, quindi ce ne sono $d$. Si può aggiungere una casella in fondo alla prima riga di ogni lunghezza e sotto l'ultima riga, quindi ce ne sono $d + 1$. Il coefficiente di $\mu$ in $DU\mu$ è il numero delle caselle che si possono aggiungere, e in $UD\mu$ il numero di quelle che si possono togliere. Per $\kappa \ne \mu$ della stessa dimensione, il coefficiente in $DU\mu$ è il numero di $\lambda$ che coprono entrambe. Ciò vale $1$ se $\kappa$ e $\mu$ differiscono per una casella in ciascun senso, e $0$ altrimenti. Lo stesso vale per $UD\mu$, con $\mu \cap \kappa$ al posto di $\mu \cup \kappa$. Quindi $DU - UD = 1$.
2. Il coefficiente di $\lambda$ in $U^n\emptyset$ conta i cammini da $\emptyset$ a $\lambda$. Per il punto 1 e per induzione, $DU^m = U^mD + mU^{m - 1}$. Poiché $D\emptyset = 0$, $D^nU^n\emptyset = nD^{n - 1}U^{n - 1}\emptyset = \dots = n!\,\emptyset$.
3. Con le partizioni ortonormali, $D$ è l'aggiunto di $U$. Quindi $\sum_\lambda (f^\lambda)^2 = \langle U^n\emptyset, U^n\emptyset \rangle = \langle D^nU^n\emptyset, \emptyset \rangle = n!$. L'indipendenza dà $\dim S^\lambda \ge f^\lambda$. Per il @thm:ytab-irreducible e il @cor:chor-sum-squares, $\sum_\lambda (\dim S^\lambda)^2 = n! = \sum_\lambda (f^\lambda)^2$. Quindi $\dim S^\lambda = f^\lambda$ per ogni $\lambda$, e i politabloidi standard generano.
:::

::: solution exr:ytab-mn-proof
Seguiamo [@sagan2001, Capitolo 4].

1. Camminiamo lungo il bordo inferiore destro di $\lambda$ dal fondo della prima colonna alla cima dell'ultima colonna, con $k$ passi verso l'alto e $\lambda_1$ passi verso destra, numerati $0, 1, 2, \dots$. Prima del passo verso l'alto della riga $i$ vengono $\lambda_i$ passi verso destra e i $k - i$ passi verso l'alto delle righe inferiori, quindi esso ha posizione $l_i$. Una striscia di bordo di dimensione $r$ si stacca spostando un passo verso l'alto dalla posizione $l$ a una posizione libera $l - r$ e spostando lì il passo verso destra in $l$. Le righe della striscia sono i passi verso l'alto tra le due posizioni, più quello spostato, quindi l'altezza conta gli elementi di $L$ strettamente compresi tra $l - r$ e $l$.
2. Per l'@exr:symr-frobenius-formula, $\chi^\lambda(\rho) = \sum_w \varepsilon(w)\xi^{\lambda + \delta - w(\delta)}(\rho)$, e $\xi^\alpha(\rho)$ è il coefficiente di $x^\alpha$ in $P = \prod_m p_{\rho_m}$, dove $p_r = x_1^r + \dots + x_k^r$. Quindi $\chi^\lambda(\rho)$ è il coefficiente di $x^{\lambda + \delta}$ in $\sum_w \varepsilon(w)x^{w(\delta)}P = \det(x_i^{k - j})P = \prod_{i < j}(x_i - x_j)P$, e $\lambda + \delta = (l_1, \dots, l_k)$.
3. Scriviamo $P = p_{\rho_1}P'$ e $F = \prod_{i < j}(x_i - x_j)P'$. Il coefficiente di $x^L$ in $p_{\rho_1}F$ è la somma su $i$ dei coefficienti di $x^{L - \rho_1e_i}$ in $F$. Il polinomio $F$ è alternante. Quindi questo coefficiente è $0$ se $l_i - \rho_1 < 0$ oppure $l_i - \rho_1 \in L$, e altrimenti è $(-1)^m$ volte il coefficiente nell'esponente ordinato, dove $m$ è il numero degli $l_j$ attraversati. Per il punto 1, l'esponente ordinato appartiene a $\lambda \setminus \gamma$, e $m = \operatorname{ht}(\gamma)$. Per il punto 2 con $n - \rho_1$ al posto di $n$, il coefficiente è $\chi^{\lambda \setminus \gamma}(\rho_2, \dots)$.
:::

::: solution exr:ytab-jucys-murphy
Seguiamo [@okounkovvershik1996].

1. Per $\sigma \in S_{k - 1}$, $\sigma(i\ k)\sigma^{-1} = (\sigma(i)\ k)$, quindi $\sigma$ commuta con $X_k$. Poiché $X_j \in \mathbb{C}[S_{k - 1}]$ per $j < k$, gli $X_k$ commutano. Il coniugio permuta le trasposizioni di $S_k$, quindi la loro somma $T_k$ è centrale.
2. Con il prodotto scalare della @sec:ytab-submodule, il coefficiente è $\langle \tau e_t, \{t\} \rangle = \langle e_t, \tau\{t\} \rangle$, il coefficiente di $\tau\{t\}$ in $e_t$. Se $\tau$ appartiene a $R_t$, allora $\tau\{t\} = \{t\}$, con coefficiente $1$. Se $\tau$ appartiene a $C_t$, il coefficiente è $\varepsilon(\tau) = -1$. Altrimenti $\tau = (a\ b)$ con $a$ nella casella $(i, j)$ e $b$ nella casella $(i', j')$, con $i \ne i'$ e $j \ne j'$. Ogni riga di un tabloide $\{qt\}$ di $e_t$ contiene un numero da ciascuna delle colonne di $t$ che la intersecano. La riga $i$ di $\tau\{t\}$ non contiene alcun numero dalla colonna $j$, che interseca la riga $i$, quindi il coefficiente è $0$. Poiché $T_n$ commuta con ogni $\sigma \in S_n$, è un'applicazione equivariante del modulo irriducibile $S^\lambda$, quindi agisce come uno scalare per il lemma di Schur (@prop:ssm-schur-closed). Questo scalare è il coefficiente di $\{t\}$ in $T_ne_t$. Questo è il numero di coppie in una riga meno il numero di coppie in una colonna, $\sum_i\binom{\lambda_i}{2} - \sum_j\binom{\lambda'_j}{2} = \sum_{(i, j)}(j - i)$.
3. Sia $\lambda^{(k)}$ la forma dei numeri $\le k$ in $t$. La retta di $t$ sta in un sottomodulo per $S_k$ isomorfo a $S^{\lambda^{(k)}}$, e in uno per $S_{k - 1}$ isomorfo a $S^{\lambda^{(k - 1)}}$. Per il punto 2, $T_k$ e $T_{k - 1}$ vi agiscono tramite le somme dei contenuti di queste forme. Quindi $X_k = T_k - T_{k - 1}$ agisce tramite il contenuto della casella $\lambda^{(k)}/\lambda^{(k - 1)}$, la casella di $k$.
:::
