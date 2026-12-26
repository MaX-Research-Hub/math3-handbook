---
title: Soluzioni
source: content/A5-galois-theory/12-infinite-galois/solutions.md
source_hash: "fa15f393"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:igal-closure-fp
1. $\mathbb{F}_{p^4}$ e $\mathbb{F}_{p^6}$ sono contenuti in $\mathbb{F}_{p^{12}}$, poiché 4 e 6 dividono 12. $\mathbb{F}_{p^9}$ non lo è, poiché $9 \nmid 12$. Il più piccolo campo che contiene $\mathbb{F}_{p^4}$ e $\mathbb{F}_{p^6}$ è $\mathbb{F}_{p^{12}}$, poiché $\operatorname{lcm}(4, 6) = 12$.
2. $20 = 4 \cdot 5$, e $e_{20} = 16$ poiché $16 \equiv 0 \pmod 4$ e $16 \equiv 1 \pmod 5$. $24 = 8 \cdot 3$, e $e_{24} = 16$ poiché $16 \equiv 0 \pmod 8$ e $16 \equiv 1 \pmod 3$. Entrambi si riducono a $16 \bmod 4 = 0 = e_4$.
3. $\operatorname{Fr}^{-1}$ ha come famiglia l'intero $-1$, cioè $a_n = n - 1$. Per $n = 1, \dots, 6$ vale $0, 1, 2, 3, 4, 5$.
:::

::: answer chk:igal-limits
1. $-1 = (2, 8, 26)$, poiché $-1 \equiv 3^k - 1 \pmod{3^k}$.
2. $5 \cdot 1 \equiv 1$ modulo 2 e 4, $5 \cdot 5 = 25 \equiv 1 \pmod 8$, e $5 \cdot 13 = 65 \equiv 1 \pmod{16}$. Quindi $1/5 = (1, 1, 5, 13, \dots)$.
3. L'intero 6 in ogni fattore: $(6, 6, 6, \dots)$. In $\mathbb{Z}_2$ è la successione $(0, 2, 6, 6, \dots)$, in $\mathbb{Z}_3$ è $(0, 6, 6, \dots)$, e in $\mathbb{Z}_5$ è $(1, 6, 6, \dots)$.
:::

::: answer chk:igal-krull
1. Gli elementi $a$ con $a_6 = 1$, cioè gli automorfismi che coincidono con $\operatorname{Fr}$ su $\mathbb{F}_{p^6}$. Allora $a_2 = 1$ e $a_3 = 1$ per compatibilità, quindi ai livelli 2, 3 e 6 la famiglia è $1, 1, 1$.
2. Non è aperto: un sottogruppo aperto ha indice finito per la @prop:igal-closed-open, e $\widehat{\mathbb{Z}}$ è infinito. È chiuso: un elemento della sua chiusura è 0 a ogni livello $n$, quindi è 0.
3. L'immagine di $\operatorname{Fr}$ genera $\operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p)$, un gruppo di ordine $n$, quindi la restrizione è suriettiva. Il quoziente rispetto al kernel è questo gruppo di ordine $n$.
:::

::: answer chk:igal-fundamental
1. $6\widehat{\mathbb{Z}}$, le famiglie con $a_6 = 0$. Il suo indice è $[\mathbb{F}_{p^6} : \mathbb{F}_p] = 6$, per il punto 3.
2. Sì a entrambe. Il gruppo $\widehat{\mathbb{Z}}$ è abeliano, quindi ogni sottogruppo è normale, e il punto 4 si applica. Su $\mathbb{F}_p$ il gruppo è $\mathbb{Z}_2$, e su $\mathbb{F}_{p^2}$ è $2\mathbb{Z}_2$, di nuovo isomorfo a $\mathbb{Z}_2$.
3. Punto 1: il campo fisso di $H$ ha gruppo $\overline{H}$. La chiusura di $\langle\operatorname{Fr}\rangle$ è $\widehat{\mathbb{Z}}$, quindi entrambi hanno come campo fisso quello di $\widehat{\mathbb{Z}}$, che è $\mathbb{F}_p$.
:::

