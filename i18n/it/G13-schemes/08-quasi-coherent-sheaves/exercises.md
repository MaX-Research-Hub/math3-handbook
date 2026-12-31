---
title: Esercizi
source: content/G13-schemes/08-quasi-coherent-sheaves/exercises.md
source_hash: "009ce39b"
translator: agent
reviewed_by: ""
---

::: exercise exr:qcoh-z60 {level=1}
Trova il rango del fascio di $\mathbb{Z}/60$ in tutti i punti di $\operatorname{Spec}\mathbb{Z}$. Poi trova tutti i gruppi abeliani con $60$ elementi il cui fascio ha rango $2$ in $(2)$. Un gruppo abeliano finito è determinato dal suo numero di elementi e dai ranghi del suo fascio?
:::

::: exercise exr:qcoh-cubics {level=1}
Dai una base delle sezioni di $\mathcal{O}(3)$ su $\mathbb{P}^2_{\mathbb{Z}}$. Per un campo $k$ trova la dimensione dello spazio delle sezioni di $\mathcal{O}(3)$ su $\mathbb{P}^2_k$ che si annullano in $(1 : 0 : 0)$.
:::

::: exercise exr:qcoh-cross-support {level=1}
Sia $A = k[x, y]$, $M = A/(xy)$ e $N = A/(x) \oplus A/(y)$. Trova i supporti e gli annullatori di $\widetilde{M}$ e $\widetilde{N}$, e i ranghi in tutti i punti. I due fasci sono isomorfi?
:::

::: exercise exr:qcoh-pullback-z12 {level=1}
Sia $\mathcal{F}$ il fascio di $\mathbb{Z}/12$ su $\operatorname{Spec}\mathbb{Z}$. Trova i suoi pullback a $\operatorname{Spec}\mathbb{F}_2$, $\operatorname{Spec}\mathbb{Z}/4$, $\operatorname{Spec}\mathbb{Z}[1/2]$ e $\operatorname{Spec}\mathbb{Q}$.
:::

::: exercise exr:qcoh-zero-fibres {level=2}
1. Sia $M$ un $A$-modulo di tipo finito. Dimostra che $\widetilde{M} = 0$ esattamente quando tutte le fibre di $\widetilde{M}$ sono $0$.
2. Dimostra che tutte le fibre del fascio del $\mathbb{Z}$-modulo $\mathbb{Q}/\mathbb{Z}$ sono $0$.
:::

::: exercise exr:qcoh-twists {level=2}
Sia $A \ne 0$ un anello, e siano $\mathcal{O}(d)$ e $\mathcal{O}(e)$ fasci su $\mathbb{P}^n_A$ con $n \ge 1$.

1. Dimostra che $\mathcal{H}om(\mathcal{O}(d), \mathcal{O}(e)) \cong \mathcal{O}(e - d)$.
2. Dimostra che $\mathcal{O}(d) \cong \mathcal{O}(e)$ solo per $d = e$.
3. Per quali $d$ ed $e$ l'applicazione $\Gamma(\mathcal{O}(d)) \otimes_A \Gamma(\mathcal{O}(e)) \to \Gamma(\mathcal{O}(d + e))$ è suriettiva?
:::

::: exercise exr:qcoh-square-map {level=2}
Sia $k$ un campo e $f : \mathbb{A}^1_k \to \mathbb{A}^1_k$ il morfismo $x \mapsto x^2$. Sia $t$ la coordinata del codominio.

1. Dimostra che $f_\ast\mathcal{O}$ è libero di rango $2$. Trova la matrice della moltiplicazione per $x$ su di esso.
2. Trova le immagini dirette dei fasci a grattacielo nei punti $x = 0$ e $x = 1$.
3. Sia $\mathcal{F}$ localmente libero di rango $r$ sul dominio. Dimostra che $f_\ast\mathcal{F}$ è localmente libero di rango $2r$.
:::

::: exercise exr:qcoh-extension-by-zero {level=2}
Sia $X = \mathbb{A}^1_k$ e sia $U$ un aperto di $X$ con $U \ne \varnothing$ e $U \ne X$. Per $V$ aperto poni $\mathcal{J}(V) = \mathcal{O}_X(V)$ se $V \subseteq U$, e $\mathcal{J}(V) = 0$ altrimenti.

1. Dimostra che $\mathcal{J}$ è un fascio di ideali, e trova le sue spighe.
2. Dimostra che $\mathcal{J}$ non è quasicoerente.
3. Dimostra che $\mathcal{J} \subseteq \mathcal{I}_Z$ per ogni sottoschema chiuso $Z$ con i punti $X \setminus U$.
:::

