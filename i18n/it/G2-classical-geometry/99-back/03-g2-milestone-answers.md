---
title: Risposte alla verifica del traguardo
source: content/G2-classical-geometry/99-back/03-g2-milestone-answers.md
source_hash: "fb1a579a"
translator: agent
reviewed_by: ""
---

Queste sono le risposte alla @sec:g2-milestone-check. Dopo ogni risposta, le parentesi indicano le sezioni da rileggere. Va bene anche una dimostrazione diversa, se è corretta.

## Il piano e lo spazio euclideo

1. Il piano ha $3^2 = 9$ punti e $3^2 + 3 = 12$ rette. Ogni retta ha $3$ punti e per ogni punto passano $4$ rette. La retta per $(0, 0)$ e $(1, 2)$ è $y = 2x$, con i punti $(0, 0)$, $(1, 2)$ e $(2, 1)$, poiché $2 \cdot 2 = 4 = 1$ in $\mathbb{F}_3$. Le sue parallele sono $y = 2x + 1$, con i punti $(0, 1)$, $(1, 0)$, $(2, 2)$, e $y = 2x + 2$, con i punti $(0, 2)$, $(1, 1)$, $(2, 0)$. (@sec:hax-finite-models.)
2. Con $\rho_{0, 90^\circ}(z) = iz$ e $\rho_{1, 90^\circ}(w) = 1 + i(w - 1)$ il prodotto è $z \mapsto 1 + i(iz - 1) = -z + 1 - i$, il mezzo giro di centro $(1 - i)/2$. (@sec:ipl-classification e la @sec:ipl-composition.)
3. Sono $1 + 6 + 3 + 8 + 6 = 24$. Sono l'identità, le rotazioni di $\pm 90^\circ$ e di $180^\circ$ attorno ai $3$ assi per le facce, di $\pm 120^\circ$ attorno ai $4$ assi per i vertici e di $180^\circ$ attorno ai $6$ assi per gli spigoli. Il gruppo permuta le quattro diagonali principali, solo l'identità fissa tutte e quattro, e $24 = |S_4|$. (@sec:isp-solid-groups.)
4. In una base di $\Lambda$ la rotazione di angolo $\theta$ ha matrice a interi, quindi la sua traccia $2 \cos \theta$ è uno tra $-2, -1, 0, 1, 2$. Quindi $\theta$ è $\pi$, $2\pi/3$, $\pi/2$, $\pi/3$ oppure $0$. Le traslazioni di un gruppo cristallografico piano formano un reticolo, e la parte lineare di ogni elemento lo manda in sé, quindi nessuna rotazione ha ordine $5$. (@sec:wpg-lattices e la @sec:wpg-wallpaper.)

## Geometria affine e coniche

5. Sì. Il prodotto è $2 \cdot (1/2) \cdot 1 = 1$, quindi per il teorema di Ceva le tre rette si incontrano in un punto. In coordinate baricentriche $P = (0 : 1 : 2)$, $Q = (1 : 0 : 2)$ e $R = (1 : 1 : 0)$. Le rette $AP$, $BQ$ e $CR$ contengono i punti $(x : 1 : 2)$, $(1 : y : 2)$ e $(1 : 1 : z)$, quindi si incontrano in $(1 : 1 : 2) = (A + B + 2C)/4$. (@sec:afg-ceva-menelaus.)
6. La matrice della forma ha righe $(1, 2)$ e $(2, 1)$, con autovalore $3$ su $(1, 1)$ e autovalore $-1$ su $(1, -1)$. Nelle coordinate ruotate $u = (x + y)/\sqrt{2}$ e $v = (x - y)/\sqrt{2}$ l'equazione è $3u^2 - v^2 = 1$, un'iperbole con assi $y = x$ e $y = -x$. Questa è la forma normale euclidea, poiché un'iperbole non richiede $a \ge b$. La dilatazione $u' = \sqrt{3}\, u$ dà la forma normale affine $u'^2 - v^2 = 1$. (@sec:cnq-euclidean e la @sec:cnq-affine.)

## Sfera e piano proiettivo

7. Cinque facce si incontrano in ogni vertice, e la rotazione di $2\pi/5$ attorno all'asse per il vertice le permuta ciclicamente. Quindi ogni angolo del triangolo sferico è $2\pi/5$. Per il teorema di Girard la sua area è $3 \cdot 2\pi/5 - \pi = \pi/5$. Allora $20 \cdot \pi/5 = 4\pi$, l'area di $S^2$. (@sec:sph-area.)
8. Per $q = 3$ ci sono $q^2 + q + 1 = 13$ punti e $13$ rette, con $q + 1 = 4$ punti su ogni retta. La retta è $(1, 0, 1) \times (0, 1, 1) = (-1, -1, 1) = (2, 2, 1)$, quindi è $2x + 2y + z = 0$, con i punti $[1 : 0 : 1]$, $[0 : 1 : 1]$, $[1 : 1 : 2]$ e $[1 : 2 : 0]$. (@sec:rpp-homogeneous e la @sec:rpp-axioms.)
9. Con $(A, B; C, D) = (c - a)(d - b)/((c - b)(d - a))$ si ottiene $(0, 1; 2, 3) = (2 \cdot 2)/(1 \cdot 3) = 4/3$. Per il coniugato armonico, $(0, 1; 2, D) = 2(D - 1)/D = -1$ dà $2D - 2 = -D$, quindi $D = 2/3$. (@sec:pmap-cross-ratio.)

## Il piano iperbolico e il programma di Klein