::: answer chk:igal-cyclotomic
1. Il coniugio complesso manda $\zeta$ in $\zeta^{-1}$, quindi è $-1 \in \mathbb{Z}_5^\times$. Fino al livello $5^3$ è $(4, 24, 124)$.
2. Modulo 9 le potenze di 2 sono $2, 4, 8, 7, 5, 1$, quindi l'ordine è 6. Modulo 27 l'ordine è $18 = 2 \cdot 3^2$, come nella @sec:igal-cyclotomic.
3. $\varphi(81)/2 = 54/2 = 27$.
:::

::: answer chk:igal-square-roots
1. La successione cambia $\sqrt 2$ e $\sqrt 3$. Fissa $\sqrt 6$, poiché $(-1)(-1) = 1$, e $\sqrt{30}$, poiché $(-1)(-1)(+1) = 1$. Cambia $\sqrt{10}$ e $\sqrt{15}$.
2. Per il punto 3 della @prop:igal-square-roots, i sottocampi quadratici sono i $\mathbb{Q}(\sqrt d)$ con $1 < d \mid 2 \cdot 3 \cdot 5 \cdot 7$. Sono $2^4 - 1 = 15$.
3. $W$ è denso, quindi la sua chiusura è $G$. Ma $W$ è numerabile e $G$ non lo è, quindi $W \neq G$.
:::

::: answer chk:igal-absolute
1. $G_{\mathbb{F}_9} \cong \widehat{\mathbb{Z}}$, topologicamente generato da $x \mapsto x^9$.
2. $E = \mathbb{Q}(\sqrt 2, \sqrt 3)$ è un'estensione di Galois finita contenuta in $\overline{\mathbb{Q}}$. Il quoziente di $G_{\mathbb{Q}}$ rispetto al sottogruppo normale aperto $\operatorname{Gal}(\overline{\mathbb{Q}}/E)$ è $\operatorname{Gal}(E/\mathbb{Q})$, per il punto 4 del @thm:igal-fundamental.
3. $G_{\mathbb{R}}$ è finito, quindi ogni sottogruppo è aperto. Il sottogruppo $\{1\}$ fissa $\mathbb{C}$, e $G_{\mathbb{R}}$ fissa $\mathbb{R}$.
:::

## Esercizi

::: solution exr:igal-family-values
$14 = 2 \cdot 7$, e $e_{14} = 8$, poiché $8 \equiv 0 \pmod 2$ e $8 \equiv 1 \pmod 7$. $18 = 2 \cdot 9$, e $e_{18} = 10$. $36 = 4 \cdot 9$, e $e_{36} = 28$, poiché $28 = 4 \cdot 7$ e $28 = 3 \cdot 9 + 1$. Allora $28 \bmod 18 = 10 = e_{18}$, $28 \bmod 12 = 4 = e_{12}$ e $28 \bmod 9 = 1 = e_9$.
:::

::: solution exr:igal-three-adic
$-1 = (2, 8, 26, 80)$. Per $1/2$: $2 \cdot 2 = 4$, $2 \cdot 5 = 10$, $2 \cdot 14 = 28$ e $2 \cdot 41 = 82$ sono 1 modulo 3, 9, 27 e 81. Quindi $1/2 = (2, 5, 14, 41)$, e i livelli sono compatibili: $41 \equiv 14 \pmod{27}$, $14 \equiv 5 \pmod 9$ e $5 \equiv 2 \pmod 3$. Un inverso $x$ di 3 dovrebbe soddisfare $3x_1 \equiv 1 \pmod 3$, che non ha soluzioni.
:::

