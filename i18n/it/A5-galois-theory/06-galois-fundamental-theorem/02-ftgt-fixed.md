---
title: Campi fissi
source: content/A5-galois-theory/06-galois-fundamental-theorem/02-ftgt-fixed.md
source_hash: "18d8e52c"
translator: agent
reviewed_by: ""
---

Il gruppo di Galois passa dai campi ai gruppi: un campo $E$ compreso tra $K$ e $L$ dà il gruppo $\operatorname{Gal}(L/E)$ degli automorfismi che lo fissano. Questa sezione costruisce l'applicazione nella direzione opposta, da un gruppo di automorfismi al campo degli elementi che esso fissa, e misura quanto è grande quel campo.

## Il campo degli elementi fissi

::: definition def:ftgt-fixed-field (Campo fisso)
Sia $L$ un campo e $H$ un insieme di automorfismi di $L$. Il **campo fisso** di $H$ è
$$ L^H = \{ a \in L : h(a) = a \text{ per ogni } h \in H \} . $$
:::

::: lean def:ftgt-fixed-field
:::

$L^H$ è un sottocampo di $L$. Contiene 0 e 1, e se $h(a) = a$ e $h(b) = b$, allora $h(a - b) = a - b$, $h(ab) = ab$ e $h(a^{-1}) = a^{-1}$ per $a \neq 0$. Se $H \subseteq \operatorname{Gal}(L/K)$, allora $K \subseteq L^H$, quindi $L^H$ è un campo intermedio di $L/K$. Il campo fisso di un insieme è il campo fisso del sottogruppo che esso genera, quindi possiamo supporre che $H$ sia un sottogruppo.

Fissare elementi è la stessa idea dei punti fissi di un'azione di gruppo (@def:act-fixed-points). Il gruppo $H$ agisce sull'insieme $L$, e $L^H$ è l'insieme dei punti fissati da tutto $H$. La novità è che l'insieme dei punti fissi è un campo.

Ora abbiamo due applicazioni tra i sottogruppi $H$ di $G = \operatorname{Gal}(L/K)$ e i campi intermedi $E$ di $L/K$:
$$ H \longmapsto L^H, \qquad E \longmapsto \operatorname{Gal}(L/E) . $$
Entrambe invertono l'inclusione: un gruppo più grande fissa meno elementi, e un campo più grande è fissato da meno automorfismi. Andando e tornando si ottiene
$$ H \subseteq \operatorname{Gal}(L/L^H), \qquad E \subseteq L^{\operatorname{Gal}(L/E)} , $$
poiché ogni $h \in H$ fissa $L^H$, e ogni elemento di $E$ è fissato da $\operatorname{Gal}(L/E)$. Il teorema fondamentale afferma che entrambe le inclusioni sono uguaglianze quando $L/K$ è di Galois. La prima è il teorema di Artin qui sotto. La seconda richiede che l'estensione sia normale e separabile, e la @sec:ftgt-galois lo dimostra.

## Due primi esempi

::: example ex:ftgt-fixed-sqrt (Campi fissi in Q(√2, √3))
Sia $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ con $\sigma \colon \sqrt 2 \mapsto -\sqrt 2$ e $\tau \colon \sqrt 3 \mapsto -\sqrt 3$, come nell'@ex:ftgt-four-groups. Ogni elemento di $L$ è $a = c_0 + c_1\sqrt 2 + c_2\sqrt 3 + c_3\sqrt 6$ con $c_i \in \mathbb{Q}$, e
$$ \sigma(a) = c_0 - c_1\sqrt 2 + c_2\sqrt 3 - c_3\sqrt 6 . $$
Quindi $\sigma(a) = a$ esattamente quando $c_1 = c_3 = 0$, e $L^{\langle\sigma\rangle} = \mathbb{Q}(\sqrt 3)$. Allo stesso modo $L^{\langle\tau\rangle} = \mathbb{Q}(\sqrt 2)$ e $L^{\langle\sigma\tau\rangle} = \mathbb{Q}(\sqrt 6)$. L'intero gruppo fissa solo $c_0$, quindi $L^{V_4} = \mathbb{Q}$.
:::

Per un campo più grande le coordinate sono più difficili da scrivere. Un elemento fissato da un sottogruppo si può costruire senza di esse, sommando un'orbita.

