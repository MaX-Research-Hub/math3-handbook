---
title: Riepilogo
source: content/G2-classical-geometry/11-disc-half-plane/summary.md
source_hash: "870687b0"
translator: agent
reviewed_by: ""
---

- L'inversione rispetto a una circonferenza trasforma le circonferenze generalizzate in circonferenze generalizzate (@thm:pdh-inversion-circles), conserva gli angoli e inverte l'orientamento (@thm:pdh-inversion-angles). In forma complessa è $z \mapsto a + r^2/(\overline{z} - \overline{a})$ (@prop:pdh-inversion-complex) e fissa ogni circonferenza ortogonale alla sua (@thm:pdh-orthogonal-fixed).
- Il gruppo delle inversioni è formato dalle applicazioni di Möbius $z \mapsto (az + b)/(cz + d)$ e dalle loro coniugate (@thm:pdh-inversive-mobius). Tre punti fissano un'applicazione di Möbius e quattro punti sono su una circonferenza generalizzata quando il loro birapporto è reale (@prop:pdh-three-points).
- La proiezione da $(0, 0, -1)$ porta l'iperboloide sul disco di Poincaré (@def:pdh-disc), con gli angoli veri. Le sue rette sono diametri e archi ortogonali alla circonferenza unitaria, le sue riflessioni sono inversioni (@thm:pdh-disc-isometric) e le sue isometrie sono $e^{i\theta}(z - a)/(1 - \overline{a} z)$ e le loro coniugate (@thm:pdh-disc-isometries).
- L'applicazione di Cayley porta il disco nel semipiano (@prop:pdh-cayley-map), dove $\cosh d = 1 + |z - w|^2/(2 \operatorname{Im} z \operatorname{Im} w)$ (@thm:pdh-distance-half-plane). Le isometrie sono $\mathrm{PSL}_2(\mathbb{R})$ e le applicazioni con determinante negativo in $\overline{z}$ (@thm:pdh-half-plane-isometries) e la distanza è $|\ln|$ di un birapporto (@prop:pdh-distance-cross-ratio).
- L'elemento di lunghezza $|dz|/y$ rende i segmenti le curve più brevi (@thm:pdh-geodesics-shortest). L'area di un triangolo è il suo difetto (@thm:pdh-area-defect) e un triangolo ideale ha area $\pi$ (@prop:pdh-ideal-area).
- Le circonferenze iperboliche sono circonferenze euclidee (@thm:pdh-circles), con lunghezza $2\pi \sinh r$ (@prop:pdh-circumference). Gli orocicli e le curve equidistanti sono circonferenze che toccano il bordo o lo incontrano agli estremi di una retta (@def:pdh-horocycle, @def:pdh-equidistant).
- Le tassellazioni regolari $\{p, q\}$ esistono esattamente quando $1/p + 1/q < 1/2$ (@thm:pdh-tilings). L'@alg:pdh-geodesic e l'@alg:pdh-tiling li disegnano per riflessioni.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\iota_C$, $\iota_{a,r}$ | l'inversione rispetto alla circonferenza $C$, o rispetto alla circonferenza di centro $a$ e raggio $r$ | @sec:pdh-inversion |
| $(A, B, C)$ | la terna della circonferenza generalizzata $A\lvert z\rvert^2 + \overline{B} z + B \overline{z} + C = 0$ | @sec:pdh-inversion |
| $(z_1, z_2; z_3, z_4)$ | il birapporto di quattro numeri complessi | @sec:pdh-inversive-group |
| $\mathbb{D}$ | il disco di Poincaré | @sec:pdh-disc |
| $\sigma$ | la proiezione di $\mathbf{H}^2$ su $\mathbb{D}$ | @sec:pdh-disc |
| $C_n$ | la terna della retta $\sigma(L_n)$ | @sec:pdh-disc |
| $\varphi_a$ | l'isometria $z \mapsto (z - a)/(1 - \overline{a} z)$ di $\mathbb{D}$ | @sec:pdh-disc |
| $\mathbb{U}$ | il semipiano superiore | @sec:pdh-half-plane |
| $\psi$ | l'applicazione di Cayley $z \mapsto i(1 + z)/(1 - z)$ | @sec:pdh-half-plane |
