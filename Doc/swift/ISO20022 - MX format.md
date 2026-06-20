# ISO 20022 — format MX (XML)

> Messages **XML** riches en données, progressivement substitués aux MT sur le réseau SWIFT.  
> Norme : **ISO 20022** (modèle en 3 couches : processus métier → modèle logique → syntaxe XML).  
> Glossaire : [glossaire.yaml](../glossaire/glossaire.yaml) · [glossaire.html](../glossaire/glossaire.html) *(consultation)*

## Sources (par fiabilité)

| Priorité | Source | Contenu |
|----------|--------|---------|
| 1 | [ISO 20022 — Catalogue officiel](https://www.iso20022.org/full_catalogue.page) | Définitions, XSD, Message Definition Reports |
| 2 | [ISO 20022 — Business Application Header (BAH)](https://www.iso20022.org/catalogue-messages/additional-content-messages/business-application-header-bah) | Spécification `head.001` |
| 3 | [SWIFT — ISO 20022 Standards](https://www.swift.com/standards/iso-20022/iso-20022-standards) | CBPR+, migration MT→MX |
| 4 | [SWIFT — MyStandards](https://www.swift.com/products/mystandards) | Usage Guidelines (CBPR+, HVPS+), schémas XML |
| 5 | [BNY — ISO 20022 Presentation Module 1 (PDF)](https://www.bny.com/assets/corporate/documents/pdf/iso-20022/presentation-module-1.pdf) | Table d'équivalence MT/MX |

---

## Modèle ISO 20022 — 3 couches

```
┌──────────────────────────────────────────────┐
│  Couche 1 — Processus & concepts métier      │  (indépendant de la syntaxe)
├──────────────────────────────────────────────┤
│  Couche 2 — Modèle logique (messages)        │  Business Components, messages
├──────────────────────────────────────────────┤
│  Couche 3 — Syntaxe                          │  XML (MX), potentiellement JSON/ASN.1
└──────────────────────────────────────────────┘
```

---

## Identification d'un message MX

Contrairement au MT (`MT103`), l'identifiant MX suit la norme ISO :

```
pain.001.001.09
 │    │   │   └── Version (2 chiffres)
 │    │   └────── Variante (3 chiffres)
 │    └────────── Identifiant message (3 caractères)
 └─────────────── Domaine métier (4 lettres)
```

Format général : **`4!a . 3!c . 3!n . 2!n`**

Exemple : **`pacs.008.001.08`** = *FI to FI Customer Credit Transfer*, variante 001, version 08.

---

## Domaines métier principaux (paiements & cash)

| Code | Nom ISO | Sens | Exemples |
|------|---------|------|----------|
| **pain** | Payment Initiation | Client → banque | pain.001 (initiation virement), pain.008 (prélèvement) |
| **pacs** | Payments Clearing & Settlement | Banque ↔ banque | pacs.008 (virement client), pacs.009 (virement FI), pacs.002 (statut) |
| **camt** | Cash Management | Banque → client / investigations | camt.053 (relevé), camt.054 (avis débit/crédit), camt.056 (annulation) |
| **acmt** | Account Management | Gestion de comptes | acmt.001 (ouverture compte) |
| **head** | Business Application Header | En-tête commun | head.001.001.02 (BAH) |

Autres domaines : `semt`, `sese` (titres), `fxtr` (change), `tsmt` (trade finance), etc.

---

## Structure d'un message MX sur le réseau SWIFT

Un message MX transporté via SWIFT n'est **pas** seulement le XML métier : il est encapsulé en plusieurs couches.

```
┌─────────────────────────────────────────────────────────────┐
│  Enveloppe réseau SWIFT (DataPDU / SWIFTNet)                │
│  Routage BIC, sécurité, transport InterAct / FileAct        │
├─────────────────────────────────────────────────────────────┤
│  Enveloppe métier (optionnelle) — ex. BizMsgEnvlp           │
│  nvlp.001.001.02                                            │
├─────────────────────────────────────────────────────────────┤
│  Business Application Header (BAH) — head.001.001.0x        │
│  Fr, To, BizMsgIdr, MsgDefIdr, CreDt, etc.                  │
├─────────────────────────────────────────────────────────────┤
│  Document — message ISO 20022 proprement dit                │
│  pacs.008, pain.001, camt.053…                              │
└─────────────────────────────────────────────────────────────┘
```

### Rôles des composants

| Composant | Namespace type | Rôle |
|-----------|----------------|------|
| **AppHdr** (`head.001`) | `urn:iso:std:iso:20022:tech:xsd:head.001.001.0x` | Métadonnées : émetteur, destinataire, ID message, type |
| **Document** | `urn:iso:std:iso:20022:tech:xsd:pacs.008.001.08` | Payload métier |
| **BizMsgEnvlp** (`nvlp.001`) | Enveloppe ISO | Conteneur parent si AppHdr + Document sont frères |

> Le routage réseau (adresses LT, BIC) est géré par les **enveloppes SWIFT**, pas par le BAH seul.

---

## Business Application Header (BAH) — champs clés

| Élément XML | Description |
|-------------|-------------|
| `Fr` | Émetteur (organisation / BIC) |
| `To` | Destinataire |
| `BizMsgIdr` | Identifiant unique du message métier |
| `MsgDefIdr` | Type de message (`pacs.008.001.08`) |
| `CreDt` | Date/heure de création (ISO 8601) |
| `PssblDplct` | Indicateur de doublon possible |

---

## Structure interne d'un Document (exemple pacs.008)

Les messages XML utilisent des **éléments imbriqués** (pas des tags `:20:`).

> Commentaires `<!-- -->` ajoutés à titre pédagogique — ils ne font **pas** partie d'un message MX réel sur le réseau.

```xml
<?xml version="1.0" encoding="UTF-8"?>                              <!-- Déclaration XML : version 1.0, encodage UTF-8 -->

<env:BizMsgEnvlp xmlns:env="urn:iso:std:iso:20022:tech:xsd:nvlp.001.001.02">
  <!-- Enveloppe métier ISO (nvlp.001) : conteneur parent AppHdr + Document -->

  <env:Hdr>                                                           <!-- Section en-tête de l'enveloppe -->
    <head:AppHdr xmlns:head="urn:iso:std:iso:20022:tech:xsd:head.001.001.02">
      <!-- BAH (Business Application Header) : métadonnées du message métier -->

      <head:Fr>...</head:Fr>                                          <!-- Émetteur (organisation / BIC) -->
      <head:To>...</head:To>                                          <!-- Destinataire -->
      <head:BizMsgIdr>MSG-2024-001</head:BizMsgIdr>                 <!-- Identifiant unique du message métier -->
      <head:MsgDefIdr>pacs.008.001.08</head:MsgDefIdr>              <!-- Type de message ISO (ici virement client interbanque) -->
      <head:CreDt>2024-06-17T10:30:00Z</head:CreDt>                 <!-- Date/heure de création (ISO 8601, UTC) -->
    </head:AppHdr>
  </env:Hdr>

  <env:Doc>                                                           <!-- Section document : payload métier -->
    <pacs:Document xmlns:pacs="urn:iso:std:iso:20022:tech:xsd:pacs.008.001.08">
      <!-- Racine du message pacs.008 v08 — namespace XSD officiel -->

      <pacs:FIToFICstmrCdtTrf>                                        <!-- FI to FI Customer Credit Transfer -->
        <pacs:GrpHdr>                                                 <!-- En-tête de lot (group header) -->
          <pacs:MsgId>MSG-2024-001</pacs:MsgId>                     <!-- ID message (souvent aligné sur BizMsgIdr) -->
          <pacs:CreDtTm>2024-06-17T10:30:00Z</pacs:CreDtTm>         <!-- Date/heure de création du lot -->
          <pacs:NbOfTxs>1</pacs:NbOfTxs>                             <!-- Nombre de transactions dans le lot -->
          <pacs:SttlmInf>...</pacs:SttlmInf>                         <!-- Infos de règlement (mode, compte, date) -->
        </pacs:GrpHdr>

        <pacs:CdtTrfTxInf>                                            <!-- Détail d'une transaction de virement -->
          <pacs:PmtId>...</pacs:PmtId>                               <!-- Identifiants de paiement (EndToEndId, etc.) -->
          <pacs:IntrBkSttlmAmt Ccy="EUR">1000.00</pacs:IntrBkSttlmAmt> <!-- Montant interbancaire + devise (EUR) -->
          <pacs:Dbtr>...</pacs:Dbtr>                                 <!-- Débiteur (donneur d'ordre) -->
          <pacs:Cdtr>...</pacs:Cdtr>                                 <!-- Créditeur (bénéficiaire) -->
        </pacs:CdtTrfTxInf>
      </pacs:FIToFICstmrCdtTrf>
    </pacs:Document>
  </env:Doc>
</env:BizMsgEnvlp>
```

### Blocs logiques récurrents (paiements)

| Bloc XML | Présent dans | Rôle |
|----------|--------------|------|
| `GrpHdr` | pain, pacs | En-tête de lot : ID, date, nombre de transactions |
| `PmtInf` | pain | Informations de paiement (côté initiation) |
| `CdtTrfTxInf` | pacs.008 | Détail d'un virement |
| `RmtInf` | pain, pacs | Informations de remise (facture, référence) |

---

## Usage Guidelines vs standard de base

| Niveau | Contenu | Exemple SWIFT |
|--------|---------|---------------|
| **Message ISO de base** | Schéma XSD générique | `pacs.008.001.08` sur iso20022.org |
| **Usage Guideline (UG)** | Règles réseau : champs obligatoires, cardinalités, codes | **CBPR+** (paiements transfrontaliers), **HVPS+** |
| **Profil institution** | Restrictions propres à une banque | Collections MyStandards des FIs |

> Sur SWIFT, un message est valide ISO mais peut être **rejeté réseau** s'il ne respecte pas CBPR+.

---

## MT vs MX — comparaison

| Critère | MT (ISO 15022) | MX (ISO 20022) |
|---------|----------------|----------------|
| Syntaxe | Texte tagué `{4::20:...}` | XML |
| Identifiant | MT103 | pacs.008.001.08 |
| Taille / richesse | Limitée (~35 car./ligne) | Champs longs, structurés |
| Transport SWIFT | FIN | InterAct, FileAct |
| Validation | User Handbook MT | XSD + Usage Guidelines |
| Outil typique | Parser custom, validateur SWIFT | XPath, XSD, SoapUI |

---

## Équivalences MT → MX (paiements courants)

| MT | MX | Description |
|----|-----|-------------|
| MT103 | pacs.008 | Virement client interbanque |
| MT202 | pacs.009 | Virement entre institutions |
| MT940/950 | camt.053 | Relevé de compte |
| MT910 | camt.054 | Avis de crédit |
| MT900 | camt.054 | Avis de débit |
| MT192/292 | camt.056 | Demande d'annulation |
| MT195/295 | camt.026 / camt.027 / camt.087 | Impossible à appliquer / réclamation |
| MT196/296 | camt.029 | Résolution d'investigation |
| MT101 | pain.001 | Initiation virement (scénario relay CBPR+) |
| — | head.001 | Business Application Header (pas d'équivalent MT) |

---

## Validation & tests

| Méthode | Outil |
|---------|-------|
| Schéma XML (XSD) | `xmllint`, SoapUI, Python `lxml` |
| Usage Guidelines | MyStandards, validateur SWIFT |
| Réseau (ITB) | Alliance Access + Integration Testbed *(abonnement SWIFT)* |
| API REST SWIFT | Portail développeur + Postman *(JSON, pas MX natif)* |

---

## Lien utile ? — SWIFT Knowledge Centre

**URL :** [https://www2.swift.com/knowledgecentre/productcategory#Standards](https://www2.swift.com/knowledgecentre/productcategory#Standards)

| Critère | Évaluation |
|---------|------------|
| **Utilité** | **Oui**, si vous avez un compte **swift.com** actif — point d'entrée vers la doc produit « Standards » (User Handbook, releases, guides) |
| **Accès** | **Restreint** — connexion swift.com requise ; vous avez rencontré des blocages (sanctions / compte inexistant) |
| **Alternative ouverte** | [iso20022.org](https://www.iso20022.org) (catalogue + XSD), pages publiques [swift.com/standards](https://www.swift.com/standards/standards-releases) |
| **Alternative complète SWIFT** | [MyStandards](https://www.swift.com/products/mystandards) — CBPR+, schémas, comparaison de versions *(compte requis)* |

**Conclusion :** le Knowledge Centre est une **porte d'entrée officielle utile** pour la documentation SWIFT Standards, mais **pas accessible** tant que votre compte swift.com n'est pas validé. En attendant, combinez **iso20022.org** (structure MX) et la documentation publique SWIFT sur les standards releases.
