# Traduction française du lanceur Craft

Ce dépôt contient un catalogue français mis à jour pour **ArtCraft Launcher 0.21.0**. Il améliore plus de 350 entrées du fichier `fr.tsv` officiel, dont les réglages, les versions de développement, les polices et les connexions MCP. Les noms des applications et des services restent inchangés.

Le catalogue a été vérifié avec les 41 tests de traduction du projet. Il ne contient aucun binaire ni élément de marque. C'est une contribution indépendante basée sur [ArtCraft Launcher](https://github.com/storytold/craft-launcher) ; elle n'est pas une version officielle du logiciel.

## Utilisation

1. Récupérer le code source de la version 0.21.0 d'ArtCraft Launcher.
2. Remplacer `crates/ui-egui/src/i18n/fr.tsv` par le fichier de ce dépôt.
3. Exécuter `cargo test -p artcraft-launcher-ui-egui i18n --locked`, puis `cargo build --release -p artcraft-launcher --locked`.
4. Dans le lanceur, choisir **Réglages → Général → Langue → Français**.

Une mise à jour officielle du lanceur peut ajouter des textes à traduire. Ce catalogue est associé à la version indiquée ci-dessus et doit être revérifié pour chaque nouvelle version.

## Licence et attribution

Le code source d'ArtCraft Launcher est sous licence MIT ou Apache 2.0, au choix. Le catalogue français est fourni dans les mêmes conditions. Les noms et les marques ArtCraft ne sont pas inclus dans ce dépôt ; leurs conditions distinctes figurent dans [la licence des marques du projet](https://github.com/storytold/craft-launcher/blob/main/docs/brand/LICENSE-brand.txt).
