---
title: Soluzioni
source: content/A7-commutative-algebra/02-localization/solutions.md
source_hash: "177de722"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lclz-opening
1. Un elemento $a$ sta nel nucleo quando $3a = 0$ oppure $9a = 0$, cioè quando $4 \mid a$. Quindi il nucleo è $(4) = \{0, 4, 8\}$, e $S^{-1}(\mathbb{Z}/12) \cong \mathbb{Z}/4$.
2. Sì. L'anello $\mathbb{Z}$ è un dominio e $0 \notin S$, quindi $sa = 0$ con $s \in S$ impone $a = 0$.
3. Serve $u(1 \cdot 1 - 2 \cdot 2) = -3u = 0$ per un certo $u \in S$. La scelta $u = 2$ funziona, poiché $6 = 0$.
:::

::: answer chk:lclz-examples
1. $\mathbb{Z}_6 = \{a/6^n : a \in \mathbb{Z}, n \ge 0\} \subseteq \mathbb{Q}$, le frazioni i cui denominatori non hanno primi diversi da $2$ e $3$.
2. Qui $S = \{1, 4\}$, poiché $4^2 = 4$. Il nucleo è l'insieme degli $a$ con $4a = 0$, cioè $(3)$. L'applicazione $\mathbb{Z}/12 \to \mathbb{Z}/3$ manda $4$ nell'elemento invertibile $1$, quindi il @thm:lclz-universal dà un'applicazione suriettiva $(\mathbb{Z}/12)_4 \to \mathbb{Z}/3$. Una frazione $a/4^n$ va a $0$ solo quando $a \in (3)$, e allora $a/4^n = 0$, quindi $(\mathbb{Z}/12)_4 \cong \mathbb{Z}/3$.
3. Un polinomio $f$ è un elemento invertibile di $k[x, y]_{(x, y)}$ esattamente quando $f \notin (x, y)$, cioè quando $f(0, 0) \neq 0$.
:::

::: answer chk:lclz-ideals
1. L'anello $\mathbb{Z}_{(3)}$ ha i primi $(0)$ e $3\mathbb{Z}_{(3)}$. L'anello $\mathbb{Z}_6$ ha $(0)$ e i $p\mathbb{Z}_6$ per i primi $p \ge 5$, poiché questi primi di $\mathbb{Z}$ evitano le potenze di $6$.
2. I primi contenuti in $(x)$ sopravvivono. Un primo non nullo $\mathfrak{p} \subseteq (x)$ contiene un elemento $x^n g$ con $x \nmid g$. Allora $g \notin \mathfrak{p}$, quindi $x \in \mathfrak{p}$ e $\mathfrak{p} = (x)$. Quindi i primi sono $(0)$ e $(x)$, e la dimensione è $1$.
3. Poiché $3$ è un elemento invertibile di $\mathbb{Z}[\tfrac13]$, l'estensione è tutto l'anello, per il @lem:lclz-ideals.
:::

::: answer chk:lclz-modules
1. $(\mathbb{Z}/12)_{(2)} \cong \mathbb{Z}/4$, per la @prop:lclz-z12. Inoltre $\mathbb{Q} \otimes_{\mathbb{Z}} \mathbb{Z}/12$ è la localizzazione in $\mathbb{Z} \setminus \{0\}$, che è $0$, poiché $12$ annulla ogni elemento.
2. Qui $x^2 - x = x(x - 1)$, e $x - 1$ è un elemento invertibile di $k[x]_{(x)}$. Quindi l'ideale diventa $(x)$, e il quoziente è $k[x]_{(x)}/(x) \cong k$.
3. $N \cap P = (12)$, e $(12)\mathbb{Z}_{(2)} = 4\mathbb{Z}_{(2)}$. D'altra parte, $N_{(2)} = 4\mathbb{Z}_{(2)}$ e $P_{(2)} = 2\mathbb{Z}_{(2)}$, che si intersecano in $4\mathbb{Z}_{(2)}$.
:::

