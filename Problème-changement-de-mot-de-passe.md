Problème: 
Les étudiants ne peuvent pas changer leur mot de passe, elle affiche un message d'erreur .
Analyse du problème:
Tous ce passe dans model.class.php, dans les lignes 508,509,510. Il y a une requête SQL, qui pose problème. Quand on la lance dans Uwamp elle Marche bien.                                                         
Résolution du problème:
Il faut enlever les lignes 508,509,510 de modèle.class.php qui est dans le dossier class, (dans mon exemplaire je les ais mis en commentaire, on peut changer les mots de passe en étant étudiant). Les professeurs n'ont pas besoins d'une requête pour changer leur mot de passe, il peuvent changer leur mot de passe.
