---
title: Hom e l'aggiunzione tensore-Hom
source: content/A6-modules/06-hom-adjunction/index.md
source_hash: "96afc53b"
translator: agent
reviewed_by: ""
---

Il Capitolo 5 ha costruito $M \otimes_R N$, il modulo in cui le applicazioni bilanciate diventano lineari. Questo capitolo studia l'altro modo fondamentale di costruire un modulo a partire da due moduli, il gruppo $\operatorname{Hom}_R(M, N)$ degli omomorfismi. Spesso è facile da calcolare: $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/4, \mathbb{Z}/6)$ ha due elementi, e $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Q}, \mathbb{Z})$ ne ha uno solo. Le due costruzioni sono legate da una regola: un'applicazione uscente da $M \otimes_R N$ è la stessa cosa di un'applicazione da $N$ in $\operatorname{Hom}(M, P)$. Questa regola dà la reciprocità di Frobenius per i moduli indotti, e una seconda dimostrazione che il prodotto tensoriale è esatto a destra. I gruppi di applicazioni tra moduli ciclici danno una formula per la dimensione dello spazio delle matrici $X$ tali che $XA = BX$. La @fig:hadj-opening mostra la regola, in generale e per $\mathbb{Z}/4 \otimes \mathbb{Z}/6$.

::: figure fig:hadj-opening {fig=a6-hadj-opening width=0.95}
L'aggiunzione tensore-Hom. (a) Un omomorfismo $f$ uscente da $M \otimes_R N$ e l'applicazione $\Phi(f)$ da $N$ a $\operatorname{Hom}_S(M, P)$ si determinano a vicenda: $\Phi(f)(n)$ è l'applicazione $m \mapsto f(m \otimes n)$. (b) Il caso $M = \mathbb{Z}/4$, $N = \mathbb{Z}/6$ e $P = \mathbb{Q}/\mathbb{Z}$ su $\mathbb{Z}$. Entrambi i gruppi di applicazioni sono $\mathbb{Z}/2$, e l'applicazione non nulla $a \otimes b \mapsto ab/2$ va in $b \mapsto (a \mapsto ab/2)$.
:::

## Obiettivi

Dopo questo capitolo saprai:

- calcolare $\operatorname{Hom}_R(R/I, N)$, i gruppi di omomorfismi tra gruppi abeliani finitamente generati, e le applicazioni uscenti da somme ed entranti in prodotti;
- applicare $\operatorname{Hom}(M, -)$ e $\operatorname{Hom}(-, N)$ a una successione esatta, dire dove l'esattezza può venire meno, e riconoscere la proiettività con $\operatorname{Hom}$;
- calcolare i moduli duali e l'applicazione $M \to M^{**}$, e identificare $M^* \otimes N$ con $\operatorname{Hom}(M, N)$ per un $M$ proiettivo finitamente generato;
- enunciare, dimostrare e usare l'aggiunzione tensore-Hom e il suo caso per l'estensione degli scalari;
- costruire un modulo indotto e usare la reciprocità di Frobenius;
- trovare la dimensione dello spazio delle matrici $X$ tali che $XA = BX$ a partire dai fattori invarianti, a mano e con il programma del capitolo.

## Prerequisiti

Dal Capitolo 5 servono il [[tensor-product-modules|prodotto tensoriale di moduli]], la sua proprietà universale e le sue regole (@def:tnsm-tensor-product, @thm:tnsm-universal, @prop:tnsm-bimodule, @prop:tnsm-unit, @prop:tnsm-direct-sums, @thm:tnsm-right-exact), e l'[[extension-of-scalars|estensione degli scalari]] (@def:tnsm-extension-of-scalars). Dal Capitolo 3 servono i [[projective-module|moduli proiettivi]] (@def:proj-projective, @thm:proj-equivalent), e dai Capitoli 1 e 2 i [[bimodule|bimoduli]], le algebre di gruppo e le successioni esatte (@def:lmod-bimodule, @def:lmod-group-algebra, @ex:exsq-two). Da A4 serve il modulo $\operatorname{Hom}_R(M, N)$ (@prop:modh-hom-module, @prop:modh-hom-from-r, @prop:modh-hom-cyclic), le somme dirette (@def:modh-direct-sum), e il [[module-of-operator|modulo di un operatore]] con i suoi fattori invarianti (@def:canf-module-of-operator, @thm:canf-rational). Da A2 servono lo [[dual-space|spazio duale]] e il doppio duale (@def:dual-space, @def:dual-basis, @thm:dual-double-dual), oltre al @thm:tp-hom e al @cor:tp-sylvester.
