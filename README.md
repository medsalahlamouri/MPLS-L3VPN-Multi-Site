# MPLS L3VPN Multi-Site

Émulation d'un **backbone opérateur MPLS** (P / PE / Route Reflector, OSPF, LDP, MP-BGP VPNv4) interconnectant **deux entreprises clientes isolées par VRF**, avec un **LAN campus multi-VLAN** et des **pare-feu OPNsense** sur les sites de l'entreprise ROBONEX — réalisé sous **GNS3**.

![Architecture](docs/architecture.png)

**Mots-clés :** `MPLS` · `L3VPN` · `VRF` · `MP-BGP` · `VPNv4` · `Route Reflector` · `OSPF` · `LDP` · `Cisco IOS` · `vIOS-L2` · `OPNsense` · `VLAN` · `EtherChannel` · `VTP` · `DHCP Relay` · `GNS3` · `Service Provider` · `Multi-Site`

---

## Points clés

- **Backbone MPLS opérateur** : 4 routeurs P en anneau, 4 routeurs PE, 1 Route Reflector dédié.
- **IGP OSPF (area 0)** + **LDP** pour la distribution des labels sur les loopbacks.
- **MP-BGP VPNv4** avec **Route Reflector** : une seule session iBGP par PE au lieu d'un maillage complet.
- **Deux VPN L3 isolés** : VRF `robonex` et VRF `meta` (RD / Route-Target distincts) — aucun trafic croisé possible.
- **OSPF PE–CE par VRF** avec redistribution bidirectionnelle OSPF ⇄ MP-BGP.
- **LAN campus ROBONEX (Nabeul & Tunis)** : 6 VLAN, switch L3 (routage inter-VLAN par SVI), switches d'accès en EtherChannel (PAgP / LACP), VTP.
- **Pare-feu OPNsense** par site : filtrage LAN ⇄ WAN, DHCP par VLAN (Kea) avec relais sur le switch L3, routes statiques.

---

## Topologie

