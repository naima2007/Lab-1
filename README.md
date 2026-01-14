# Lab-1

prenom = input("Quel est votre prénom ? ")
.strip()  .strip() pour nettoyer les espaces
print(f"Bonjour {prenom} !")  
print(f"Votre prénom contient {len(prenom)} caractères.")



seuil = 10 # Note minimale pour être admis
notes = []
mot_cle_fin = "fin"

while True:
    saisie = input(f"Entrez une note ou '{mot_cle_fin}' pour quitter : ")
    
    if saisie.lower() == mot_cle_fin:
        break
        
    try:
        
        note = float(saisie)
        
        if 0 <= note <= 20:
            notes.append(note)
             Test immédiat (Admis/Refusé)
            if note >= seuil:
                print(">> Statut temporaire : Admis")
            else:
                print(">> Statut temporaire : Refusé")
        else:
            print("Attention : La note doit être entre 0 et 20.")
            
    except ValueError:
         Gestion des erreurs de saisie
        print("Erreur : Veuillez entrer un nombre valide.")

if notes:
    print("\n--- RÉSUMÉ DES RÉSULTATS ---")
    
    # Utilisation de enumerate() pour indexer les notes (Step 4)
    # Utilisation de range() pour une boucle simple si nécessaire
    for i, n in enumerate(notes, start=1):
        statut = "ADMIS" if n >= seuil else "REFUSÉ"
        print(f"Note n°{i} : {n}/20 [{statut}]")

    # Calcul de la moyenne (Extension Step 6)
    moyenne = sum(notes) / len(notes)
    print(f"\nMOYENNE GÉNÉRALE : {moyenne:.2f}/20")
else:
    print("Aucune note n'a été saisie.")

print("\nProgramme terminé avec succès.")
