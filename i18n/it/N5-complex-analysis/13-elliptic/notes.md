---
title: Note
source: content/N5-complex-analysis/13-elliptic/notes.md
source_hash: "7655faa0"
translator: agent
reviewed_by: ""
---

## Storia

Gli integrali ellittici nascono dalla geometria e dalla meccanica. La lunghezza di un'ellisse, l'arco della lemniscata e il periodo di un pendolo conducono a integrali di $1/\sqrt{p(t)}$ con $p$ di terzo o quarto grado. Eulero e Legendre trovarono molte relazioni tra questi integrali. Gauss calcolò la media aritmetico-geometrica di $1$ e $\sqrt2$ e il 30 maggio 1799 vide che è uguale a $\pi/\varpi$. Scrisse nel suo diario che questo avrebbe aperto un nuovo campo dell'analisi, ma pubblicò poco sull'argomento. David Cox racconta questa storia e segue la media nella teoria delle funzioni modulari [@cox1984].

Niels Henrik Abel invertì l'integrale nel 1827 [@abel1827b]. Studiò la funzione inversa dell'integrale, la estese ad argomenti complessi e scoprì che ha due periodi indipendenti. Divise inoltre la lemniscata in archi uguali con riga e compasso, come nell'@exr:ell-lemniscate. Carl Gustav Jacob Jacobi pubblicò la sua teoria delle funzioni inverse nel 1829 [@jacobi1829], con le loro trasformazioni e i loro sviluppi in serie theta.

Joseph Liouville tenne nel 1847 un corso di lezioni private in cui una funzione doppiamente periodica era il punto di partenza. Dimostrò che una funzione di questo tipo priva di poli è costante e ne dedusse i risultati della @sec:ell-liouville. Carl Wilhelm Borchardt pubblicò i suoi appunti di quelle lezioni nel 1880 [@borchardt1880]. Nello stesso anno 1847 Gotthold Eisenstein costruì funzioni ellittiche mediante somme su un reticolo e studiò le serie doppie che ora portano il suo nome [@eisenstein1847].

Karl Weierstrass fece della funzione $\wp$, della sua equazione differenziale e degli invarianti $g_2$ e $g_3$ la base delle sue lezioni, a partire dagli anni Sessanta dell'Ottocento. Non le pubblicò direttamente. Hermann Amandus Schwarz raccolse le formule di quelle lezioni [@schwarz1893]. Il libro di Henry McKean e Victor Moll tratta l'intero argomento dal punto di vista dell'analisi complessa, dal toro al gruppo modulare e alla lemniscata [@mckeanmoll1997].

## Dove porta

Le curve ellittiche sui numeri razionali sono un argomento centrale della teoria dei numeri. I loro punti formano un gruppo finitamente generato, e la legge di gruppo della @sec:ell-curves è il punto di partenza di quella teoria. Il gruppo modulare e la funzione $j$ della @sec:ell-modular sono il primo esempio di funzioni modulari e forme modulari. Le serie $G_k(\tau)$ sono forme modulari di peso $k$, e $j$ ha lo sviluppo $j(\tau) = q^{-1} + 744 + 196884 q + \cdots$ in $q = e^{2\pi i \tau}$. Il toro è una superficie di Riemann compatta di genere $1$, e il teorema di uniformizzazione tratta tutte le superfici di Riemann in modo analogo.

## Altri libri

[@ahlfors1979, Capitolo 7] tratta le funzioni ellittiche con $\wp$, l'equazione differenziale e la funzione modulare $\lambda$. [@steinshakarchi2003, Capitolo 9] tratta la funzione $\wp$ e le serie di Eisenstein, con i loro sviluppi in $q$. [@serre1973, Capitolo VII] tratta il gruppo modulare, il suo dominio fondamentale e le forme modulari, e dimostra che $j$ è suriettiva. [@mckeanmoll1997] tratta tutto questo capitolo, oltre alla media aritmetico-geometrica.

In Mathlib [@mathlib2026], un reticolo è dato da un `PeriodPair`, con `PeriodPair.lattice`. La funzione $\wp$ è `PeriodPair.weierstrassP`, con `PeriodPair.periodic_weierstrassP` e `PeriodPair.weierstrassP_neg`, e la sua derivata è `PeriodPair.derivWeierstrassP`. Gli invarianti sono `PeriodPair.g₂` e `PeriodPair.g₃`, e `PeriodPair.derivWeierstrassP_sq` è il @thm:ell-differential-equation. Il dominio fondamentale è `ModularGroup.fd`, e `ModularGroup.exists_smul_mem_fd` è la prima affermazione della @prop:ell-fundamental-domain. Le curve cubiche sono `WeierstrassCurve`, con la condizione `WeierstrassCurve.IsElliptic`, l'invariante `WeierstrassCurve.j` e il gruppo dei punti `WeierstrassCurve.Affine.Point`. I teoremi di Liouville e Abel per le funzioni ellittiche, il @thm:ell-rational-in-wp, il @thm:ell-addition e il @thm:ell-uniformization non sono ancora in Mathlib.

## Collegamenti

A3 tratta i reticoli come gruppi e quozienti di gruppi come $\mathbb{C}/\Lambda$. T4 tratta le curve ellittiche sui numeri razionali, dove la legge di gruppo della @sec:ell-curves è il punto di partenza. T7 tratta le forme modulari, l'argomento a cui le funzioni $G_k(\tau)$ e $j$ introducono. G6 tratta il toro come superficie di Riemann di genere $1$.