::: solution exr:igal-fixed-fields
$\operatorname{Fr}^6$ fissa $x$ esattamente quando $x^{p^6} = x$, quindi il suo campo fisso è $\mathbb{F}_{p^6}$. Poiché $\operatorname{Fr}^2 = \operatorname{Fr}^6\operatorname{Fr}^{-4}$ e $2$ divide 4 e 6, il secondo sottogruppo è $\langle\operatorname{Fr}^2\rangle$, con campo fisso $\mathbb{F}_{p^2}$. Per il punto 1 del @thm:igal-fundamental le chiusure sono i gruppi di questi campi, $6\widehat{\mathbb{Z}}$ e $2\widehat{\mathbb{Z}}$.
:::

::: solution exr:igal-count-3
Da $\sum_{d \mid n} d\,N_d = 3^n$: $N_1 = 3$, $2N_2 = 9 - 3$, quindi $N_2 = 3$, e $3N_3 = 27 - 3$, quindi $N_3 = 8$. Infine, $4N_4 = 81 - 3 - 6 = 72$, quindi $N_4 = 18$. La verifica per $n = 4$ è $3 + 2 \cdot 3 + 4 \cdot 18 = 81$.
:::

::: solution exr:igal-sign-vector
$\varepsilon$ manda $\sqrt d$ in $\chi_d(\varepsilon)\sqrt d$. Quindi $\sqrt 6 \mapsto -\sqrt 6$, $\sqrt{10} \mapsto \sqrt{10}$, $\sqrt{15} \mapsto -\sqrt{15}$ e $\sqrt{30} \mapsto \sqrt{30}$. Quindi $\varepsilon$ appartiene a $H_{10}$ e $H_{30}$, ma non a $H_6$ né a $H_{15}$.
:::

::: solution exr:igal-compute
`Compatible(Odd, 1000)` restituisce vero. Per $n = 1, \dots, 15$, `Match` sui livelli $1, \dots, n$ dà
$$ k = 0, 0, 4, 4, 16, 16, 316, 736, 1576, 1576, 24256, 24256, 135136, 135136, 135136 , $$
unico modulo il minimo comune multiplo dei livelli, che arriva a 360360. Il più piccolo $k$ può cambiare solo quando cambia il minimo comune multiplo, cioè a $n = 2, 3, 4, 5, 7, 8, 9, 11, 13$. Cambia a ciascuno di questi valori tranne $n = 2$ e $n = 4$, dove il vecchio $k$ funziona già.

`CountIrreducible(2, n)` per $n = 1, \dots, 12$ dà $2, 1, 2, 3, 6, 9, 18, 30, 56, 99, 186, 335$, e `BruteIrreducible` è d'accordo per $n \leq 8$. Per $n = 12$: $2 + 2 \cdot 1 + 3 \cdot 2 + 4 \cdot 3 + 6 \cdot 9 + 12 \cdot 335 = 4096 = 2^{12}$.

`FrobOrder` dà 4 per $x^4 + x + 1$, che è irriducibile di grado 4. Per $m = x^5 + x^4 + 1$ dà 6. Per il teorema cinese dei resti $\mathbb{F}_2[x]/(m) \cong \mathbb{F}_4 \times \mathbb{F}_8$. Il Frobenius ha ordine 2 sul primo fattore e 3 sul secondo, quindi ordine $\operatorname{lcm}(2, 3) = 6$ sul prodotto.
:::

::: solution exr:igal-lean
Si riscrive $L$ come campo fisso del suo gruppo, si sostituisce il gruppo con quello di $M$ e si riscrive di nuovo.

```lean
import Mathlib.FieldTheory.Galois.Infinite

example {k K : Type*} [Field k] [Field K] [Algebra k K] [IsGalois k K]
    (L M : IntermediateField k K) (h : L.fixingSubgroup = M.fixingSubgroup) : L = M := by
  rw [← InfiniteGalois.fixedField_fixingSubgroup L, h,
    InfiniteGalois.fixedField_fixingSubgroup M]
```

Il lemma non richiede alcuna ipotesi di finitezza, poiché Mathlib dimostra la @prop:igal-extend per ogni estensione algebrica.
:::

