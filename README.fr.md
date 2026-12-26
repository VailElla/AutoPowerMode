<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <strong>Français</strong> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

# AutoPowerMode

Version actuelle : v1.3.3

AutoPowerMode est une application dans le panneau système exclusivement pour Windows qui passe automatiquement les plans d’alimentation de Windows en fonction du fait que l’utilisateur actuel utilise activement l’ordinateur.

Les publications GitHub fournissent un petit paquet dépendant du framework Windows x64. Windows doit avoir .NET 8 Desktop Runtime installé. Comme l’application n’est pas signée par code, Windows peut afficher un avertissement « Éditeur inconnu » ; continuez uniquement si vous avez téléchargé le paquet depuis ce dépôt.

L’application démarre directement dans le panneau système. Après le seuil d’inactivité configuré, elle passe au plan d’alimentation d’inactivité, et revient au plan d’alimentation actif lorsque l’entrée clavier ou souris reprend.

## Langue

- Au premier lancement, si Windows est configuré dans une variante du chinois, l’application utilise le chinois simplifié (`zh-*`).
- Pour toutes les autres langues de Windows, l’application utilise l’anglais.
- Ouvrez **Paramètres → Langue** pour choisir **Suivre la langue du système**, **Anglais** ou **Chinois simplifié** à tout moment.
- La préférence sélectionnée est stockée localement dans le fichier de configuration de l’utilisateur actuel.

## Fonctionnalités

- Fonctionne dans le panneau système sans ouvrir une fenêtre principale au démarrage.
- Utilise `GetLastInputInfo` de Windows pour détecter le temps d’inactivité de la souris et du clavier.
- Utilise par défaut un seuil d’inactivité de 1 200 secondes. Les vérifications actives et d’inactivité-plan sont configurables indépendamment de 1 à 60 secondes ; elles se réinitialisent à 30 secondes lorsqu’il y a activité ou lorsqu’elles ne sont pas encore classées, et à 1 seconde après entrée dans le plan d’inactivité afin que les entrées de retour puissent restaurer rapidement le plan actif.
- Propose deux protections d’inactivité indépendantes et facultatives, toutes deux désactivées par défaut : contourner la règle d’inactivité lorsqu’un autre programme déclare `ES_SYSTEM_REQUIRED`, `ES_DISPLAY_REQUIRED` ou `ES_AWAYMODE_REQUIRED`, et la contourner lorsque la fenêtre en premier plan est en plein écran.
- Appelle `powercfg /setactive` uniquement lorsque l’état cible change, puis vérifie le GUID du plan actif avant de signaler un succès.
- Fournit des notifications concises pour la synchronisation de démarrage, les changements réussis, les changements échoués et les modifications externes du plan énergétique.
- Exige deux vérifications consécutives de disponibilité inactive avant de passer au plan inactive, tandis que l’activité utilisateur reprend immédiatement le plan actif.
- Prend en charge pause/redémarrage, changement manuel de plan, protection par override externe, diagnostics, enregistrement de démarrage et activation d’une seule instance.
- Utilise le layout Per-Monitor V2 DPI de 100 % à 250 %, y compris un redimensionnement dynamique sur les écrans, une initialisation de taille adaptée au contenu, un layout à fenêtre étroite empilée avec défilement uniquement vertical, et une barre d’actions inférieure toujours visible.
- Stocke la configuration et les logs de rotation localement dans le répertoire AppData de l’utilisateur actuel.

## Confidentialité

AutoPowerMode ne contient aucun SDK de télémétrie, d’analyse, de publicité, de client API distant, de beacon de mise à jour ou de code d’envoi en arrière-plan. Il ne transmet pas de configuration, de détails de plan de puissance, de diagnostics, de journaux, de noms d’utilisateur, de chemins de fichiers ou d’informations sur le dispositif à ce projet ni à un tiers.

Toute traitement normal est local : détection d’inactivité de Windows, lectures de l’état d’exécution du système, comparaisons entre fenêtres en premier plan et affichages liés au moniteur, `powercfg`, enregistrement de démarrage de l’utilisateur actuel, configuration, diagnostics et journaux. La seule fonctionnalité capable d’ouvrir une destination réseau est le bouton **page de projet GitHub** initié par l’utilisateur, qui demande à Windows d’ouvrir ce répertoire public dans le navigateur par défaut. La copie des diagnostics est également initiée par l’utilisateur et écrit uniquement dans le presse-papiers local.

Les logs sont limités par rotation et nettoient le chemin d’application AppData ainsi que le répertoire exécutable. Les builds de sortie désactivent les symboles de débogage, et les builds GitHub Actions génèrent des archives de sortie à partir du code source sans artefacts de build locaux.

## Structure du projet

```text
AutoPowerMode.sln               Visual Studio / dotnet solution
src/AutoPowerMode/              Application source
  Configuration/               Configuration model and persistence
  Localization/                System-language detection and UI strings
  Models/                       State and data models
  Policies/                     Switching and notification policies
  Services/                     Windows and local-system services
  UI/                           Tray, settings, and diagnostics UI
tests/AutoPowerMode.Tests/      Logic tests
tests/AutoPowerMode.WindowsUi.Tests/ Windows-only Settings UI smoke test
docs/reviews/                   Historical release reviews
archive/                        Git-ignored local build history
```

## Construire et tester

```bash
dotnet build AutoPowerMode.sln --configuration Release
dotnet run --project tests/AutoPowerMode.Tests/AutoPowerMode.Tests.csproj
# Windows only:
dotnet run --project tests/AutoPowerMode.WindowsUi.Tests/AutoPowerMode.WindowsUi.Tests.csproj
```

Les tests de logique couvrent la migration de configuration, la surveillance à deux taux configurable indépendamment, les protections en veille, le choix de langue et la persistance, l’analyse des plans d’alimentation, les politiques de commutateur, les notifications, le formatage DPI, la rotation des journaux et la nettoyage des chemins, l’enregistrement au démarrage, et la protection contre les surrégulations externes. Le test smoke uniquement pour Windows ouvre le formulaire Paramètres localisé et exerce à la fois les formats large et compact.

## Licence et contribution

AutoPowerMode est un logiciel open source publié sous la [Licence MIT](LICENSE).
Les contributions, les signalements de bogues et les pull requests ciblés sont les bienvenus. Voir
[CONTRIBUTING.md](CONTRIBUTING.md) pour le flux de développement et de validation.
Pour les vulnérabilités de sécurité, suivez [SECURITY.md](SECURITY.md) plutôt que
d’ouvrir une issue publique.
