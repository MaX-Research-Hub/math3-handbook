---
title: Riepilogo
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/summary.md
source_hash: "3951a23d"
translator: agent
reviewed_by: ""
---

- Il carattere $\chi_\rho(g) = \operatorname{tr}\rho(g)$ è una funzione di classe con $\chi(1) = \dim V$ e $\chi(g^{-1}) = \overline{\chi(g)}$, e i suoi valori sono somme di radici dell'unità (@prop:chor-basic).
- I caratteri trasformano somme, duali, prodotti tensoriali e spazi di applicazioni in somme, coniugati e prodotti, e i quadrati danno $(\chi(g)^2 \pm \chi(g^2))/2$ (@prop:chor-constructions, @prop:chor-sym-alt).
- I caratteri irriducibili sono ortonormali rispetto a $\langle \varphi, \psi \rangle = \frac{1}{|G|}\sum_g \varphi(g)\overline{\psi(g)}$ (@thm:chor-orthogonality).
- Le molteplicità sono prodotti scalari, una rappresentazione è determinata dal suo carattere, e $\langle \chi, \chi \rangle = 1$ caratterizza l'irriducibilità (@cor:chor-multiplicity, @cor:chor-determines, @thm:chor-irreducibility).
- I caratteri irriducibili formano una base delle funzioni di classe, quindi il loro numero è il numero delle classi, e $|G| = \sum \chi(1)^2$ (@thm:chor-basis, @cor:chor-sum-squares).
- Una funzione su $G$ si ricostruisce dai suoi coefficienti di Fourier $\hat{f}(\rho)$ (@thm:chor-fourier-inversion).
- Le somme di classe formano una base del centro di $\mathbb{C}[G]$, e gli idempotenti centrali $e_\chi$ proiettano sulle componenti isotipiche (@prop:chor-class-sums, @thm:chor-central-idempotents).
- Un carattere virtuale di norma $1$ e grado positivo è irriducibile (@prop:chor-virtual-irreducible).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\chi_V$ | il carattere di una rappresentazione $V$ o $\rho$, dato da $\chi_V(g) = \operatorname{tr} \rho(g)$ | @sec:chor-opening |
| $\operatorname{Irr}(G)$ | l'insieme dei caratteri irriducibili di $G$ | @sec:chor-opening |
| $\mathcal{C}(G)$ | lo spazio delle funzioni di classe su $G$ | @sec:chor-constructions |
| $\langle \varphi, \psi \rangle$ | il prodotto scalare delle funzioni di classe, lineare nel primo argomento | @sec:chor-orthogonality |
| $\chi_{\mathrm{reg}}$ | il carattere della rappresentazione regolare | @sec:chor-decompose |
| $\hat{f}$ | il coefficiente di Fourier di $f$ in $\rho$, dato da $\hat f(\rho)$, la somma di $f(g) \rho(g)$ | @sec:chor-basis |
| $z_C$ | la somma di classe di una classe $C$ nell'algebra di gruppo | @sec:chor-centre |
| $Z(\mathbb{C}[G])$ | il centro dell'algebra di gruppo | @sec:chor-centre |
| $e_\chi$ | l'idempotente centrale di un carattere irriducibile $\chi$ | @sec:chor-centre |
| $\omega_\chi$ | il carattere centrale di un carattere irriducibile $\chi$ | @sec:chor-centre |
| $R(G)$ | l'anello dei caratteri virtuali di $G$ | @sec:chor-virtual |
