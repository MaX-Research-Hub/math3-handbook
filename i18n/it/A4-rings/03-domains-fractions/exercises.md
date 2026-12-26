---
title: Esercizi
source: content/A4-rings/03-domains-fractions/exercises.md
source_hash: "95f334fa"
translator: agent
reviewed_by: ""
---

::: exercise exr:idom-is-domain {level=1}
Quali di questi anelli sono domini d'integrità? Indica un motivo per ogni risposta.

1. $\mathbb{Z}/15$ e $\mathbb{Z}/13$.
2. $(\mathbb{Z}/4)[x]$.
3. $\mathbb{Q} \times \mathbb{Q}$.
4. L'insieme dei numeri complessi $a + 2bi$ con $a, b \in \mathbb{Z}$.
5. L'anello delle matrici reali diagonali $2 \times 2$.
:::

::: exercise exr:idom-char-product {level=1}
1. Trova la caratteristica di $\mathbb{Z}/4 \times \mathbb{Z}/6$, di $\mathbb{Z}/5 \times \mathbb{Z}/5$ e di $\mathbb{Z} \times \mathbb{Z}/2$.
2. Siano $R$ e $S$ anelli di caratteristiche positive $m$ e $n$. Dimostra che $\operatorname{char}(R \times S) = \operatorname{lcm}(m, n)$.
3. Quali dei tre anelli del punto 1 sono domini?
:::

::: exercise exr:idom-units-sqrt-minus-two {level=1}
In $\mathbb{Z}[\sqrt{-2}]$:

1. trova gli elementi invertibili;
2. trova tutti gli elementi di norma $2$, di norma $3$ e di norma $6$;
3. dimostra che $2 + \sqrt{-2} = \sqrt{-2}\,(1 - \sqrt{-2})$, e confronta le scomposizioni $6 = 2 \cdot 3$ e $6 = (2 + \sqrt{-2})(2 - \sqrt{-2})$ con quelle di $6$ in $\mathbb{Z}[\sqrt{-5}]$.
:::

::: exercise exr:idom-norm-mult {level=2}
1. Dimostra l'identità $(a^2 - db^2)(c^2 - de^2) = (ac + dbe)^2 - d(ae + bc)^2$ sviluppando entrambi i membri.
2. Poni $d = -1$. Usa $5 = 1^2 + 2^2$ e $13 = 2^2 + 3^2$ per scrivere $65$ come somma di due quadrati in due modi. (Suggerimento: usa $(1 + 2i)(2 + 3i)$ e $(1 + 2i)(2 - 3i)$.)
3. Poni $d = 2$. Usa $7 = 3^2 - 2 \cdot 1^2$ per trovare interi $u$ e $v$ con $49 = u^2 - 2v^2$ e $v \neq 0$.
:::

::: exercise exr:idom-sqrt3-units {level=2}
1. Dimostra che $2 + \sqrt 3$ è un elemento invertibile di $\mathbb{Z}[\sqrt 3]$, e deduci che $\mathbb{Z}[\sqrt 3]$ ha infiniti elementi invertibili.
2. Dimostra che nessun elemento di $\mathbb{Z}[\sqrt 3]$ ha norma $-1$. (Suggerimento: lavora modulo $3$.)
3. Dimostra che gli elementi invertibili di $\mathbb{Z}[\sqrt 3]$ sono i numeri $\pm(2 + \sqrt 3)^n$ con $n \in \mathbb{Z}$, con il metodo della @prop:idom-sqrt2-units.
:::

::: exercise exr:idom-finite-char {level=2}
Sia $R$ un anello finito con $n$ elementi.

