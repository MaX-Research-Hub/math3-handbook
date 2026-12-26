---
title: Soluzioni
source: content/A4-rings/03-domains-fractions/solutions.md
source_hash: "9dd0ad80"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:idom-domains
1. $\mathbb{Z}/9$ non è un dominio d'integrità, poiché $3 \cdot 3 = 0$. $\mathbb{Z}/11$ è un dominio d'integrità, poiché $11$ è primo. In $\mathbb{Z}[x]/(x^2)$ la classe $\alpha$ di $x$ non è nulla, ma $\alpha \cdot \alpha = 0$. In $\mathbb{Q} \times \mathbb{Q}$, $(1, 0)(0, 1) = (0, 0)$. Quindi solo $\mathbb{Z}/11$ è un dominio d'integrità.
2. Prendi $c = 4$, $a = 0$ e $b = 3$. Allora $ac = 0$ e $bc = 12 = 0$.
3. I valori $4x$ per $x = 1, 2, 3$ sono $4, 8, 1$. Quindi $4^{-1} = 3$.
4. $x^2 + x = x(x + 1)$ è uguale a $0$ per $x = 0, 2, 3, 5$. Queste sono quattro radici di un polinomio di grado $2$, ma $\mathbb{Z}/6$ non è un dominio d'integrità, quindi la @prop:idom-roots non si applica.
:::

::: answer chk:idom-quadratic
1. $(2 + \sqrt 3)(5 - 2\sqrt 3) = 10 - 4\sqrt 3 + 5\sqrt 3 - 6 = 4 + \sqrt 3$. Le norme sono $4 - 3 = 1$, $25 - 12 = 13$ e $16 - 3 = 13$, e $1 \cdot 13 = 13$.
2. Abbiamo bisogno di $a^2 + 5b^2 = 9$. Allora $b = 0$ e $a = \pm 3$, oppure $b = \pm 1$ e $a = \pm 2$. Gli elementi sono $\pm 3$ e $\pm 2 \pm \sqrt{-5}$, sei in tutto.
3. $N(3 + 2\sqrt 2) = 9 - 8 = 1$, quindi l'inverso è il coniugato $3 - 2\sqrt 2$. Poiché $(1 + \sqrt 2)^2 = 3 + 2\sqrt 2$, l'inverso è $(1 + \sqrt 2)^{-2}$.
4. No. Se $3 = (1 + \sqrt{-5})y$, allora $9 = 6N(y)$, ma $6$ non divide $9$.
:::

::: answer chk:idom-characteristic
1. Le caratteristiche sono $3$, $6$ e $3$. Per l'ultimo anello, $3 \cdot 1$ appartiene all'ideale $(3)$, ma $1$ e $2$ non vi appartengono, poiché $1/3$ e $2/3$ non sono interi gaussiani.
2. No, poiché $10$ non è primo (@thm:idom-characteristic). Poiché $10a = 0$, $25a = 5a + 2 \cdot 10a = 5a$.
3. Non ce n'è uno con $15$ elementi, poiché $15$ non è una potenza di un primo (@cor:idom-finite-domain-size). Ce n'è uno con $49$ elementi: i quadrati in $\mathbb{F}_7$ sono $0, 1, 2, 4$, quindi $x^2 - 3$ non ha radici in $\mathbb{F}_7$, e $\mathbb{F}_7[x]/(x^2 - 3)$ è un campo.
:::

::: answer chk:idom-frobenius
1. $(a + b)^3 = a^3 + b^3$ per l'@eq:idom-freshman. In caratteristica $2$, $(a + b)^4 = \big((a + b)^2\big)^2 = (a^2 + b^2)^2 = a^4 + b^4$.
2. $3^{13} \equiv 3 \pmod{13}$ per il @cor:idom-fermat. Poiché $2^3 = 8 \equiv 1 \pmod 7$, otteniamo $2^{100} = (2^3)^{33} \cdot 2 \equiv 2 \pmod 7$.
3. $\operatorname{Fr}(2 + \alpha) = 2 - \alpha = 2 + 2\alpha$. Poiché $\operatorname{Fr}^2$ è l'identità, $(1 + \alpha)^9 = \operatorname{Fr}^2(1 + \alpha) = 1 + \alpha$.
4. L'applicazione $x \mapsto x^2$ non lo è, poiché $(1 + 1)^2 = 4$ ma $1^2 + 1^2 = 2$. L'applicazione $x \mapsto x^3$ è l'identità di $\mathbb{Z}/6$, poiché $x^3 - x = (x - 1)x(x + 1)$ è un prodotto di tre interi consecutivi, quindi un multiplo di $6$. Quindi è un omomorfismo di anelli, sebbene $6$ non sia primo.
:::

