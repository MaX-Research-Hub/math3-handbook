---
title: Esattezza a destra
source: content/A6-modules/05-tensor-modules/04-tnsm-right-exact.md
source_hash: "4232c536"
translator: agent
reviewed_by: ""
---

## Prodotti tensoriali di applicazioni

Siano $f : M \to M'$ e $g : N \to N'$ omomorfismi rispettivamente di $R$-moduli destri e di $R$-moduli sinistri. L'applicazione $(m, n) \mapsto f(m) \otimes g(n)$ è additiva in ciascuna variabile e bilanciata:
$$ f(mr) \otimes g(n) = f(m)r \otimes g(n) = f(m) \otimes r\,g(n) = f(m) \otimes g(rn) . $$
Quindi il @thm:tnsm-universal fornisce un omomorfismo $f \otimes g : M \otimes_R N \to M' \otimes_R N'$ tale che
$$ (f \otimes g)(m \otimes n) = f(m) \otimes g(n) . $$
Con una verifica sui tensori puri si ottiene $(f'f) \otimes (g'g) = (f' \otimes g')(f \otimes g)$ e $\mathrm{id}_M \otimes \mathrm{id}_N = \mathrm{id}$. Per gli spazi vettoriali questa è l'applicazione della @prop:tp-map-product. Scriviamo $f \otimes 1$ per $f \otimes \mathrm{id}_N$.

## Un'applicazione iniettiva che diventa nulla

La successione
$$ 0 \to \mathbb{Z} \xrightarrow{\ 2\ } \mathbb{Z} \xrightarrow{\ \pi\ } \mathbb{Z}/2 \to 0 $$
è esatta (@ex:exsq-two). Tensorizziamola con $\mathbb{Z}/2$. Per la @prop:tnsm-unit e la @prop:tnsm-cyclic-groups, ogni termine diventa $\mathbb{Z}/2$, e la prima applicazione diventa
$$ (2 \otimes \mathrm{id})(k \otimes b) = 2k \otimes b = k \otimes 2b = k \otimes 0 = 0 , $$
mentre $\pi \otimes \mathrm{id}$ è un isomorfismo. La nuova successione
$$ \mathbb{Z}/2 \xrightarrow{\ 0\ } \mathbb{Z}/2 \xrightarrow{\ \cong\ } \mathbb{Z}/2 \to 0 $$
è esatta, ma non con $0 \to$ davanti (@fig:tnsm-not-left-exact). A meno di $2\mathbb{Z} \cong \mathbb{Z}$, questa è la situazione dell'@ex:tnsm-2z.

::: figure fig:tnsm-not-left-exact {fig=a6-tnsm-not-left-exact width=0.9}
La tensorizzazione può distruggere l'iniettività di un'applicazione. (a) La moltiplicazione per $2$ su $\mathbb{Z}$ è iniettiva; i numeri dispari, vuoti, non appartengono alla sua immagine. (b) Il suo prodotto tensoriale con $\mathbb{Z}/2$ è l'applicazione $2 \otimes \mathrm{id}$ di $\mathbb{Z} \otimes \mathbb{Z}/2 \cong \mathbb{Z}/2$. Manda $1 \otimes 1$ in $2 \otimes 1 = 1 \otimes 2 = 0$, quindi è l'applicazione nulla.
:::

Quindi la tensorizzazione non è esatta a sinistra, ma è esatta a destra.

## Esattezza a destra

::: theorem thm:tnsm-right-exact (Il prodotto tensoriale è esatto a destra)
Sia $N$ un $R$-modulo sinistro e sia
$$ M' \xrightarrow{\ f\ } M \xrightarrow{\ g\ } M'' \to 0 $$
una successione esatta di $R$-moduli destri. Allora
$$ M' \otimes_R N \xrightarrow{\ f \otimes 1\ } M \otimes_R N \xrightarrow{\ g \otimes 1\ } M'' \otimes_R N \to 0 $$
è esatta. Analogamente, una successione esatta $N' \to N \to N'' \to 0$ di $R$-moduli sinistri fornisce una successione esatta $M \otimes_R N' \to M \otimes_R N \to M \otimes_R N'' \to 0$ per ogni $R$-modulo destro $M$.
:::

::: proof
Dimostriamo la prima parte. Sia $L = \operatorname{im}(f \otimes 1)$.

$g \otimes 1$ è suriettiva, poiché ogni tensore puro $g(m) \otimes n$ di $M'' \otimes_R N$ è $(g \otimes 1)(m \otimes n)$.

