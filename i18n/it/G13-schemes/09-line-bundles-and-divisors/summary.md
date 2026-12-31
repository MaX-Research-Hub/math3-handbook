---
title: Riepilogo
source: content/G13-schemes/09-line-bundles-and-divisors/summary.md
source_hash: "f7ee670e"
translator: agent
reviewed_by: ""
---

- Un fascio invertibile è localmente libero di rango $1$. Le classi formano il gruppo $\operatorname{Pic}(X)$, e le unità sulle intersezioni di un ricoprimento le descrivono (@prop:lbd-transition). Per un dominio di Dedekind $A$ si ha $\operatorname{Pic}(\operatorname{Spec} A) \cong \operatorname{Cl}(A)$ (@prop:lbd-dedekind).
- Un dominio noetheriano integralmente chiuso è l'intersezione delle sue localizzazioni nei primi di altezza $1$ (@thm:lbd-intersection). Quindi su uno schema normale per i poli di una funzione conta solo la codimensione uno.
- Una funzione razionale ha un divisore finito di zeri e poli. Il gruppo delle classi è $\operatorname{Div}(X)$ modulo questi divisori. È $0$ per un dominio a fattorizzazione unica, e $\mathbb{Z}$ per $\mathbb{P}^n_k$ (@thm:lbd-class-pn).
- Togliere un chiuso dà una successione esatta (@prop:lbd-open). Se l'aperto ha gruppo delle classi $0$, allora le sue unità danno tutte le relazioni (@prop:lbd-class-open).
- Su uno schema integro i divisori di Cartier modulo quelli principali sono i fibrati in rette (@thm:lbd-cartier-pic). I divisori di Cartier effettivi sono gli schemi degli zeri di sezioni regolari (@prop:lbd-zeros).
- Su uno schema normale noetheriano integro $\operatorname{Pic}(X) \subseteq \operatorname{Cl}(X)$, con uguaglianza esattamente quando $X$ è localmente fattoriale (@thm:lbd-factorial). Sul cono quadrico i gruppi sono $0$ e $\mathbb{Z}/2$ (@prop:lbd-cone).
- Un morfismo verso $\mathbb{P}^n_A$ è un fascio invertibile con $n + 1$ sezioni che lo generano (@thm:lbd-maps).
- Per uno schema di tipo finito su un anello noetheriano $\mathcal{L}$ è ampio esattamente quando una sua potenza è molto ampia (@thm:lbd-ample).
- Un morfismo si fattorizza attraverso lo scoppiamento di $Z$ in un solo modo se rende l'ideale di $Z$ invertibile (@thm:lbd-blow-up).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{Pic}(X)$ | il gruppo dei fasci invertibili su $X$ a meno di isomorfismo | @sec:lbd-picard |
| $\mathcal{L}^\vee$ | il duale di un fascio invertibile | @sec:lbd-picard |
| $v_Y(f)$ | l'ordine di $f$ lungo il divisore primo $Y$ | @sec:lbd-weil |
| $\operatorname{Div}(X)$, $\operatorname{Cl}(X)$ | il gruppo dei divisori di Weil e il gruppo delle classi | @sec:lbd-weil |
| $\operatorname{div} f$ | il divisore di una funzione razionale | @sec:lbd-weil |
| $D \sim E$ | equivalenza lineare tra divisori | @sec:lbd-weil |
| $\mathcal{K}$ | il fascio costante del campo delle funzioni | @sec:lbd-cartier |
| $\mathcal{O}_X(D)$ | il fascio di un divisore di Cartier | @sec:lbd-cartier |
| $1_D$ | la sezione canonica di $\mathcal{O}_X(D)$ | @sec:lbd-cartier |
| $Z(s)$ | lo schema degli zeri di una sezione | @sec:lbd-cartier |
| $[D]$ | il divisore di Weil di un divisore di Cartier | @sec:lbd-factorial |
| $(s_0 : \dots : s_n)$ | il morfismo verso $\mathbb{P}^n$ dato dalle sezioni | @sec:lbd-maps |
| $\mathcal{O}(a, b)$ | il fascio $p^\ast\mathcal{O}(a) \otimes q^\ast\mathcal{O}(b)$ su un prodotto di spazi proiettivi | @sec:lbd-ample |
| $\mathcal{I}\mathcal{O}_T$ | il fascio di ideali della controimmagine di un sottoschema chiuso | @sec:lbd-blow-up |
| $\deg(D)$ | il grado di un divisore su una curva | @sec:lbd-computing |
