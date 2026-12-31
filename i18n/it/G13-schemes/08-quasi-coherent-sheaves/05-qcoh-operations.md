---
title: Che cosa resta quasicoerente
source: content/G13-schemes/08-quasi-coherent-sheaves/05-qcoh-operations.md
source_hash: "c07282bf"
translator: agent
reviewed_by: ""
---

## Operazioni su uno schema

::: proposition prop:qcoh-operations (Operazioni con fasci quasicoerenti) {lean="none: the proof is long and is left to a later pass"}
Sia $X$ uno schema.

1. Il nucleo, l'immagine e il conucleo di un morfismo di fasci quasicoerenti sono quasicoerenti. Lo sono anche le somme dirette e il prodotto tensoriale di due fasci quasicoerenti.
2. La somma di due sottomoduli quasicoerenti di un fascio quasicoerente $\mathcal{F}$, e la loro intersezione, sono sottomoduli quasicoerenti.
3. Se $f : X \to Y$ è un morfismo di schemi e $\mathcal{G}$ è quasicoerente su $Y$, allora $f^\ast\mathcal{G}$ è quasicoerente.
:::

::: proof
Per la parte 3, $f^\ast$ conserva conuclei, somme dirette e fascio strutturale (@prop:qcoh-pullback-rules). Trasforma quindi l'@eq:qcoh-presentation in una successione dello stesso tipo su $f^{-1}(U)$. Per la parte 1 possiamo restringerci a un aperto affine $U = \operatorname{Spec} A$. Lì i fasci sono associati a moduli su $A$, e un morfismo proviene da un'applicazione lineare $u : M \to N$ (@prop:qcoh-tilde-functor). Per la @prop:qcoh-tilde-rules il nucleo è il fascio di $\ker u$, e lo stesso vale per le altre costruzioni. Per la parte 2, $\mathcal{F}' + \mathcal{F}''$ è l'immagine di $\mathcal{F}' \oplus \mathcal{F}'' \to \mathcal{F}$, e $\mathcal{F}' \cap \mathcal{F}''$ è il nucleo di $\mathcal{F}' \to \mathcal{F}/\mathcal{F}''$.
:::

Il fascio $\mathcal{H}om(\mathcal{F}, \mathcal{G})$ richiede una condizione su $\mathcal{F}$ (@exr:qcoh-hom).

## Immagini dirette

Per l'immagine diretta dobbiamo calcolare sezioni su aperti che non sono affini.

::: theorem thm:qcoh-direct-image (Immagini dirette) {lean="none: the proof is long and is left to a later pass"}
Sia $f : X \to Y$ un morfismo quasicompatto e quasiseparato, e $\mathcal{F}$ un fascio quasicoerente su $X$. Allora $f_\ast\mathcal{F}$ è quasicoerente. Per un aperto affine $V$ di $Y$ il fascio $(f_\ast\mathcal{F})|_V$ è associato all'$\mathcal{O}_Y(V)$-modulo $\Gamma(f^{-1}(V), \mathcal{F})$.
:::