| Rôle | Équipements | Plateforme |
|---|---|---|
| Routeurs P (cœur) | P1, P2, P3, P4 | Cisco c7200 — IOS 15.3(3)XB12 |
| Routeurs PE (bordure opérateur) | PE1, PE2, PE3, PE4 | Cisco c7200 — IOS 15.3(3)XB12 |
| Route Reflector | RR | Cisco c7200 — IOS 15.3(3)XB12 |
| Routeurs CE | ROBONEX-NABEUL, ROBONEX-TUNIS, META-NABEUL, META-TUNIS | Cisco c7200 — IOS 15.3(3)XB12 |
| Pare-feu | FIREWALL (Nabeul), FIREWALL1 (Tunis) | OPNsense 26.1 |
| Switches L3 (distribution) | MLS (Nabeul), MLS1 (Tunis) | Cisco vIOS-L2 |
| Switches L2 (accès) | S1, S2 (Nabeul) — S3, S4 (Tunis) | Cisco vIOS-L2 |
| Postes | 22 VPCS + 2 nœuds Cloud (VLAN 99, accès d'administration) | VPCS / GNS3 Cloud |

### Rattachement PE — CE — VRF

| PE | CE | Client | Site | VRF | RD | Route-Target |
|---|---|---|---|---|---|---|
| PE1 | ROBONEX-TUNIS | ROBONEX | Tunis | `robonex` | 100:1 | 100:100 |
| PE2 | ROBONEX-NABEUL | ROBONEX | Nabeul | `robonex` | 100:1 | 100:100 |
| PE2 | META-NABEUL | META | Nabeul | `meta` | 100:2 | 100:200 |
| PE4 | META-TUNIS | META | Tunis | `meta` | 100:2 | 100:200 |
| PE3 | — | — | — | (réservé extension) | — | — |

---

## Plan d'adressage (résumé)

| Segment | Réseau |
|---|---|
| Liens backbone (P / PE / RR) | `10.0.0.0/24` découpé en /30 |
| Loopbacks backbone | P1–P4 `1.1.1.1`–`4.4.4.4`, PE1–PE4 `11.11.11.11`–`44.44.44.44`, RR `1.2.3.4` |
| Liens PE–CE ROBONEX | `172.16.10.0/30` (Nabeul), `172.16.10.4/30` (Tunis) |
| Liens PE–CE META | `172.16.20.0/30` (Nabeul), `172.16.20.4/30` (Tunis) |
| Loopbacks CE | ROBONEX `100.100.100.100` / `200.200.200.200`, META `110.110.110.110` / `220.220.220.220` |
| CE ⇄ OPNsense | `192.168.10.0/24` (Nabeul), `192.168.20.0/24` (Tunis) |
| OPNsense ⇄ switch L3 | `192.168.11.0/24` (Nabeul), `192.168.22.0/24` (Tunis) |
| LAN ROBONEX Nabeul | `10.10.0.0/16` — VLAN 10 `10.10.1.0/24`, VLAN 20–99 `10.10.<vlan>.0/24` |
| LAN ROBONEX Tunis | `10.20.0.0/16` — VLAN `10.20.<vlan>.0/24` |

| VLAN | Nom | Usage |
|---|---|---|
| 10 | SERVERS | Serveurs |
| 20 | IT | Équipes techniques |
| 30 | RH | Ressources humaines |
| 40 | FINANCE | Finance |
| 50 | DIRECTION | Direction |
| 99 | MANAGEMENT | Administration des équipements |
| 999 | NATIVE | VLAN natif des trunks |

Le plan complet, interface par interface, est détaillé dans la [documentation technique (PDF)](docs/documentation-technique.pdf).

---

## Structure du dépôt

```
MPLS-L3VPN-Multi-Site/
├── README.md
├── LICENSE
├── docs/
│   ├── architecture.png             # schéma de la topologie (rendu du projet GNS3)
│   └── documentation-technique.pdf  # conception, configuration et tests
└── configs/
    ├── routeurs/   # startup-config des 13 routeurs (P, PE, RR, CE)
    ├── switchs/    # running-config des 6 switches vIOS-L2
    ├── pare-feu/   # config.xml OPNsense (secrets retirés)
    └── vpcs/       # startup.vpc des postes
```

> Les fichiers `config.xml` OPNsense ont été **assainis** : hash du mot de passe, clé privée du certificat et clé pré-partagée IPsec sont remplacés par `***RETIRE***`.

---

## Reproduire le lab

**Prérequis**

- GNS3 2.2.x + GNS3 VM (8 vCPU et ~12 Go de RAM recommandés pour tout lancer ; la virtualisation imbriquée / KVM accélère fortement vIOS et OPNsense).
- Images (non fournies, licences éditeurs) :
  - `c7200-adventerprisek9-mz.153-3.XB12.image` (Cisco IOS)
  - `vios_l2-adventerprisek9-m.ssa.high_iron_20200929.qcow2` (Cisco vIOS-L2)
  - `OPNsense-26.1.2-nano-amd64.img` (OPNsense)

**Méthode**

1. Recréer la topologie selon le schéma (`docs/architecture.png`).
2. Appliquer les configurations de `configs/` sur chaque équipement (routeurs et switches : copier-coller en mode configuration ; OPNsense : *System → Configuration → Backups → Restore*, puis redéfinir le mot de passe et le certificat).
3. Démarrer d'abord le backbone (P, RR, PE), puis les CE, les pare-feu, les switches et les postes.

---

## Validation

| Test | Commande | Résultat attendu |
|---|---|---|
| Voisinage OSPF backbone | `show ip ospf neighbor` (P / PE / RR) | Voisins en FULL |
| Sessions LDP / labels | `show mpls ldp neighbor`, `show mpls forwarding-table` | Sessions établies, LFIB peuplée |
| MP-BGP VPNv4 | `show bgp vpnv4 unicast all summary` (PE) | Session établie avec le RR, préfixes reçus |
| OSPF PE–CE | `show ip ospf neighbor` (CE) | Voisin PE en FULL |
| VPN ROBONEX | `ping 200.200.200.200 source 100.100.100.100` (ROBONEX-NABEUL) | 100 % |
| VPN META | `ping 220.220.220.220 source 110.110.110.110` (META-NABEUL) | 100 % |
| Isolation des VPN | `ping 220.220.220.220 source 100.100.100.100` (ROBONEX-NABEUL) | 0 % (attendu) |
| Inter-sites de bout en bout | ping / traceroute PC Nabeul → PC Tunis | Succès via pare-feu, CE et backbone |
| Routage inter-VLAN | ping VLAN 30 → VLAN 40 (même site) | Succès via les SVI du switch L3 |

---

## Licence

Distribué sous licence MIT — voir [LICENSE](LICENSE).

**Auteur :** Mohamed Salah Lamouri