::: answer chk:lclz-local
1. L'applicazione $f_{(p)}$ è la moltiplicazione per $10$ su $\mathbb{Z}_{(p)}$. È suriettiva esattamente quando $10$ è invertibile lì, cioè quando $p \nmid 10$. Quindi non lo è in $2$ e in $5$.
2. No, poiché $2^2 = 0$. L'unico primo è $(2)$, e $(\mathbb{Z}/4)_{(2)} = \mathbb{Z}/4$, poiché le classi dispari sono già elementi invertibili.
3. I primi sono $(2)$ e $(3)$, con anelli locali $\mathbb{F}_2$ e $\mathbb{F}_3$ per l'@exr:lclz-z12. Entrambi sono campi, quindi $\mathbb{Z}/6$ è ridotto per la @prop:lclz-reduced-local.
:::

::: answer chk:lclz-support
1. $\operatorname{Supp}\mathbb{Z}/60 = V(60) = \{(2), (3), (5)\}$. Il supporto di $\mathbb{Z} \oplus \mathbb{Z}/2$ è $\operatorname{Spec}\mathbb{Z} \cup \{(2)\} = \operatorname{Spec}\mathbb{Z}$.
2. $\operatorname{Ann} = (4) \cap (6) = (12)$, e il supporto è $V(12) = \{(2), (3)\}$.
3. L'unione $V(x) \cup V(y - 1)$ dell'asse $y$ e della retta $y = 1$.
:::

::: answer chk:lclz-fibres
1. L'applicazione $k[x, y] \to k[x]$, $y \mapsto x^2$, dà $A/\mathfrak{p} \cong k[x]$. Quindi $k(\mathfrak{p}) \cong k(x)$.
2. L'anello della fibra è $\mathbb{F}_3[x]/(x^2 + 5) = \mathbb{F}_3[x]/((x - 1)(x + 1)) \cong \mathbb{F}_3 \times \mathbb{F}_3$. La fibra ha due punti, $(3, \sqrt{-5} - 1)$ e $(3, \sqrt{-5} + 1)$.
3. Sopra $(x - 1)$ l'anello della fibra è $k[y]/(y^2 - 1) \cong k \times k$, due punti $y = \pm 1$, poiché $1 \neq -1$. Sopra $(x)$ è $k[y]/(y^2)$, un punto con il nilpotente $y$.
:::

::: answer chk:lclz-nakayama
1. $M_{(2)} = \mathbb{Z}/4 \oplus \mathbb{Z}/2$ richiede $2$ generatori, poiché $M_{(2)}/2M_{(2)} \cong \mathbb{F}_2^2$. $M_{(3)} = \mathbb{Z}/3$ richiede $1$ generatore, e $M_{(5)} = 0$ non ne richiede nessuno.
2. La matrice diagonale con elementi $4$ e $6$ presenta $M$. Quindi $\operatorname{Fitt}_0 = (24)$ e $\operatorname{Fitt}_1 = (4, 6) = (2)$. In $2$ entrambi sono contenuti in $(2)$ e $\operatorname{Fitt}_2 = \mathbb{Z}$ non lo è, quindi servono $2$ generatori. In $3$ solo $\operatorname{Fitt}_0$ lo è, quindi $1$. In $5$ nessuno dei due lo è, quindi $0$.
3. Per la @prop:lclz-generators il numero è $\dim_k \mathfrak{m}/\mathfrak{m}^2 = 2$, con base le classi di $x$ e $y$.
:::

## Esercizi

::: solution exr:lclz-z6
Qui $2 \cdot 4 = 2$ e $4^2 = 4$ in $\mathbb{Z}/6$, quindi $S$ è chiuso per prodotto. Modulo $3$, $2 \equiv -1$ e $4 \equiv 1$ sono invertibili, quindi il @thm:lclz-universal dà $\psi(a/s) = a s^{-1} \bmod 3$. È suriettiva, poiché $\psi(a/1) = a \bmod 3$. Se $a s^{-1} \equiv 0 \pmod 3$, allora $3 \mid a$, quindi $2a = 0$ in $\mathbb{Z}/6$, e $a/s = 0$ poiché $2 \in S$. Quindi $\psi$ è un isomorfismo. Manda $1/2$ in $2^{-1} = 2$ e $5/4$ in $5 \cdot 1 = 2$.
:::

