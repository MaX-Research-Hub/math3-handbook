---
title: Riepilogo
source: content/N7-functional-analysis/08-spectrum/summary.md
source_hash: "a7b97d13"
translator: agent
reviewed_by: ""
---

- Gli operatori $V$, $S$ e $M$ non hanno autovalori, ma $z - T$ non ha inverso limitato per alcuni $z$ (@sec:sptr-examples).
- L'aggiunto di Hilbert soddisfa $\langle T^* y, x \rangle = \langle y, T x \rangle$ (@def:sptr-hilbert-adjoint), con $\lVert T^* \rVert = \lVert T \rVert$ e $\lVert T^* T \rVert = \lVert T \rVert^2$ (@thm:sptr-adjoint). Il nucleo di $T^*$ è il complemento ortogonale dell'immagine di $T$ (@prop:sptr-kernel-range). Su uno spazio di Banach l'applicazione duale $T'$ è l'aggiunto (@def:sptr-banach-adjoint).
- Lo spettro è chiuso e contenuto nel disco di raggio $\lVert T \rVert$ (@thm:sptr-closed-bounded). Si suddivide in spettro puntuale, continuo e residuo (@def:sptr-parts), e il suo bordo è formato da autovalori approssimati (@prop:sptr-boundary). Gli shift hanno come spettro il disco chiuso, e $M$ ha $[0, 1]$ (@prop:sptr-shift, @prop:sptr-left-shift, @prop:sptr-multiplication).
- Per l'identità della risolvente e le equazioni di Cauchy-Riemann, le medie di $f(R(z) x)$ sulle circonferenze non dipendono dal raggio (@lem:sptr-cauchy-riemann). Quindi lo spettro di un operatore su uno spazio di Banach complesso $X \ne \{0\}$ non è vuoto (@thm:sptr-nonempty).
- Il raggio spettrale è $r(T) = \lim_n \lVert T^n \rVert^{1/n}$ (@thm:sptr-gelfand), e $\sigma(p(T)) = p(\sigma(T))$ per i polinomi $p$ (@prop:sptr-polynomial-mapping). L'operatore di Volterra ha $\sigma(V) = \{ 0 \}$ (@prop:sptr-volterra).
- Lo spettro di un operatore autoaggiunto è compreso tra l'estremo inferiore e l'estremo superiore di $\langle x, T x \rangle$ sui vettori unitari e contiene entrambi (@thm:sptr-self-adjoint). Per un operatore autoaggiunto $T$, l'estremo superiore di $|\langle x, T x \rangle|$ sui vettori unitari è $\lVert T \rVert$ (@prop:sptr-numerical-norm). Un operatore normale non ha spettro residuo, e $r(T) = \lVert T \rVert$ (@thm:sptr-normal-radius).
- Nello spazio di Hardy $H^2$ lo shift è la moltiplicazione per $z$, e gli autovettori dello shift a sinistra sono $1/(1 - w z)$. Una funzione olomorfa limitata sul disco non identicamente nulla è un prodotto di Blaschke moltiplicato per una funzione limitata senza zeri (@prop:sptr-blaschke-factorization).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $T^{*}$ | l'aggiunto di Hilbert di $T$ | @sec:sptr-adjoint |
| $T'$ | l'aggiunto di Banach, l'applicazione duale di $T$ | @sec:sptr-adjoint |
| $\sigma(T)$ | lo spettro di $T$ | @sec:sptr-spectrum |
| $R(z)$ | la risolvente $(z - T)^{-1}$ | @sec:sptr-spectrum |
| $\sigma_p(T)$ | lo spettro puntuale di $T$ | @sec:sptr-spectrum |
| $\sigma_c(T)$ | lo spettro continuo di $T$ | @sec:sptr-spectrum |
| $\sigma_r(T)$ | lo spettro residuo di $T$ | @sec:sptr-spectrum |
| $r(T)$ | il raggio spettrale di $T$ | @sec:sptr-radius |
| $W(T)$ | l'insieme numerico di $T$ | @sec:sptr-self-adjoint |
