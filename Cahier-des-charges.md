# Spécifications fonctionnelles
Cette section va décrire les spécifications fonctionnelles attendues de l'application. Celles-ci résultent de l'analyse du contexte et des besoins, énoncés précédemment, auxquels elle doit répondre. Les spécifications fonctionnelles vont décrire le comportement attendu de l'application en terme d'activités.

## Front-end
Cette section se concentre exclusivement sur les fonctionnalités attendues de l'interface entre les utilisateurs et l'application.

### Structure de l'information
L'arborescence des pages n'est pas profonde, afin que l'utilisateur ne se perde pas dans un dédale sans fin de pages pour trouver l'information qu'il désire. Pour ce faire l'application est limitée à une profondeur de deux pages. Depuis toutes les pages racines se trouvant au deuxième étage de l'arbre, il est possible d'accéder directement aux autres pages racines se trouvant au même niveau, à l'aide du menu de navigation. Pour les pages enfants des pages racines, le bouton retour en arrière les ramène à la page parent précédente. Avec une telle structure horizontale, il est important de bien catégoriser les fonctionnalités afin qu'il n'y en ait pas trop en vu de minimiser le nombre pages racines, différentes pour que l'utilisateur se retrouve facilement dans la structure.

### Description des fonctionnalités par écran

- [News] La page news est également la page d'accueil de l'application. Elle contiendra une liste des nouvelles diffusées. L'utilisateur peut s'abonner ou se désabonner des différents flux en fonction de ses envies.
- [Détails news] Affiche l'ensemble détaillé des informations pour une nouvelle particulière.
- [Événements] Affiche une liste des événements en cours ou à venir sur le campus. Cette liste peut être filtrée selon différents paramètres : le campus, le type d'activité, l'écart de temps avec l'événement à venir. L'événement peut également être ajouté à son agenda ou à ses événements favoris.
- [Détails événement] Affiche de plus amples informations sur l'événement sélectionné. Les actions possibles sont les même que pour la liste des événements. Une action supplémentaire est d'être dirigé directement sur la page de l'événement. 
- [Sports] Affiche une liste des activités sportives en cours ou à venir  sur le campus. Cette liste peut être filtrée selon différents paramètres : le lieu, le type de sport, l'heure du début de l'activité. On peut ajouter une séance de sport à son agenda de manière ponctuelle ou de manière périodique. Une séance de sport peut être ajoutée comme favori.
- [Détails sport] En sélectionnant dans la liste une séance de sport, l'utilisateur peut accéder aux informations détaillées de celle-ci.
- [Services Desk] Affiche les informations utiles concernant la connexion au réseau edurom, et d'autres informations utiles aux étudiants nouvellement arrivés.
- [Restaurants] Lance l'application des restaurants universitaires Resto4u si celle-ci est déjà installée sur le smartphone. Si ce n'est pas le cas, l'application lance le store pour proposer de l'installer. Lorsque l'utilisateur a fini avec l'application Resto4u, il revient sur la page "restaurants" qui affiche des informations pratiques sur ceux-ci.
- [Configuration] Page permettant à l'utilisateur de choisir la langue d'affichage et de se déconnecter. 
- [Carte interactive] Affiche une carte Google map avec une liste des différents points d'intérêt tels que les Cercles étudiants, les kots à projet, les bibliothèques, les auditoires, .... Les points d'intérêt sont également affichés sur la carte à l'aide de marqueur. L'utilisateur pourra afficher l'itinéraire jusqu'au point d'intérêt sélectionné.
- [Covoiturage] Lance l'application de la plateforme Commuty si l'application est installée sur le smartphone. Si ce n'est pas le cas, l'application propose d'installer l'application depuis le store. Lorsque l'utilisation de l'application est terminée, l'utilisateur revient vers la page covoiturage qui affiche des informations concernant le covoiturage au sein de l'université.
- [Connexion] Cette page permettra à l'utilisateur, faisant partie de la communauté UCL, de se connecter et d'accéder à certaines fonctionnalités sécurisées.
- [Études] Affiche la liste des cours auxquels l'utilisateur est inscrit. La liste serait pré-remplie à l'aide des information connues sur le bureau virtuel de l'étudiant. L'utilisateur peut également ajouter des cours selon ses désirs. Sur cette page, l'utilisateur a également accès au lien vers les sites Internet officiels de l'université (moodle et portail UCL) . L'utilisateur peut également accéder aux résultats obtenus pour les cours auxquels il est inscrit. 
- [Informations pratiques] La page affiche les informations pratiques sur le cours sélectionné. Le terme "informations pratiques" sous-entend les dates de remise de travaux, les horaires des cours magistraux, des séances de travaux pratiques ainsi que les auditoires où les séances sont données. 
- [Répertoire] Page permettant d'effectuer une recherche dans le répertoire des étudiants ou le répertoire des membres du personnel de l'université en fonction d'un nom, d'un prénom ou d'une année d'étude.
- [Détails] La page Détails permet d'afficher les informations spécifiques d'un étudiant ou d'un membre du personnel de l'université.

