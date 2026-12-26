---
title: Riepilogo
source: content/A3-groups/03-homomorphisms-quotients/summary.md
source_hash: "82adce9d"
translator: agent
reviewed_by: ""
---

- Un omomorfismo è un'applicazione tale che $\varphi(ab) = \varphi(a)\varphi(b)$ (@def:hom-homomorphism). Manda $e$ in $e$ e inversi in inversi. Esempi sono $\det$, $\operatorname{sgn}$, $\exp$, riduzione modulo $n$ e $k \mapsto g^k$.
- Il nucleo e l'immagine di un omomorfismo sono sottogruppi. Le fibre di $\varphi$ sono le classi laterali del nucleo, quindi $\varphi$ è iniettiva esattamente quando il suo nucleo è $\{e\}$, e $|G| = |\ker \varphi| \cdot |\operatorname{im} \varphi|$ per $G$ finito.
- Un automorfismo è un isomorfismo di $G$ con sé stesso, e $\operatorname{Aut}(\mathbb{Z}/n) \cong U(n)$. Il coniugio $c_g(x) = gxg^{-1}$ è un automorfismo, e $g \mapsto c_g$ è un omomorfismo con nucleo il centro $Z(G)$ e immagine $\operatorname{Inn}(G)$.
- Un sottogruppo $N$ è normale quando $gNg^{-1} = N$ per ogni $g$, oppure quando le sue classi laterali sinistre e destre coincidono. I nuclei, i centri e i sottogruppi di indice 2 sono normali. Un sottogruppo normale di un sottogruppo normale non è necessariamente normale. Basta verificare i generatori (@alg:hom-normal-test).
- Per un sottogruppo normale $N$ le classi laterali formano il gruppo quoziente $G/N$ con $(aN)(bN) = abN$, e questa regola è ben definita solo quando $N$ è normale. I sottogruppi normali sono esattamente i nuclei.
- Primo teorema di isomorfismo: $G/\ker \varphi \cong \operatorname{im} \varphi$ (@thm:hom-first-isomorphism). Quindi $\mathbb{R}/\mathbb{Z}$ è il gruppo della circonferenza, $\mathrm{GL}_n(\mathbb{R})/\mathrm{SL}_n(\mathbb{R}) \cong \mathbb{R}^{\times}$, $S_n/A_n$ ha ordine 2, e ogni gruppo ciclico è $\mathbb{Z}$ oppure $\mathbb{Z}/m$.
- Secondo teorema: $HN/N \cong H/(H \cap N)$, quindi $S_4/V \cong S_3$. Terzo teorema: $(G/K)/(N/K) \cong G/N$. Corrispondenza: i sottogruppi di $G/N$ corrispondono ai sottogruppi di $G$ che contengono $N$, con inclusione, indice e normalità conservati.
- Il sottogruppo dei commutatori $G'$ è generato dai commutatori $[a, b] = aba^{-1}b^{-1}$. È normale, $G/N$ è abeliano esattamente quando $G' \subseteq N$, e $G/G'$ è il più grande quoziente abeliano.
- Gli spazi quoziente di A2 sono i gruppi quoziente del gruppo additivo di uno spazio vettoriale, con gli scalari conservati.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\ker \varphi$ | il nucleo di un omomorfismo | @sec:hom-homomorphisms |
| $\operatorname{im} \varphi$ | l'immagine di un omomorfismo | @sec:hom-homomorphisms |
| $\operatorname{Aut}(G)$ | gli automorfismi di $G$ | @sec:hom-automorphisms |
| $c_g$ | coniugio per $g$, l'applicazione $x \mapsto g x g^{-1}$ | @sec:hom-automorphisms |
| $\operatorname{Inn}(G)$ | gli automorfismi interni di $G$ | @sec:hom-automorphisms |
| $Z(G)$ | il centro di $G$ | @sec:hom-automorphisms |
| $N \trianglelefteq G$ | $N$ è un sottogruppo normale di $G$ | @sec:hom-normal |
| $G/N$ | il gruppo quoziente di $G$ per un sottogruppo normale $N$ | @sec:hom-quotients |
| $[a, b]$ | il commutatore $a b a^{-1} b^{-1}$ | @sec:hom-abelianization |
| $G'$ | il sottogruppo dei commutatori di $G$ | @sec:hom-abelianization |