::: solution exr:lclz-odd
Gli interi dispari sono il complementare del primo $(2)$, quindi $S^{-1}\mathbb{Z} = \mathbb{Z}_{(2)}$ per la @def:lclz-at-prime. I primi di $\mathbb{Z}$ che evitano $S$ sono i primi contenuti in $(2)$, cioè $(0)$ e $(2)$. Quindi i primi di $\mathbb{Z}_{(2)}$ sono $(0)$ e $2\mathbb{Z}_{(2)}$.
:::

::: solution exr:lclz-nilpotent
$A_f = 0$ esattamente quando $1/1 = 0/1$. Per l'@eq:lclz-equivalence questo significa $u \cdot 1 = 0$ per un certo $u = f^n$, cioè $f^n = 0$ per un certo $n$.
:::

::: solution exr:lclz-residue
Per la @sec:lclz-fibres, $k(\mathfrak{p})$ è il campo delle frazioni di $\mathbb{Z}[x]/\mathfrak{p}$. I quozienti sono $\mathbb{Z}[x]$, $\mathbb{F}_3[x]$, $\mathbb{Z}$ e $\mathbb{F}_3$. Quindi i campi residui sono $\mathbb{Q}(x)$, $\mathbb{F}_3(x)$, $\mathbb{Q}$ e $\mathbb{F}_3$.
:::

::: solution exr:lclz-away-quotient
Sia $B = A[x]/(fx - 1)$ e $\varphi : A \to B$. La classe di $f$ è un elemento invertibile di $B$ con inverso $x$, quindi il @thm:lclz-universal dà $\psi : A_f \to B$ con $\psi(a/f^n) = a x^n$. L'applicazione $A[x] \to A_f$ che è $\iota$ su $A$ e manda $x$ in $1/f$ annulla $fx - 1$, quindi induce $\chi : B \to A_f$. Allora $\chi\psi\iota = \chi\varphi = \iota$, quindi $\chi\psi$ è l'identità per l'unicità nel @thm:lclz-universal. Inoltre $\psi\chi$ fissa le classi di $A$ e la classe $x$, che generano $B$, quindi anche $\psi\chi$ è l'identità.
:::

::: solution exr:lclz-z12
Scriviamo $n = p^e m$ con $p \nmid m$, e sia $S$ l'insieme delle classi prime rispetto a $p$. Ogni $s \in S$ è invertibile modulo $p^e$, quindi il @thm:lclz-universal dà $\psi(a/s) = a s^{-1} \bmod p^e$, che è suriettiva. Se $p^e \mid a$, allora $ma = 0$ in $\mathbb{Z}/n$, e $m \in S$, quindi $a/s = 0$. Quindi $\psi$ è iniettiva. Per $\mathbb{Z}/12$ i primi sono $(2)$ e $(3)$, con anelli locali $\mathbb{Z}/4$ e $\mathbb{Z}/3$.
:::

::: solution exr:lclz-radical
Se $a^n \in I$, allora $(a/s)^n = a^n/s^n \in S^{-1}I$. Viceversa, sia $(a/s)^n = b/t$ con $b \in I$. Allora $u(ta^n - s^n b) = 0$ per un certo $u \in S$, quindi $uta^n = us^n b \in I$. Dunque $(uta)^n = (ut)^{n - 1} \cdot uta^n \in I$, quindi $uta \in \operatorname{rad}(I)$. E $a/s = uta/(uts)$ appartiene a $S^{-1}\operatorname{rad}(I)$.
:::

::: solution exr:lclz-support-qz
In $(0)$ la localizzazione è $\mathbb{Q} \otimes \mathbb{Q}/\mathbb{Z} = 0$, poiché $b$ annulla $a/b + \mathbb{Z}$. In un primo $p$, se $s \notin (p)$ annullasse $1/p + \mathbb{Z}$, avremmo $s/p \in \mathbb{Z}$ e $p \mid s$, che è falso. Quindi $1/p + \mathbb{Z}$ è non nullo in $(\mathbb{Q}/\mathbb{Z})_{(p)}$, e il supporto è l'insieme dei primi non nulli. Gli insiemi chiusi di $\operatorname{Spec}\mathbb{Z}$ sono $V(0)$, tutto lo spazio, e gli insiemi finiti $V(n)$ per $n \neq 0$. Quindi un sottoinsieme proprio infinito non è chiuso. Poiché $n$ non annulla $1/(2n) + \mathbb{Z}$, $\operatorname{Ann}(\mathbb{Q}/\mathbb{Z}) = 0$, e $V(0) \neq \operatorname{Supp}$.
:::