::: solution exr:igal-finite-closed
Sia $\sigma \notin H$. Per ogni $h \in H$ si ha $h^{-1}\sigma \neq 1$, quindi sposta qualche $\alpha_h \in L$. Per i punti 1 e 2 della @prop:igal-finite-pieces qualche $E \in \mathcal{E}$ contiene gli $\alpha_h$, che sono in numero finito. Se qualche $h \in H$ stesse in $\sigma N_E$, allora $h$ e $\sigma$ coinciderebbero su $E$, e $h^{-1}\sigma$ fisserebbe $\alpha_h$. Quindi $\sigma N_E$ non incontra $H$, e $\sigma \notin \overline{H}$.

Il gruppo banale è finito, quindi è chiuso. Per l'insieme $\{\sigma\}$, sia $\tau \neq \sigma$. Allora $\sigma^{-1}\tau$ sposta qualche $\alpha$, e con $E \ni \alpha$ l'insieme $\tau N_E$ non contiene $\sigma$. Quindi $\overline{\{\sigma\}} = \{\sigma\}$.
:::

::: solution exr:igal-orders-two
Gli ordini sono $2, 6, 18, 54$, che coincidono con $\varphi(3^k)$. Quindi 2 genera $(\mathbb{Z}/3^k)^\times$ per $k \leq 4$. Per ogni $k$, scriviamo $2 = (-1)(-2)$ con $-2 = 1 - 3$. L'induzione dell'@exr:igal-units-3, con $1 - 3$ al posto di $1 + 3$, dà a $-2$ ordine $3^{k-1}$. I due fattori commutano e hanno ordini coprimi, quindi 2 ha ordine $2 \cdot 3^{k-1} = \varphi(3^k)$. Sia $\tau \in \operatorname{Gal}(\mathbb{Q}(\zeta_{3^\infty})/\mathbb{Q})$ e $E \in \mathcal{E}$. Allora $E \subseteq \mathbb{Q}(\zeta_{3^k})$ per un certo $k$, e qualche potenza $\sigma_2^m$ coincide con $\tau$ su $\mathbb{Q}(\zeta_{3^k})$. Quindi $\sigma_2^m \in \tau N_E$, e $\langle\sigma_2\rangle$ è denso. Non è tutto il gruppo. È numerabile, mentre $\mathbb{Z}_3^\times$ non lo è, poiché contiene $1 + 3\mathbb{Z}_3 \cong \mathbb{Z}_3$ (@exr:igal-units-3).
:::

::: solution exr:igal-sign-subgroup
$H$ è l'insieme dove $\varepsilon_1\varepsilon_2 = 1$ e $\varepsilon_1\varepsilon_3 = 1$, quindi $H = H_6 \cap H_{10}$. $H$ contiene $\operatorname{Gal}(L/L_3)$, le successioni con $\varepsilon_1 = \varepsilon_2 = \varepsilon_3 = 1$, quindi è aperto. La sua immagine in $\operatorname{Gal}(L_3/\mathbb{Q}) \cong (\mathbb{Z}/2)^3$ è $\{(+,+,+), (-,-,-)\}$, di indice 4, quindi $H$ ha indice 4. I suoi elementi fissano $\sqrt 6$ e $\sqrt{10}$. Il campo $\mathbb{Q}(\sqrt 6, \sqrt{10})$ ha grado 4, poiché $\mathbb{Q}(\sqrt 6) \neq \mathbb{Q}(\sqrt{10})$ per il punto 3 della @prop:igal-square-roots. Per il punto 3 del @thm:igal-fundamental il campo fisso ha grado 4, quindi è $\mathbb{Q}(\sqrt 6, \sqrt{10})$. Il campo contiene anche $\sqrt{15} = \sqrt 6\sqrt{10}/2$.
:::