::: answer chk:idom-fractions
1. La coppia $(a, b)$ è in relazione con $(1, 3)$ quando $3a = b$. Questo vale per $(2, 6)$, $(-1, -3)$ e $(5, 15)$, ma non per $(3, 1)$.
2. $\dfrac{1}{x} + \dfrac{1}{x + 1} = \dfrac{2x + 1}{x^2 + x}$, e $\dfrac{x}{x + 1} \cdot \dfrac{x + 1}{x^2} = \dfrac{x(x + 1)}{x^2(x + 1)} = \dfrac{1}{x}$.
3. $\dfrac{2 + i}{1 + i} = \dfrac{(2 + i)(1 - i)}{2} = \dfrac32 - \dfrac12 i$, e $\dfrac{1}{1 + \sqrt 2} = \dfrac{1 - \sqrt 2}{-1} = -1 + \sqrt 2$.
:::

::: answer chk:idom-universal
1. Sì. Un polinomio $f \neq 0$ nel nucleo avrebbe $\pi$ come radice. Quindi $\Phi$ esiste, e manda $(x^2 + 1)/(x - 3)$ in $(\pi^2 + 1)/(\pi - 3)$.
2. L'applicazione non è iniettiva: manda $x - 2 \neq 0$ in $0$. Un'estensione manderebbe $1/(x - 2)$ in un inverso di $0$.
3. Il campo $\mathbb{Q}(\sqrt{-5})$ dei numeri $r + s\sqrt{-5}$ con $r$ e $s$ razionali, per il @cor:idom-smallest-field e il calcolo della @sec:idom-fractions.
:::

::: answer chk:idom-localization
1. Le potenze di $3$, l'insieme $\{1\} \cup 2\mathbb{Z}$ e gli interi dispari sono insiemi moltiplicativi. Il secondo contiene $0$, quindi non dà un anello di frazioni. L'insieme $\{1, 2, 3\}$ non lo è, poiché $2 \cdot 2 = 4$ non vi appartiene.
2. La frazione è ridotta ai minimi termini, e $3 \mid 21$, quindi non appartiene a $\mathbb{Z}_{(3)}$. Appartiene a $\mathbb{Z}_{(5)}$, poiché $5 \nmid 21$. Lì non è un elemento invertibile, poiché $5 \mid 10$ (@prop:idom-local).
3. $\tfrac{18}{5} = 3^2 \cdot \tfrac25$, con $k = 2$ e l'elemento invertibile $\tfrac25$.
:::

## Esercizi

::: solution exr:idom-is-domain
1. $\mathbb{Z}/15$ non è un dominio d'integrità, poiché $3 \cdot 5 = 0$. $\mathbb{Z}/13$ è un dominio d'integrità per la @prop:idom-zn-domain.
2. Non è un dominio d'integrità: le costanti $2$ e $2$ sono non nulle, e $2 \cdot 2 = 0$.
3. Non è un dominio d'integrità: $(1, 0)(0, 1) = (0, 0)$.
4. È un dominio d'integrità. L'insieme contiene $1$, e $(a + 2bi)(c + 2ei) = (ac - 4be) + 2(ae + bc)i$, quindi è un sottoanello del campo $\mathbb{C}$. Un sottoanello di un campo non ha divisori dello zero.
5. Non è un dominio d'integrità: il prodotto delle matrici diagonali con elementi $1, 0$ e $0, 1$ è $0$.
:::