::: solution exr:lclz-ann-local
Se $a \in \operatorname{Ann}(M)$, allora $(a/s)(m/t) = am/(st) = 0$. Viceversa, siano $m_1, \dots, m_n$ generatori di $M$, e supponiamo che $a/s$ annulli $S^{-1}M$. Allora $am_i/s = 0$, quindi $u_i a m_i = 0$ per un certo $u_i \in S$. Con $u = u_1 \cdots u_n$, $ua \in \operatorname{Ann}(M)$, e $a/s = ua/(us) \in S^{-1}\operatorname{Ann}(M)$. Per $M = \mathbb{Q}/\mathbb{Z}$ e $S = \mathbb{Z} \setminus \{0\}$, l'@exr:lclz-support-qz dà $S^{-1}M = 0$. Quindi $\operatorname{Ann}(S^{-1}M) = \mathbb{Q}$, mentre $S^{-1}\operatorname{Ann}(M) = S^{-1}0 = 0$.
:::

::: solution exr:lclz-domain-not-local
Per l'@eq:prsp-spec-product i primi sono $\mathfrak{p}_1 = k \times 0$ e $\mathfrak{p}_2 = 0 \times k$. Il complementare di $\mathfrak{p}_1$ è l'insieme degli $(a, b)$ con $b \neq 0$. Contiene $(0, 1)$, che annulla $(a, 0)$. La proiezione $(a, b) \mapsto b$ manda questo insieme negli elementi invertibili di $k$, quindi il @thm:lclz-universal dà $\psi((a, b)/(c, d)) = b/d$, che è suriettiva. Se $b = 0$, allora $(0, 1)$ annulla $(a, b)$, quindi $\psi$ è iniettiva, e la localizzazione è $k$. Il primo $\mathfrak{p}_2$ si tratta allo stesso modo. Ma $(1, 0)(0, 1) = 0$, quindi $k \times k$ non è un dominio.
:::

::: solution exr:lclz-prime-correspondence
Sia $\mathfrak{p}$ un primo con $\mathfrak{p} \cap S = \emptyset$. Se $a/s = b/t$ con $b \in \mathfrak{p}$, allora $u(at - bs) = 0$ per un certo $u \in S$. Quindi $uta = usb \in \mathfrak{p}$ e $ut \notin \mathfrak{p}$, dunque $a \in \mathfrak{p}$. Quindi $\iota^{-1}(S^{-1}\mathfrak{p}) = \mathfrak{p}$, e $1 \notin S^{-1}\mathfrak{p}$. Se $(a/s)(b/t) \in S^{-1}\mathfrak{p}$, allora $ab \in \mathfrak{p}$ con lo stesso ragionamento, quindi $a$ oppure $b$ sta in $\mathfrak{p}$. Quindi $S^{-1}\mathfrak{p}$ è primo.

Viceversa, per un primo $\mathfrak{q}$ di $S^{-1}A$, l'ideale $\iota^{-1}(\mathfrak{q})$ è primo come controimmagine di un primo. Evita $S$, poiché ogni $\iota(s)$ è invertibile e $\mathfrak{q}$ è proprio. Inoltre $S^{-1}\iota^{-1}(\mathfrak{q}) = \mathfrak{q}$ per il @lem:lclz-ideals. Quindi le due applicazioni sono biiezioni inverse. Tutte e due conservano le inclusioni, come fanno sempre l'estensione e la controimmagine.
:::