::: solution exr:igal-three-part
Scriviamo $n = 3^j m$ con $3 \nmid m$. Allora $f_n \equiv 1 \pmod{3^j}$ e $f_n \equiv 0 \pmod m$. Per $n = 1, \dots, 9$ questo dà $0, 0, 1, 0, 0, 4, 0, 0, 1$. Su $\mathbb{F}_{p^n}$ l'applicazione $\sigma_f$ è $\operatorname{Fr}^{f_n}$, che fissa $\mathbb{F}_{p^d}$ con $d = \gcd(f_n, n) = m$. Quindi il campo fisso è l'unione dei campi $\mathbb{F}_{p^m}$ con $3 \nmid m$. Per il punto 1 del @thm:igal-fundamental la chiusura di $\langle\sigma_f\rangle$ è il gruppo di questo campo. In $\prod_\ell \mathbb{Z}_\ell$ è $\mathbb{Z}_3$ nel fattore $\ell = 3$ e 0 in ogni altro fattore.
:::

::: solution exr:igal-factorial-limit
Per $k \geq n$, $n$ divide $k!$, quindi $\operatorname{Fr}^{k!}$ è l'identità su $\mathbb{F}_{p^n}$. Un insieme aperto $U$ che contiene l'identità contiene qualche $N_{\mathbb{F}_{p^n}}$. Allora $\operatorname{Fr}^{k!} \in U$ per ogni $k \geq n$. In $\widehat{\mathbb{Z}}$ questo significa che $k! \in n\widehat{\mathbb{Z}}$ appena $k \geq n$: a ogni livello, $k!$ è 0 da un certo punto in poi. Allo stesso modo $k! - 1 \equiv -1 \pmod n$ per $k \geq n$, quindi $\operatorname{Fr}^{k! - 1}$ tende a $\operatorname{Fr}^{-1}$.
:::

::: solution exr:igal-chain
Elenchiamo gli elementi di $L$ come $\alpha_1, \alpha_2, \dots$, e sia $E_n$ il campo generato su $K$ dalle radici di $m_{\alpha_1}\cdots m_{\alpha_n}$, come nella dimostrazione della @prop:igal-extend. Queste radici stanno in $L$ poiché $L/K$ è normale, e ogni $E_n$ è un campo di spezzamento di un polinomio separabile. Quindi $E_n$ è finito e di Galois su $K$, e l'unione è $L$.

Ogni $E \in \mathcal{E}$ è generato da un numero finito di elementi, quindi è contenuto in qualche $E_n$. Data una famiglia compatibile $(\sigma_n)$ sulla catena, poniamo $\sigma_E = \sigma_n|_E$ per ogni $n$ con $E \subseteq E_n$. Questo non dipende da $n$, per compatibilità. Quindi la restrizione da $\mathcal{E}$ alla catena è una biiezione tra famiglie compatibili, e il @thm:igal-galois-limit dà l'isomorfismo. Per $\overline{\mathbb{F}}_p$ funziona la catena $K_n = \mathbb{F}_{p^{n!}}$ della @sec:igal-closure-fp. Per $\mathbb{Q}^{\mathrm{ab}}$ prendiamo $E_n = \mathbb{Q}(\zeta_{n!})$.
:::

