[日本語](README.md) | [English](README.en.md) | **Français**

# TecGihan AI Toolkit

TecGihan AI Toolkit permet aux applications d'IA (Claude Desktop, l'application de bureau ChatGPT, Claude Code et Codex)
de commander les produits de Tec Gihan Co., Ltd. (applications Windows). Il fonctionne sur votre PC et relie l'application
d'IA à nos produits.

Ce dépôt sert uniquement à la distribution. Les programmes d'installation se trouvent dans
[Releases](https://github.com/tecgihan/ai-toolkit/releases). Le code source n'est pas publié.

## Installation

1. Dans [Releases](https://github.com/tecgihan/ai-toolkit/releases), téléchargez le programme d'installation de votre langue :

   | Langue | Fichier |
   |---|---|
   | Français | `TecGihanAIToolkit-<version>-fr.msi` |
   | English | `TecGihanAIToolkit-<version>-en.msi` |
   | 日本語 (japonais) | `TecGihanAIToolkit-<version>.msi` |

   La langue détermine les écrans d'installation, le manuel, les conditions de licence et les messages des outils.
   N'en installez qu'un seul.
2. Vérifiez que le fichier est authentique en comparant son SHA-256 avec la valeur indiquée dans la Release (PowerShell) :

   ```powershell
   Get-FileHash .\TecGihanAIToolkit-<version>-fr.msi -Algorithm SHA256
   ```

3. Ouvrez le programme d'installation. Les droits d'administrateur ne sont pas nécessaires, ni aucun autre logiciel
   comme .NET.
   - Le programme d'installation n'est pas signé numériquement ; Windows affiche donc « Windows a protégé votre ordinateur ».
     Après avoir vérifié que vous avez téléchargé le fichier depuis cette page, cliquez sur « Informations complémentaires »,
     puis sur « Exécuter quand même ».
   - Avant l'installation, lisez les [Conditions de licence](Conditions.txt). Le Toolkit n'est installé que si vous les
     acceptez dans le programme d'installation.
4. Pour relier votre application d'IA, consultez le manuel après l'installation : menu Démarrer → « TecGihan » →
   « Manuel de TecGihan AI Toolkit ».

## Produits pris en charge

| Produit | Version | Vérification par Tec Gihan |
|---|---|---|
| SeatTracer V4 | 4.16.1.0 ou ultérieure | Test de conformité du Toolkit 0.2.0.0 réussi (2026-11) |
| SeatTracer V3 | 3.3.0.0 ou ultérieure | Test de conformité du Toolkit 0.2.0.0 réussi (2026-11, mode simulation). L'étalonnage, l'enregistrement et le déclenchement externe ont aussi été vérifiés avec de vraies unités de mesure |
| Application de correction des données ST | 1.5.0.0 ou ultérieure | Test de conformité du Toolkit 0.2.0.0 réussi (2026-12, y compris une tâche de conversion et son annulation) |
| HapLog (Wearable Contact Sensor System) | 1.1.3 ou ultérieure | Test de conformité du Toolkit 0.2.1.0 réussi (2026-12, deux instances en mode simulation ; aucune non-conformité non plus avec de vrais amplificateurs et calibrateurs). Le réglage du zéro, l'enregistrement et l'étalonnage ont aussi été vérifiés avec de vrais appareils |
| Système de mesure intégré (Integrated Measurement System) | 1.12.0.0 ou ultérieure | Test de conformité du Toolkit 0.2.1.0 réussi (2026-12, deux instances en mode simulation, y compris une tâche d'enregistrement et son annulation) |

Nous mettons à jour cette liste sur cette page lorsque d'autres produits sont pris en charge. Les produits de la liste
s'utilisent sans mettre à jour le Toolkit.

## Configuration requise

- Windows (64 bits). Nous effectuons nos tests sous Windows 11.
- Une version de notre produit qui prend en charge la commande par l'IA (voir la liste ci-dessus).
- Des applications d'IA installées sur votre PC (applications de bureau et CLI). ChatGPT et Claude utilisés dans un
  navigateur Web ne peuvent pas utiliser le Toolkit.

## Informations envoyées aux services d'IA

Le Toolkit et nos produits communiquent uniquement à l'intérieur de votre PC, et le Toolkit n'envoie aucune information
à Tec Gihan. En revanche, l'application d'IA envoie des informations telles que l'état du produit, les valeurs mesurées,
les journaux et les noms de fichiers aux serveurs de son fournisseur d'IA. Décidez si ces informations peuvent être
envoyées selon les règles de votre organisation (article 4 des Conditions de licence).

## Opérations dangereuses

Les opérations dangereuses, comme la mise en mouvement d'un équipement, ne sont pas exécutées immédiatement, même si l'IA
les demande. Elles ne sont exécutées qu'après que vous avez vérifié leur contenu et la sécurité des alentours sur l'écran
du produit et que vous les avez approuvées.

## Conditions de licence et logiciels tiers

- [Conditions de licence](Conditions.txt). Il s'agit d'une traduction ; l'[original japonais](利用条件.txt) prévaut
  (article 13).
- [Mentions relatives aux logiciels tiers](THIRD-PARTY-NOTICES.txt) (également installées dans le dossier `licenses`)
