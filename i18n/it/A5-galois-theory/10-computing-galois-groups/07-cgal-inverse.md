---
title: Il problema inverso
source: content/A5-galois-theory/10-computing-galois-groups/07-cgal-inverse.md
source_hash: "be17a85e"
translator: agent
reviewed_by: ""
---

Finora siamo partiti da un polinomio e ne abbiamo trovato il gruppo. Il **problema inverso di Galois** chiede il contrario: dato un gruppo finito $G$, esiste un'estensione di Galois $L/\mathbb{Q}$ con $\operatorname{Gal}(L/\mathbb{Q}) \cong G$? Equivalentemente, $G$ è il gruppo di qualche polinomio in $\mathbb{Q}[x]$? Nessuno conosce la risposta per tutti i gruppi finiti. Questa sezione dimostra che è sì per i gruppi abeliani e passa in rassegna il resto.

## Gruppi abeliani

I campi ciclotomici hanno gruppi abeliani, e i loro sottocampi realizzano ogni gruppo abeliano.

::: theorem thm:cgal-abelian-inverse (Ogni gruppo abeliano finito si realizza su Q) {lean="none: the proof needs primes in arithmetic progressions, which is left to a later pass"}
Sia $A$ un gruppo abeliano finito. Esiste allora un'estensione di Galois $E/\mathbb{Q}$, dentro un campo ciclotomico, con $\operatorname{Gal}(E/\mathbb{Q}) \cong A$.
:::

::: proof
Per il @thm:fab-structure, $A \cong C_{n_1} \times \dots \times C_{n_r}$ con $n_j \geq 2$. Per il punto 2 della @prop:cycl-primes-1-mod-n esistono infiniti primi $p \equiv 1 \pmod{n_j}$ per ogni $j$. Quindi possiamo scegliere primi distinti $p_1, \dots, p_r$ con $p_j \equiv 1 \pmod{n_j}$. Poniamo $m = p_1 \cdots p_r$ e $G = \operatorname{Gal}(\mathbb{Q}(\zeta_m)/\mathbb{Q})$.

Per il @thm:cycl-galois-group, $G \cong (\mathbb{Z}/m\mathbb{Z})^\times$. Il teorema cinese dei resti (@cor:rcrt-f1) dà un isomorfismo di anelli $\mathbb{Z}/m \cong \prod_j \mathbb{Z}/p_j$, e gli elementi invertibili di un prodotto sono i prodotti degli elementi invertibili (@prop:rcrt-units-product). Quindi
$$ G \cong (\mathbb{Z}/p_1)^\times \times \dots \times (\mathbb{Z}/p_r)^\times \cong C_{p_1 - 1} \times \dots \times C_{p_r - 1} , $$
poiché ogni $(\mathbb{Z}/p_j)^\times$ è ciclico (@prop:fab-field-cyclic). Essendo $n_j$ divisore di $p_j - 1$, l'applicazione $g \mapsto g^{(p_j - 1)/n_j}$ manda $C_{p_j - 1}$ nel suo sottogruppo di ordine $n_j$, che è $C_{n_j}$. Nel complesso queste applicazioni danno un omomorfismo suriettivo $G \to A$. Sia $N$ il suo kernel ed $E$ il campo fisso di $N$. Il gruppo $G$ è abeliano, quindi $N$ è normale, e per il punto 3 del @thm:ftgt-fundamental $E/\mathbb{Q}$ è di Galois con gruppo $G/N \cong A$.
:::

::: example ex:cgal-abelian-small (Due casi piccoli)
1. Per $A = C_3$, prendiamo $p = 7$. Il sottogruppo di ordine 2 in $(\mathbb{Z}/7)^\times$ è $\{\pm 1\}$, e il suo campo fisso è il sottocampo reale $\mathbb{Q}(\zeta_7 + \zeta_7^{-1})$. Il polinomio minimo di $2\cos(2\pi/7)$ è $x^3 + x^2 - 2x - 1$, il polinomio di terzo grado con $\Delta = 49$ dell'@ex:cgal-cubic-discriminants.
2. Per $A = C_2 \times C_2$, prendiamo $p_1 = 3$ e $p_2 = 5$. Allora $G \cong C_2 \times C_4$, ed $E$ è il campo fisso dei quadrati. È $\mathbb{Q}(\sqrt{-3}, \sqrt 5)$, poiché $\sqrt{-3} \in \mathbb{Q}(\zeta_3)$ e $\sqrt 5 \in \mathbb{Q}(\zeta_5)$ per la @prop:cycl-quadratic-subfield.
:::

Il teorema di Kronecker-Weber (@thm:cycl-kronecker-weber) aggiunge il viceversa: ogni estensione abeliana di $\mathbb{Q}$ è contenuta in un campo ciclotomico. Non sempre però basta uno dei campi $\mathbb{Q}(\zeta_m)$ usati nella dimostrazione, con $m$ dispari e privo di quadrati: $\mathbb{Q}(i)$, per esempio, non è contenuto in nessuno di questi.

## Oltre i gruppi abeliani

Per i gruppi non abeliani non esiste una riserva di campi altrettanto uniforme. Lo strumento principale è un teorema di Hilbert. Un polinomio $f \in \mathbb{Q}(t)[x]$ ha un gruppo di Galois sul campo $\mathbb{Q}(t)$ delle funzioni razionali. Hilbert dimostrò che la maggior parte dei valori di $t$ lo conserva.

