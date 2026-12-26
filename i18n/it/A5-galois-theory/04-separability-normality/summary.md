---
title: Riepilogo
source: content/A5-galois-theory/04-separability-normality/summary.md
source_hash: "3c7d718b"
translator: agent
reviewed_by: ""
---

- La derivata formale di $f = \sum a_ix^i$ è $f' = \sum ia_ix^{i-1}$ (@def:sepn-formal-derivative). È lineare e soddisfa la regola del prodotto (@prop:sepn-derivative-rules). In caratteristica $p$ può essere 0 per un $f$ non costante, come per $x^p$.
- Una radice $\alpha$ di $f$ è multipla esattamente quando $f'(\alpha) = 0$. Il massimo comune divisore di $f$ e $f'$ è lo stesso su ogni estensione, e le sue radici sono le radici multiple di $f$ (@thm:sepn-multiple-root). Per esempio $\gcd(f, f') = (x - 1)^2(x + 1)$ per $f = (x - 1)^3(x + 1)^2$.
- Un polinomio è separabile quando non ha radici multiple, cioè quando $\gcd(f, f') = 1$. Un elemento è separabile quando il suo polinomio minimo lo è, e un'estensione algebrica è separabile quando tutti i suoi elementi lo sono (@def:sepn-separable).
- Un $f$ irriducibile è separabile esattamente quando $f' \neq 0$. In caratteristica 0 ogni polinomio irriducibile è separabile (@thm:sepn-char-zero). In caratteristica $p$, $f' = 0$ esattamente quando $f = g(x^p)$ (@prop:sepn-inseparable-form). Su $\mathbb{F}_p(t)$, $x^p - t = (x - \beta)^p$ è irriducibile e inseparabile (@ex:sepn-xp-t).
- L'algoritmo di Yun ripete il massimo comune divisore con la derivata per scrivere $f = c\,a_1a_2^2\cdots a_k^k$ con $a_i$ privi di quadrati (@alg:sepn-squarefree). Su $\mathbb{F}_p$ aggiunge un passo di estrazione della radice $p$-esima.
- Un campo è perfetto quando ogni polinomio irriducibile su di esso è separabile (@def:sepn-perfect). I campi di caratteristica 0 e i campi finiti sono perfetti, e un campo di caratteristica $p$ è perfetto esattamente quando la sua applicazione di Frobenius è suriettiva (@thm:sepn-perfect-fields). $\mathbb{F}_p(t)$ non è perfetto.
- La separabilità si trasmette verso il basso in una torre (@prop:sepn-tower), e anche verso l'alto: $L/K$ è separabile esattamente quando $L/E$ ed $E/K$ lo sono (@cor:sepn-separable-tower).
- Un'estensione algebrica è normale quando ogni polinomio irriducibile con una radice in essa si spezza in essa (@def:sepn-normal). Un'estensione finita è normale esattamente quando è un campo di spezzamento (@thm:sepn-normal-splitting). $\mathbb{Q}(\sqrt[3]{2})$ non è normale su $\mathbb{Q}$, e in $\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt[4]{2})$ ogni passo è normale ma l'intera estensione non lo è (@ex:sepn-not-transitive).
- La chiusura normale di $L = K(\alpha_1, \dots, \alpha_n)$ è il campo di spezzamento di $m_{\alpha_1}\cdots m_{\alpha_n}$, la più piccola estensione normale di $K$ che contiene $L$ (@def:sepn-normal-closure).
- Le $K$-immersioni di un'estensione finita $L/K$ in un campo grande sono $[L : K]_s \leq [L : K]$, con uguaglianza esattamente quando $L/K$ è separabile (@thm:sepn-embeddings). Allora $\lvert\operatorname{Aut}(L/K)\rvert \leq [L : K]_s$, e $\lvert\operatorname{Aut}(L/K)\rvert = [L : K]$ esattamente quando $L/K$ è normale e separabile (@prop:sepn-aut-equality).
- Ogni estensione finita separabile è semplice (@thm:sepn-primitive-element). Su un campo infinito, $\alpha + c\beta$ funziona per tutti tranne un numero finito di $c$. $\sqrt 2 + \sqrt 3$ genera $\mathbb{Q}(\sqrt 2, \sqrt 3)$, e $\sqrt[3]{2} + \omega$ con polinomio minimo $x^6 + 3x^5 + 6x^4 + 3x^3 + 9x + 9$ genera $\mathbb{Q}(\sqrt[3]{2}, \omega)$.
- $\mathbb{F}_p(s, t)/\mathbb{F}_p(s^p, t^p)$ ha grado $p^2$ e non ammette elemento primitivo, poiché ogni elemento ha grado al più $p$ (@prop:sepn-no-primitive).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $f'$ | la derivata formale di un polinomio $f$ su un campo | @sec:sepn-derivative |
| $[L : K]_s$ | il grado separabile di un'estensione finita $L/K$, il numero delle sue immersioni in un campo grande | @sec:sepn-embeddings |
