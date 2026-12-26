---
title: Quando due gruppi sono uguali
source: content/A3-groups/01-symmetries/07-grp-isomorphic.md
source_hash: "5b08de2a"
translator: agent
reviewed_by: ""
---

Gli interi modulo 4 con l'addizione e gli elementi invertibili modulo 5 con la moltiplicazione sembrano diversi. Uno usa $+$, l'altro usa $\times$, e i loro elementi sono numeri diversi. Eppure le loro tabelle hanno lo stesso schema. Questa sezione rende preciso «lo stesso schema» e fornisce criteri per stabilire quando due gruppi non sono uguali.

## Rinominare una tabella

Elenca $\mathbb{Z}/4$ come $0, 1, 2, 3$ ed $U(5)$ come $1, 2, 4, 3$. Queste sono le potenze $2^0, 2^1, 2^2, 2^3$ modulo 5. Ora rinomina ogni $k$ in $\mathbb{Z}/4$ come $2^k \bmod 5$. La somma $1 + 2 = 3$ diventa il prodotto $2 \cdot 4 = 8 = 3$, e la somma $3 + 3 = 2$ diventa $3 \cdot 3 = 9 = 4$. La @fig:grp-same-tables verifica tutte le 16 caselle: dopo il cambio di nomi la prima tabella è la seconda.

::: figure fig:grp-same-tables {fig=a3-grp-same-tables width=0.75}
La tabella di $\mathbb{Z}/4$ con l'addizione e la tabella di $U(5)$ con la moltiplicazione, con gli elementi di $U(5)$ elencati come $1, 2, 4, 3$. Una casella ha il colore della posizione del suo elemento nell'elenco. Le due tabelle hanno gli stessi colori nelle stesse caselle.
:::

Il cambio di nomi funziona perché $2^{a+b} = 2^a 2^b$, e perché $2^4 = 16 = 1$ modulo 5 fa sì che gli esponenti contino modulo 4. Un cambio di nomi di questo tipo è l'idea della definizione seguente.