::: solution exr:idom-char-product
1. In $\mathbb{Z}/4 \times \mathbb{Z}/6$, $n(1, 1) = (0, 0)$ esattamente quando $4 \mid n$ e $6 \mid n$, quindi la caratteristica è $12$. Allo stesso modo, $\mathbb{Z}/5 \times \mathbb{Z}/5$ ha caratteristica $5$. In $\mathbb{Z} \times \mathbb{Z}/2$, $n \cdot 1 \neq 0$ in $\mathbb{Z}$ per $n \neq 0$, quindi la caratteristica è $0$.
2. Il nucleo di $\mathbb{Z} \to R$ è $m\mathbb{Z}$, quindi $k \cdot 1_R = 0$ esattamente quando $m \mid k$. Quindi $k(1_R, 1_S) = 0$ esattamente quando $m \mid k$ e $n \mid k$. Il più piccolo $k > 0$ di questo tipo è $\operatorname{lcm}(m, n)$.
3. Nessuno di essi, poiché $(1, 0)(0, 1) = 0$ in ogni prodotto di due anelli non nulli.
:::

::: solution exr:idom-units-sqrt-minus-two
Qui $N(a + b\sqrt{-2}) = a^2 + 2b^2$.

1. La norma $1$ richiede $b = 0$ e $a = \pm 1$. Gli elementi invertibili sono $\pm 1$.
2. La norma $2$ dà $\pm \sqrt{-2}$. La norma $3$ dà $\pm 1 \pm \sqrt{-2}$. La norma $6$ richiede $b = \pm 1$ e $a^2 = 4$, quindi dà $\pm 2 \pm \sqrt{-2}$.
3. $\sqrt{-2}\,(1 - \sqrt{-2}) = \sqrt{-2} - (-2) = 2 + \sqrt{-2}$. Allo stesso modo $2 - \sqrt{-2} = -\sqrt{-2}\,(1 + \sqrt{-2})$. Inoltre $2 = -(\sqrt{-2})^2$ e $3 = (1 + \sqrt{-2})(1 - \sqrt{-2})$. Quindi entrambe le scomposizioni di $6$ si scompongono negli stessi quattro fattori $\sqrt{-2}$, $\sqrt{-2}$, $1 + \sqrt{-2}$ e $1 - \sqrt{-2}$, a meno dell'elemento invertibile $-1$. In $\mathbb{Z}[\sqrt{-5}]$ nessun elemento ha norma $2$ o $3$. Quindi $2$, $3$ e $1 \pm \sqrt{-5}$, di norme $4$, $9$ e $6$, non si scompongono in fattori più piccoli, e le due scomposizioni di $6$ restano diverse.
:::

::: solution exr:idom-norm-mult
1. Il membro di sinistra è $a^2c^2 - da^2e^2 - db^2c^2 + d^2b^2e^2$. Il membro di destra è
$$ a^2c^2 + 2dabce + d^2b^2e^2 - d(a^2e^2 + 2abce + b^2c^2) , $$
e i termini $\pm 2dabce$ si annullano. I due membri sono uguali.
2. $(1 + 2i)(2 + 3i) = -4 + 7i$ e $(1 + 2i)(2 - 3i) = 8 + i$. Entrambi hanno norma $5 \cdot 13 = 65$. Quindi $65 = 4^2 + 7^2 = 8^2 + 1^2$.
3. $(3 + \sqrt 2)^2 = 11 + 6\sqrt 2$ ha norma $7 \cdot 7 = 49$. Quindi $u = 11$ e $v = 6$: $121 - 72 = 49$.
:::

::: solution exr:idom-sqrt3-units
1. $N(2 + \sqrt 3) = 4 - 3 = 1$, quindi $2 + \sqrt 3$ è un elemento invertibile con inverso $2 - \sqrt 3$. Poiché $2 + \sqrt 3 > 1$, le sue potenze crescono, quindi sono tutte elementi invertibili diversi.
2. $a^2 - 3b^2 \equiv a^2 \pmod 3$, e i quadrati modulo $3$ sono $0$ e $1$. Poiché $-1 \equiv 2 \pmod 3$, nessun elemento ha norma $-1$.
3. Poni $\varepsilon = 2 + \sqrt 3$. Sia $v = a + b\sqrt 3$ un elemento invertibile con $v > 1$. Per il punto 2, $v\bar v = 1$, quindi $0 < \bar v < 1$. Come nella @prop:idom-sqrt2-units, $2a = v + \bar v > 0$ e $2b\sqrt 3 = v - \bar v > 0$. Quindi $a, b \geq 1$, e $a^2 = 1 + 3b^2 \geq 4$ dà $a \geq 2$. Quindi $v \geq 2 + \sqrt 3 = \varepsilon$. La seconda parte della dimostrazione della @prop:idom-sqrt2-units ora si applica alla lettera: ogni elemento invertibile è $\pm \varepsilon^n$.
:::

