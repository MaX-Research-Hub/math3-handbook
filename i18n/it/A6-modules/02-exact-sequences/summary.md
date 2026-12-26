---
title: Riepilogo
source: content/A6-modules/02-exact-sequences/summary.md
source_hash: "9609468e"
translator: agent
reviewed_by: ""
---

- Una successione di moduli è esatta quando ogni immagine è il nucleo successivo. Un'applicazione $f$ dà la successione esatta $0 \to \ker f \to M \to N \to \operatorname{coker} f \to 0$, e un'applicazione tra successioni esatte brevi è un diagramma commutativo con righe esatte (@def:exsq-commutative-diagram).
- Il lemma dei cinque breve (@prop:exsq-short-five) e il lemma dei cinque (@thm:exsq-five) si dimostrano con inseguimenti nel diagramma. Le condizioni esterne non si possono eliminare (@pit:exsq-five-hypotheses).
- Il lemma del serpente (@thm:exsq-snake) collega i nuclei e i conuclei di un'applicazione tra righe esatte mediante l'omomorfismo di connessione $\delta$, costruito in quattro passaggi. Per la moltiplicazione per $n$ su $0 \to \mathbb{Z} \xrightarrow{m} \mathbb{Z} \to \mathbb{Z}/m \to 0$ dà $0 \to \mathbb{Z}/d \to \mathbb{Z}/n \xrightarrow{m} \mathbb{Z}/n \to \mathbb{Z}/d \to 0$ con $d = \gcd(m, n)$. L'@alg:exsq-snake lo calcola per gruppi abeliani finiti.
- Il lemma di spezzamento vale su qualsiasi anello. $0 \to \mathbb{Z}/p \to \mathbb{Z}/p^2 \to \mathbb{Z}/p \to 0$ non si spezza, e su un anello a divisione ogni successione esatta breve si spezza (@prop:exsq-division-ring-splits).
- Estensioni equivalenti si confrontano tramite un'applicazione che è l'identità a entrambi gli estremi (@def:exsq-module-extension). Esistono $p$ classi di estensioni di $\mathbb{Z}/p$ per $\mathbb{Z}/p$, e $p - 1$ di esse hanno come modulo centrale $\mathbb{Z}/p^2$ (@prop:exsq-zp-extensions).
- L'indice $i(f) = |\operatorname{coker} f| / |\ker f|$ è moltiplicativo (@thm:exsq-index-product), per il lemma del serpente. Vale $|N|/|M|$ per un'applicazione tra moduli finiti (@prop:exsq-index-endomorphism), e $|\det A|$ per una matrice quadrata a coefficienti interi con $\det A \neq 0$.
- L'omologia di un complesso è $H_k = \ker d_k / \operatorname{im} d_{k+1}$ (@def:exsq-chain-complex). Su $\mathbb{Z}$ si ricava dalle forme normali di Smith delle matrici di bordo (@prop:exsq-homology-smith, @alg:exsq-homology). Una successione esatta breve di complessi dà una successione esatta lunga di omologia (@thm:exsq-long-exact).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{coker} f$ | il conucleo di un omomorfismo di moduli, il quoziente del codominio per l'immagine | @sec:exsq-diagrams |
| $i(f)$ | l'indice di un'applicazione $f$, l'ordine del suo conucleo diviso l'ordine del suo nucleo | @sec:exsq-index |
| $H_k(C)$ | la $k$-esima omologia di un complesso di catene $C$ | @sec:exsq-homology |
