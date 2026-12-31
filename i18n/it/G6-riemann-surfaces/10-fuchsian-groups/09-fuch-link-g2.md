---
title: "Collegamento: tassellazioni"
source: content/G6-riemann-surfaces/10-fuchsian-groups/09-fuch-link-g2.md
source_hash: "2fafa934"
translator: agent
reviewed_by: ""
---

Questa sezione è per chi legge G2. Il resto del volume non la usa.

## Le tassellazioni di G2 e i loro gruppi {#sec:fuch-link-g2-tilings link=G2}

G2 studia il disco come geometria con rette, angoli e movimenti. La sua formula per l'area dei triangoli (@thm:pdh-area-defect) è la nostra @prop:fuch-triangle-area. I nostri automorfismi di $\mathbb{D}$ sono i movimenti di G2 che conservano l'orientamento.

Per il @thm:pdh-tilings la tassellazione regolare $\{ p, q \}$ della @def:pdh-regular-tiling esiste esattamente quando $\frac{1}{p} + \frac{1}{q} < \frac{1}{2}$. Questa è la condizione della @prop:fuch-triangle-groups per i numeri $2$, $p$, $q$. Le rette dal centro di una piastrella ai suoi vertici e ai punti medi dei suoi lati dividono la piastrella in $2p$ triangoli con angoli $\frac{\pi}{2}$, $\frac{\pi}{p}$, $\frac{\pi}{q}$. Quindi $\Delta(2, p, q)$ è formato dagli automorfismi di $\mathbb{D}$ che conservano la tassellazione. Gli ottagoni della @fig:fuch-opening formano $\{ 8, 8 \}$, con $16$ triangoli in ogni piastrella, e gli ettagoni formano $\{ 7, 3 \}$, con $14$.

I gruppi nell'@exr:pdh-fuchsian sono generati da riflessioni. I prodotti di un numero pari di queste riflessioni formano un sottogruppo di indice $2$, il gruppo $\Delta(l, m, n)$ della Sezione 10.4. Quindi un singolo triangolo è una piastrella per il gruppo con riflessioni, mentre per il gruppo fuchsiano servono due triangoli. I domini fondamentali dei gruppi cristallografici piani nella @def:wpg-fundamental-domain coincidono con i nostri, ma l'area si comporta diversamente. Un gruppo cristallografico piano si può riscalare, quindi la sua piastrella può avere qualsiasi area. Per la @prop:fuch-least-area l'area di una piastrella compatta di un gruppo fuchsiano è almeno $\frac{\pi}{21}$, e per il @thm:fuch-area le aree assumono solo i valori dati dalle segnature.
