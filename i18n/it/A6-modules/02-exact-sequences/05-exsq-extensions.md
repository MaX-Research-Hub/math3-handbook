---
title: Estensioni di moduli
source: content/A6-modules/02-exact-sequences/05-exsq-extensions.md
source_hash: "57b5baae"
translator: agent
reviewed_by: ""
---

## Estensioni equivalenti

Dati due moduli $A$ e $C$, ci chiediamo quali siano tutti i moduli $E$ che contengono una copia di $A$ con quoziente $C$. A3 ha posto la stessa domanda per i gruppi. Per i moduli la risposta è più regolare, e questa sezione la calcola per $A = C = \mathbb{Z}/p$.

::: definition def:exsq-module-extension (Estensione di moduli)
Siano $A$ e $C$ moduli sinistri su $R$. Un'**estensione di moduli** di $C$ per $A$ è una successione esatta breve $0 \to A \xrightarrow{f} E \xrightarrow{g} C \to 0$. Due estensioni $E$ ed $E'$ di $C$ per $A$ sono *equivalenti* se esiste un omomorfismo $\varphi: E \to E'$ tale che $\varphi f = f'$ e $g' \varphi = g$, cioè in modo che il diagramma
$$ \begin{array}{ccccccccc} 0 & \to & A & \xrightarrow{f} & E & \xrightarrow{g} & C & \to & 0 \\ & & \| & & \downarrow{\scriptstyle \varphi} & & \| & & \\ 0 & \to & A & \xrightarrow{f'} & E' & \xrightarrow{g'} & C & \to & 0 \end{array} $$ {#eq:exsq-equivalence}
commuti.
:::

::: lean def:exsq-module-extension
:::

Per il lemma dei cinque breve (@prop:exsq-short-five) l'applicazione $\varphi$ è un isomorfismo, e la sua inversa è ancora un'applicazione di questo tipo. Quindi l'equivalenza è una relazione di equivalenza: è riflessiva con $\varphi = \mathrm{id}$, simmetrica con $\varphi^{-1}$, e transitiva per composizione. L'*estensione spezzata* è $0 \to A \to A \oplus C \to C \to 0$, e un'estensione è equivalente ad essa esattamente quando si spezza, per il @thm:modh-split.

L'equivalenza chiede più di $E \cong E'$. L'isomorfismo deve essere l'identità su $A$ e sopra $C$. Vediamo ora che questa è una vera restrizione.

## Le estensioni di ℤ/p per ℤ/p

::: proposition prop:exsq-zp-extensions (Estensioni di ℤ/p per ℤ/p) {lean="none: the classification needs a count of all equivalence classes of extensions, a long case analysis that is not in Lean yet"}
Sia $p$ un primo. Esistono esattamente $p$ classi di estensioni di $\mathbb{Z}/p$ per $\mathbb{Z}/p$ come $\mathbb{Z}$-moduli. Una classe si spezza, con modulo centrale $\mathbb{Z}/p \oplus \mathbb{Z}/p$. Le altre $p - 1$ classi hanno tutte modulo centrale $\mathbb{Z}/p^2$.
:::

::: proof
Sia $0 \to \mathbb{Z}/p \xrightarrow{f} E \xrightarrow{g} \mathbb{Z}/p \to 0$ un'estensione. Scegliamo $e \in E$ con $g(e) = 1$. Allora $g(pe) = p \cdot 1 = 0$, quindi $pe \in \ker g = \operatorname{im} f$, e $pe = f(c)$ per un unico $c \in \mathbb{Z}/p$, poiché $f$ è iniettiva.

*Il numero $c$ non dipende da $e$.* Un'altra scelta è $e + f(a)$ con $a \in \mathbb{Z}/p$, e $p(e + f(a)) = pe + f(pa) = pe$, poiché $pa = 0$ in $\mathbb{Z}/p$.

*Ogni elemento di $E$ ha la forma $f(a) + je$.* Per $x \in E$, sia $j$ un intero con $g(x) = j \bmod p$. Allora $g(x - je) = 0$, quindi $x - je = f(a)$ per un certo $a$.

*Estensioni equivalenti hanno lo stesso $c$.* Sia $\varphi: E \to E'$ un'equivalenza. Allora $g'(\varphi(e)) = g(e) = 1$, quindi $\varphi(e)$ è un sollevamento di $1$ in $E'$, e $p\varphi(e) = \varphi(f(c)) = f'(c)$. Quindi $c' = c$.

*Estensioni con lo stesso $c$ sono equivalenti.* Sia $e'$ un sollevamento di $1$ in $E'$ con $pe' = f'(c)$. Poniamo $\varphi(f(a) + je) = f'(a) + je'$. Per vedere che è ben definita, supponiamo $f(a) + je = f(b) + ke$. Applichiamo $g$: allora $j \equiv k \pmod p$, diciamo $k = j + tp$. Allora $f(a) = f(b) + tpe = f(b + tc)$, quindi $a = b + tc$, e $f'(a) + je' = f'(b) + tf'(c) + je' = f'(b) + tpe' + je' = f'(b) + ke'$. L'applicazione $\varphi$ è additiva, e $\varphi f = f'$ e $g'\varphi = g$ valgono per la sua definizione.

*Ogni $c$ si realizza.* Per $c = 0$ prendiamo l'estensione spezzata, dove $e = (0, 1)$ ha $pe = 0$. Per $c \neq 0$ prendiamo $E = \mathbb{Z}/p^2$, con $g(x) = x \bmod p$ e $f(a) = p c^{-1} a$, dove $c^{-1}$ è l'inverso di $c$ modulo $p$ e $c^{-1}a$ si legge come intero. Questa $f$ è ben definita e iniettiva, la sua immagine è $p\mathbb{Z}/p^2 = \ker g$, e con $e = 1$ si ha $pe = p = f(c)$.

Quindi le classi corrispondono agli elementi $c$ di $\mathbb{Z}/p$. Quando $c \neq 0$, l'elemento $f(c)$ ha ordine $p$, quindi $e$ ha ordine $p^2$, e $E$ ha ordine $p^2$. Dunque $E$ è ciclico, $E \cong \mathbb{Z}/p^2$.
:::

La @fig:exsq-extensions disegna le tre classi per $p = 3$.

::: figure fig:exsq-extensions {fig=a6-exsq-extensions width=0.95}
Le tre classi di estensioni di $\mathbb{Z}/3$ per $\mathbb{Z}/3$. A sinistra: $\mathbb{Z}/3 \oplus \mathbb{Z}/3$, l'estensione spezzata. Al centro e a destra: $\mathbb{Z}/9$ con $f(x) = 3x$, e con $g(1) = 1$ oppure $g(1) = 2$; i punti colorati stanno sopra $1$. Le ultime due hanno lo stesso modulo centrale, ma non sono equivalenti.
:::

::: example ex:exsq-same-middle (Lo stesso modulo centrale, due classi)
Prendiamo $p = 3$ e $E = E' = \mathbb{Z}/9$ con $f(x) = f'(x) = 3x$. Sia $g(x) = x \bmod 3$ e $g'(x) = 2x \bmod 3$. Entrambe le righe sono esatte. In $E$ il sollevamento di $1$ è $e = 1$, e $3e = 3 = f(1)$, quindi $c = 1$. In $E'$ il sollevamento di $1$ è $e' = 2$, poiché $g'(2) = 4 \bmod 3 = 1$, e $3e' = 6 = f'(2)$, quindi $c' = 2$. Le due estensioni non sono equivalenti, benché i loro moduli centrali siano uguali. Un isomorfismo $\varphi$ di $\mathbb{Z}/9$ con $\varphi f = f'$ deve fissare $3$, quindi è la moltiplicazione per un elemento invertibile $u \equiv 1 \pmod 3$. Allora $g'\varphi(1) = 2u \bmod 3 = 2$, mentre $g(1) = 1$.
:::

## La somma di Baer

Le classi di estensioni di $C$ per $A$ formano un gruppo abeliano. Baer definì la somma di due estensioni nel 1934 [@baer1934]. Prendiamo il pullback di $E \oplus E' \to C \oplus C$ lungo la diagonale di $C$, e poi passa al quoziente per l'antidiagonale di $A$. Lo zero è la classe spezzata. Per $C = A = \mathbb{Z}/p$ la somma di Baer addiziona gli invarianti: la classe di $c$ più la classe di $c'$ è la classe di $c + c'$. Quindi il gruppo delle classi è $\mathbb{Z}/p$. A10 chiama questo gruppo $\operatorname{Ext}^1_R(C, A)$ e lo calcola a partire da una risoluzione proiettiva di $C$. Il Capitolo 3 dà il primo passo di quel metodo.

::: check chk:exsq-extensions
1. Trova l'invariante $c$ dell'estensione $0 \to \mathbb{Z}/5 \xrightarrow{f} \mathbb{Z}/25 \xrightarrow{g} \mathbb{Z}/5 \to 0$ con $f(x) = 10x$ e $g(x) = x \bmod 5$.
2. Le estensioni $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ sono tutte equivalenti? Quante classi ci sono?
3. Perché $0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$, con $f(x) = (x, x)$ e $g(x, y) = x + y$, si spezza?
:::