::: solution exr:idom-finite-char
1. L'ordine $m$ di $1$ nel gruppo $(R, +)$ è il più piccolo $m > 0$ tale che $m \cdot 1 = 0$, quindi $m = \operatorname{char} R$. Per il teorema di Lagrange, $m$ divide $n$.
2. Sia $q$ un primo che divide $n$. Per il @thm:act-cauchy esiste un $a \neq 0$ in $R$ tale che $q \cdot a = 0$. Allora $(q \cdot 1)a = 0$ con $a \neq 0$, quindi $q \cdot 1 = 0$, poiché $R$ è un dominio d'integrità. Quindi $p \mid q$, e $q = p$. Ogni fattore primo di $n$ è $p$, quindi $n$ è una potenza di $p$.
3. $\mathbb{Z}/6 \times \mathbb{Z}/2$ ha $12$ elementi e caratteristica $\operatorname{lcm}(6, 2) = 6$, per l'@exr:idom-char-product.
:::

::: solution exr:idom-frac-gaussian
1. L'insieme $\mathbb{Q}(i)$ contiene $0$ e $1$, ed è chiuso rispetto a somme, opposti e prodotti. Per $r + si \neq 0$ l'inverso $(r - si)/(r^2 + s^2)$ appartiene a $\mathbb{Q}(i)$. Quindi è un sottocampo di $\mathbb{C}$. Sia $m \geq 1$ un denominatore comune di $r$ e $s$. Allora $r + si = (a + bi)/m$ con interi $a$ e $b$. L'inclusione $\mathbb{Z}[i] \to \mathbb{Q}(i)$ è iniettiva, quindi $\Phi$ esiste ed è iniettiva. Manda $x/y$ nel numero complesso $x/y$, quindi è suriettiva.
2. $\dfrac{3 + 4i}{1 - 2i} = \dfrac{(3 + 4i)(1 + 2i)}{5} = \dfrac{-5 + 10i}{5} = -1 + 2i$. Quindi $1 - 2i$ divide $3 + 4i$, con $3 + 4i = (1 - 2i)(-1 + 2i)$. Inoltre $\dfrac{2 + i}{1 + i} = \dfrac32 - \dfrac12 i$ non è un intero gaussiano, quindi $1 + i$ non divide $2 + i$. Lo mostrano anche le norme: $2 \nmid 5$.
:::

::: solution exr:idom-frac-x2
1. $R$ contiene $1$. Le somme e gli opposti di polinomi pari sono pari, e $x^{2i}x^{2j} = x^{2(i + j)}$. Quindi $R$ è un sottoanello del dominio d'integrità $F[x]$, ed è un dominio d'integrità.
2. Sia $x = f/g$ con $f, g \in R$ e $g \neq 0$. Allora $f = xg \neq 0$. Ma $\deg f$ è pari e $\deg(xg) = 1 + \deg g$ è dispari. Questo non è possibile.
3. Se $h = f/g$ con $f, g \in R$, allora $h(-x) = f(-x)/g(-x) = f/g = h$. Viceversa, sia $h = f/g$ con $h(-x) = h(x)$. Poni $G = g(x)g(-x)$ e $H = f(x)g(-x)$. Allora $G \neq 0$, $h = H/G$, e $G(-x) = G(x)$. Inoltre $H = hG$, quindi $H(-x) = h(-x)G(-x) = H(x)$. Un polinomio con $P(-x) = P(x)$ ha $c = -c$ per ogni coefficiente $c$ di una potenza dispari. Poiché $2 \neq 0$ in $F$, $c = 0$. Quindi $G$ e $H$ appartengono a $R$, e $h \in L$.

In caratteristica $2$ ogni $h$ ha $h(-x) = h(x)$, ma $x \notin L$. Quindi la condizione su $F$ è necessaria.
:::

