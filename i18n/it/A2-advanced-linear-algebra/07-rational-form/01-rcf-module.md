---
title: Il modulo di un operatore
source: content/A2-advanced-linear-algebra/07-rational-form/01-rcf-module.md
source_hash: "9cb8f4e4"
translator: agent
reviewed_by: ""
---

Sia $T$ un operatore su uno spazio vettoriale $V$ di dimensione finita $n$ su un campo $F$. Per un polinomio $p$ in $F[x]$ e un vettore $v$, il vettore $p(T)v$ è definito, e il Capitolo 5 ha mostrato che $p \mapsto p(T)$ conserva somme e prodotti (@prop:minp-evaluation). Quindi i polinomi agiscono su $V$, allo stesso modo degli scalari.

::: definition def:rcf-module-of-operator (Modulo di un operatore)
Il **modulo dell'operatore** $T$ è lo spazio $V$ con la moltiplicazione di un vettore per un polinomio
$$ p \cdot v = p(T) v \qquad (p \in F[x], \; v \in V). $$
Lo scriviamo $V_T$. Per una matrice $A$ di dimensione $n \times n$, scriviamo $V_A$ per il modulo di $A$ su $F^n$.
:::

::: lean def:rcf-module-of-operator
:::

Le regole di uno spazio vettoriale valgono per questa moltiplicazione, con i polinomi al posto degli scalari:
$$ p \cdot (u + v) = p \cdot u + p \cdot v, \quad (p + q) \cdot v = p \cdot v + q \cdot v, \quad (pq) \cdot v = p \cdot (q \cdot v), \quad 1 \cdot v = v. $$
La terza regola è $(pq)(T) = p(T) q(T)$. Un insieme con un'addizione e una moltiplicazione per gli elementi di un anello, con queste regole, è un [modulo]{.idx} sull'anello. A4 studia i moduli in generale. Qui ci serve solo il modulo $V_T$, e usiamo la parola come nome per questa struttura. Un polinomio costante $c$ agisce come lo scalare $c$, e $x$ agisce come $T$. Quindi $V_T$ racchiude lo spazio vettoriale $V$ e l'operatore $T$ in un unico oggetto.

C'è una grande differenza rispetto a uno spazio vettoriale. In uno spazio vettoriale, $c \cdot v = 0$ con $c \neq 0$ impone $v = 0$. In $V_T$, il polinomio $m_T$ non è $0$, e $m_T \cdot v = 0$ per ogni $v$.

::: example ex:rcf-module-diagonal (Il modulo di una matrice diagonale)
Sia $A = \operatorname{diag}(2, 3)$ su $\mathbb{Q}^2$. Allora $p \cdot (a, b) = (p(2) a, p(3) b)$. Il polinomio $x - 2$ annulla il primo asse, e $x - 3$ annulla il secondo. Il loro prodotto $(x - 2)(x - 3) = m_A$ annulla $\mathbb{Q}^2$. Il vettore $v = (1, 1)$ è annullato solo dai multipli di $m_A$, e $p \cdot v = (p(2), p(3))$ percorre tutto $\mathbb{Q}^2$ al variare di $p$ in $\mathbb{Q}[x]$.
:::

## Il dizionario

Ogni nozione relativa a un operatore ha un nome nel linguaggio dei moduli. Un [sottomodulo]{.idx} di $V_T$ è un sottospazio $W$ tale che $p \cdot w$ sta in $W$ per ogni $p$ e ogni $w$ in $W$. Un [omomorfismo di moduli]{.idx} $S: V_T \to V'_{T'}$ è un'applicazione lineare tale che $S(p \cdot v) = p \cdot S(v)$. Un isomorfismo di moduli è un omomorfismo di moduli iniettivo e suriettivo.

::: proposition prop:rcf-dictionary (Il dizionario)
Sia $T$ un operatore su $V$ e $T'$ un operatore su $V'$, entrambi su $F$.