::: solution exr:lclz-fitting-generators
Siano $m_1, \dots, m_n$ generatori di $M$, e sia $K \subseteq A^n$ il modulo delle loro relazioni. La localizzazione è esatta (@prop:injf-localization-exact), quindi le relazioni delle immagini degli $m_i$ in $M_{\mathfrak{p}}$ formano $K_{\mathfrak{p}}$. Ogni colonna in $K_{\mathfrak{p}}$ è l'immagine di una colonna in $K$ moltiplicata per un elemento invertibile $1/s$. Quindi i minori delle matrici con colonne in $K_{\mathfrak{p}}$ e le immagini dei minori delle matrici con colonne in $K$ generano lo stesso ideale. Per la @def:talg-fitting-ideal, $\operatorname{Fitt}_j(M_{\mathfrak{p}}) = \operatorname{Fitt}_j(M)A_{\mathfrak{p}}$ per $j < n$, ed entrambi sono tutto l'anello per $j \ge n$. Per il @lem:lclz-ideals, $\operatorname{Fitt}_j(M)A_{\mathfrak{p}} = A_{\mathfrak{p}}$ esattamente quando $\operatorname{Fitt}_j(M) \not\subseteq \mathfrak{p}$.

Basta quindi dimostrare, per un anello locale $R$ con ideale massimale $\mathfrak{m}$ e $d = \dim M/\mathfrak{m}M$, che $\operatorname{Fitt}_j(M) = R$ esattamente quando $j \ge d$. Per la @prop:jrad-minimal-generators, $M$ ha un insieme di generatori $m_1, \dots, m_d$ le cui immagini formano una base di $M/\mathfrak{m}M$. Una relazione $\sum r_i m_i = 0$ si riduce a una relazione tra gli elementi di questa base, quindi ogni $r_i \in \mathfrak{m}$. Allora ogni minore di una matrice delle relazioni sta in $\mathfrak{m}$, e $\operatorname{Fitt}_j(M) \subseteq \mathfrak{m}$ per $j < d$. Per $j \ge d$, $\operatorname{Fitt}_j(M) = R$ per la @def:talg-fitting-ideal. Questi ideali non dipendono dai generatori (@thm:talg-fitting-invariant). Infine, $M$ è generato da $j$ elementi esattamente quando $j \ge d$, ancora per la @prop:jrad-minimal-generators.
:::

::: solution exr:lclz-product-fields
1. Ogni coordinata è $0$ oppure $1$, e $0^2 = 0$, $1^2 = 1$, quindi $a^2 = a$. Sia $I_n$ l'ideale delle successioni che si annullano dopo la posizione $n$. Allora $I_1 \subsetneq I_2 \subsetneq \cdots$, quindi $A$ non è noetheriano.
2. Sia $\mathfrak{p}$ un primo. Per ogni $a$, $a(1 - a) = 0 \in \mathfrak{p}$, quindi $a \in \mathfrak{p}$ oppure $1 - a \in \mathfrak{p}$. Quindi ogni classe di $A/\mathfrak{p}$ è $0$ oppure $1$, e $A/\mathfrak{p} \cong \mathbb{F}_2$ è un campo. Dunque $\mathfrak{p}$ è massimale. Per $a \in \mathfrak{p}$, l'elemento $1 - a$ non sta in $\mathfrak{p}$ e annulla $a$, quindi $a/1 = 0$ in $A_{\mathfrak{p}}$. L'applicazione $A \to A/\mathfrak{p}$ manda $A \setminus \mathfrak{p}$ in $1$, quindi il @thm:lclz-universal dà un'applicazione suriettiva $A_{\mathfrak{p}} \to \mathbb{F}_2$. Il suo nucleo è l'insieme degli $a/s$ con $a \in \mathfrak{p}$, che è $0$. Quindi $A_{\mathfrak{p}} \cong \mathbb{F}_2$.
:::

::: solution exr:lclz-sqrt-5
Per il @thm:lclz-fibre l'anello della fibra sopra $p$ è $\mathbb{F}_p[x]/(x^2 + 5)$.

1. In $2$, $x^2 + 5 \equiv (x + 1)^2$. La fibra è un punto, la controimmagine $(2, 1 + \sqrt{-5})$ di $(x + 1)$, e $x + 1$ è nilpotente.
2. In $3$, $x^2 + 5 \equiv (x - 1)(x + 1)$, quindi l'anello della fibra è $\mathbb{F}_3 \times \mathbb{F}_3$, con due punti $(3, \sqrt{-5} \mp 1)$.
3. In $5$, $x^2 + 5 \equiv x^2$. La fibra è l'unico punto $(5, \sqrt{-5}) = (\sqrt{-5})$, poiché $5 = -(\sqrt{-5})^2$, e $x$ è nilpotente.