::: solution exr:idom-zp-ideals
1. Sia $I \neq (0)$ un ideale. Per l'@eq:idom-zp-form ogni elemento non nullo di $I$ è $p^k u$ con un elemento invertibile $u$. Prendine uno con il più piccolo $k$. Allora $p^k = (p^k u)u^{-1} \in I$, quindi $p^k\mathbb{Z}_{(p)} \subseteq I$. Ogni elemento non nullo $p^j v$ di $I$ ha $j \geq k$, quindi è uguale a $p^k \cdot p^{j - k}v$. Quindi $I = p^k\mathbb{Z}_{(p)}$. Il numero $k$ è unico: per $l > k$, $p^k = p^l c$ dà $c = 1/p^{l - k}$, che non appartiene a $\mathbb{Z}_{(p)}$.
2. Ogni ideale è $(0)$ o $(p^k)$, quindi è principale. Per $k \leq l$, $(p^l) \subseteq (p^k)$, quindi due ideali qualsiasi sono confrontabili.
3. Manda $\mathbb{Z}$ nel quoziente tramite $n \mapsto n + M$, con $M = p\mathbb{Z}_{(p)}$. L'applicazione è suriettiva. Per $a/b$ con $p \nmid b$, prendi $c$ tale che $bc \equiv 1 \pmod p$. Allora $a/b - ac = a(1 - bc)/b$ appartiene a $M$. Il nucleo è l'insieme degli $n$ con $n \in M$, cioè $p\mathbb{Z}$. Per il @thm:rquo-first-isomorphism il quoziente è una copia di $\mathbb{Z}/p$, un campo con $p$ elementi.
:::

::: solution exr:idom-universal-localization
1. Se $\Phi$ esiste, allora $\Phi(a/s)\varphi(s) = \Phi(a/s)\Phi(s/1) = \Phi(a/1) = \varphi(a)$, quindi $\Phi(a/s) = \varphi(a)\varphi(s)^{-1}$. Questo dimostra l'unicità. Per l'esistenza, usa questa formula come definizione. Se $a/s = b/t$, allora $at = bs$, quindi $\varphi(a)\varphi(t) = \varphi(b)\varphi(s)$. Moltiplica per $\varphi(s)^{-1}\varphi(t)^{-1}$ per ottenere lo stesso valore. La dimostrazione che $\Phi$ conserva le somme e i prodotti è il calcolo nella dimostrazione del @thm:idom-universal, con $\varphi(s)^{-1}$ al posto di $\varphi(b)^{-1}$.
2. Per $S = R \setminus \{0\}$, $S^{-1}R = \operatorname{Frac} R$. Quando $T$ è un campo e $\varphi$ è iniettiva, ogni $\varphi(s)$ con $s \neq 0$ è un elemento non nullo di $T$, quindi un elemento invertibile.
3. L'unico omomorfismo $\mathbb{Z} \to \mathbb{Z}/5$ è $n \mapsto \bar n$ (@prop:rng-from-z). Poiché $\bar 2$ ha l'inverso $\bar 3$, il punto 1 dà esattamente un omomorfismo, $m/2^k \mapsto \overline{m \cdot 3^k}$. Un omomorfismo $\Phi : \mathbb{Z}[\tfrac12] \to \mathbb{Z}/4$ darebbe $\Phi(\tfrac12) \cdot \bar 2 = \bar 1$. Ma $\bar 2 \cdot y$ è $\bar 0$ o $\bar 2$ per ogni $y$.
:::

::: solution exr:idom-frobenius-onto
1. Per la @prop:idom-frobenius-hom, $\operatorname{Fr}$ è iniettiva. Un'applicazione iniettiva di un insieme finito in sé stesso è suriettiva. Quindi ogni $y$ in $F$ è $x^p$ per un unico $x$. In $\mathbb{F}_9$, $\operatorname{Fr}(a + b\alpha) = a - b\alpha$ è uguale ad $\alpha$ per $a = 0$ e $b = -1 = 2$. Quindi la radice cubica di $\alpha$ è $2\alpha$. Verifica: $(2\alpha)^3 = 8\alpha^3 = 2 \cdot (-\alpha) = \alpha$.
2. Sia $x = (f/g)^p$ con $f, g \in \mathbb{F}_p[x]$ e $g \neq 0$. Allora $f^p = xg^p$. Il grado del membro di sinistra è $p \deg f$, un multiplo di $p$. Il grado del membro di destra è $1 + p\deg g$, che lascia il resto $1$ nella divisione per $p$. Questo non è possibile.
3. $\operatorname{Fr}$ è un omomorfismo di anelli da un campo, quindi è iniettiva (@prop:rng-hom-from-field). Per il punto 2, $x$ non è nella sua immagine.
:::