$L \subseteq \ker(g \otimes 1)$, poiché $(g \otimes 1)(f \otimes 1) = (gf) \otimes 1 = 0$.

$\ker(g \otimes 1) \subseteq L$. $g \otimes 1$ induce $\bar g : (M \otimes_R N)/L \to M'' \otimes_R N$ con $\bar g(m \otimes n + L) = g(m) \otimes n$. Costruiamo un'inversa sinistra $h$ di $\bar g$. Per $m'' \in M''$, scegliamo $m$ tale che $g(m) = m''$ e poniamo
$$ \beta(m'', n) = m \otimes n + L . $$
Non dipende da $m$: se $g(m_1) = m''$, allora $m - m_1 = f(m')$ per un certo $m'$, quindi $(m - m_1) \otimes n \in L$. L'applicazione $\beta$ è bilanciata, poiché $g(m + m_1) = g(m) + g(m_1)$, $g(mr) = g(m)r$ e $mr \otimes n = m \otimes rn$. Quindi il @thm:tnsm-universal fornisce $h$ con $h(g(m) \otimes n) = m \otimes n + L$. Allora $h\bar g$ fissa le classi $m \otimes n + L$, che generano $(M \otimes_R N)/L$, dunque $h\bar g = \mathrm{id}$. Così $\bar g$ è iniettiva e $\ker(g \otimes 1) = L$.
:::

::: lean thm:tnsm-right-exact
:::

Quindi $M'' \otimes_R N$ è il quoziente di $M \otimes_R N$ per l'immagine di $M' \otimes_R N$. Il Capitolo 7 chiama un modulo $N$ piatto quando $- \otimes_R N$ conserva tutte le applicazioni iniettive, e quindi conserva tutte le successioni esatte. Dall'esempio sopra, $\mathbb{Z}/2$ non è piatto su $\mathbb{Z}$.

## Somme dirette

::: proposition prop:tnsm-direct-sums (Prodotti tensoriali e somme dirette)
Sia $(M_i)_{i \in I}$ una famiglia di $R$-moduli destri e $N$ un $R$-modulo sinistro. Allora
$$ \Bigl(\bigoplus_{i \in I} M_i\Bigr) \otimes_R N \cong \bigoplus_{i \in I} (M_i \otimes_R N), \qquad (m_i)_i \otimes n \mapsto (m_i \otimes n)_i . $$
Analogamente, $M \otimes_R \bigoplus_j N_j \cong \bigoplus_j (M \otimes_R N_j)$ per un $R$-modulo destro $M$ e una famiglia di $R$-moduli sinistri $N_j$.
:::

::: proof
Per $m = (m_i)_i$, solo un numero finito di $m_i$ è non nullo, quindi $(m, n) \mapsto (m_i \otimes n)_i$ è un'applicazione bilanciata a valori in $\bigoplus_i (M_i \otimes_R N)$. Quindi il @thm:tnsm-universal fornisce $\Phi$ con $\Phi(m \otimes n) = (m_i \otimes n)_i$. Con le inclusioni $\iota_i$ (@def:modh-direct-sum), poniamo $\Psi(x) = \sum_i (\iota_i \otimes 1)(x_i)$. Allora $\Psi\Phi(m \otimes n) = m \otimes n$, e $\Phi\Psi(x) = x$ quando $x$ ha una sola coordinata non nulla $x_k = m_k \otimes n$. Tali elementi generano la somma diretta, quindi $\Phi$ e $\Psi$ sono inverse l'una dell'altra.
:::

::: lean prop:tnsm-direct-sums
:::

Ad esempio, $(\mathbb{Z} \oplus \mathbb{Z}/4) \otimes \mathbb{Z}/10 \cong \mathbb{Z}/10 \oplus \mathbb{Z}/2$.

## Moduli liberi

Un [[free-module|modulo libero]] è una somma diretta di copie di $R$ (@def:modh-free).

::: theorem thm:tnsm-free (Prodotti tensoriali di moduli liberi)
Sia $R$ un anello.

1. Per ogni $R$-modulo sinistro $M$, $R^n \otimes_R M \cong M^n$ come $R$-moduli sinistri, con $(r_1, \dots, r_n) \otimes m \mapsto (r_1 m, \dots, r_n m)$.
2. Sia $R$ commutativo e siano $E$ e $F$ due $R$-moduli liberi con basi $(e_i)_{i \in I}$ e $(f_j)_{j \in J}$. Allora i tensori $e_i \otimes f_j$ formano una base di $E \otimes_R F$. Quindi $R^m \otimes_R R^n \cong R^{mn}$.
:::

::: proof
1. Per la @prop:tnsm-direct-sums e la @prop:tnsm-unit,
$$ R^n \otimes_R M \cong \bigoplus_{i = 1}^n (R \otimes_R M) \cong M^n, \qquad (r_i)_i \otimes m \mapsto (r_i \otimes m)_i \mapsto (r_i m)_i . $$
Entrambe le applicazioni sono $R$-lineari rispetto all'azione della @prop:tnsm-bimodule.
2. Scriviamo $E = \bigoplus_i R e_i$. Come al punto 1, la @prop:tnsm-direct-sums e la @prop:tnsm-unit danno $E \otimes_R F \cong \bigoplus_{i \in I} F$, e $e_i \otimes f_j$ va in $f_j$ nella posizione $i$. Questi elementi formano una base di $\bigoplus_i F$.
:::

::: lean thm:tnsm-free
:::

Per $x = \sum_i x_i e_i$ e $y = \sum_j y_j f_j$, $x \otimes y = \sum_{i, j} x_i y_j\, e_i \otimes f_j$, con matrice dei coefficienti $x y^{\mathsf T}$. In $\mathbb{Z}^2 \otimes \mathbb{Z}^3$, per esempio, $(1, 2) \otimes (3, -1, 4)$ ha i coefficienti $\begin{pmatrix} 3 & -1 & 4 \\ 6 & -2 & 8 \end{pmatrix}$. Un tensore puro ha matrice dei coefficienti di rango al più $1$, quindi $e_1 \otimes f_1 + e_2 \otimes f_2$ non è un tensore puro.

## Prodotti tensoriali da una presentazione

L'esattezza a destra trasforma una presentazione di $M$ in una presentazione di $M \otimes_R N$. Sia $R$ commutativo e sia $M = R^l / AR^k$ per una matrice $A$ di tipo $l \times k$ (@def:modh-presentation), in modo che $R^k \xrightarrow{A} R^l \to M \to 0$ sia esatta. Per il @thm:tnsm-right-exact e il punto 1 del @thm:tnsm-free,
$$ N^k \xrightarrow{\ A\ } N^l \to M \otimes_R N \to 0 $$
è esatta, dove $A$ agisce sulle colonne degli elementi di $N$: $e_j \otimes n$ va in $Ae_j \otimes n = \sum_i a_{ij}\, e_i \otimes n$, cioè nella colonna $(a_{1j} n, \dots, a_{lj} n)$. Quindi $M \otimes_R N \cong N^l / AN^k$. Per $N = R/I$, questo è il modulo presentato da $A$ con i suoi elementi letti modulo $I$.

Prendiamo $M = \mathbb{Z}^2/A\mathbb{Z}^2$ con $A = \begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$. Modulo $2$, $A$ è $0$, quindi $M \otimes \mathbb{Z}/2 \cong (\mathbb{Z}/2)^2$. Modulo $5$, $A$ è $\begin{pmatrix} 4 & 1 \\ 1 & 4 \end{pmatrix}$, di rango $1$ su $\mathbb{Z}/5$, quindi $M \otimes \mathbb{Z}/5 \cong \mathbb{Z}/5$. La forma normale di Smith $\operatorname{diag}(2, 10)$ di $A$ dà $M \cong \mathbb{Z}/2 \oplus \mathbb{Z}/10$, e l'@eq:tnsm-groups dà gli stessi risultati. Il metodo non richiede la forma normale di Smith.

::: check chk:tnsm-right-exact
1. Tensorizza $0 \to \mathbb{Z} \xrightarrow{3} \mathbb{Z} \to \mathbb{Z}/3 \to 0$ con $\mathbb{Z}/3$. Quali applicazioni diventano nulle, e dove viene meno l'esattezza?
2. Tensorizza la stessa successione con $\mathbb{Z}/2$. Il risultato è esatto, con $0 \to$ davanti?
3. Scrivi $(1, 2) \otimes (3, 1)$ in $\mathbb{Z}^2 \otimes \mathbb{Z}^2$ nella base $e_i \otimes f_j$.
4. Calcola $(\mathbb{Z} \oplus \mathbb{Z}/3) \otimes \mathbb{Z}/6$ con la @prop:tnsm-direct-sums.
:::