::: solution exr:igal-finite-index
Se $a = nb$, allora $a_n = n b_n = 0$ in $\mathbb{Z}/n$. Viceversa, supponiamo $a_n = 0$. Per ogni $m$ si ha $a_{mn} \equiv a_n = 0 \pmod n$, quindi $a_{mn} = nc$ con $c$ determinato modulo $m$. Poniamo $b_m = c$. Se $m' \mid m$, allora $nb_m \equiv nb_{m'} \pmod{m'n}$, quindi $b_m \equiv b_{m'} \pmod{m'}$. Inoltre $a_m \equiv a_{mn} = nb_m \pmod m$. Quindi $b$ è compatibile e $a = nb$.

Sia $H$ di indice $n$. Il quoziente $\widehat{\mathbb{Z}}/H$ ha ordine $n$, quindi $nx \in H$ per ogni $x$, e $n\widehat{\mathbb{Z}} \subseteq H$. Poiché $n\widehat{\mathbb{Z}} = N_{\mathbb{F}_{p^n}}$ è aperto, $H$ è aperto per la @prop:igal-closed-open. In $(\mathbb{Z}/2)^{\mathbb{N}}$ ogni elemento soddisfa $2x = 0$, quindi questo ragionamento non porta a nulla, e la @prop:igal-index-two trova sottogruppi di indice 2 che non sono aperti.
:::

::: solution exr:igal-units-2
Mostriamo che $5^{2^{k-3}} \equiv 1 + 2^{k-1} \pmod{2^k}$ per $k \geq 3$. Per $k = 3$ si legge $5 \equiv 5 \pmod 8$. Se $5^{2^{k-3}} = 1 + 2^{k-1} + t2^k$, elevando al quadrato si ottiene $1 + 2^k$ più multipli di $2^{k+1}$, poiché $2(k - 1) \geq k + 1$. Quindi l'ordine di 5 modulo $2^k$ divide $2^{k-2}$ e non divide $2^{k-3}$. È quindi $2^{k-2}$.

Le potenze di 5 sono congrue a 1 modulo 4, e $-1$ non lo è. Quindi $\{\pm 1\} \cap \langle 5\rangle = \{1\}$, e il prodotto $\{\pm 1\} \times \langle 5\rangle$ ha $2^{k-1} = \lvert(\mathbb{Z}/2^k)^\times\rvert$ elementi. Inoltre $\langle 5\rangle$ è l'insieme delle $2^{k-2}$ classi che sono $1 \bmod 4$. Le applicazioni $\mathbb{Z}/2^{k-2} \to (1 + 4\mathbb{Z})/2^k$, $a \mapsto 5^a$, sono isomorfismi compatibili con la riduzione. Nel limite danno $\mathbb{Z}_2 \cong 1 + 4\mathbb{Z}_2$. Ogni elemento invertibile di $\mathbb{Z}_2$ è $\pm 1$ per un unico elemento di $1 + 4\mathbb{Z}_2$, quindi $\mathbb{Z}_2^\times \cong \{\pm 1\} \times \mathbb{Z}_2$.
:::

::: solution exr:igal-units-3
Mostriamo che $4^{3^{k-1}} = 1 + 3^k u$ con $u \equiv 1 \pmod 3$. Per $k = 1$, $4 = 1 + 3$. Elevando al cubo $1 + 3^k u$ si ottiene $1 + 3^{k+1}u + 3^{2k+1}u^2 + 3^{3k}u^3$, e gli ultimi due termini sono multipli di $3^{k+2}$. Quindi l'ordine di 4 modulo $3^k$ è $3^{k-1}$. Le classi che sono $1 \bmod 3$ sono $3^{k-1}$, quindi sono le potenze di 4. Le applicazioni $\mathbb{Z}/3^{k-1} \to (1 + 3\mathbb{Z})/3^k$, $a \mapsto 4^a$, sono isomorfismi compatibili, e il limite è $\mathbb{Z}_3 \cong 1 + 3\mathbb{Z}_3$.

I sottogruppi $3^k\mathbb{Z}_3$ sono i kernel delle applicazioni $\mathbb{Z}_3 \to \mathbb{Z}/3^k$, quindi sono aperti, e quindi chiusi. Il sottogruppo $\{0\}$ è chiuso per l'@exr:igal-finite-closed. Sia $H \neq \{0\}$ chiuso. Scegliamo $x \in H$ con il più piccolo $v$ tale che $x \in 3^v\mathbb{Z}_3$ e $x \notin 3^{v+1}\mathbb{Z}_3$. Allora $x = 3^v u$ con $u$ invertibile. Per $y \in \mathbb{Z}_3$ e per ogni livello $k$, un intero $m \equiv y \pmod{3^k}$ dà $mx \equiv yx \pmod{3^k}$. Quindi $yx \in \overline{H} = H$, e $H \supseteq x\mathbb{Z}_3 = 3^v\mathbb{Z}_3$. Per la scelta di $v$, $H \subseteq 3^v\mathbb{Z}_3$.
:::

::: solution exr:igal-two-power-field
Un sottocampo $F'$ di $F$ è l'unione dei campi $\mathbb{F}_{p^{2^j}}$ che contiene, poiché ogni $x \in F'$ genera qualche $\mathbb{F}_{p^{2^j}}$. Questi $j$ formano un segmento iniziale $0, 1, 2, \dots$. Se sono tutti, $F' = F$. Altrimenti si fermano a un certo $J$, e $F' = \mathbb{F}_{p^{2^J}}$.

Un elemento di grado 3 genererebbe $\mathbb{F}_{p^3}$, che sta in qualche $\mathbb{F}_{p^{2^j}}$ solo se $3 \mid 2^j$. Per $p \equiv 1 \pmod 3$ il gruppo ciclico $\mathbb{F}_p^\times$ ha ordine divisibile per 3, quindi l'elevamento al cubo su questo gruppo non è suriettivo. Prendiamo un $a$ che non è un cubo. Allora $x^3 - a$ non ha radici in $\mathbb{F}_p$, quindi è irriducibile. Le sue radici hanno grado 3 e nessuna sta in $F$.
:::

::: solution exr:igal-krull1928
Gli intorni di Krull dell'identità sono i gruppi $\operatorname{Gal}(L/E)$ con $E/K$ finita. Danno la stessa topologia dei nostri $N_E$ con $E \in \mathcal{E}$, poiché ogni $E$ finito è contenuto in uno finito di Galois, e $\operatorname{Gal}(L/E)$ contiene $N_{E'}$ quando $E \subseteq E'$. Krull dimostra che i campi intermedi corrispondono ai sottogruppi chiusi, come nel @thm:igal-fundamental.