::: solution exr:idom-finite-ideals
1. Gli ideali $(a) \supseteq (a^2) \supseteq (a^3) \supseteq \cdots$ non possono essere tutti diversi. Quindi $(a^n) = (a^m)$ per un certo $n < m$. Allora $(a^{n+1})$ è compreso tra loro, quindi $(a^n) = (a^{n+1})$.
2. $a^n \in (a^{n+1})$, quindi $a^n = ra^{n+1}$ per un certo $r$. Allora $a^n(1 - ra) = 0$. Poiché $a^n \neq 0$ in un dominio d'integrità, $ra = 1$. Quindi ogni elemento non nullo è un elemento invertibile, e $R$ è un campo.
3. $\mathbb{Z}/4$ ha i tre ideali $(0)$, $(2)$ e $\mathbb{Z}/4$, e $2$ non è un elemento invertibile. Non è un dominio d'integrità, come richiede il punto 2.
:::

::: solution exr:idom-subrings-q
1. Per il @thm:bezout esistono interi $u$ e $v$ tali che $ua + vb = 1$. Allora $1/b = u \cdot (a/b) + v$, e questo appartiene ad $A$.
2. $S$ contiene $1$, e un prodotto di due prodotti di primi in $P$ è un prodotto dello stesso tipo. Quindi $S$ è un insieme moltiplicativo, e $0 \notin S$. Se $s = p_1 \cdots p_r$ con ogni $p_j \in P$, allora $1/s = (1/p_1) \cdots (1/p_r) \in A$, quindi $a/s \in A$. Viceversa, sia $a/b \in A$ ridotta ai minimi termini con $b > 0$. Per il punto 1, $1/b \in A$. Per ogni primo $p \mid b$, $1/p = (b/p) \cdot (1/b) \in A$, quindi $p \in P$. Quindi $b \in S$ e $a/b \in S^{-1}\mathbb{Z}$.
3. Ogni insieme $P$ di primi dà l'anello $S^{-1}\mathbb{Z}$, e il suo insieme di primi è di nuovo $P$. Infatti, se $1/q = a/s$ con $s \in S$, allora $s = qa$, quindi il primo $q$ divide $s$, e $q \in P$ per il @thm:euclid-lemma. Quindi $A \mapsto P$ è una corrispondenza biunivoca. L'insieme vuoto dà $\mathbb{Z}$, l'insieme di tutti i primi dà $\mathbb{Q}$, e l'insieme di tutti i primi tranne $3$ dà $\mathbb{Z}_{(3)}$.
:::

::: solution exr:idom-gauss-fermat
1. Per induzione su $k$. Il caso $k = 1$ è chiaro. Per $k \geq 2$, l'@eq:idom-freshman con $a = a_1 + \dots + a_{k-1}$ e $b = a_k$ dà $(a_1 + \dots + a_k)^p = (a_1 + \dots + a_{k-1})^p + a_k^p$. Poi applica l'ipotesi di induzione.
2. Lavora in $\mathbb{Z}/p$. Con $a$ termini, $\bar a = \bar 1 + \dots + \bar 1$, quindi $\bar a^p = \bar 1^p + \dots + \bar 1^p = \bar a$ per il punto 1.
3. Sia $c = p!/(e_1! \cdots e_k!)$ con $e_1 + \dots + e_k = p$ e ogni $e_j < p$. Allora $c \cdot e_1! \cdots e_k! = p!$, e $p$ divide $p!$. Ogni $e_j!$ è un prodotto di interi positivi minori di $p$, quindi $p$ non lo divide, per il @thm:euclid-lemma. Quindi $p \mid c$. Gauss deduce il punto 1 da questo, senza la nostra induzione [@gauss1801, Art. 51].
4. Ci sono $a^p$ stringhe, e $a$ di esse usano una sola lettera. Lo scorrimento ciclico $\sigma$ sposta l'ultima lettera all'inizio, e $\sigma^p$ è l'identità. Quindi il gruppo $\langle \sigma \rangle$ ha ordine $1$ o $p$, e ogni orbita ha $1$ o $p$ elementi. Una stringa fissata da $\sigma$ ha tutte le lettere uguali. Quindi le altre $a^p - a$ stringhe si raggruppano in orbite di $p$ elementi, e $p \mid a^p - a$.
:::

