---
title: Riepilogo
source: content/A9-lie-algebras/06-root-space-decomposition/summary.md
source_hash: "338b8d25"
translator: agent
reviewed_by: ""
---

- Una sottoalgebra torale di un'algebra semisemplice $L$ su $\mathbb{C}$ è costituita da elementi semisemplici. È abeliana (@prop:rtsp-toral-abelian) e quelle massimali non sono $0$ (@lem:rtsp-toral-exists).
- Ogni $L$-modulo è la somma diretta dei suoi spazi di peso per una sottoalgebra torale (@prop:rtsp-weight-decomposition), e $L_\alpha V_\mu \subseteq V_{\mu + \alpha}$ (@prop:rtsp-additive).
- Una sottoalgebra torale massimale $H$ è il proprio centralizzatore (@thm:rtsp-centralizer). Quindi è una sottoalgebra di Cartan e $\kappa$ è non degenere su $H$ (@cor:rtsp-form-on-h).
- $L = H \oplus \bigoplus_{\alpha \in \Phi} L_\alpha$, e $\kappa$ accoppia $L_\alpha$ solo con $L_{-\alpha}$ (@prop:rtsp-decomposition).
- Ogni radice $\alpha$ ha una terna $e_\alpha, h_\alpha, f_\alpha$ e una copia di $\mathfrak{sl}_2$ (@thm:rtsp-sl2-of-root). Gli spazi delle radici hanno dimensione $1$, e gli unici multipli di $\alpha$ in $\Phi$ sono $\pm\alpha$ (@thm:rtsp-dim-one).
- La stringa di $\beta$ lungo $\alpha$ non ha buchi, $\beta(h_\alpha) = r - q$, e $[L_\alpha, L_\beta] = L_{\alpha + \beta}$ quando $\alpha + \beta$ è una radice (@prop:rtsp-string).
- Il sottospazio reale $E$ generato dalle radici è uno spazio euclideo di dimensione reale $\dim_{\mathbb{C}} H$, e le riflessioni nelle radici mandano $\Phi$ in $\Phi$ (@thm:rtsp-euclidean).
- Le radici di $\mathfrak{sl}_{n+1}$, $\mathfrak{so}_{2n+1}$, $\mathfrak{sp}_{2n}$ e $\mathfrak{so}_{2n}$ sono nella tabella della @prop:rtsp-classical-roots.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\varepsilon_i$ | la funzione che dà l'elemento $i$-esimo di una matrice diagonale, un peso delle matrici diagonali | @sec:rtsp-weights |
| $V_\mu$ | lo spazio di peso di $\mu$ in un modulo $V$, per una sottoalgebra torale $H$ | @sec:rtsp-weights |
| $L_\alpha$ | lo spazio di peso di $\alpha$ nel modulo aggiunto, lo spazio di radice quando $\alpha$ è una radice | @sec:rtsp-weights |
| $C_L(K)$ | il centralizzatore di un sottoinsieme $K$ di un'algebra di Lie $L$ | @sec:rtsp-cartan |
| $N_L(K)$ | il normalizzatore di una sottoalgebra $K$ di un'algebra di Lie $L$ | @sec:rtsp-cartan |
| $t_\lambda$ | l'elemento di $H$ che rappresenta una funzione lineare $\lambda$ su $H$ tramite la forma di Killing | @sec:rtsp-cartan |
| $\Phi$ | l'insieme delle radici di un'algebra di Lie semisemplice rispetto a $H$ | @sec:rtsp-decomposition |
| $h_\alpha$ | la coradice di una radice $\alpha$, il multiplo di $t_{\alpha}$ tale che $\alpha(h_{\alpha}) = 2$ | @sec:rtsp-sl2 |
| $S_\alpha$ | la copia di $\mathfrak{sl}_2$ che appartiene a una radice $\alpha$ | @sec:rtsp-sl2 |
| $\langle \beta, \alpha \rangle$ | l'intero $\beta(h_{\alpha}) = 2(\beta, \alpha)/(\alpha, \alpha)$ per due radici | @sec:rtsp-euclidean |
| $E$ | il sottospazio reale generato dalle radici, con il prodotto scalare dato dalla forma di Killing | @sec:rtsp-euclidean |
