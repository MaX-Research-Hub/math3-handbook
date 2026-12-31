---
title: Riepilogo
source: content/G5-algebraic-topology/07-exact-sequences-excision/summary.md
source_hash: "00a329db"
translator: agent
reviewed_by: ""
---

- Una successione esatta breve di complessi di catene dà una successione esatta lunga in omologia. L'omomorfismo di connessione solleva un ciclo, ne prende il bordo e lo riporta indietro, e la successione è naturale (@thm:exc-long-exact, @eq:exc-connecting).
- In un'applicazione tra due righe esatte di cinque gruppi, se le quattro applicazioni esterne sono isomorfismi, lo è anche quella centrale (@prop:exc-five-lemma).
- L'omologia relativa $H_n(X, A)$ è l'omologia di $C_\bullet(X) / C_\bullet(A)$. Ogni coppia e ogni terna ha una successione esatta lunga, e $H_n(X, A) = 0$ quando $A \to X$ è un'equivalenza omotopica (@def:exc-relative, @prop:exc-pair-sequence).
- Escissione: se la chiusura di $Z$ sta nell'interno di $A$, allora $H_n(X \setminus Z, A \setminus Z) \cong H_n(X, A)$. La dimostrazione suddivide baricentricamente i simplessi finché ogni pezzo è piccolo, e le catene di simplessi piccoli hanno la stessa omologia di tutte le catene (@thm:exc-excision, @def:exc-subdivision, @lem:exc-diameter, @prop:exc-small-chains).
- Per una coppia buona, $H_n(X, A) \cong \tilde{H}_n(X / A)$. Per questo l'omologia simpliciale e l'omologia singolare coincidono, per spazi e per coppie (@def:exc-good-pair, @prop:exc-good-pair-quotient, @lem:exc-simplex-pair, @thm:shom-simplicial-singular, @prop:exc-simplicial-singular).
- La sospensione sposta l'omologia ridotta di uno, e $\tilde{H}_k(S^n)$ è $\mathbb{Z}$ per $k = n$ e $0$ altrimenti. Quindi $D^n$ non si retrae su $S^{n-1}$, ogni applicazione $D^n \to D^n$ ha un punto fisso, e gli insiemi aperti di $\mathbb{R}^m$ e $\mathbb{R}^n$ non sono omeomorfi per $m \ne n$ (@prop:exc-suspension, @thm:exc-spheres, @cor:exc-brouwer, @cor:exc-invariance-dimension).
- Se gli interni di $A$ e $B$ coprono $X$, la successione di Mayer-Vietoris in omologia mette in relazione $H_n(A \cap B)$, $H_n(A) \oplus H_n(B)$ e $H_n(X)$. Dà $H_n(M_g) \cong \mathbb{Z}, \mathbb{Z}^{2g}, \mathbb{Z}$ e $H_n(N_h) \cong \mathbb{Z}, \mathbb{Z}^{h-1} \oplus \mathbb{Z}/2, 0$, l'omologia delle somme wedge, e l'omologia di $S^1$ per la circonferenza a quattro punti (@thm:exc-mayer-vietoris, @eq:exc-two-cell, @eq:exc-wedge).
- Su $\mathbb{Q}$, i numeri di Betti di $X = A \cup B$ si deducono da quelli dei pezzi e dai ranghi $\varphi_n$, e il pacchetto Go `mayervietoris` li calcola (@eq:exc-mv-ranks, @alg:exc-subdivide, @alg:exc-mv).
- L'omologia locale $H_n(M, M - x)$ è $\mathbb{Z}$ in un punto interno di una varietà di dimensione $n$ e $0$ in un punto di bordo, quindi il bordo è ben definito (@def:exc-local-homology, @prop:exc-manifold-local, @cor:exc-boundary).
- L'immagine di un embedding di un disco non separa $S^n$, mentre quella di un'$(n-1)$-sfera la separa in due parti, ognuna con la sfera come bordo. Un'applicazione continua iniettiva di un insieme aperto di $\mathbb{R}^n$ in $\mathbb{R}^n$ è aperta (@prop:exc-complements, @thm:exc-jordan-brouwer, @thm:exc-invariance-domain).
- La successione esatta lunga è il lemma del serpente di A6 applicato in ogni grado (Sezione 7.7).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\partial_n$ | l'omomorfismo di connessione $H_n(C_\bullet) \to H_{n-1}(A_\bullet)$, scritto $\partial$ | @sec:exc-long-exact |
| $C_\bullet(X, A)$ | le catene relative $C_\bullet(X) / C_\bullet(A)$ | @sec:exc-long-exact |
| $H_n(X, A)$ | il gruppo di omologia relativa della coppia $(X, A)$ | @sec:exc-long-exact |
| $\operatorname{Sd}$ | la suddivisione baricentrica di catene, di un simplesso o di un complesso | @sec:exc-excision |
| $C^{\mathcal{U}}_\bullet(X)$, $H^{\mathcal{U}}_n(X)$ | le catene di simplessi piccoli rispetto al ricoprimento $\mathcal{U}$, e la loro omologia | @sec:exc-excision |
| $\Phi$, $\Psi$ | le applicazioni $x \mapsto (i_* x, -j_* x)$ e $(y, z) \mapsto k_* y + l_* z$ della successione di Mayer-Vietoris | @sec:exc-mayer-vietoris |
| $\varphi_n$ | il rango di $\Phi$ in grado $n$, su $\mathbb{Q}$ | @sec:exc-mayer-vietoris |
| $H_n(X, X - x)$ | il gruppo di omologia locale di $X$ in $x$ | @sec:exc-invariance |
| $\mathbb{H}^n$ | il semispazio chiuso $y_n \ge 0$ di $\mathbb{R}^n$ | @sec:exc-invariance |