10. Poiché $\cosh \ln 2 = 5/4$, il teorema di Pitagora iperbolico dà $\cosh c = 25/16$, quindi $c = \operatorname{arcosh}(25/16) \approx 1.016$. L'ipotenusa euclidea è $\sqrt{2} \ln 2 \approx 0.980$, quindi quella iperbolica è più lunga. (@sec:hyb-trigonometry.)
11. In $\mathbb{D}$, $d(0, r) = 2 \operatorname{artanh} r = \ln \frac{1 + r}{1 - r}$, quindi $d(0, 1/2) = \ln 3$. L'applicazione di Cayley $\psi(z) = i(1 + z)/(1 - z)$ manda $0$ in $i$ e $1/2$ in $3i$, e $d(i, 3i) = \ln 3$ in $\mathbb{U}$. L'area del triangolo è il suo difetto, $\pi - \pi/2 - \pi/4 - \pi/6 = \pi/12$. (@sec:pdh-disc, @sec:pdh-half-plane e la @sec:pdh-metric.)
12. La catena è $\mathrm{E}(2) \subset \mathrm{Sim}(2) \subset \mathrm{AGL}_2(\mathbb{R}) \subset \mathrm{PGL}_3(\mathbb{R})$. Le trasformazioni affini sono le trasformazioni proiettive che fissano la retta all'infinito. Le similitudini perdono le distanze, come mostra $x \mapsto 2x$, ma conservano gli angoli e i rapporti tra distanze. Le trasformazioni affini perdono anche gli angoli, come mostra lo scorrimento $(x, y) \mapsto (x + y, y)$, ma conservano il parallelismo e i rapporti su una retta. Le trasformazioni proiettive perdono anche queste, poiché possono spostare la retta all'infinito. Tutti e quattro i gruppi conservano l'incidenza e il birapporto di quattro punti su una retta. (@sec:erl-program e la @sec:erl-hierarchy.)

## Il traguardo

13. Le equazioni $x = y + 1$ e $y = x + 1$ non hanno soluzione, quindi $f$ non fissa alcun punto. Scriviamo $f = \tau_{(1, 1)} \sigma_\ell$, dove $\ell$ è la retta $y = x$ e $\sigma_\ell(x, y) = (y, x)$. Il vettore $(1, 1)$ è parallelo a $\ell$, quindi $f$ è una glissoriflessione con asse $\ell$. Per le rette $m_1 \colon x + y = 0$ e $m_2 \colon x + y = 1$ si ha $\sigma_{m_1}(x, y) = (-y, -x)$ e $\sigma_{m_2}(x, y) = (1 - y, 1 - x)$, quindi $\sigma_{m_2} \sigma_{m_1} = \tau_{(1, 1)}$. Quindi $f = \sigma_{m_2} \sigma_{m_1} \sigma_\ell$. Ogni riflessione ha determinante $-1$, e lo ha anche la parte lineare di $f$, quindi un prodotto di $k$ riflessioni uguale a $f$ ha $k$ dispari. Una sola riflessione ha punti fissi, mentre $f$ non ne ha. Quindi servono tre riflessioni. (@sec:ipl-reflections, @sec:ipl-classification e la @sec:ipl-composition.)
14. L'applicazione $A$ ruota la sfera di $90^\circ$ attorno all'asse $e_3$ e la riflette rispetto all'equatore $x_3 = 0$. Siano $\sigma_a(x) = (x_1, -x_2, x_3)$ e $\sigma_b(x) = (x_2, x_1, x_3)$ le riflessioni rispetto ai piani $x_2 = 0$ e $x_1 = x_2$. Allora $\sigma_b \sigma_a e_1 = e_2$, $\sigma_b \sigma_a e_2 = \sigma_b(-e_2) = -e_1$ e $\sigma_b \sigma_a e_3 = e_3$, quindi $\sigma_b \sigma_a$ è la rotazione di $90^\circ$. Con $\sigma_3(x) = (x_1, x_2, -x_3)$ si ottiene $A = \sigma_3 \sigma_b \sigma_a$. Come nella Domanda 13, $\det A = -1$, e $A$ non fissa alcun punto di $S^2$, poiché i suoi autovalori sono $i$, $-i$ e $-1$. Quindi servono tre riflessioni. (@sec:sph-isometries.)
15. Con $\cosh \ln 2 = 5/4$ e $\sinh \ln 2 = 3/4$, la matrice $A = r_{e_2} B_{\ln 2}$ ha righe $(5/4, 0, 3/4)$, $(0, -1, 0)$ e $(3/4, 0, 5/4)$. I punti della retta $x_2 = 0$ sono $p(s) = (\sinh s, 0, \cosh s)$. Allora $B_{\ln 2}\, p(s) = p(s + \ln 2)$ e $r_{e_2}$ fissa $p(s)$, quindi $A\, p(s) = p(s + \ln 2)$. Un punto fisso $x$ di $A$ soddisfa $x_2 = -x_2$, quindi appartiene a questa retta, e $A$ lo sposta. Quindi $A$ è una glissoriflessione con asse questa retta. Per scrivere $B_{\ln 2}$ come prodotto di riflessioni, poniamo $y = B_{\ln 2}\, e_3 = (3/4, 0, 5/4)$. Allora $\langle e_3 - y, e_3 - y \rangle = 9/16 - 1/16 = 1/2$, quindi $r_n$ con $n = \sqrt{2}\, (3/4, 0, 1/4)$ scambia $e_3$ e $y$, e $r_{e_1}$ fissa $e_3$. Quindi $G = B_{\ln 2}^{-1} r_n r_{e_1}$ ha determinante $1$ e fissa $e_3$ e $e_2$, quindi $G = I$. Allora $B_{\ln 2} = r_n r_{e_1}$ e $A = r_{e_2} r_n r_{e_1}$. Come prima, $\det A = -1$ e $A$ non fissa alcun punto, quindi servono tre riflessioni. (@sec:hyb-lorentz-group e la @sec:hyb-classification.)