La nostra dimostrazione elenca gli elementi di $L$ una sola volta, nella @prop:igal-extend, per estendere un automorfismo di un pezzo finito a tutto $L$. Ogni altro passaggio lavora con un numero finito di pezzi finiti alla volta. Per $L$ non numerabile l'estensione richiede un ragionamento transfinito: un buon ordinamento di $L$, come nella costruzione delle chiusure algebriche di Steinitz [@steinitz1910], oppure il lemma di Zorn (@thm:fld-zorn), come nella dimostrazione del @thm:aclo-uniqueness.
:::

::: solution exr:igal-steinitz
Per un sottocampo $F$, sia $S$ l'insieme degli $n$ tali che $\mathbb{F}_{p^n} \subseteq F$. $S$ è chiuso rispetto ai divisori e rispetto al minimo comune multiplo, poiché $\mathbb{F}_{p^m}\mathbb{F}_{p^n} = \mathbb{F}_{p^{\operatorname{lcm}(m,n)}}$. Sia $k_\ell$ il più grande $k$ con $\ell^k \in S$, oppure $\infty$. Allora $n \in S$ esattamente quando ogni potenza di primo che divide esattamente $n$ sta in $S$, quindi $S$ è l'insieme degli $n$ i cui esponenti di $\ell$ sono al più $k_\ell$. Poiché $F$ è l'unione dei campi $\mathbb{F}_{p^n}$ che contiene, $F$ è determinato dal suo numero di Steinitz $\prod_\ell \ell^{k_\ell}$. Viceversa, per ogni numero di Steinitz l'unione dei campi $\mathbb{F}_{p^n}$ con questi $n$ è un campo, poiché l'insieme di questi $n$ è chiuso rispetto al minimo comune multiplo. L'inclusione tra campi è l'ordine sugli esponenti.

Per $2^\infty \cdot 3$ il gruppo è $\{0\} \times 3\mathbb{Z}_3 \times \prod_{\ell \geq 5}\mathbb{Z}_\ell$: un elemento fissa il campo esattamente quando è 0 modulo ogni $2^j$ e modulo 3. I numeri di Steinitz con ogni $k_\ell \in \{0, \infty\}$ corrispondono agli insiemi di primi, che sono una quantità non numerabile per il @thm:cantor-power-set.
:::