::: definition def:grp-isomorphism (Isomorfismo di gruppi)
Siano $G$ e $H$ gruppi. Un **isomorfismo** da $G$ a $H$ è una biiezione $\varphi \colon G \to H$ tale che
$$ \varphi(ab) = \varphi(a)\,\varphi(b) \quad \text{per ogni } a, b \in G . $$ {#eq:grp-hom-rule}
Se esiste un isomorfismo da $G$ a $H$, i gruppi sono isomorfi, e si scrive $G \cong H$.
:::

Il prodotto $ab$ a sinistra è calcolato in $G$, e il prodotto a destra in $H$. Se un gruppo è scritto con $+$, la regola si legge con $+$ da quella parte: per $\varphi(k) = 2^k$ sopra, si legge $\varphi(a + b) = \varphi(a)\varphi(b)$. In termini di tabelle, $\varphi$ manda l'elemento nella riga di $a$ e nella colonna di $b$ nell'elemento nella riga di $\varphi(a)$ e nella colonna di $\varphi(b)$. Quindi un isomorfismo è un cambio di nomi degli elementi che trasforma una [[cayley-table|tabella di Cayley]] nell'altra.

Due altri esempi. L'applicazione $\mathbb{Z}/2 \to \{1, -1\}$ con $0 \mapsto 1$ e $1 \mapsto -1$ è un isomorfismo sul gruppo $\{1, -1\}$ con la moltiplicazione: $1 + 1 = 0$ va in $(-1)(-1) = 1$. La funzione esponenziale $x \mapsto e^x$ è una biiezione da $\mathbb{R}$ sui reali positivi, e $e^{a+b} = e^a e^b$. Quindi i numeri reali con l'addizione e i reali positivi con la moltiplicazione sono isomorfi, e il logaritmo è l'isomorfismo inverso. Le tavole logaritmiche hanno trasformato i prodotti in somme grazie a questo isomorfismo per tre secoli.

## Ciò che un isomorfismo conserva

::: proposition prop:grp-isomorphism-basics (Identità, inversi e potenze)
Sia $\varphi \colon G \to H$ un isomorfismo. Allora $\varphi(e_G) = e_H$, $\varphi(g^{-1}) = \varphi(g)^{-1}$ e $\varphi(g^n) = \varphi(g)^n$ per ogni $g$ in $G$ e ogni intero $n$. L'applicazione inversa $\varphi^{-1} \colon H \to G$ è un isomorfismo.
:::

::: proof
Da $e_G e_G = e_G$ si ricava $\varphi(e_G)\varphi(e_G) = \varphi(e_G)$, e la cancellazione (@prop:grp-cancellation) dà $\varphi(e_G) = e_H$. Inoltre, $\varphi(g)\varphi(g^{-1}) = \varphi(g g^{-1}) = e_H$, quindi $\varphi(g^{-1})$ è l'inverso di $\varphi(g)$. Per $n \geq 0$ la regola sulle potenze segue per induzione dall'@eq:grp-hom-rule, e per $n < 0$ si applica a $g^{-1}$.

L'inversa $\varphi^{-1}$ è una biiezione (@thm:bijective-iff-inverse). Prendiamo $x$ e $y$ in $H$, e poniamo $a = \varphi^{-1}(x)$ e $b = \varphi^{-1}(y)$. Allora $\varphi(ab) = xy$, quindi $\varphi^{-1}(xy) = ab = \varphi^{-1}(x)\varphi^{-1}(y)$.
:::

L'isomorfismo si comporta come l'uguaglianza. Ogni gruppo è isomorfo a sé stesso tramite l'applicazione identità. Se $G \cong H$ allora $H \cong G$ per la proposizione. Se $\varphi \colon G \to H$ e $\psi \colon H \to K$ sono isomorfismi, allora $\psi \circ \varphi$ è una biiezione (@cor:fun-comp-bijective) e $\psi(\varphi(ab)) = \psi(\varphi(a))\,\psi(\varphi(b))$. Quindi $\cong$ ha le tre proprietà di una [[equivalence-relation|relazione di equivalenza]] su qualsiasi insieme di gruppi.

::: proposition prop:grp-isomorphism-invariants (Invarianti per l'isomorfismo)
Sia $G \cong H$. Allora:

1. $|G| = |H|$;
2. $G$ è abeliano esattamente quando $H$ è abeliano;
3. per ogni $n \geq 1$, $G$ e $H$ hanno lo stesso numero di elementi di ordine $n$.
:::

::: proof
Un isomorfismo $\varphi$ è una biiezione, il che dà la prima affermazione. Se $G$ è abeliano, prendiamo $x = \varphi(a)$ e $y = \varphi(b)$ in $H$. Allora $xy = \varphi(ab) = \varphi(ba) = yx$. Lo stesso ragionamento con $\varphi^{-1}$ dà il viceversa. Per la terza affermazione, $g^k = e_G$ esattamente quando $\varphi(g)^k = \varphi(g^k) = e_H$, poiché $\varphi$ è iniettiva e manda $e_G$ in $e_H$. Quindi $g$ e $\varphi(g)$ hanno lo stesso ordine, e $\varphi$ manda gli elementi di ordine $n$ in $G$ sugli elementi di ordine $n$ in $H$.
:::

Gli invarianti rispondono alla domanda «questi gruppi sono diversi?». I gruppi $\mathbb{Z}/6$ e $S_3$ hanno entrambi sei elementi, ma $\mathbb{Z}/6$ è abeliano e $S_3$ no, quindi non sono isomorfi. I gruppi $\mathbb{Z}/4$ e $U(8)$ sono entrambi abeliani di ordine 4. Ma $1$ ha ordine 4 in $\mathbb{Z}/4$, e ogni elemento di $U(8)$ diverso da $1$ ha ordine 2. Quindi $U(8) \not\cong \mathbb{Z}/4$, e il gruppo di Klein a quattro elementi è un secondo gruppo di ordine 4.

::: pitfall pit:grp-invariants-not-enough
Questi tre invarianti possono coincidere per gruppi non isomorfi. Gli esempi più piccoli hanno ordine 16. Quindi gli invarianti dimostrano che due gruppi sono diversi, ma non dimostrano che due gruppi sono uguali. Per quello serve un isomorfismo.
:::

## Trovare un isomorfismo

Per dimostrare $G \cong H$, scrivi una biiezione e verifica l'@eq:grp-hom-rule. Per gruppi dati mediante generatori, la verifica è breve. L'esempio seguente lo mostra per il triangolo.

::: example ex:grp-d3-s3 (Il gruppo del triangolo è $S_3$)
Manda ogni simmetria del triangolo nella permutazione delle posizioni 1, 2, 3 che essa induce. La rotazione $r$ va in $(1\ 2\ 3)$, e la riflessione $s$ rispetto all'asse per la posizione 1 va in $(2\ 3)$. Una simmetria è determinata da ciò che fa a tre vertici non allineati (@lem:grp-three-points). Quindi simmetrie diverse danno permutazioni diverse, e l'applicazione è iniettiva. Entrambi i gruppi hanno sei elementi, quindi è una biiezione. La regola del prodotto vale perché componendo i movimenti si compone il loro effetto sulle posizioni. Quindi $D_3 \cong S_3$. Per $n \geq 4$ la stessa applicazione è iniettiva ma non suriettiva, poiché $2n < n!$.
:::

 Allo stesso modo, la @sec:grp-permutations ha dato una copia di $S_n$ dentro $GL_n$: l'applicazione $\sigma \mapsto M_\sigma$ soddisfa $M_\sigma M_\tau = M_{\sigma\tau}$, ed è un isomorfismo da $S_n$ sul gruppo delle matrici di permutazione.

Quanti gruppi di ordine 4 esistono a meno di isomorfismo? L'@exr:grp-cayley-1854 mostra che ce ne sono due, $\mathbb{Z}/4$ e il gruppo di Klein a quattro elementi, e che ce ne sono due di ordine 6, $\mathbb{Z}/6$ e $S_3$. Arthur Cayley trovò entrambi i conteggi nel 1854. Il Capitolo 12 estende l'elenco a tutti gli ordini fino a 15.

::: check chk:grp-isomorphic
1. Scrivi un isomorfismo da $\mathbb{Z}/2$ al gruppo delle due simmetrie $e$ e $s$ di un triangolo isoscele non equilatero.
2. $\mathbb{Z}/6$ e $U(7)$ sono isomorfi? Trova l'ordine di $3$ in $U(7)$.
3. $\mathbb{Z}/8$ è isomorfo a $D_4$? $D_4$ è isomorfo a $U(15)$?
:::