1. Dimostra che $\operatorname{char} R$ è positiva e divide $n$. (Suggerimento: l'ordine additivo di $1$ nel gruppo $(R, +)$.)
2. Sia $R$ un dominio di caratteristica $p$. Usa il teorema di Cauchy (@thm:act-cauchy) per il gruppo $(R, +)$ per dimostrare che $n$ è una potenza di $p$, senza usare gli spazi vettoriali di A2.
3. Trova un anello con $12$ elementi e caratteristica $6$.
:::

::: exercise exr:idom-frac-gaussian {level=2}
1. Dimostra che $\mathbb{Q}(i)$ è un sottocampo di $\mathbb{C}$ e che ogni elemento di $\mathbb{Q}(i)$ è un quoziente di due interi gaussiani. Deduci che $\Phi : \operatorname{Frac} \mathbb{Z}[i] \to \mathbb{Q}(i)$ del @thm:idom-universal è un isomorfismo.
2. Scrivi $\dfrac{3 + 4i}{1 - 2i}$ e $\dfrac{2 + i}{1 + i}$ nella forma $r + si$. $1 - 2i$ divide $3 + 4i$ in $\mathbb{Z}[i]$? $1 + i$ divide $2 + i$?
:::

::: exercise exr:idom-frac-x2 {level=2}
Sia $F$ un campo, e sia $R = F[x^2]$ l'insieme dei polinomi in $F[x]$ che hanno solo potenze pari di $x$.

1. Dimostra che $R$ è un sottoanello di $F[x]$, quindi un dominio.
2. Per il @cor:idom-smallest-field, $\operatorname{Frac} R$ è una copia dell'insieme $L$ dei quozienti $f/g$ in $F(x)$ con $f, g \in R$. Dimostra che $x \notin L$.
3. Sia $\operatorname{char} F \neq 2$. Dimostra che $L$ è l'insieme degli $h$ in $F(x)$ con $h(-x) = h(x)$. (Suggerimento: moltiplica il numeratore e il denominatore di $h = f/g$ per $g(-x)$.)
:::

::: exercise exr:idom-zp-ideals {level=2}
Sia $p$ un primo.

1. Dimostra che ogni ideale non nullo di $\mathbb{Z}_{(p)}$ è $p^k\mathbb{Z}_{(p)}$ per un unico $k \geq 0$. (Suggerimento: prendi un elemento dell'ideale con il più piccolo $k$ nell'@eq:idom-zp-form.)
2. Deduci che ogni ideale di $\mathbb{Z}_{(p)}$ è principale, e che gli ideali formano una catena.
3. Dimostra che $\mathbb{Z}_{(p)}/p\mathbb{Z}_{(p)}$ è un campo con $p$ elementi.
:::

::: exercise exr:idom-universal-localization {level=3}
Sia $R$ un dominio, e sia $S$ un insieme moltiplicativo con $0 \notin S$. Sia $\varphi : R \to T$ un omomorfismo di anelli in un anello commutativo $T$ tale che $\varphi(s)$ sia un elemento invertibile di $T$ per ogni $s$ in $S$.

1. Dimostra che esiste un unico omomorfismo di anelli $\Phi : S^{-1}R \to T$ con $\Phi(a/1) = \varphi(a)$ per ogni $a$ in $R$, e che $\Phi(a/s) = \varphi(a)\varphi(s)^{-1}$.
2. Spiega perché il @thm:idom-universal è il caso $S = R \setminus \{0\}$.
3. Trova gli omomorfismi di anelli da $\mathbb{Z}[\tfrac12]$ a $\mathbb{Z}/5$, e dimostra che non ce ne sono da $\mathbb{Z}[\tfrac12]$ a $\mathbb{Z}/4$.
:::

::: exercise exr:idom-frobenius-onto {level=3}
Sia $p$ un primo.

1. Sia $F$ un campo finito di caratteristica $p$. Dimostra che ogni elemento di $F$ ha esattamente una radice $p$-esima in $F$. In $\mathbb{F}_9$ dell'@ex:idom-frobenius-f9, trova la radice cubica di $\alpha$.
2. Dimostra che $x$ non è una $p$-esima potenza in $\mathbb{F}_p(x)$. (Suggerimento: confronta i gradi in $f^p = xg^p$.)
3. Deduci che l'applicazione di Frobenius del campo infinito $\mathbb{F}_p(x)$ è iniettiva ma non suriettiva.
:::

::: exercise exr:idom-finite-ideals {level=3}
Sia $R$ un dominio d'integrità con solo un numero finito di ideali.

1. Per $a \neq 0$ in $R$, dimostra che $(a^n) = (a^{n+1})$ per un certo $n \geq 1$.
2. Deduci che $a$ è un elemento invertibile, quindi che $R$ è un campo.
3. Dai un esempio di un anello con un numero finito di ideali che non è un campo.
:::

::: exercise exr:idom-subrings-q {level=3}
Sia $A$ un sottoanello di $\mathbb{Q}$. Osserva che $A$ contiene $\mathbb{Z}$, poiché contiene $1$.

1. Sia $a/b \in A$ ridotta ai minimi termini. Dimostra che $1/b \in A$. (Suggerimento: usa il @thm:bezout.)
2. Sia $P$ l'insieme dei primi $p$ con $1/p \in A$, e sia $S$ l'insieme dei prodotti di primi in $P$, con $1$ come prodotto vuoto. Dimostra che $S$ è un insieme moltiplicativo e che $A = S^{-1}\mathbb{Z}$.
3. Deduci che i sottoanelli di $\mathbb{Q}$ corrispondono biunivocamente agli insiemi di numeri primi. Quale insieme dà $\mathbb{Z}$, quale dà $\mathbb{Q}$, e quale dà $\mathbb{Z}_{(3)}$?
:::

::: exercise exr:idom-gauss-fermat {level=4 source=gauss1801}
Gauss diede una dimostrazione del teorema di Fermat con il teorema del binomio nelle sue *Disquisitiones Arithmeticae* del 1801.

1. Siano $a_1, \dots, a_k$ elementi di un anello commutativo di caratteristica prima $p$. Dimostra che $(a_1 + \dots + a_k)^p = a_1^p + \dots + a_k^p$.
2. Deduci che $a^p \equiv a \pmod p$ per ogni intero $a \geq 0$, scrivendo $a = 1 + 1 + \dots + 1$.
3. Gauss usò invece i coefficienti multinomiali: dimostra direttamente che $p$ divide il coefficiente $p!/(e_1! \cdots e_k!)$ di $a_1^{e_1} \cdots a_k^{e_k}$ in $(a_1 + \dots + a_k)^p$, a meno che un $e_j$ sia uguale a $p$.
4. Conta le stringhe di lunghezza $p$ su un alfabeto di $a$ lettere che non sono tutte formate da una sola lettera, e raggruppale per rotazioni cicliche. Deduci $a^p \equiv a \pmod p$ per la terza volta.
:::

::: exercise exr:idom-pell {level=4 source=lenstra2002}
Sia $d > 1$ un intero che non è un quadrato perfetto.

1. Dimostra che le soluzioni intere di $x^2 - dy^2 = 1$ sono gli elementi $x + y\sqrt d$ di norma $1$ in $\mathbb{Z}[\sqrt d]$, e che formano un sottogruppo di indice $1$ o $2$ in $\mathbb{Z}[\sqrt d]^{\times}$.
2. Ammetti che esista un elemento invertibile $u \neq \pm 1$, come dimostra T1. Dimostra che esiste un elemento invertibile minimo $\varepsilon > 1$, e che gli elementi invertibili sono i numeri $\pm \varepsilon^n$ con $n \in \mathbb{Z}$.
3. Per $d = 7$, trova $\varepsilon$ con una ricerca su $b = 1, 2, 3, \dots$, e dimostra che nessun elemento invertibile ha norma $-1$.
4. Per $d = 61$, ammetti che $\varepsilon = 29718 + 3805\sqrt{61}$. Verifica che $N(\varepsilon) = -1$, e trova la soluzione minima di $x^2 - 61y^2 = 1$ in interi positivi.
:::

::: exercise exr:idom-units-compute {level=2 compute=true}
Usa il pacchetto `quadint` dell'@alg:idom-factor-norm.

1. Per $d = 2, 3, 5, 6, 7, 13$, elenca gli elementi invertibili di $\mathbb{Z}[\sqrt d]$ con $\lvert b \rvert \leq 10^5$. Trova l'elemento invertibile minimo $\varepsilon > 1$, e verifica che ogni elemento invertibile nell'elenco sia $\pm \varepsilon^n$.
2. Per quali di questi $d$ esiste un elemento invertibile di norma $-1$?
3. Per $d = -5$, elenca le scomposizioni di $6$, $9$, $14$ e $21$. Quante di queste hanno più di una scomposizione?
:::

## Parliamone

- La cancellazione è così naturale in $\mathbb{Z}$ che è facile dimenticare che è un teorema. Discuti con un amico dove hai usato la cancellazione nell'algebra scolastica, e quali di questi passi non valgono modulo $6$.
- La dimostrazione che un dominio finito è un campo non trova l'inverso. Rifletti su come si troverebbe $a^{-1}$ in pratica, in $\mathbb{Z}/p$ e in $\mathbb{F}_9$.
- Spiega a un amico perché i numeri razionali, le funzioni razionali e $\mathbb{Q}(i)$ sono tre casi di un'unica costruzione, e perché la costruzione non funziona per $\mathbb{Z}/6$.
- Un piccolo progetto: per ogni $d$ da $-10$ a $-1$, trova gli elementi di $\mathbb{Z}[\sqrt d]$ di norma al più $30$, e cerca numeri con due scomposizioni diverse.