::: example ex:ftgt-period (Una somma lungo un'orbita in Q(ζ₇))
Sia $\zeta = e^{2\pi i/7}$ e $H = \langle\sigma_2\rangle$, dove $\sigma_2(\zeta) = \zeta^2$ come nell'@ex:ftgt-zeta7. Le potenze di 2 modulo 7 sono $2, 4, 1$, quindi $H = \{1, \sigma_2, \sigma_4\}$ ha ordine 3. Manda $\zeta \mapsto \zeta^2 \mapsto \zeta^4 \mapsto \zeta$ (@fig:ftgt-fixed-field). La somma
$$ \eta = \zeta + \zeta^2 + \zeta^4 $$
è fissata da $\sigma_2$, poiché $\sigma_2$ permuta i suoi tre termini. Quindi $\eta \in L^H$. Le altre tre radici danno $\eta' = \zeta^3 + \zeta^5 + \zeta^6$. Allora $\eta + \eta' = -1$, la somma di tutte e sei le radici non banali. Moltiplicando, $\eta\eta' = 3 + (\zeta + \dots + \zeta^6) = 2$, quindi $\eta$ e $\eta'$ sono le radici di $x^2 + x + 2$, e
$$ \eta = \frac{-1 + \sqrt{-7}}{2} . $$
Quindi $\mathbb{Q}(\sqrt{-7}) \subseteq L^H$. Gauss chiamava somme come $\eta$ periodi.
:::

::: figure fig:ftgt-fixed-field {fig=a5-ftgt-fixed-field width=0.55}
Le radici settime dell'unità sulla circonferenza goniometrica. L'automorfismo $\sigma_2 \colon \zeta \mapsto \zeta^2$ sposta $\zeta \to \zeta^2 \to \zeta^4 \to \zeta$ (frecce). La somma $\eta$ di questa orbita è fissata da $\sigma_2$. È il punto $(-1 + i\sqrt 7)/2$, e la somma $\eta'$ delle altre tre radici è il suo complesso coniugato.
:::

$L^H$ è più grande di $\mathbb{Q}(\sqrt{-7})$? Il suo grado su $\mathbb{Q}$ non è ancora noto. Il teorema di Artin lo dà: $[L : L^H] = \lvert H\rvert = 3$, quindi $[L^H : \mathbb{Q}] = 2$, e $L^H = \mathbb{Q}(\sqrt{-7})$.

## Il teorema di Dedekind

La dimostrazione del teorema di Artin usa l'algebra lineare su $L$, e parte da un enunciato sulle applicazioni da un gruppo a un campo.

::: definition def:ftgt-character (Carattere)
Sia $G$ un gruppo e $L$ un campo. Un **carattere di un gruppo** $G$ in $L$ è un omomorfismo di gruppi $\chi \colon G \to L^\times$ nel gruppo moltiplicativo di $L$.
:::

::: lean def:ftgt-character
:::

Ogni omomorfismo di campi $\sigma \colon L \to M$ si restringe a un carattere $L^\times \to M^\times$, poiché $\sigma(ab) = \sigma(a)\sigma(b)$ e $\sigma(a) \neq 0$ per $a \neq 0$. I caratteri a valori in $L$ si possono sommare e moltiplicare per elementi di $L$, come funzioni $G \to L$. Una relazione tra caratteri è un'equazione $c_1\chi_1 + \dots + c_n\chi_n = 0$ con $c_i \in L$, il che significa $\sum c_i\chi_i(g) = 0$ per ogni $g \in G$. Il teorema seguente, l'**indipendenza dei caratteri**, afferma che l'unica relazione è quella banale.

::: theorem thm:ftgt-dedekind (Teorema di Dedekind sull'indipendenza dei caratteri)
Siano $\chi_1, \dots, \chi_n$ caratteri distinti di un gruppo $G$ in un campo $L$. Se $c_1, \dots, c_n \in L$ e
$$ c_1\chi_1(g) + \dots + c_n\chi_n(g) = 0 \quad \text{per ogni } g \in G , $$
allora $c_1 = \dots = c_n = 0$.
:::

::: proof
Supponiamo il contrario e scegliamo una relazione con il minor numero possibile di coefficienti non nulli. Eliminiamo i caratteri il cui coefficiente è 0 e rinumeriamo, in modo che $c_1, \dots, c_m$ siano tutti non nulli. Allora $m \geq 2$, poiché $c_1\chi_1(g) = 0$ impone $c_1 = 0$, dato che $\chi_1(g) \neq 0$.

Poiché $\chi_1 \neq \chi_m$, esiste $h \in G$ con $\chi_1(h) \neq \chi_m(h)$. Applichiamo la relazione a $hg$ e usiamo $\chi_i(hg) = \chi_i(h)\chi_i(g)$:
$$ \sum_{i=1}^m c_i\chi_i(h)\chi_i(g) = 0 \quad \text{per ogni } g . $$
Moltiplichiamo la relazione iniziale per $\chi_m(h)$ e sottraiamo:
$$ \sum_{i=1}^{m-1} c_i\bigl(\chi_i(h) - \chi_m(h)\bigr)\chi_i(g) = 0 \quad \text{per ogni } g . $$
Il termine con $i = m$ è sparito, e il coefficiente di $\chi_1$ è $c_1(\chi_1(h) - \chi_m(h)) \neq 0$. Questa è una relazione non banale con meno di $m$ coefficienti non nulli, una contraddizione.
:::

::: lean thm:ftgt-dedekind
:::

Per gli automorfismi il teorema dice questo. Se $\sigma_1, \dots, \sigma_n$ sono automorfismi distinti di $L$ e $\sum c_i\sigma_i(a) = 0$ per ogni $a \in L$, allora ogni $c_i$ è 0. Basta applicare il teorema con $G = L^\times$. Il caso $a = 0$ non aggiunge nulla.

::: example ex:ftgt-dedekind-matrix (Quattro automorfismi su una base)
Per $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$, scriviamo i valori dei quattro automorfismi $1, \sigma, \tau, \sigma\tau$ sulla base $1, \sqrt 2, \sqrt 3, \sqrt 6$. La matrice dei valori $\chi(w)$ ha righe
$$ (1, \sqrt 2, \sqrt 3, \sqrt 6), \quad (1, -\sqrt 2, \sqrt 3, -\sqrt 6), \quad (1, \sqrt 2, -\sqrt 3, -\sqrt 6), \quad (1, -\sqrt 2, -\sqrt 3, \sqrt 6) . $$
Raccogliamo i fattori $\sqrt 2$, $\sqrt 3$ e $\sqrt 6$ dalle ultime tre colonne. Ciò che resta è una matrice di segni le cui quattro righe sono ortogonali, ciascuna di lunghezza 2, e il suo determinante è 16. Quindi il determinante della matrice dei valori è $16\sqrt 2\sqrt 3\sqrt 6 = 96 \neq 0$. Una relazione $\sum c_i\sigma_i = 0$ con $c \neq 0$ renderebbe le righe linearmente dipendenti. Quindi qui il teorema di Dedekind dice semplicemente che una matrice è invertibile.
:::

## Il teorema di Artin

::: theorem thm:ftgt-artin (Teorema di Artin)
Sia $H$ un gruppo finito di automorfismi di un campo $L$, e $F = L^H$. Allora

1. $[L : F] = \lvert H\rvert$;
2. $\operatorname{Gal}(L/F) = H$.
:::

::: proof
Sia $H = \{\sigma_1, \dots, \sigma_n\}$ con $\sigma_1 = 1$.

Innanzitutto, $[L : F] \geq n$. Supponiamo che $L$ abbia una base $w_1, \dots, w_m$ su $F$ con $m < n$. Le $m$ equazioni lineari
$$ \sum_{i=1}^n \sigma_i(w_j)\,x_i = 0, \qquad j = 1, \dots, m , $$
nelle $n$ incognite $x_i$ hanno una soluzione $x \in L^n$ con $x \neq 0$. Ogni $a \in L$ è $a = \sum_j b_jw_j$ con $b_j \in F$, e $\sigma_i(b_j) = b_j$. Quindi
$$ \sum_i x_i\sigma_i(a) = \sum_j b_j \sum_i x_i\sigma_i(w_j) = 0 $$
per ogni $a \in L$. Questa è una relazione non banale tra i $\sigma_i$, che il @thm:ftgt-dedekind esclude.

Poi, $[L : F] \leq n$. Siano $w_1, \dots, w_{n+1} \in L$; mostriamo che sono linearmente dipendenti su $F$. Le $n$ equazioni
$$ \sum_{j=1}^{n+1} \sigma_i(w_j)\,x_j = 0, \qquad i = 1, \dots, n , $$
nelle $n + 1$ incognite hanno una soluzione $x \neq 0$ in $L^{n+1}$ (@fig:ftgt-artin). Ne scegliamo una con il minor numero possibile di componenti non nulle. Rinumeriamo in modo che $x_1 \neq 0$, e dividiamo per $x_1$, così che $x_1 = 1$.

Sia $\tau \in H$. Applicando $\tau$ all'equazione della riga $i$ si ottiene $\sum_j \tau\sigma_i(w_j)\tau(x_j) = 0$. Al variare di $i$ su $1, \dots, n$, i prodotti $\tau\sigma_i$ percorrono tutto $H$ una volta ciascuno. Quindi $\tau(x) = (\tau(x_1), \dots, \tau(x_{n+1}))$ è anch'essa una soluzione, e lo è anche $x - \tau(x)$. La prima componente di quest'ultima è $1 - \tau(1) = 0$, e le altre sono 0 dove $x$ è 0. Quindi ha meno componenti non nulle di $x$, e per la scelta di $x$ è la soluzione nulla. Quindi $\tau(x_j) = x_j$ per ogni $j$ e ogni $\tau \in H$, cioè $x_j \in F$.

Ora guardiamo la riga con $\sigma_1 = 1$: $\sum_j w_jx_j = 0$, con $x_j \in F$ e $x_1 = 1$. Quindi $w_1, \dots, w_{n+1}$ sono dipendenti su $F$. Perciò $[L : F] \le n$, e il punto 1 è dimostrato.

Per il punto 2, ogni elemento di $H$ fissa $F$, quindi $H \subseteq \operatorname{Gal}(L/F)$. Per la @prop:sepn-aut-equality, $\lvert\operatorname{Gal}(L/F)\rvert \le [L : F] = n = \lvert H\rvert$. Quindi i due gruppi sono uguali.
:::

::: lean thm:ftgt-artin
:::

::: figure fig:ftgt-artin {fig=a5-ftgt-artin width=0.8}
Il sistema lineare nella seconda metà della dimostrazione, per $n = 3$. La riga $i$ contiene i valori $\sigma_i(w_1), \dots, \sigma_i(w_4)$. Tre equazioni in quattro incognite hanno sempre una soluzione $x \neq 0$, e la soluzione più corta di questo tipo risulta avere le componenti nel campo fisso.
:::

Il teorema non richiede un campo base: qualsiasi gruppo finito di automorfismi di qualsiasi campo va bene. Il campo base esce dal gruppo come $L^H$. È il contrario di quanto fatto nel Capitolo 2, dove partivamo da $K$ e $f$ e trovavamo il gruppo.

::: example ex:ftgt-fixed-kappa (Il campo fisso di una trasposizione)
In $L = \mathbb{Q}(\theta, \omega)$ con $\theta = \sqrt[3]{2}$, il coniugio complesso $\kappa$ fissa $\theta$, quindi $\mathbb{Q}(\theta) \subseteq L^{\langle\kappa\rangle}$. Per il @thm:ftgt-artin, $[L : L^{\langle\kappa\rangle}] = 2$, quindi $[L^{\langle\kappa\rangle} : \mathbb{Q}] = 3 = [\mathbb{Q}(\theta) : \mathbb{Q}]$. Perciò $L^{\langle\kappa\rangle} = \mathbb{Q}(\theta)$. Lo stesso conteggio conclude l'@ex:ftgt-period: $L^{\langle\sigma_2\rangle} = \mathbb{Q}(\sqrt{-7})$.
:::

Lo schema dell'esempio è quello da seguire. Si trovano alcuni elementi fissati da $H$, si calcola il grado del campo che generano e lo si confronta con $[L : K]/\lvert H\rvert$. Se i gradi coincidono, il campo fisso è stato trovato.

::: check chk:ftgt-fixed
1. Trova il campo fisso di $\sigma\tau$ in $\mathbb{Q}(\sqrt 2, \sqrt 3)$ direttamente dalle coordinate, come nell'@ex:ftgt-fixed-sqrt.
2. Sia $H = \{1, \sigma_6\}$ in $\operatorname{Gal}(\mathbb{Q}(\zeta)/\mathbb{Q})$ con $\zeta = e^{2\pi i/7}$. Quale numero reale è $\zeta + \sigma_6(\zeta)$? Quanto vale $[L^H : \mathbb{Q}]$?
3. Siano $\chi_1, \chi_2 \colon \mathbb{Z} \to \mathbb{C}^\times$ definiti da $\chi_1(k) = 2^k$ e $\chi_2(k) = 3^k$. Dimostra direttamente che $c_12^k + c_23^k = 0$ per ogni $k$ implica $c_1 = c_2 = 0$.
:::
