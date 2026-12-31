---
title: Il teorema dei coefficienti universali
source: content/G5-algebraic-topology/09-cohomology/05-coh-uct.md
source_hash: "fa8344f1"
translator: agent
reviewed_by: ""
---

Per un complesso di catene di gruppi abeliani liberi, questa sezione dimostra che l'omologia integrale determina la coomologia con $\operatorname{Hom}$ e $\operatorname{Ext}$, e l'omologia a coefficienti con $\otimes$ e $\operatorname{Tor}$.

## L'enunciato

Sia $C$ un complesso di catene e $G$ un gruppo abeliano. Per un cociclo $\varphi \in \operatorname{Hom}(C_n, G)$ e un ciclo $z \in C_n$, il valore $\varphi(z)$ dipende solo dalle classi di $\varphi$ e $z$, per il calcolo della Sezione 9.1. Esiste quindi un omomorfismo
$$ \operatorname{ev} \colon H^n(C; G) \to \operatorname{Hom}(H_n(C), G) , \qquad \operatorname{ev}[\varphi]([z]) = \varphi(z) . $$ {#eq:coh-evaluation}
È naturale: per un'applicazione di catene $f \colon C \to C'$ e un cociclo $\varphi$ di $C'$, $\operatorname{ev}(f^* [\varphi]) = \operatorname{ev}[\varphi] \circ f_*$.

::: theorem thm:coh-uct (Il teorema dei coefficienti universali per la coomologia) {lean="none: Mathlib has no universal coefficient theorem"}
Sia $C$ un complesso di catene di gruppi abeliani liberi e sia $G$ un gruppo abeliano. Per ogni $n$ esiste una successione esatta breve
$$ 0 \to \operatorname{Ext}(H_{n-1}(C), G) \to H^n(C; G) \xrightarrow{\operatorname{ev}} \operatorname{Hom}(H_n(C), G) \to 0 . $$ {#eq:coh-uct}
È naturale rispetto alle applicazioni di catene $C \to C'$ di complessi di catene liberi. Si scinde, quindi
$$ H^n(C; G) \cong \operatorname{Hom}(H_n(C), G) \oplus \operatorname{Ext}(H_{n-1}(C), G) , $$
ma lo spezzamento non è naturale.
:::

Questo è il **teorema dei coefficienti universali** (@fig:coh-uct-diagram). Si applica alle catene singolari, simpliciali e cellulari, che sono libere. Per uno spazio $X$ diventa
$$ H^n(X; G) \cong \operatorname{Hom}(H_n(X), G) \oplus \operatorname{Ext}(H_{n-1}(X), G) . $$ {#eq:coh-uct-space}

::: figure fig:coh-uct-diagram {fig=g5-coh-uct-diagram width=0.9}
Il teorema dei coefficienti universali come successione esatta breve di tre gruppi. Il gruppo di sinistra viene dalla torsione di $H_{n-1}$, quello di destra da $H_n$. La freccia tratteggiata di ritorno è uno spezzamento. Esiste, ma dipende da una scelta.
:::

## La dimostrazione

::: proof
Siano $Z_n$ e $B_n$ i cicli e i bordi di $C$ in grado $n$, e sia $i_n \colon B_n \to Z_n$ l'inclusione.

1. *Una successione che si spezza.* I gruppi $Z_n$ e $B_{n-1}$ sono sottogruppi dei gruppi liberi $C_n$ e $C_{n-1}$, quindi sono liberi (@prop:coh-subgroup-free). La successione
$$ 0 \to Z_n \to C_n \xrightarrow{\partial} B_{n-1} \to 0 $$ {#eq:coh-uct-split}
è esatta e si spezza poiché $B_{n-1}$ è libero (@prop:modh-free-splits). Consideriamo $Z$ e $B$ come complessi di catene con applicazioni di bordo nulle. Allora l'@eq:coh-uct-split è una successione esatta breve di complessi di catene $0 \to Z \to C \to B' \to 0$, con $B'_n = B_{n-1}$, poiché $\partial \partial = 0$.
2. *La successione duale.* Per la parte 2 del @lem:coh-dual la successione duale $0 \to \operatorname{Hom}(B', G) \to \operatorname{Hom}(C, G) \to \operatorname{Hom}(Z, G) \to 0$ è esatta. I due complessi di cocatene esterni hanno cobordi nulli, quindi coincidono con la loro coomologia. La successione esatta lunga @eq:coh-long-exact diventa
$$ \cdots \to \operatorname{Hom}(Z_{n-1}, G) \xrightarrow{\delta} \operatorname{Hom}(B_{n-1}, G) \to H^n(C; G) \to \operatorname{Hom}(Z_n, G) \xrightarrow{\delta} \operatorname{Hom}(B_n, G) \to \cdots . $$
3. *L'applicazione di connessione.* Mostriamo che $\delta$ è la restrizione $i_n^*$, con $i_n^* \varphi = \varphi \circ i_n$. Sia $\varphi \colon Z_n \to G$. Estendila a $\tilde{\varphi} \colon C_n \to G$ con lo spezzamento. Allora $\delta \tilde{\varphi} = \tilde{\varphi} \circ \partial_{n+1}$, e $\partial_{n+1}$ ha valori in $B_n \subseteq Z_n$. Quindi $\delta \tilde{\varphi}$ è il pullback di $\varphi \circ i_n$ lungo $\partial \colon C_{n+1} \to B_n$. Per la definizione dell'applicazione di connessione, $\delta \varphi = \varphi \circ i_n$.
4. *Nucleo e conucleo.* La successione esatta lunga dà la successione esatta breve
$$ 0 \to \operatorname{coker} i_{n-1}^* \to H^n(C; G) \to \ker i_n^* \to 0 . $$
Un'applicazione $Z_n \to G$ che annulla $B_n$ è un'applicazione $H_n(C) \to G$, quindi $\ker i_n^* = \operatorname{Hom}(H_n(C), G)$. L'applicazione $H^n(C; G) \to \ker i_n^*$ restringe un cociclo ai cicli, quindi è $\operatorname{ev}$. La successione $0 \to B_{n-1} \xrightarrow{i_{n-1}} Z_{n-1} \to H_{n-1}(C) \to 0$ è una risoluzione libera di $H_{n-1}(C)$. Quindi $\operatorname{coker} i_{n-1}^* = \operatorname{Ext}(H_{n-1}(C), G)$ per la @def:coh-ext. Questo dà l'@eq:coh-uct.
5. *Naturalità e spezzamento.* Un'applicazione di catene $f$ manda i cicli in cicli e i bordi in bordi. Quindi trasforma le successioni delle parti 1 e 4 in quelle di $C'$, e la naturalità dell'@eq:coh-long-exact dà la naturalità dell'@eq:coh-uct. Sul termine $\operatorname{Ext}$, $f$ manda una risoluzione libera nell'altra, e il @thm:coh-ext-well-defined mostra che l'applicazione è quello indotto da $f_*$. Per lo spezzamento, sia $\psi \in \operatorname{Hom}(H_n(C), G)$, considera $\psi$ come un'applicazione $Z_n \to G$ che annulla $B_n$ ed estendila a $\tilde{\psi} \colon C_n \to G$ con lo spezzamento della parte 1. Allora $\delta \tilde{\psi} = \tilde{\psi} \circ \partial = \psi \circ \partial = 0$, poiché $\partial$ ha valori in $B_n$. Quindi $\tilde{\psi}$ è un cociclo e $\operatorname{ev}[\tilde{\psi}] = \psi$. L'applicazione $\psi \mapsto [\tilde{\psi}]$ è un'inversa destra di $\operatorname{ev}$, e la successione si spezza per il @thm:modh-split.
:::

Lo spezzamento del passo 5 dipende da quella del passo 1. L'esempio successivo mostra che nessuna scelta può renderle naturali. Sia $q \colon \mathbb{R}P^2 \to S^2$ l'applicazione che contrae a un punto lo $1$-scheletro $\mathbb{R}P^1$ della struttura CW della @prop:cw-projective. Prendi $G = \mathbb{Z}/2$.

* In $S^2$, $H_1(S^2) = 0$, quindi $H^2(S^2; \mathbb{Z}/2) \cong \operatorname{Hom}(H_2(S^2), \mathbb{Z}/2) \cong \mathbb{Z}/2$, senza parte $\operatorname{Ext}$.
* In $\mathbb{R}P^2$, $H_2(\mathbb{R}P^2) = 0$, quindi $H^2(\mathbb{R}P^2; \mathbb{Z}/2) \cong \operatorname{Ext}(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2$, senza parte $\operatorname{Hom}$.
* L'applicazione $q^*$ su $H^2(\cdot; \mathbb{Z}/2)$ è un isomorfismo. L'applicazione di catene $q_\sharp \colon C_\bullet(\mathbb{R}P^2, \mathbb{R}P^1) \to C_\bullet(S^2, \mathrm{pt})$ di complessi liberi è un isomorfismo in omologia (@prop:exc-good-pair-quotient), quindi lo è in $H^2(\cdot; \mathbb{Z}/2)$ per il @cor:coh-quasi-iso qui sotto. Per le successioni delle coppie, $H^2(S^2, \mathrm{pt}; \mathbb{Z}/2) \to H^2(S^2; \mathbb{Z}/2)$ è un isomorfismo, e $H^2(\mathbb{R}P^2, \mathbb{R}P^1; \mathbb{Z}/2) \to H^2(\mathbb{R}P^2; \mathbb{Z}/2)$ è suriettiva, poiché $H^2(\mathbb{R}P^1; \mathbb{Z}/2) = 0$. Un'applicazione suriettiva tra gruppi di ordine $2$ è un isomorfismo.

Con uno spezzamento naturale $q^*$ manderebbe la parte $\operatorname{Hom}$ di $H^2(S^2; \mathbb{Z}/2)$ nella parte $\operatorname{Hom}$ di $H^2(\mathbb{R}P^2; \mathbb{Z}/2)$, che è $0$. Allora $q^* = 0$, una contraddizione. La successione @eq:coh-uct è naturale, e solo la somma diretta non lo è.

Se tutti gli $H_n(C)$ sono liberi, i termini $\operatorname{Ext}$ si annullano e $H^n(C; G) \cong \operatorname{Hom}(H_n(C), G)$. Se $G$ è un campo di caratteristica $0$, come $\mathbb{Q}$ o $\mathbb{R}$, allora $\operatorname{Ext}(A, G) = 0$ per ogni $A$ finitamente generato, poiché $G = n G$, e $H^n(C; G)$ è lo spazio vettoriale duale di $H_n(C; G)$. Per gruppi finitamente generati $H_n(C) \cong \mathbb{Z}^{b_n} \oplus T_n$ con $T_n$ finito, e con $G = \mathbb{Z}$,
$$ H^n(C) \cong \mathbb{Z}^{b_n} \oplus T_{n-1} . $$ {#eq:coh-uct-z}
La parte libera resta in grado $n$, mentre la torsione sale dal grado $n - 1$ al grado $n$. Per $\mathbb{R}P^2$ ottieni $\mathbb{Z}$, $0$, $\mathbb{Z}/2$, il risultato della Sezione 9.4.

## Omologia a coefficienti

La stessa dimostrazione, con $\cdot \otimes G$ al posto di $\operatorname{Hom}(\cdot, G)$, dà l'omologia a coefficienti.

::: theorem thm:coh-uct-homology (Il teorema dei coefficienti universali per l'omologia) {lean="none: Mathlib has no universal coefficient theorem"}
Sia $C$ un complesso di catene di gruppi abeliani liberi e sia $G$ un gruppo abeliano. Per ogni $n$ esiste una successione esatta breve naturale
$$ 0 \to H_n(C) \otimes G \to H_n(C; G) \to \operatorname{Tor}(H_{n-1}(C), G) \to 0 . $$ {#eq:coh-uct-homology}
Si scinde, ma lo spezzamento non è naturale.
:::

::: proof
Fai il prodotto tensoriale della successione @eq:coh-uct-split, che si spezza, con $G$. Per il @lem:coh-right-exact il risultato $0 \to Z \otimes G \to C \otimes G \to B' \otimes G \to 0$ è esatto. I complessi esterni hanno bordi nulli, e la successione esatta lunga di omologia (@thm:exc-long-exact) diventa
$$ \cdots \to B_n \otimes G \xrightarrow{i_n \otimes 1} Z_n \otimes G \to H_n(C; G) \to B_{n-1} \otimes G \xrightarrow{i_{n-1} \otimes 1} Z_{n-1} \otimes G \to \cdots . $$
Come nel punto 3 della dimostrazione del @thm:coh-uct, l'applicazione di connessione è $i \otimes 1$. Ottieni così una successione esatta breve $0 \to \operatorname{coker}(i_n \otimes 1) \to H_n(C; G) \to \ker(i_{n-1} \otimes 1) \to 0$. Per il @lem:coh-right-exact applicato a $B_n \to Z_n \to H_n(C) \to 0$, il conucleo è $H_n(C) \otimes G$. Il nucleo è $\operatorname{Tor}(H_{n-1}(C), G)$ per la @def:coh-tor. La naturalità segue come prima. La proiezione $C_n \to Z_n$ dello spezzamento della parte 1, moltiplicata per $G$, dà un'applicazione $H_n(C; G) \to H_n(C) \otimes G$ che spezza la successione.
:::

Per $\mathbb{R}P^2$ e $G = \mathbb{Z}/2$ il teorema dà $H_2(\mathbb{R}P^2; \mathbb{Z}/2) \cong 0 \oplus \operatorname{Tor}(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2$, come nella @prop:coh-rp2. La classe $\sigma + \tau$ trovata lì è la parte $\operatorname{Tor}$.

::: corollary cor:coh-quasi-iso (Applicazioni di catene che sono isomorfismi in omologia) {lean="none: the proof needs the universal coefficient theorem, which Mathlib does not have"}
Sia $f \colon C \to C'$ un'applicazione di catene tra complessi di catene di gruppi abeliani liberi tale che $f_* \colon H_n(C) \to H_n(C')$ sia un isomorfismo per ogni $n$. Allora per ogni gruppo abeliano $G$ e ogni $n$, le applicazioni $f^* \colon H^n(C'; G) \to H^n(C; G)$ e $f_* \colon H_n(C; G) \to H_n(C'; G)$ sono isomorfismi.
:::

::: proof
Per naturalità, $f$ trasforma la successione @eq:coh-uct per $C'$ in quella per $C$. Le applicazioni sui termini esterni sono indotti dagli isomorfismi $f_*$ su $H_n$ e $H_{n-1}$, quindi sono isomorfismi. Per il lemma dei cinque (@prop:exc-five-lemma), applicato con zeri agli estremi, l'applicazione centrale $f^*$ è un isomorfismo. Lo stesso ragionamento vale per l'@eq:coh-uct-homology.
:::

Con l'applicazione di catene del @thm:shom-simplicial-singular, l'omologia e la coomologia simpliciale e singolare a coefficienti coincidono, e la dimostrazione della parte 1 della @prop:coh-cellular è completa. Il Capitolo 8 non dà un'applicazione di catene tra le catene cellulari e singolari. Quindi per l'omologia cellulare a coefficienti le successioni che si spezzano danno solo un isomorfismo astratto con i gruppi singolari, come nella parte 2 della @prop:coh-cellular.

## Due algoritmi

::: algorithm alg:coh-coboundary (Coomologia dalle matrici di cobordo)
1. In ingresso: le matrici di bordo $\partial_n$ di un complesso di catene libero finito, con $c_n$ il numero di celle di dimensione $n$
2. per ogni $n$, sia $\delta^n$ la trasposta di $\partial_{n+1}$, una matrice con $c_{n+1}$ righe e $c_n$ colonne
3. calcola la forma normale di Smith di ogni $\delta^n$, con rango $r_n$ e fattori invarianti $d_1, \dots, d_{r_n}$
4. restituisci $H^n = \mathbb{Z}^{c_n - r_n - r_{n-1}} \oplus \bigoplus_{d_i > 1} \mathbb{Z}/d_i$, dove i $d_i$ sono quelli di $\delta^{n-1}$
:::

Il rango dei cocicli $\ker \delta^n$ è $c_n - r_n$, e i cobordi $\operatorname{im} \delta^{n-1}$ hanno rango $r_{n-1}$. La forma di Smith di $\delta^{n-1}$ mostra che il quoziente ha la torsione $\mathbb{Z}/d_i$, come nel @thm:shom-snf-homology. Su $\mathbb{Z}/p$ gli stessi passaggi funzionano con i ranghi sul campo $\mathbb{Z}/p$.

::: algorithm alg:coh-uct (Coomologia dall'omologia)
1. In ingresso: i gruppi di omologia $H_n = \mathbb{Z}^{b_n} \oplus \bigoplus_i \mathbb{Z}/t_{n,i}$ di un complesso di catene libero, e un gruppo $G$ che è $\mathbb{Z}$ o $\mathbb{Z}/m$
2. per ogni $n$, calcola $\operatorname{Hom}(H_n, G)$ come $G^{b_n}$ più $\operatorname{Hom}(\mathbb{Z}/t_{n,i}, G)$ per ogni $i$, per la @prop:modh-hom-cyclic
3. calcola $\operatorname{Ext}(H_{n-1}, G)$ come la somma di $\operatorname{Ext}(\mathbb{Z}/t_{n-1,i}, G)$, per la @prop:coh-ext-cyclic
4. restituisci $H^n(G) = \operatorname{Hom}(H_n, G) \oplus \operatorname{Ext}(H_{n-1}, G)$, per il @thm:coh-uct
:::

Il pacchetto `examples/G5/cohomology` implementa tutti e due gli algoritmi, con il metodo `Cohomology` e la funzione `UCT`. Per gli spazi di esempio del Capitolo 6 coincidono, con coefficienti in $\mathbb{Z}$, $\mathbb{Z}/2$, $\mathbb{Z}/3$ e $\mathbb{Z}/5$:

| Spazio | $H_0, H_1, H_2$ | $H^0, H^1, H^2$ | $H^0, H^1, H^2$ con $\mathbb{Z}/2$ |
| --- | --- | --- | --- |
| toro | $\mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$ | $\mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$ | $\mathbb{Z}/2, (\mathbb{Z}/2)^2, \mathbb{Z}/2$ |
| $\mathbb{R}P^2$ | $\mathbb{Z}, \mathbb{Z}/2, 0$ | $\mathbb{Z}, 0, \mathbb{Z}/2$ | $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/2$ |
| bottiglia di Klein | $\mathbb{Z}, \mathbb{Z} \oplus \mathbb{Z}/2, 0$ | $\mathbb{Z}, \mathbb{Z}, \mathbb{Z}/2$ | $\mathbb{Z}/2, (\mathbb{Z}/2)^2, \mathbb{Z}/2$ |
| $S^1 \vee S^1$ | $\mathbb{Z}, \mathbb{Z}^2, 0$ | $\mathbb{Z}, \mathbb{Z}^2, 0$ | $\mathbb{Z}/2, (\mathbb{Z}/2)^2, 0$ |

Il programma verifica anche $\delta \delta = 0$ su questi complessi, sulle triangolazioni del toro con $7$ vertici e di $\mathbb{R}P^2$ con $6$ vertici, e sugli spazi proiettivi e sugli spazi lenticolari della Sezione 9.6.

::: check chk:coh-uct
1. Uno spazio ha $H_0 = \mathbb{Z}$, $H_1 = \mathbb{Z}^2 \oplus \mathbb{Z}/3$, $H_2 = \mathbb{Z}/4$ e $H_n = 0$ per $n \ge 3$. Trova $H^n$ per ogni $n$.
2. Per lo stesso spazio, trova $H^n(\cdot; \mathbb{Z}/2)$ e $H_n(\cdot; \mathbb{Z}/2)$.
3. Perché il teorema richiede che i gruppi $C_n$ siano liberi? Guarda la parte 1 della dimostrazione.
:::
