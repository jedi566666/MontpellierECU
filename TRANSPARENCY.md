# Transparency

## 2026-12-11 · Base 8453

**FR** Le solde de l’adresse de déploiement représente 47,64 % de l’offre au bloc étudié. Un reçu provient de cette adresse. Trois autres proviennent d’une même adresse distincte, d’attribution inconnue. Un même hash comprend un achat et une vente dans deux pools. BaseScan et Blockscout ont répondu HTTP 403.

**EN** The deployment address held 47.64% of supply at the sampled block. One receipt originated from that address. Three others came from a single different address whose ownership is unknown. One hash covers a buy and a sell in two pools. BaseScan and Blockscout returned HTTP 403.

**OC** L’adreça de desplegament teniá 47,64 % de l’ofèrta al blòt estudiat. Un recebut proven d’aquela adreça. Tres autres venon d’una meteissa autra adreça de proprietari desconegut. Un meteis hash compren una crompa e una venda dins doas pools. BaseScan e Blockscout an respondut HTTP 403.

**FR** Automatisation proposée pour GitHub Actions sur dépôt public, en lecture seule. Collecte quotidienne, pagination, contrôle du réseau et du jeton, dédoublonnage par identifiant de pool. Sur 429 respecter Retry-After, limiter les reprises, conserver le dernier instantané valide et signaler son âge au-delà de 48 h. Soumettre les différences à revue.

**EN** Proposed read-only collection in GitHub Actions on a public repository. Poll daily, paginate, validate chain and token, deduplicate by pool ID. On 429 honor Retry-After, bound retries, preserve the last valid snapshot and flag age above 48 hours. Submit changes for review.

**OC** Collecta prepausada en lectura sola amb GitHub Actions dins un depaus public. Cada jorn, percórrer las paginas, verificar la cadena e lo jeton e comptar cada identificant de pool un sol còp. En cas de 429, respectar Retry-After, limitar las represas, conservar lo darrièr estat valid e senhalar se passa 48 oras. Sometre los cambiaments a revista.

[Sources UTC · JSON](data/market-snapshot.json) · [Pools](data/pools.json)
