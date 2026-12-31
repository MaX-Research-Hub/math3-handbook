---
title: Che cosa si sa
source: content/G9-differential-topology/10-exotic-spheres/07-exot-table.md
source_hash: "04bbe1e6"
translator: agent
reviewed_by: ""
---

Questa sezione enuncia risultati senza dimostrazioni. Nel complesso rispondono alla domanda su quante strutture lisce abbia una sfera, in molte dimensioni. Nella maggior parte delle dimostrazioni la teoria dell'omotopia fa il lavoro principale: il gruppo $\Theta_n$ viene confrontato con gruppi di applicazioni tra sfere.

## Un numero finito

Una varietà è *parallelizzabile* se il suo fibrato tangente è banale. Sia $bP_{n+1} \subseteq \Theta_n$ l'insieme delle classi di tutte le sfere di omotopia che sono bordo di una varietà compatta parallelizzabile di dimensione $n + 1$.

::: theorem thm:exot-kervaire-milnor (Kervaire e Milnor, enunciato) {lean="none: Mathlib has no cobordism relation and no stable homotopy groups"}
1. $\Theta_n$ è un gruppo finito per $n \geq 4$.
2. $bP_{n+1}$ è un sottogruppo ciclico finito di $\Theta_n$. Per $n$ pari è $0$. Per $n + 1 = 4k + 2$ ha uno o due elementi.
3. Sia $k \geq 2$. Allora $bP_{4k}$ è generato dal bordo del plumbing dei fibrati in dischi di $TS^{2k}$ lungo $E_8$, e ha ordine
$$ |bP_{4k}| = 2^{2k-2} \bigl( 2^{2k-1} - 1 \bigr) \cdot \text{numeratore di } \frac{4 |B_{2k}|}{k} . $$ {#eq:exot-bp-order}
:::

L'articolo [@kervairemilnor1963] contiene le parti 1 e 2 e la maggior parte della parte 3. L'ultimo fattore deriva dall'immagine di un omomorfismo $J$ nei gruppi di omotopia stabili delle sfere. La forma finale della parte 3 usa lavori successivi su questa immagine, e la prendiamo dal Teorema 1.7 di Wang e Xu [@wangxu2017]. La varietà $W$ della @sec:exot-plumbing è parallelizzabile, quindi $\Sigma_E$ genera $bP_8$.

*Numeri di Bernoulli.* Qui $B_2 = \frac16$, $B_4 = -\frac1{30}$, $B_6 = \frac1{42}$, $B_8 = -\frac1{30}$ e $B_{10} = \frac5{66}$. Alcuni libri numerano solo i numeri diversi da $0$, e senza segni. Allora il nostro $|B_{2k}|$ è il loro $B_k$.

::: example ex:exot-bp-orders (I primi quattro ordini)
Per $k = 2$ si ha $4|B_4|/2 = \frac1{15}$ e il numeratore è $1$. Quindi $|bP_8| = 4 \cdot 7 = 28$. Per $k = 3$ si ha $4|B_6|/3 = \frac{2}{63}$ e $|bP_{12}| = 16 \cdot 31 \cdot 2 = 992$. Per $k = 4$ si ha $4|B_8|/4 = \frac1{30}$ e $|bP_{16}| = 64 \cdot 127 = 8128$. Per $k = 5$ si ha $4|B_{10}|/5 = \frac{2}{33}$ e $|bP_{20}| = 256 \cdot 511 \cdot 2 = 261632$.
:::

L'altra parte di $\Theta_n$, il quoziente $\Theta_n/bP_{n+1}$, deriva dai gruppi di omotopia stabili delle sfere. La tabella mostra tutte e due le parti [@kervairemilnor1963; @isaksenwangxu2023]. La @fig:exot-orders mostra il prodotto.

| $n$ | ordine di $\Theta_n$ | ordine di $bP_{n+1}$ | ordine del quoziente |
| --- | --- | --- | --- |
| 5 | 1 | 1 | 1 |
| 6 | 1 | 1 | 1 |
| 7 | 28 | 28 | 1 |
| 8 | 2 | 1 | 2 |
| 9 | 8 | 2 | 4 |
| 10 | 6 | 1 | 6 |
| 11 | 992 | 992 | 1 |
| 12 | 1 | 1 | 1 |
| 13 | 3 | 1 | 3 |
| 14 | 2 | 1 | 2 |
| 15 | 16256 | 8128 | 2 |
| 16 | 2 | 1 | 2 |
| 17 | 16 | 2 | 8 |
| 18 | 16 | 1 | 16 |
| 19 | 523264 | 261632 | 2 |
| 20 | 24 | 1 | 24 |

::: figure fig:exot-orders {fig=g9-exot-orders width=1.0}
L'ordine di $\Theta_n$ per $n = 5, \dots, 20$ su scala logaritmica. La parte scura di ogni barra è $bP_{n+1}$ e quella chiara è il quoziente. Nelle dimensioni $7$ e $11$ ogni sfera di omotopia è bordo di una varietà parallelizzabile. Nelle dimensioni $15$ e $19$ lo è esattamente metà di esse.
:::

Per $n \geq 5$ l'ordine di $\Theta_n$ è il numero delle sfere di omotopia orientate a meno di diffeomorfismi che conservano l'orientazione. Se si dimentica l'orientazione, si contano $\Sigma$ e $-\Sigma$ come una sola. In dimensione $7$ il gruppo è ciclico di ordine $28$. Gli elementi $0$ e $14$ sono inversi di se stessi, e i restanti $26$ formano $13$ coppie. Quindi la varietà topologica $S^7$ ha $15$ strutture lisce a meno di diffeomorfismi, e $14$ di esse sono esotiche.

## Tutte in dimensione 7

Il numero $\ell$ assume solo $7$ valori sulle $28$ classi. Eells e Kuiper hanno trovato un invariante più fine [@eellskuiper1962]. Una varietà $W$ si dice *3-connessa* se è connessa e $\pi_1(W)$, $\pi_2(W)$ e $\pi_3(W)$ sono nulli. Tutte le varietà $W_{h,j}$ e i plumbing di 4-sfere sono 3-connesse.

::: theorem thm:exot-eells-kuiper (Eells e Kuiper, enunciato) {lean="none: Mathlib has no characteristic classes of vector bundles"}
Sia $\Sigma$ una sfera di omotopia orientata di dimensione $7$. È il bordo di una 8-varietà compatta orientata 3-connessa $W$. Il numero
$$ \mu(\Sigma) = \frac{p_1^2[W] - 4\sigma(W)}{2^7 \cdot 7} \in \mathbb{Q}/\mathbb{Z} $$ {#eq:exot-eells-kuiper}
non dipende da $W$, e $28\mu(\Sigma)$ è un intero modulo $28$. L'applicazione $28\mu \colon \Theta_7 \to \mathbb{Z}/28$ è un isomorfismo.
:::

Quindi due 7-sfere di omotopia sono diffeomorfe conservando l'orientazione esattamente quando hanno lo stesso $\mu$. Per $M_{h,1-h}$ si ha $p_1^2 = 4k^2$ e $\sigma = 1$, con $k = 2h - 1$. Quindi
$$ 28 \, \mu(M_{h,1-h}) = \frac{4k^2 - 4}{32} = \frac{k^2 - 1}{8} = \frac{h(h-1)}{2} \bmod 28 . $$ {#eq:exot-mu-bundle}
Per il plumbing vale $28\mu(\Sigma_E) = -32/32 = -1$. Quindi $\Sigma_E$ è un generatore, come dice la parte 3 del @thm:exot-kervaire-milnor.

*La relazione con $\ell$.* Si ha $32 \cdot 28\mu = p_1^2 - 4\sigma$. Modulo $7$ questo dà $4 \cdot 28\mu \equiv p_1^2 - 4\sigma$. Moltiplica per $2$: $28\mu \equiv 2p_1^2 - 8\sigma \equiv \ell$. Quindi $\ell$ è $28\mu$ modulo $7$.

::: example ex:exot-sixteen (Quali sfere sono fibrati?)
Per tutti gli interi $h$ i numeri $h(h-1)/2$ modulo $28$ sono
$$ 0, 1, 3, 6, 7, 8, 10, 13, 14, 15, 17, 20, 21, 22, 24, 27 . $$ {#eq:exot-sixteen}
Sono $16$ valori. Quindi $16$ delle $28$ classi orientate sono fibrati in sfere $M_{h,1-h}$: la sfera standard e $15$ delle $27$ esotiche. Con le orientazioni opposte entrano quattro nuovi valori, cioè $4$, $11$, $18$ e $25$. Quindi senza orientazione $11$ delle $15$ strutture lisce sono fibrati di questo tipo. Il valore $27 = -1$ compare, per esempio per $h = 11$, poiché $55 = 2 \cdot 28 - 1$. Quindi $\Sigma_E$ è uno dei fibrati di Milnor, $M_{11,-10}$.
:::

Crowley ed Escher classificano tutte le varietà $M_{h,j}$, anche quelle con $h + j \neq \pm 1$ [@crowleyescher2003].

## Equazioni

Un polinomio a coefficienti complessi dà un secondo tipo di formula. Sia $f = z_1^{a_1} + \dots + z_5^{a_5}$ con esponenti $a_i \geq 2$. L'insieme $f = 0$ in $\mathbb{C}^5$ ha un punto singolare nell'origine. Il suo *link* è
$$ \Sigma(a_1, \dots, a_5) = \{ z \in \mathbb{C}^5 : f(z) = 0 , \ |z| = 1 \} , $$ {#eq:exot-brieskorn}
una varietà liscia di dimensione $7$. Brieskorn ha determinato quando un link di questo tipo è una sfera di omotopia e in quale classe cade [@brieskorn1966]. I $28$ link $\Sigma(6r - 1, 3, 2, 2, 2)$ con $r = 1, \dots, 28$ rappresentano tutti i $28$ elementi di $\Theta_7$. L'@exr:exot-brieskorn chiede altro.

Quindi una sfera esotica può essere l'insieme delle soluzioni di due brevi equazioni. Gromoll e Meyer ne hanno descritta una come quoziente di un gruppo di matrici, e ha quindi una metrica la cui curvatura sezionale è ovunque non negativa [@gromollmeyer1974].

## Le dimensioni senza sfere esotiche

La tabella ha valore $1$ per $n = 5$, $6$ e $12$. In quali dimensioni esiste una sola struttura liscia sulla sfera?

::: theorem thm:exot-wang-xu (Wang e Xu, enunciato) {lean="none: Mathlib has no stable homotopy groups of spheres"}
Le dimensioni dispari $n$ per cui ogni varietà omeomorfa a $S^n$ è diffeomorfa a $S^n$ sono esattamente $1$, $3$, $5$ e $61$.
:::

La dimostrazione si trova in [@wangxu2017]. Il caso $61$ richiede un lungo calcolo dei gruppi di omotopia stabili. Per le dimensioni pari $n > 4$ gli esempi noti sono $6$, $12$ e $56$, e si congettura che non ce ne siano altri [@isaksenwangxu2023].

*La domanda di Kervaire.* Nella parte 2 del @thm:exot-kervaire-milnor il gruppo $bP_{4k+2}$ ha un elemento esattamente quando un certo invariante assume il valore $1$ su una certa varietà con framing di dimensione $4k + 2$. Ciò accade nelle dimensioni $2$, $6$, $14$, $30$ e $62$. Hill, Hopkins e Ravenel hanno dimostrato che può accadere al massimo in una dimensione in più, $126$ [@hillhopkinsravenel2016]. Per quest'ultimo caso Lin, Wang e Xu hanno una dimostrazione che accade davvero, in un preprint del 2024 [@linwangxu2024].

*Dimensione 4.* Non si conosce nessuna dimostrazione con revisione che stabilisca se esista una 4-sfera esotica (vedi le note). I metodi di questo capitolo non ne dicono niente. Una 4-sfera di omotopia è omeomorfa a $S^4$ [@freedman1982] e rappresenta $0$ in $\Theta_4 = 0$. Manca l'ultimo passo verso il diffeomorfismo.

::: check chk:exot-table
1. Calcola $|bP_{12}|$ dall'@eq:exot-bp-order.
2. Quali delle sfere $M_{h,1-h}$ con $1 \leq h \leq 4$ sono diffeomorfe a $S^7$?
3. $\ell(M_{7,-6}) = 0$. $M_{7,-6}$ è esotica?
4. Esprimi $[M_{3,-2}]$ come multiplo di $[M_{2,-1}]$ in $\Theta_7$.
:::