::: exercise exr:qcoh-onto-iso {level=2}
1. Sia $\varphi : \mathcal{E} \to \mathcal{F}$ un morfismo suriettivo tra fasci localmente liberi dello stesso rango finito $r$ su uno schema. Dimostra che $\varphi$ è un isomorfismo.
2. Dimostra che questo è falso con «iniettivo» al posto di «suriettivo», e anche per fasci liberi di rango infinito.
:::

::: exercise exr:qcoh-lean {level=2 lean=true}
Enuncia e dimostra in Lean che il fascio della somma diretta $M \oplus N$ di due $R$-moduli è la somma diretta dei due fasci.
:::

::: lean exr:qcoh-lean
:::

::: exercise exr:qcoh-random-strata {level=2 compute=true}
Prendi una matrice con $n$ righe e $m$ colonne i cui elementi sono $a + bx + cy$ con $a, b, c \in \mathbb{F}_p$.

1. Considera tutte le $p^{3mn}$ matrici di questo tipo. Dimostra che il numero medio di punti di $\mathbb{F}_p^2$ nei quali il conucleo ha rango $r$ è $p^2 N_{n - r}/p^{mn}$. Qui $N_s$ è il numero delle matrici di rango $s$ su $\mathbb{F}_p$ con $n$ righe e $m$ colonne.
2. Calcola le medie per $n = m = 2$ e $p = 3, 5, 7$.
3. Scrivi un programma che prenda $2000$ matrici casuali di questo tipo, trovi gli strati con l'@alg:qcoh-rank, e confronti le medie.
:::

::: exercise exr:qcoh-hom {level=3}
Siano $\mathcal{F}$ e $\mathcal{G}$ fasci quasicoerenti su uno schema $X$.

1. Sia $\mathcal{F}$ di presentazione finita. Dimostra che $\mathcal{H}om(\mathcal{F}, \mathcal{G})$ è quasicoerente.
2. Sia $X$ localmente noetheriano, e siano $\mathcal{F}$ e $\mathcal{G}$ coerenti. Dimostra che $\mathcal{H}om(\mathcal{F}, \mathcal{G})$ è coerente.
3. Sia $X = \operatorname{Spec}\mathbb{Z}$ e $\mathcal{F} = \mathcal{O}_X^{(\mathbb{N})}$. Dimostra che $\mathcal{H}om(\mathcal{F}, \mathcal{O}_X)$ non è quasicoerente.
:::

::: exercise exr:qcoh-projection-formula {level=3}
Sia $f : X \to Y$ un morfismo di spazi anellati, $\mathcal{F}$ un $\mathcal{O}_X$-modulo, e $\mathcal{E}$ un fascio localmente libero di rango finito su $Y$.

1. Costruisci un morfismo $f_\ast\mathcal{F} \otimes \mathcal{E} \to f_\ast(\mathcal{F} \otimes f^\ast\mathcal{E})$, e dimostra che è un isomorfismo.
2. Sia $f : \mathbb{P}^n_A \to \operatorname{Spec} A$. Trova $\Gamma(\mathbb{P}^n_A, f^\ast\widetilde{P})$ per un $A$-modulo libero di tipo finito $P$.
3. Sia $f$ l'inclusione nel piano del piano privato dell'origine. Dimostra che la parte 1 fallisce per $\mathcal{F} = \mathcal{O}$ e il fascio a grattacielo $\mathcal{E} = \kappa(0)$ dell'origine.
:::

::: exercise exr:qcoh-infinite-union {level=3}
Sia $X$ l'unione disgiunta degli schemi $X_n = \operatorname{Spec}\mathbb{Z}$ per $n \in \mathbb{N}$, e $f : X \to \operatorname{Spec}\mathbb{Z}$ il morfismo che è l'identità su ogni $X_n$.

1. Dimostra che $f_\ast\mathcal{O}_X$ non è quasicoerente.
2. Quale ipotesi del @thm:qcoh-direct-image fallisce, e quale vale?
3. Sia $\mathcal{F}$ il fascio su $X$ associato a $\mathbb{Z}/2$ su ogni $X_n$. $f_\ast\mathcal{F}$ è quasicoerente?
:::

::: exercise exr:qcoh-large-degrees {level=3}
Sia $A$ un anello, $S = A[x_0, \dots, x_n]$, e $M$ un $S$-modulo graduato. Per $e \in \mathbb{Z}$ poni $M_{\ge e} = \bigoplus_{d \ge e} M_d$.

