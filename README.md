# Charles-HOUNSOU-KAN-
Chapitre 5 et 6 de Python crash course appliqué à mon projet anémie 
# Dataset simulé anémie (projet phare Mois 1 – on ajoute dicts + conditions)
patients = [
    {"id": 1, "nom": "Ali", "age": 28, "hb": 12.5, "fer": 80},  # hb = hémoglobine, fer = fer sérique
    {"id": 2, "nom": "Sarah", "age": 35, "hb": 11.2, "fer": 65},
    {"id": 3, "nom": "Karim", "age": 22, "hb": 10.8, "fer": 50},
    {"id": 4, "nom": "Amina", "age": 45, "hb": 9.5, "fer": 40},
    {"id": 5, "nom": "Omar", "age": 31, "hb": 13.1, "fer": 90},
]

# 1. Boucle sur patients avec f-string + dict access
print("=== Détails patients ===")
for patient in patients:
    print(f"ID {patient['id']}: {patient['nom']} ({patient['age']} ans) – HB: {patient['hb']:.1f} g/dL, Fer: {patient['fer']} µg/dL")

print("\n")

# 2. Calcul score risque avec if/elif (formule simple)
scores = {}
for patient in patients:
    hb = patient["hb"]
    fer = patient["fer"]
    if hb < 10:
        risque = "Élevé"
    elif hb < 12 or fer < 60:
        risque = "Moyen"
    else:
        risque = "Faible"
    
    score = (14 - hb) * 5 + (100 - fer) * 0.5   # formule bidon
    scores[patient["id"]] = {"score": score, "risque": risque}

# 3. Afficher scores triés par ID avec boucle sur dict.items()
print("=== Scores de risque ===")
for id_patient, details in sorted(scores.items()):
    print(f"Patient ID {id_patient}: Score = {details['score']:.1f} | Risque = {details['risque']}")

print("\n")

# 4. Patients à risque élevé seulement (avec if)
print("=== Patients à risque élevé ===")
for id_patient, details in scores.items():
    if details["risque"] == "Élevé":
        nom = next(p["nom"] for p in patients if p["id"] == id_patient)  # trouve nom via list comprehension
        print(f"⚠️ {nom} (ID {id_patient}) → Score {details['score']:.1f} → Intervention urgente !")

# Bonus : Moyenne HB des patients à risque moyen ou élevé
patients_risque = [p["hb"] for p in patients if scores[p["id"]]["risque"] != "Faible"]
if patients_risque:
    moyenne = sum(patients_risque) / len(patients_risque)
    print(f"\nMoyenne HB patients à risque (moyen/élevé) : {moyenne:.2f} g/dL ❤️")
else:
    print("\nAucun patient à risque ❤️")
