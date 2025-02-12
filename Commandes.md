# Voici les commandes et leurs actions :
`//` : commentaire (ne fait rien lors de l’exécution)

`var_nom` : définir une variable ⚠️ n’oubliez pas le `var_` pour la définir, en revanche pas besoin pour l’utiliser dans un calcul par exemple. 

    Exemple 1 :
    var_nom = "Scratch" : la variable nom est définie sur « Scratch » ⚠️ ne pas oublier les "..."

    Exemple 2 :
    var_i = i+1 : la variable i est définie sur i+1 donc cela ajoute 1 à i

    Exemple 3 :
    var_n = 67*0.7 : la variable n est définie sur 46.9

`nom` : renvoi la valeur de la variable (nom) si elle a été définie

    Exemple :
    var_nom = "Pasfutfut"
    afficher(nom) : affiche « Pasfutfut »

`afficher()` : afficher du texte ou des variables

    Exemple 1 : 
    afficher("Texte") : affiche « texte »

    Exemple 2 :
    afficher(5+4) : affiche 9

    Exemple 3 :
    var_variable = 3
    afficher("Test = ", variable) : affiche « Test = 3 »

    Exemple 4 :
    afficher("salut ", nom) : affiche salut et la valeur de la variable nom

`rep (nombre):`

`…`

`fin rep` : répète (nombre) fois le code entre `rep` et `fin rep` ⚠️ n’oubliez pas le `fin rep`

    Exemple 1 :
    var_n = 0
    rep 5:
    var_n = n+1
    afficher(n)
    fin rep

Si on exécute le code cela donne :

    1
    2
    3
    4
    5

`stop` : arrête l’exécution du programme

`:commandes:` : affiche les commandes

`:suppr: (touche)` : définie la touche supprimer sur (touche). Définie de base sur `$`

### À venir :

`entrer()` afficher ce qui est dans (), l’utilisateur peut entrer du texte durant l’exécution de cette ligne et envoyer avec la touche (entrer)

`[entrée]` renvoie ce que l’utilisateur du programme a entré en dernier

    Exemple :
    entrer(“Nombre 1 :“)
    var_a = [entrée]   
    entrer(“Nombre 2 :“)
    var_b = [entrée]
    afficher(a+b)
Si on exécute le code ça donne :
 
    Nombre 1 :
    >> 5 //l’utilisateur peut mettre ce qu’il veut
    Nombre 2 :
    >> 7 //l’utilisateur peut mettre ce qu’il veut
    12