::: solution exr:idom-pell
1. Un elemento di norma $1$ è un elemento invertibile per la @prop:idom-units-norm, e $x^2 - dy^2 = 1$ dice esattamente che $N(x + y\sqrt d) = 1$. Per la @prop:idom-norm-multiplicative, $N$ è un omomorfismo dal gruppo degli elementi invertibili a $\{1, -1\}$. Il suo nucleo, gli elementi invertibili di norma $1$, è un sottogruppo di indice $1$ o $2$.
2. Uno tra $\pm u$, $\pm u^{-1}$ è maggiore di $1$, quindi ci sono elementi invertibili maggiori di $1$. Come nella @prop:idom-sqrt2-units, un elemento invertibile $a + b\sqrt d > 1$ ha $a, b \geq 1$. Solo un numero finito di questi elementi è minore di un dato elemento invertibile. Quindi esiste un elemento invertibile minimo $\varepsilon > 1$. La seconda parte della dimostrazione della @prop:idom-sqrt2-units dà gli elementi invertibili $\pm \varepsilon^n$.
3. Gli elementi invertibili maggiori di $1$ hanno $a = \sqrt{db^2 \pm 1}$, quindi un $b$ più grande dà un elemento invertibile più grande. Quindi $\varepsilon$ ha il più piccolo $b \geq 1$ per cui $7b^2 + 1$ o $7b^2 - 1$ è un quadrato. Per $b = 1, 2$ otteniamo $8, 6, 29, 27$, e nessuno è un quadrato. Per $b = 3$, $7 \cdot 9 + 1 = 64 = 8^2$. Quindi $\varepsilon = 8 + 3\sqrt 7$, di norma $1$. Poiché $a^2 - 7b^2 \equiv a^2 \pmod 7$ e i quadrati modulo $7$ sono $0, 1, 2, 4$, nessun elemento ha norma $-1 \equiv 6$.
4. $29718^2 = 883159524$ e $61 \cdot 3805^2 = 61 \cdot 14478025 = 883159525$, quindi $N(\varepsilon) = -1$. Allora $N(\varepsilon^n) = (-1)^n$, quindi gli elementi invertibili di norma $1$ maggiori di $1$ sono gli $\varepsilon^{2m}$ con $m \geq 1$. Il più piccolo è
$$ \varepsilon^2 = 1766319049 + 226153980\sqrt{61} , $$
quindi $x = 1766319049$ e $y = 226153980$.
:::

::: solution exr:idom-units-compute
1. `FundamentalUnit(100000)` dà $\varepsilon = 1 + \sqrt 2$, $2 + \sqrt 3$, $2 + \sqrt 5$, $5 + 2\sqrt 6$, $8 + 3\sqrt 7$ e $18 + 5\sqrt{13}$. `Units(100000)` restituisce $58$, $38$, $38$, $22$, $18$ e $14$ elementi invertibili. Per ogni elemento invertibile $u$, la divisione ripetuta per $\varepsilon$ o per $\bar\varepsilon$ con `Div` raggiunge $\pm 1$, quindi $u = \pm \varepsilon^n$.
2. Le norme di $\varepsilon$ sono $-1$, $1$, $-1$, $1$, $1$ e $-1$. Quindi per $d = 2, 5, 13$ esistono elementi invertibili di norma $-1$, mentre per $d = 3, 6, 7$ non ne esistono.
3. `Factorizations` dà
$$ 6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}), \qquad 9 = 3 \cdot 3 = (2 + \sqrt{-5})(2 - \sqrt{-5}), $$
$$ 14 = 2 \cdot 7 = (3 + \sqrt{-5})(3 - \sqrt{-5}), \qquad 21 = 3 \cdot 7 = (4 + \sqrt{-5})(4 - \sqrt{-5}) = (1 + 2\sqrt{-5})(1 - 2\sqrt{-5}) . $$
Tutti e quattro i numeri hanno più di una scomposizione, e $21$ ne ha tre.
:::