1. Dimostra che $M_{\ge e}$ è un sottomodulo, e che dà su $\mathbb{P}^n_A$ lo stesso fascio di $M$.
2. Sia $M$ di tipo finito. Dimostra che $\widetilde{M} = 0$ esattamente quando $M_d = 0$ per tutti i $d$ sufficientemente grandi.
3. Trova due ideali omogenei diversi di $k[x_0, x_1]$ che danno lo stesso sottoschema chiuso con un punto. Dimostra anche che la parte 2 fallisce senza l'ipotesi «di tipo finito».
:::

::: exercise exr:qcoh-many-extensions {level=3}
Sia $X = \mathbb{A}^2_k$ e $U$ il piano senza l'origine.

1. Dimostra che il fascio $\mathcal{O}_U$ ha infinite estensioni a fasci coerenti su $X$, a due a due non isomorfe.
2. Sia $\mathcal{E}$ localmente libero di rango finito su $X$, con l'inclusione $j : U \to X$. Dimostra che $\mathcal{E} \cong j_\ast(\mathcal{E}|_U)$. Deduci che un fascio su $U$ ha al più una estensione a un fascio localmente libero di rango finito.
:::

::: exercise exr:qcoh-curve-splitting {level=3}
Sia $X$ uno schema noetheriano, normale e integro di dimensione $1$, e $\mathcal{F}$ un fascio coerente su $X$.

1. Dimostra che gli elementi di torsione dei moduli $\Gamma(U, \mathcal{F})$, per $U$ affine, formano un sottomodulo coerente $\mathcal{T}$, e che $\mathcal{F}/\mathcal{T}$ è localmente libero.
2. Dimostra che $\mathcal{T}$ è una somma diretta finita di fasci $i_{z\ast}T_z$ nei punti chiusi $z$. Qui $T_z = \mathcal{T}_z$, e $i_z : \{z\} \to X$ è l'inclusione.
3. Dimostra che $\mathcal{F} \cong \mathcal{T} \oplus \mathcal{F}/\mathcal{T}$.
4. Dimostra che l'ultima affermazione della parte 1 fallisce per la cuspide $\operatorname{Spec} k[t^2, t^3]$.
:::

::: exercise exr:qcoh-line-bundles-sum {level=4 source=hazewinkelmartin1982}
Sia $k$ un campo e $\mathcal{E}$ un fascio localmente libero di rango $r$ su $\mathbb{P}^1_k$. Dimostra che $\mathcal{E} \cong \mathcal{O}(m_1) \oplus \dots \oplus \mathcal{O}(m_r)$, e che gli $m_i$ sono unici a meno del loro ordine. Sia $t = x_1/x_0$, $s = 1/t$, $M_0 = \Gamma(U_0, \mathcal{E})$ e $M_1 = \Gamma(U_1, \mathcal{E})$. Tutti e due sono sottomoduli di $L = \Gamma(U_0 \cap U_1, \mathcal{E})$.

1. Dimostra che $M_0$ è libero su $k[t]$ e $M_1$ è libero su $k[s]$, tutti e due di rango $r$.
2. Per $e \in M_0$, $e \ne 0$, dimostra che esiste un intero minimo $\delta(e)$ tale che $s^{\delta(e)}e \in M_1$.
3. Dimostra che esiste una base $e_1, \dots, e_r$ di $M_0$ per cui la somma dei $d_i = \delta(e_i)$ è la più piccola possibile. Usa il determinante della matrice che esprime gli $e_i$ in una base di $M_1$.
4. Dimostra che per una base di questo tipo gli elementi $s^{d_i}e_i$ sono linearmente indipendenti in $M_1/sM_1$. Deduci che sono una base di $M_1$.
5. Completa la dimostrazione. Per l'unicità usa le dimensioni di $\Gamma(\mathbb{P}^1_k, \mathcal{E}(j))$ per ogni $j$.
:::

## Approfondimento

1. «Un modulo è una famiglia di spazi vettoriali su uno spazio.» Che cosa c'è di giusto in questa frase, e che cosa dimentica la famiglia delle fibre? Usa $\mathbb{Z}/4$ e $k[\varepsilon]/(\varepsilon)$.
2. Su uno schema affine le sezioni globali conoscono il fascio. Su $\mathbb{P}^n$ non è così. Spiega a un amico come i fasci twistanti riparano questa situazione.
3. Quali dimostrazioni di questo capitolo usano che un numero finito di aperti è sufficiente? Che cosa non funziona con infiniti?

Progetto: prendi la matrice dell'@ex:qcoh-strata su $\mathbb{F}_p$ per tutti i primi $p < 50$. Conta i punti in ogni strato, indovina formule che dipendono da $p$ modulo $3$, e dimostrale. Poi scegli una tua matrice di forme lineari, e confronta il risultato con la curva $\det\Phi = 0$.