Quindi le fibre sopra $2$ e $5$ contengono nilpotenti non nulli. I test dell'@alg:lclz-fibre-quadratic confermano i tre casi.
:::

::: solution exr:lclz-krull
1. Ogni catena di primi termina in qualche primo $\mathfrak{p}$, quindi ha lunghezza al più $\operatorname{ht}\mathfrak{p}$. Il primo $\mathfrak{p}$ sta in un ideale massimale $\mathfrak{m}$, e una catena che termina in $\mathfrak{p}$ si allunga con $\mathfrak{m}$ quando $\mathfrak{p} \neq \mathfrak{m}$. Quindi $\operatorname{ht}\mathfrak{p} \le \operatorname{ht}\mathfrak{m}$, e $\dim A = \sup_{\mathfrak{m}} \operatorname{ht}\mathfrak{m} = \sup_{\mathfrak{m}} \dim A_{\mathfrak{m}}$ per la @prop:lclz-height.
2. Gli elementi di $A_{\mathfrak{m}}$ sono i $g/h$ con $h(a) \neq 0$. Ciascuno è una funzione sull'insieme aperto $D(h)$, che contiene $a$. Quindi $A_{\mathfrak{m}}$ conserva solo ciò che accade intorno al punto $a$, il luogo (*Stelle*) del nome. Per il punto 1, la dimensione di $A$ si legge da questi anelli, un punto alla volta. Questo è il punto di vista dell'articolo di Krull.
:::

::: solution exr:lclz-chevalley
1. L'ideale $\mathfrak{m}$ è l'insieme dei $g \in A$ con $g(P) = 0$. Quindi $h \notin \mathfrak{m}$ esattamente quando $h(P) \neq 0$. Poiché $A$ è un dominio, $A_{\mathfrak{m}}$ è il sottoanello dei $g/h \in K$ con $h \notin \mathfrak{m}$, che è l'anello delle funzioni definite in $P$.
2. Ogni $A_{\mathfrak{m}}$ contiene $A$. Sia $f$ un elemento di ogni $A_{\mathfrak{m}}$, e sia $J$ l'ideale degli $a \in A$ tali che $af \in A$. Per ogni $\mathfrak{m}$, scriviamo $f = g/h$ con $h \notin \mathfrak{m}$. Allora $hf = g \in A$, quindi $h \in J$ e $J \not\subseteq \mathfrak{m}$. Quindi $J$ non sta in nessun ideale massimale, $J = A$, e $f = 1 \cdot f \in A$. Per il Nullstellensatz (Capitolo 6), gli ideali massimali di $A$ sono quelli dei punti, quindi $A$ è l'anello delle funzioni definite in ogni punto.
:::

::: solution exr:lclz-compute-360
Poiché $360 = 2^3 \cdot 3^2 \cdot 5$, il programma `Locals(360)` dell'@alg:lclz-zn-local restituisce $\mathbb{Z}/8$, $\mathbb{Z}/9$ e $\mathbb{Z}/5$. Il programma `AtPrime` dell'@alg:lclz-fraction costruisce gli anelli delle frazioni in $2$, $3$ e $5$, ed essi hanno $8$, $9$ e $5$ elementi. La funzione `Image` manda $a$ in $(a \bmod 8, a \bmod 9, a \bmod 5)$, e il test `TestLocals` verifica che sia iniettiva su $\mathbb{Z}/360$. Entrambi i lati hanno $360$ elementi, quindi l'applicazione è una biiezione, come afferma il teorema cinese dei resti. L'immagine di $100$ è $(4, 1, 0)$.
:::

::: solution exr:lclz-lean
```lean
import Mathlib

example (R : Type*) [CommRing R] (P : Ideal R) [P.IsPrime] :
    IsLocalRing (Localization.AtPrime P) := by
  infer_instance
```

L'istanza che `infer_instance` trova è `Localization.AtPrime.isLocalRing`, che è la @prop:lclz-local in Mathlib.
:::
