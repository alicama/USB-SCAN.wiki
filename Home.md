# FICHE DE COURS PYTHON

Python est un langage interprété, simple et puissant créé en 1991.  
Il sert pour le web, l’intelligence artificielle, l’analyse de données,  
l’automatisation de tâches et bien plus.  

Python est polyvalent et facile à apprendre.  
Il permet de coder rapidement tout en restant lisible et organisé.  

# INSTALLATION DE PYTHON

1. Aller sur le site officiel : https://www.python.org  
2. Télécharger la version adaptée à ton système (Windows, macOS, Linux)  
3. Pendant l’installation, cocher "Add Python to PATH".  
4. Vérifier l’installation en ouvrant le terminal et en tapant :  
   `python --version`  

# IDE POUR PYTHON

IDE recommandés : IDLE (simple), VS Code (léger), PyCharm (complet), Jupyter (Data Science).  
Avec un IDE, coder devient plus rapide, organisé et plus facile à déboguer.  

# TÉLÉCHARGER PYCHARM (5 ÉTAPES)

1. Aller sur le site officiel : https://www.jetbrains.com/pycharm  
2. Cliquer sur "Download" et choisir la version adaptée à ton système (Windows, macOS, Linux).  
3. Prendre la version "Community Edition" qui est gratuite.  
4. Lancer le fichier téléchargé et suivre les instructions pour installer PyCharm.  
5. Ouvrir PyCharm, créer un nouveau projet et sélectionner l’interpréteur Python installé sur ton PC.  


# ===========================
# PREMIER PROGRAMME PYTHON
# ===========================

# Ce programme demande le nom et l’âge de l’utilisateur,
# puis affiche un message personnalisé.

# Demande du nom
nom = input("Quel est ton nom ? ")

# Demande de l’âge
age = int(input("Quel âge as-tu ? "))

# Affichage du message
print(f"Bonjour {nom}, tu as {age} ans ! Bienvenue dans le monde de Python 🚀")