::: proof
Per la parte 3 del @thm:qcoh-affine dobbiamo mostrare che per ogni aperto affine $V = \operatorname{Spec} A$ e $a \in A$ l'applicazione
$$ \Gamma(f^{-1}(V), \mathcal{F})_a \to \Gamma(f^{-1}(V_a), \mathcal{F}) $$ {#eq:qcoh-direct-image}
è biiettiva. Sostituisci $Y$ con $V$ e $X$ con $f^{-1}(V)$. Allora $X$ è uno schema quasicompatto e quasiseparato (@def:mph-quasi-compact), e $f^{-1}(V_a) = X_b$ con $b = f^\flat(a)$.

Ricopri $X$ con un numero finito di aperti affini $U_i$. Ogni $U_i \cap U_j$ è un aperto quasicompatto, quindi è un'unione finita di aperti affini $U_{ijl}$. Una sezione di $\mathcal{F}$ su $X$ è una famiglia di sezioni sugli $U_i$ che coincidono su tutti gli $U_{ijl}$. Quindi la successione
$$ 0 \to \Gamma(X, \mathcal{F}) \to \prod_i \Gamma(U_i, \mathcal{F}) \to \prod_{i, j, l} \Gamma(U_{ijl}, \mathcal{F}) $$ {#eq:qcoh-cover-sequence}
è esatta, dove l'ultima applicazione prende le differenze. La localizzazione in $a$ lascia esatta la successione, e commuta con questi prodotti perché sono finiti. Gli insiemi $X_b$, $X_b \cap U_i = (U_i)_b$ e $X_b \cap U_{ijl} = (U_{ijl})_b$ danno una seconda successione esatta dello stesso tipo. Le applicazioni canoniche vanno dalla prima alla seconda successione. Su $U_i$ e su $U_{ijl}$ sono biiettive per il @thm:qcoh-affine, perché questi insiemi sono affini. Quindi l'applicazione sui nuclei, $\Gamma(X, \mathcal{F})_a \to \Gamma(X_b, \mathcal{F})$, è biiettiva.
:::

La quasicompattezza dà il primo prodotto finito, e la quasiseparatezza dà il secondo. Un prodotto infinito non commuta con la localizzazione, e l'@exr:qcoh-infinite-union ne fornisce un controesempio. Per $\mathcal{F} = \mathcal{O}_X$ il teorema contiene il @lem:schm-qcqs.

::: example ex:qcoh-gaussian (Un'immagine diretta di rango 2)
Sia $f : \operatorname{Spec}\mathbb{Z}[i] \to \operatorname{Spec}\mathbb{Z}$. Per la parte 3 della @prop:qcoh-tilde-rules l'immagine diretta $f_\ast\mathcal{O}$ è il fascio di $\mathbb{Z}[i] = \mathbb{Z} \oplus \mathbb{Z}i$. È libero di rango $2$, benché $\mathcal{O}$ abbia rango $1$. Le due dimensioni in un primo $p$ appartengono ai punti sopra $p$: l'anello $\mathbb{Z}[i] \otimes \mathbb{F}_p$ è $\mathbb{F}_5 \times \mathbb{F}_5$ per $p = 5$, il campo $\mathbb{F}_9$ per $p = 3$, e $\mathbb{F}_2[\varepsilon]$ per $p = 2$. La @fig:qcoh-direct-image mostra la stessa cosa per un rivestimento doppio di una retta.

Ora sia $x$ il punto di $\operatorname{Spec}\mathbb{Z}[i]$ con ideale $(2 + i)$. L'immagine diretta del fascio a grattacielo $\kappa(x)$ è il fascio a grattacielo $\mathbb{F}_5$ in $(5)$.
:::

::: figure fig:qcoh-direct-image {fig=g13-qcoh-direct-image width=0.95}
Un fascio di rango $1$ su un rivestimento doppio $X$ di una retta, e la sua immagine diretta. I segmenti corti sono le fibre del fascio in due punti $x_1$ e $x_2$ sopra $y$. La fibra dell'immagine diretta in $y$ è la loro somma diretta, un piano. Nel punto di ramificazione, sopra $b$, c'è un solo punto di $X$, e la fibra è comunque un piano.
:::

## Fasci coerenti

::: definition def:qcoh-finite-type (Fascio di tipo finito) {lean="none: the definition is left to a later pass, with the results that use it"}
Un $\mathcal{O}_X$-modulo $\mathcal{F}$ è *di tipo finito* se ogni punto ha un intorno aperto $U$ con un morfismo suriettivo $\mathcal{O}_U^n \to \mathcal{F}|_U$ per un $n$ finito. È *di presentazione finita* se ogni punto ha un $U$ con una successione esatta $\mathcal{O}_U^m \to \mathcal{O}_U^n \to \mathcal{F}|_U \to 0$ con $m$ e $n$ finiti.
:::

::: proposition prop:qcoh-finite-type (Tipo finito sugli insiemi affini) {lean="none: the statement uses sheaves of finite type, which this library has not stated yet"}
Un fascio quasicoerente $\mathcal{F}$ su uno schema $X$ è di tipo finito esattamente quando l'$\mathcal{O}_X(U)$-modulo $\Gamma(U, \mathcal{F})$ è finitamente generato per ogni aperto affine $U$.
:::

::: proof
Se i moduli sono finitamente generati, allora $\mathcal{F}$ è di tipo finito per la @prop:qcoh-tilde-rules. Per il viceversa usiamo il @lem:mph-communication con la condizione «$\Gamma(U, \mathcal{F})$ è finitamente generato». *Verso il basso*: se $M$ è finitamente generato su $A$, allora $M_f$ è finitamente generato su $A_f$. *Verso l'alto*: siano $f_1, \dots, f_n$ generatori dell'ideale unità di $A$, e siano gli $M_{f_i}$ finitamente generati. I numeratori di un numero finito di generatori di tutti gli $M_{f_i}$ generano un sottomodulo $N$ di $M$ con $(M/N)_{f_i} = 0$ per ogni $i$. Per il @thm:aff-exact il modulo $M/N$ si immerge nel prodotto di questi moduli, quindi $M = N$.

Ora sia $\mathcal{F}$ di tipo finito. Ogni punto ha un intorno affine $U$ con un morfismo suriettivo $\mathcal{O}_U^n \to \mathcal{F}|_U$. Per il @cor:qcoh-sections-exact esso è suriettivo sulle sezioni su $U$. Quindi gli insiemi $U$ soddisfano la condizione, e ricoprono $X$.
:::

::: definition def:qcoh-coherent (Fascio coerente) {lean="none: the definition is left to a later pass, with the results that use it"}
Sia $X$ uno schema localmente noetheriano. Un **fascio coerente** su $X$ è un fascio quasicoerente di tipo finito.
:::

Quindi su uno schema localmente noetheriano i fasci coerenti sono dati su aperti affini da moduli finitamente generati. Su un anello noetheriano i sottomoduli di un modulo finitamente generato sono finitamente generati. Quindi i sottomoduli quasicoerenti, i quozienti, i nuclei, i conuclei e le somme dirette finite di fasci coerenti sono coerenti. Lo sono anche i prodotti tensoriali, e i fasci coerenti sono di presentazione finita. Il pullback di un fascio coerente su uno schema localmente noetheriano è coerente, perché i generatori vanno in generatori.

::: pitfall pit:qcoh-coherent
Usiamo il termine coerente solo su schemi localmente noetheriani. Su altri spazi anellati un fascio si dice coerente quando è di tipo finito e ogni morfismo $\mathcal{O}_U^n \to \mathcal{F}|_U$, su ogni aperto $U$, ha nucleo di tipo finito. Su uno schema non localmente noetheriano le due condizioni differiscono, e $\mathcal{O}_X$ stesso potrebbe non soddisfare la seconda.

L'immagine diretta di un fascio coerente non è necessariamente coerente. Per $\mathbb{A}^1_k \to \operatorname{Spec} k$ l'immagine diretta di $\mathcal{O}$ è lo spazio vettoriale $k[t]$. Per un morfismo finito è coerente, per la definizione di finito. È coerente per ogni morfismo proprio di schemi localmente noetheriani [@grothendieck1961, Theorem 3.2.1]. Non dimostriamo questo fatto.
:::

## Sezioni con poli

Il @lem:qcoh-affine-extension ha una versione per schemi non affini. Su $\mathbb{P}^n$ non ci sono abbastanza funzioni, quindi prendiamo una sezione di un fascio localmente libero al posto della funzione $f$.

Sia $\mathcal{L}$ localmente libero di rango $1$ su uno schema $X$, e $f \in \Gamma(X, \mathcal{L})$. Sia $X_f$ l'insieme dei punti $x$ nei quali il germe $f_x$ genera $\mathcal{L}_x$. Se $\mathcal{L}|_U = \mathcal{O}_U e$ e $f = f_0 e$, allora $X_f \cap U = U_{f_0}$. Quindi $X_f$ è aperto. Scrivi $\mathcal{L}^n$ per il prodotto tensoriale di $n$ copie di $\mathcal{L}$, e $f^n \in \Gamma(X, \mathcal{L}^n)$ per il prodotto di $n$ fattori $f$.

::: lemma lem:qcoh-extend (Estensione di sezioni) {lean="none: the proof is long and is left to a later pass"}
Sia $X$ uno schema, $\mathcal{L}$ localmente libero di rango $1$ su $X$, $f \in \Gamma(X, \mathcal{L})$, e $\mathcal{F}$ quasicoerente su $X$.

1. Sia $X$ quasicompatto, e sia $s \in \Gamma(X, \mathcal{F})$ con $s|_{X_f} = 0$. Allora $s \otimes f^n = 0$ in $\Gamma(X, \mathcal{F} \otimes \mathcal{L}^n)$ per un opportuno $n$.
2. Sia $X$ quasicompatto e quasiseparato, e sia $t \in \Gamma(X_f, \mathcal{F})$. Allora per un opportuno $n$ la sezione $t \otimes f^n$ è la restrizione di una sezione di $\mathcal{F} \otimes \mathcal{L}^n$ su $X$.
:::

::: proof
Ricopri $X$ con un numero finito di aperti affini $U_i$ tali che $\mathcal{L}|_{U_i}$ abbia una base $e_i$. Scrivi $f = f_i e_i$ su $U_i$. Allora $X_f \cap U_i = (U_i)_{f_i}$, e ogni sezione di $\mathcal{F} \otimes \mathcal{L}^n$ su $U_i$ è $m \otimes e_i^n$ per un $m \in \Gamma(U_i, \mathcal{F})$.

1. Per il @lem:qcoh-affine-extension esiste un $n$ tale che $f_i^n s|_{U_i} = 0$ per ogni $i$. Quindi $s \otimes f^n = f_i^n s \otimes e_i^n = 0$ su ogni $U_i$.
2. Per lo stesso lemma esistono un $n$ e $m_i \in \Gamma(U_i, \mathcal{F})$ con $m_i = f_i^n t$ su $X_f \cap U_i$. La sezione $s_i = m_i \otimes e_i^n$ è uguale a $t \otimes f^n$ su $X_f \cap U_i$. Quindi $s_i - s_j$ è una sezione di $\mathcal{F} \otimes \mathcal{L}^n$ su $U_i \cap U_j$ che è $0$ su $X_f \cap U_i \cap U_j$. L'aperto $U_i \cap U_j$ è quasicompatto. Per la parte 1 per questo schema, $(s_i - s_j) \otimes f^r = 0$ per un opportuno $r$, e prendiamo un unico $r$ per tutte le coppie. Quindi gli $s_i \otimes f^r$ si incollano in una sezione di $\mathcal{F} \otimes \mathcal{L}^{n + r}$ che estende $t \otimes f^{n + r}$.
:::

## Fasci coerenti su uno schema più grande

Su uno schema affine ogni modulo è l'unione dei suoi sottomoduli finitamente generati. Per gli schemi assumiamo la condizione noetheriana.

::: proposition prop:qcoh-extend-coherent (Estensione di fasci coerenti) {lean="none: the statement uses coherent sheaves, which this library has not stated yet"}
Sia $X$ uno schema noetheriano e $U$ un sottoschema aperto.

1. Sia $\mathcal{G}$ quasicoerente su $X$ e $\mathcal{E} \subseteq \mathcal{G}|_U$ un sottomodulo coerente. Esiste un sottomodulo coerente $\mathcal{F} \subseteq \mathcal{G}$ con $\mathcal{F}|_U = \mathcal{E}$.
2. Ogni fascio quasicoerente su $X$ è l'unione dei suoi sottomoduli coerenti.
3. Per ogni fascio coerente $\mathcal{E}$ su $U$ esiste un fascio coerente $\mathcal{F}$ su $X$ con $\mathcal{F}|_U \cong \mathcal{E}$.
:::

::: proof
Sia $j : U \to X$ l'inclusione. Tutti gli aperti di $X$ sono quasicompatti, quindi $j$ è quasicompatto e quasiseparato. Per il @thm:qcoh-direct-image l'immagine diretta $j_\ast$ di un fascio quasicoerente è quasicoerente.

1. *$X$ affine.* Sia $\mathcal{H}$ il nucleo di $\mathcal{G} \to j_\ast(\mathcal{G}|_U)/j_\ast\mathcal{E}$. È quasicoerente, e $\mathcal{H}|_U = \mathcal{E}$. Quindi $\mathcal{H}$ è il fascio di un modulo $H$ su $A = \mathcal{O}_X(X)$. Ricopri $U$ con un numero finito di insiemi $D(g_i)$. Il modulo $\Gamma(D(g_i), \mathcal{E}) = H_{g_i}$ è finitamente generato su $A_{g_i}$. I numeratori di un numero finito di generatori, per tutti gli $i$ insieme, generano un sottomodulo $H' \subseteq H$ con $H'_{g_i} = H_{g_i}$ per ogni $i$. Il fascio $\mathcal{F}$ di $H'$ è coerente, e $\mathcal{F}|_U = \mathcal{E}$.

   *Il caso generale.* Sia $X = U_1 \cup \dots \cup U_m$ con $U_i$ affini. Estendiamo $\mathcal{E}$ in $m$ passi da $W_0 = U$ a $W_i = W_{i - 1} \cup U_i$. Sia $\mathcal{E}_{i - 1} \subseteq \mathcal{G}|_{W_{i - 1}}$ quello trovato. Per il caso affine esiste un sottomodulo coerente di $\mathcal{G}|_{U_i}$ che coincide con $\mathcal{E}_{i - 1}$ su $U_i \cap W_{i - 1}$. I due sottomoduli si incollano in un sottomodulo coerente $\mathcal{E}_i$ di $\mathcal{G}|_{W_i}$.
2. Sia $s$ una sezione di $\mathcal{G}$ su un aperto affine $U$. Il sottomodulo $\mathcal{O}_U s$ di $\mathcal{G}|_U$ è coerente. Per la parte 1 è la restrizione di un sottomodulo coerente di $\mathcal{G}$. Quindi $s$ è una sezione di un sottomodulo coerente.
3. Applica la parte 1 a $\mathcal{G} = j_\ast\mathcal{E}$, con $\mathcal{G}|_U = \mathcal{E}$.
:::

::: check chk:qcoh-operations
1. Sia $X$ quasicompatto e quasiseparato, e $f \in \Gamma(X, \mathcal{O}_X)$. Deduci $\Gamma(X, \mathcal{F})_f \cong \Gamma(X_f, \mathcal{F})$ dal @thm:qcoh-direct-image e poi dal @lem:qcoh-extend.
2. $\mathbb{Q}$ è un fascio coerente su $\operatorname{Spec}\mathbb{Z}$? È un fascio coerente su $\operatorname{Spec}\mathbb{Q}$?
3. Sia $f : \operatorname{Spec} k \to \mathbb{A}^1_k$ l'origine. Descrivi $f_\ast\mathcal{O}$ e $f^\ast$ del fascio di ideali dell'origine.
4. Quali sottomoduli coerenti del fascio di $\mathbb{Q}$ su $\operatorname{Spec}\mathbb{Z}$ esistono? Dimostra che $\mathbb{Q}$ è la loro unione.
:::
