<p align="center">
  <b>
    Ici, vous allez apprendre à utiliser i18nDotPropertiesGUI en tant qu'utilisateur final, un traducteur.<br>
    <a href="https://github.com/ClementGre/i18nDotPropertiesGUI/wiki/Home">Read english version</a>
  </b>
</p>

## Première étape : télécharger l'application
Vous pouvez télécharger i18nDotPropertiesGUI [ici](https://github.com/ClementGre/i18nDotPropertiesGUI/releases/latest). En bas de la page, en dessous de la section déroulante "Assets", vous pourrez télécharger le fichier correspondant à votre système d'exploitation.

***Attention:** Il y a des instructions spéciales pour l'installation MacOSX*

## Comment utiliser l'application

### Charger les fichiers .properties

Dans ce panneau, vous pouvez sélectionner tous les fichiers de traductions que vous souhaitez utiliser :

![Files Chooser Panel](https://raw.githubusercontent.com/ClementGre/i18nDotPropertiesGUI/master/images/translations-files-panel.png)

- Source translation: il s'agit d'un fichier de traduction source, un fichier déjà traduit que vous utiliserez comme exemple pour créer les nouvelles traductions.
- Alternative translation: presque la même chose que ``source translation``, vous pouvez l'utiliser pour afficher en plus une autre traduction connue pour vous aider.
- Target translation: ceci est le fichier de traduction que vous allez créer, vous pouvez juste créer un fichier ``xx_xx.properties``, et l'ouvrir dans l'application

### Commencer à traduire

Après avoir choisit au moins un fichier de traduction source et un fichier de traduction destination, vous verrez une liste de traductions. Vous pouvez en sélectionner une, puis dans le second panneau, vous pourrez saisir la traduction destination ("target", traduction à créer). Vous aurez aussi plusieurs informations tel que la clé de la traduction, la valeur de traduction source et alternative, et peut-être des commentaires (précédés par ``#``) qui sont définis dans le fichier de traduction source.

Vous pouvez aussi éditer les traductions source et alternatives en cliquant sur le texte.

N'oubliez pas de sauvegarder fréquemment (Ctrl/Cmd + S).

### Système d'arguments

Certaines traductions utilisent des arguments. Les arguments sont juste des informations (ex. nom de fichier, nombre variable), qui peuvent dynamiquement être changés par le logiciel qui utilise les traductions.
Par exemple, la phrase finale ``Cet évènement se termine dans 10 minutes``, sera marqué ``Cet évènement se termine dans {0} minutes`` dans le fichier de traductions. Ainsi, le nombre de minutes pourra être édité dynamiquement par le logiciel. ``{0}`` signifie qu'il s'agit de n'argument numéro 0 (le premier).

Les arguments sont notés ``{0}``, ``{1}``, ``{2}``, etc...

### Raccourcis claviers

Dans le champ de traduction, vous pouvez utiliser les raccourcis claviers suivants pour économiser du temps :
- ``Ctrl + Espace`` : Ajoute le prochain argument dans le champ de traduction (ex: {0}, {1}...).
- ``Ctrl/Cmd + Shift + C`` : Copie la traduction source dans le champ de traduction.
- ``TAB or Shift + Enter`` : Passe à la traduction suivante.

Vous pouvez aussi rechercher une traduction avec ``Ctrl/Cmd + F``, et trier les traductions en cliquant sur le titre des colonnes.

*Bonne chance !*