::: proposition prop:cgal-hilbert-irreducibility (Teorema di irriducibilità di Hilbert) {lean="none: Hilbert's irreducibility theorem is not in Mathlib, and its proof is beyond this volume"}
Sia $f \in \mathbb{Q}[t_1, \dots, t_k][x]$ irriducibile e separabile sul campo $\mathbb{Q}(t_1, \dots, t_k)$, con gruppo $G$. Esistono allora infiniti $c \in \mathbb{Q}^k$ per cui $f(c, x)$ è irriducibile su $\mathbb{Q}$ con gruppo $G$.
:::

Non lo dimostriamo; le note del capitolo indicano dove trovare le dimostrazioni. Appliciamolo al polinomio generale
$$ f = x^n - t_1x^{n-1} + t_2x^{n-2} - \dots + (-1)^nt_n , $$
i cui coefficienti sono variabili nuove. Le sue radici $y_1, \dots, y_n$ soddisfano $t_k = e_k(y_1, \dots, y_n)$, e sono variabili indipendenti. Quindi il suo campo di spezzamento è $\mathbb{Q}(y_1, \dots, y_n)$. Ogni permutazione delle $y_i$ è un automorfismo su $\mathbb{Q}(t)$, e il gruppo è $S_n$. Per il teorema di Hilbert, $S_n$ è il gruppo di un polinomio in $\mathbb{Q}[x]$ per ogni $n$. Hilbert ottenne $A_n$ nello stesso articolo.

Gli altri risultati richiedono più strumenti. Šafarevič dimostrò che ogni gruppo finito risolubile si realizza su $\mathbb{Q}$. Noether chiese quando il campo degli invarianti di un gruppo che agisce su $\mathbb{Q}(y_1, \dots, y_n)$ è a sua volta un campo di funzioni razionali. Quando lo è, il teorema di Hilbert dà il gruppo su $\mathbb{Q}$, ma per alcuni gruppi la risposta è no. I metodi di rigidità realizzano la maggior parte dei gruppi semplici finiti. Si sa che tutti i gruppi semplici sporadici, tranne forse il gruppo di Mathieu $M_{23}$, si realizzano su $\mathbb{Q}$ [@malle1999].

## I gruppi di ordine al più 8

Ogni gruppo di ordine al più 8 si realizza come gruppo di un polinomio in questo volume. La tabella dà un polinomio per ciascuno.

| ordine | gruppo | polinomio | dove |
| --- | --- | --- | --- |
| 1 | $1$ | $x$ | |
| 2 | $C_2$ | $x^2 + 1$ | |
| 3 | $C_3$ | $x^3 - 3x + 1$ | @ex:cgal-cubic-groups |
| 4 | $C_4$ | $x^4 - 4x^2 + 2$ | @ex:cgal-quartic-groups |
| 4 | $V_4$ | $x^4 + 1$ | @ex:cgal-quartic-groups |
| 5 | $C_5$ | $x^5 + x^4 - 4x^3 - 3x^2 + 3x + 1$ | @ex:cgal-sextic-four |
| 6 | $C_6$ | $\Phi_7$ | @thm:cycl-galois-group |
| 6 | $S_3$ | $x^3 - 2$ | @ex:cgal-cubic-groups |
| 7 | $C_7$ | $x^7 + x^6 - 12x^5 - 7x^4 + 28x^3 + 14x^2 - 9x + 1$ | un periodo di Gauss di $\zeta_{29}$ |
| 8 | $C_8$ | $x^8 + x^7 - 7x^6 - 6x^5 + 15x^4 + 10x^3 - 10x^2 - 4x + 1$ | $2\cos(2\pi/17)$ |
| 8 | $C_4 \times C_2$ | $\Phi_{15}$ | @thm:cycl-galois-group |
| 8 | $C_2^3$ | $x^8 - 40x^6 + 352x^4 - 960x^2 + 576$ | $\sqrt 2 + \sqrt 3 + \sqrt 5$ |
| 8 | $D_4$ | $x^4 - 2$ | @prop:ftgt-d4 |
| 8 | $Q_8$ (@def:cos-quaternion) | $x^8 - 24x^6 + 144x^4 - 288x^2 + 144$ | $\sqrt{(2 + \sqrt 2)(3 + \sqrt 3)}$ |

La riga di $C_7$ è il polinomio minimo del periodo di Gauss $\zeta + \zeta^{12} + \zeta^{17} + \zeta^{28}$ per $\zeta = \zeta_{29}$, la somma sugli elementi del sottogruppo di ordine 4 di $(\mathbb{Z}/29)^\times$ (@def:cycl-gauss-period). Il suo campo è il campo fisso di quel sottogruppo, ciclico di grado 7. La riga di $C_8$ è il sottocampo reale di $\mathbb{Q}(\zeta_{17})$. La riga di $Q_8$ è la più difficile. Il campo $\mathbb{Q}(\sqrt{(2 + \sqrt 2)(3 + \sqrt 3)})$ è un esempio classico: è di Galois su $\mathbb{Q}$, di grado 8, e il suo gruppo è il gruppo dei quaternioni (@exr:cgal-q8).

::: check chk:cgal-inverse
1. Segui la dimostrazione del @thm:cgal-abelian-inverse per $A = C_5$. Quale primo e quale campo ciclotomico usa?
2. Perché la dimostrazione non può usare due volte lo stesso primo $p$, per $A = C_2 \times C_2$?
3. Il polinomio $x^4 + 1$ è una specializzazione del polinomio generale di quarto grado con gruppo $S_4$? Questo contraddice il teorema di Hilbert?
:::