1. Un sottospazio $W$ di $V$ è un sottomodulo di $V_T$ esattamente quando è invariante per $T$.
2. Un'applicazione lineare $S: V \to V'$ è un omomorfismo di moduli $V_T \to V'_{T'}$ esattamente quando $S T = T' S$.
3. $V_T$ e $V'_{T'}$ sono isomorfi esattamente quando esiste un'applicazione lineare invertibile $S: V \to V'$ con $T' = S T S^{-1}$. Per due matrici $n \times n$, $V_A \cong V_B$ esattamente quando $A$ e $B$ sono simili.
4. I polinomi $p$ tali che $p \cdot v = 0$ per ogni $v$ in $V$ sono i multipli di $m_T$.
5. Il più piccolo sottomodulo che contiene $v$ è $\{ p(T)v : p \in F[x] \}$, il sottospazio generato da $v, Tv, T^2 v, \dots$
:::

::: proof
1. Se $W$ è un sottomodulo, allora $x \cdot w = Tw$ appartiene a $W$. Se $W$ è invariante, allora $T^k w$ appartiene a $W$ per ogni $k$, e così anche ogni combinazione $p(T)w$.
2. Se $S$ è un omomorfismo di moduli, prendiamo $p = x$: $S(Tv) = T'S(v)$. Se $ST = T'S$, allora $S T^k = T'^k S$ per induzione, e quindi $S p(T) = p(T') S$ per ogni $p$.
3. Questa è la parte 2 per una $S$ invertibile. Per le matrici, una $S: F^n \to F^n$ invertibile è una matrice invertibile, e $B = SAS^{-1}$ è la definizione di similitudine.
4. Questa è la definizione di $m_T$ (@thm:minp-minimal-polynomial).
5. Ogni sottomodulo che contiene $v$ contiene ogni $p(T)v$. L'insieme di questi vettori è un sottomodulo, perché $q \cdot p(T)v = (qp)(T)v$.
:::

::: lean prop:rcf-dictionary
:::

La @fig:rcf-dictionary mette i due linguaggi uno accanto all'altro. Il resto del capitolo lavora in entrambi. Gli enunciati riguardano matrici e similitudine. Le dimostrazioni sono spesso più facili da leggere in termini di moduli.

::: figure fig:rcf-dictionary {fig=a2-rcf-dictionary width=0.85}
Il dizionario tra un operatore e il suo modulo. Ogni riga accoppia una nozione relativa a $T$ su $V$ (a sinistra) con la nozione relativa a $V_T$ su $F[x]$ (a destra).
:::

Il modulo della parte 5 è il sottospazio ciclico della sezione successiva. Anche le somme dirette del Capitolo 4 si traducono. Se $V = W_1 \oplus W_2$ con entrambi i $W_i$ invarianti, allora $V_T$ è la somma diretta dei sottomoduli $W_1$ e $W_2$. In una base formata da basi di $W_1$ e $W_2$, la matrice di $T$ è a blocchi diagonali (@thm:inv-block-triangular). Quindi una scomposizione di $V_T$ in sottomoduli è una scomposizione della matrice in blocchi. L'obiettivo del capitolo è una scomposizione di $V_T$ in pezzi il più semplici possibile.

::: pitfall pit:rcf-not-vector-space (Un modulo su F[x] non è uno spazio vettoriale su F[x])
L'anello $F[x]$ non è un campo: $x$ non ha inversa. Quindi i fatti sulle basi non si estendono. Per esempio, $V_T$ non ha una base su $F[x]$ a meno che $V = 0$, perché $m_T \cdot v = 0$ per ogni $v$, e quindi nessun singolo vettore è indipendente su $F[x]$. Il modulo $V_T$ ha una base su $F$, ma la sua struttura su $F[x]$ è una somma diretta di pezzi ciclici, come mostra questo capitolo.
:::

::: check chk:rcf-module
Sia $A = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ su $\mathbb{Q}^2$. Calcola $(x^2 + 3x + 5) \cdot (a, b)$ in $V_A$. Quali polinomi annullano ogni vettore? Trova i sottomoduli di $V_A$.
:::
