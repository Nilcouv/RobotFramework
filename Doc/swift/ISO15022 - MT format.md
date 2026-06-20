# ISO 15022 — format MT (SWIFT FIN)

> Messages texte, structurés par **tags**, transportés historiquement via le service **FIN** de SWIFT.  
> Norme : **ISO 15022** (évolution des formats SWIFT propriétaires des années 1970).  
> Glossaire : [glossaire.yaml](../glossaire/glossaire.yaml) · [glossaire.html](../glossaire/glossaire.html) *(consultation)*

## Sources (par fiabilité)

| Priorité | Source | Contenu |
|----------|--------|---------|
| 1 | [SWIFT — Design / Standards](https://www.swift.com/ordering-support/developer-resource-centre/design/standards) | Vue officielle MT vs MX |
| 2 | [SWIFT — Standards Releases](https://www.swift.com/standards/standards-releases) | MT User Handbook, règles de validation |
| 3 | [SWIFT — MyStandards](https://www.swift.com/products/mystandards) | Spécifications MT complètes (accès compte) |
| 4 | [ISO 15022 — Data Field Dictionary](https://www.iso15022.org/) | Dictionnaire de champs (référence ISO) |
| 5 | Documentation technique tierce (neapay, Wikipedia) | Illustrations pédagogiques — à recouper avec le User Handbook |

---

## Identification d'un message MT

```
MT + 3 chiffres  →  MT103, MT202, MT940
 │    │ │ │
 │    │ │ └── Type (message précis)
 │    └──┴──── Groupe
 └─────────── Catégorie métier (1er chiffre)
```

Exemple **MT304** : catégorie `3` (Trésorerie), groupe `0`, type `4` (notification).

---

## Structure globale — 5 blocs

Un message MT est une chaîne texte composée de **5 blocs** délimités par des accolades `{n:...}` :

```
{1: Basic Header Block}        ← routage réseau (obligatoire)
{2: Application Header Block}  ← type de message, sens, destinataire (obligatoire)
{3: User Header Block}         ← services optionnels (urgence, référence, etc.)
{4: Text Block}                ← données métier (cœur du message)
{5: Trailer Block}             ← intégrité / sécurité (MAC, CHK)
```

### Schéma

```
┌─────────────────────────────────────────────────────────┐
│  Bloc 1 — Basic Header (fixe, 25 car. pour FIN)         │
│  Application ID + Service ID + BIC émetteur + session   │
├─────────────────────────────────────────────────────────┤
│  Bloc 2 — Application Header (fixe)                     │
│  Input (I) ou Output (O) + type MT + BIC destinataire   │
├─────────────────────────────────────────────────────────┤
│  Bloc 3 — User Header (optionnel)                       │
│  Tags de service : {113:...} urgence, {108:...} ref.    │
├─────────────────────────────────────────────────────────┤
│  Bloc 4 — Text Block (variable)                         │
│  Champs tagués :20:, :32A:, :50K:, séquences :16R:/:16S:  │
├─────────────────────────────────────────────────────────┤
│  Bloc 5 — Trailer                                       │
│  {MAC:...} {CHK:...}                                     │
└─────────────────────────────────────────────────────────┘
```

---

## Détail des blocs

### Bloc 1 — Basic Header `{1:}`

Informations de routage sur le réseau SWIFT.

| Position | Élément | Exemple | Description |
|----------|---------|---------|-------------|
| 1 | Application ID | `F` | `F` = FIN (paiements), `A`/`L` = GPA |
| 2-3 | Service ID | `01` | `01` = FIN/GPA, `21` = ACK/NAK |
| 4-15 | LT Address | `BANKBEBBAXXX` | BIC + code terminal logique (12 car.) |
| 16-25 | Session & seq. | `1234567890` | Numéro de session + séquence |

Exemple : `{1:F01BANKBEBBAXXX1234567890}`

### Bloc 2 — Application Header `{2:}`

| Type | Préfixe | Contenu |
|------|---------|---------|
| **Input** (émission) | `I` | `I` + type MT (3 ch.) + adresse destinataire + priorité + délai |
| **Output** (réception) | `O` | `O` + type MT + heure I/O + date + adresse + session + numéro |

Exemple input : `{2:I103BANKDEFFXXXXN}`

### Bloc 3 — User Header `{3:}` (optionnel)

Blocs imbriqués `{tag:valeur}` pour services réseau.

Exemple : `{3:{113:URGT}{108:REF123456}}`

| Tag courant | Usage |
|-------------|-------|
| `{108:}` | Référence utilisateur (MUR) |
| `{113:}` | Code de service bancaire (ex. URGT, SEPA) |
| `{119:}` | Code d'identification de service |

### Bloc 4 — Text Block `{4:}` (données métier)

- Délimité par `{4:` au début et `-}` à la fin.
- Champs séparés par **CRLF** (`\r\n`).
- Ordre des champs **imposé** par le type de message (User Handbook).
- Chaque champ : `:TAG:contenu` ou `:TAG:qualifiant//données`.

#### Types de champs (ISO 15022)

| Type | Syntaxe | Description |
|------|---------|-------------|
| **Discret** | `:16R:GENL` | Sens fixe pour tous les messages (délimiteurs de bloc) |
| **Générique** | `:98A::SETT//20240617` | Tag + qualifiant + données réutilisables |

#### Tags de structure (séquences / blocs)

| Tag | Rôle |
|-----|------|
| `:16R:NAME` | Début de bloc / séquence nommée |
| `:16S:NAME` | Fin de bloc / séquence |
| `:15A:`, `:15B:`… | Délimiteurs de sous-séquences |

#### Notation de format (User Handbook)

```
:32A:  →  tag 32, option A
Format 6!n3!a15d  →  6 chiffres date + 3 lettres devise + montant
```

| Symbole | Signification |
|---------|---------------|
| `n` | Numérique |
| `a` | Alphabétique |
| `x` | Alphanumérique |
| `d` | Séparateur décimal (virgule) |
| `6!n` | Exactement 6 chiffres |
| `16x` | Jusqu'à 16 caractères alphanumériques |

### Bloc 5 — Trailer `{5:}`

Contrôles d'intégrité et d'authentification.

Exemple : `{5:{MAC:ABCDEF12}{CHK:123456789ABC}}`

---

## Catégories de messages MT

| Catégorie | Plage | Domaine | Exemples |
|-----------|-------|---------|----------|
| 0 | MT0xx | Messages système | ACK/NAK |
| 1 | MT1xx | Paiements client & chèques | **MT103** (virement client), MT101 |
| 2 | MT2xx | Transferts entre institutions | **MT202** (virement interbanque) |
| 3 | MT3xx | Marchés de trésorerie (FX, MM) | MT300 (confirmation change) |
| 4 | MT4xx | Encaissement & lettres de caisse | MT400 |
| 5 | MT5xx | Marchés de titres | MT502, MT537 |
| 6 | MT6xx | Trésorerie — métaux & syndications | MT600 |
| 7 | MT7xx | Crédits documentaires & garanties | MT700, MT707 |
| 8 | MT8xx | Chèques de voyage | MT800 |
| 9 | MT9xx | Gestion de trésorerie & relevés | **MT940**, MT942, MT950 |
| n | MTn92/99 | Messages communs (annulation, libre) | MT192, MT199 |

---

## Exemple simplifié — MT103

> Commentaires `#` ajoutés à titre pédagogique — ils ne font **pas** partie du message SWIFT réel.

```
{1:F01SENDERBICXXXX1234567890}          # Bloc 1 — Basic Header : routage réseau
                                        #   F    = Application FIN (paiements)
                                        #   01   = Service FIN/GPA
                                        #   SENDERBICXXXX = BIC émetteur + terminal logique (12 car.)
                                        #   1234567890 = n° session (4) + n° séquence (6)

{2:I103RECEIVERBICXXXXN}                # Bloc 2 — Application Header (message émis)
                                        #   I    = Input (envoi)
                                        #   103  = type MT103 (virement client unique)
                                        #   RECEIVERBICXXXX = adresse logique destinataire
                                        #   N    = priorité normale

{3:{113:URGT}{108:REF001}}              # Bloc 3 — User Header (optionnel)
                                        #   113:URGT  = code service bancaire « urgent »
                                        #   108:REF001 = référence utilisateur (MUR)

{4:                                     # Bloc 4 — Text Block : données métier
:20:REFERENCE123                        #   :20: = référence de transaction (unique côté émetteur)
:23B:CRED                               #   :23B: = type opération bancaire (CRED = crédit/virement)
:32A:240617EUR1000,00                   #   :32A: = date valeur (YYMMDD) + devise ISO + montant
:50K:/BE68539007547034                  #   :50K: = donneur d'ordre (K = compte IBAN + nom/adresse)
CLIENT NAME                             #       lignes 2-3 : nom et ville du donneur d'ordre
BRUSSELS
:59:/DE89370400440532013000             #   :59: = bénéficiaire (compte + nom/adresse)
BENEFICIARY NAME
BERLIN
:71A:SHA                                #   :71A: = répartition des frais (SHA = partagés)
-}                                      # Fin du bloc 4 (tiret obligatoire)

{5:{MAC:ABCDEF12}{CHK:123456789ABC}}    # Bloc 5 — Trailer : authentification (MAC) + checksum (CHK)
```

| Champ | Rôle |
|-------|------|
| `:20:` | Référence de transaction |
| `:23B:` | Code opération bancaire |
| `:32A:` | Date / devise / montant |
| `:50K:` | Donneur d'ordre (K = compte + adresse) |
| `:59:` | Bénéficiaire |
| `:71A:` | Code frais (SHA, OUR, BEN) |

---

## Contraintes notables

- Format **texte** (pas XML), taille limitée (~10 000 caractères selon contexte).
- Champs **rigides** : longueurs courtes (souvent 35 caractères par ligne).
- Validation réseau : syntaxe, ordre des champs, présence conditionnelle.
- En migration vers ISO 20022, nombreux MT ont un équivalent MX (voir [ISO20022 - MX format](ISO20022%20-%20MX%20format.md)).

---

## Équivalences MT → MX (paiements courants)

| MT | MX (ISO 20022) | Usage |
|----|----------------|-------|
| MT103 | pacs.008 | Virement client interbanque |
| MT202 | pacs.009 | Virement entre institutions |
| MT940/950 | camt.053 | Relevé de compte |
| MT910 | camt.054 | Avis de crédit |
| MT192/292 | camt.056 | Demande d'annulation |
| MT196/296 | camt.029 | Clôture d'investigation |

**Références vérifiées pour les équivalences MT ↔ MX :**

| Source | Accès | Note |
|--------|-------|------|
| [MyStandards — Translation Portal / CBPR+](https://www.swift.com/products/mystandards) | Compte swift.com | Source **officielle et à jour** des tables d'équivalence |
| [SWIFT — Translation services (FAQ)](https://www.swift.com/standards/iso-20022/iso-20022-faqs/translation-services) | Public | Décrit le service de traduction in-flow MT↔MX |
| [ISO 20022 Community Readiness Deck (PDF)](https://www.swift.com/sites/default/files/files/iso-20022-community-readiness-deck_202412_final.pdf) | Public | Table partielle CBPR+ (pacs.008 ↔ MT103, etc.) |
| [BNY — ISO 20022 Presentation Module 1 (PDF)](https://www.bny.com/assets/corporate/documents/pdf/iso-20022/presentation-module-1.pdf) | Public | Table d'équivalence pédagogique |

---

## Outils de test

| Outil | Usage MT |
|-------|----------|
| **SoapUI** | Parsing, assertions XPath si encapsulé XML ; plutôt adapté au XML |
| **Validateur SWIFT / MyStandards** | Validation syntaxe et sémantique officielle |
| **Robot Framework** | Automatisation de tests sur fichiers `.fin` / payloads extraits |
