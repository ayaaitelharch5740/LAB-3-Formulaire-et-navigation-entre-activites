# 📋 Lab Android – Formulaire & Récapitulatif

## 📌 Aperçu

Construire deux écrans :
- **Écran 1** : Formulaire de saisie (Nom, Email, Téléphone, Adresse, Ville)
- **Écran 2** : Récapitulatif des données saisies

**Compétences** : layouts XML, `EditText`, `Button`, Intent explicite, `putExtra / getStringExtra`, `finish()`, validations de base.

---

## 🛠️ Étape 0 – Créer le projet

1. Ouvre **Android Studio**
2. Clique sur **New Project > Empty Views Activity**
3. Configure : **Name** `FormContact` · **Language** `Java` · **Minimum SDK** API 24
4. Clique **Finish**

---

## 📄 Étape 1 – Interface Formulaire (`activity_main.xml`)

Fichier : `res > layout > activity_main.xml`

✨ **Éléments utilisés**
- `ScrollView` : permet le défilement si l'écran est petit
- `EditText` × 5 : saisie du Nom, Email, Téléphone, Adresse, Ville
- `Button` : déclenche l'envoi vers l'écran 2

---

## 📄 Étape 2 – Interface Récapitulatif (`screen2activity.xml`)

Fichier : `res > layout > screen2activity.xml`

> Clic droit sur `res > layout` → **New > Layout Resource File** → nom : `screen2activity`

✨ **Éléments utilisés**
- `TextView` titre : affiche "Récapitulatif"
- `TextView` recap : affiche toutes les données reçues
- `Button` Retour : ferme l'écran et revient au formulaire

---

## ☕ Étape 3 – Code Formulaire (`MainActivity.java`)

Fichier : `java > com.example.formcontact > MainActivity.java`

🧩 **Explications pas à pas**
1. `findViewById(...)` : lie chaque champ XML à une variable Java
2. `.getText().toString().trim()` : lit et nettoie la valeur saisie
3. Validation : si Nom ou Email est vide → `Toast` d'erreur + `return`
4. `Intent` explicite : crée un pont vers `Screen2Activity`
5. `putExtra("clé", valeur)` : attache les données à l'Intent
6. `startActivity(i)` : lance l'écran 2

---

## ☕ Étape 4 – Code Récapitulatif (`Screen2Activity.java`)

> Clic droit sur `java > com.example.formcontact` → **New > Java Class** → nom : `Screen2Activity`

🧩 **Explications pas à pas**
1. `getIntent()` : récupère l'Intent qui a lancé cet écran
2. `getStringExtra("clé")` : extrait chaque donnée envoyée depuis MainActivity
3. `safe(String s)` : retourne `—` si la valeur est vide ou nulle
4. `setText(resume)` : affiche le récapitulatif formaté
5. `finish()` : ferme l'écran 2 et revient au formulaire

---

## 📋 Étape 5 – Déclarer l'Activity (`AndroidManifest.xml`)

Fichier : `app > manifests > AndroidManifest.xml`

> ⚠️ **Obligatoire** — sans cette déclaration, l'app crashe au clic Envoyer.

Ajouter à l'intérieur de `<application>` :
```
<activity android:name=".Screen2Activity"/>
```

---

## 🔁 Flux de navigation

```
MainActivity  ──[Envoyer + putExtra]──▶  Screen2Activity
     ▲                                        │
     └──────────────[finish()]────────────────┘
```

---

## ⭐ Bonus – Validation Email

Ajouter dans `MainActivity.java` avant `startActivity(i)` :

```
if (!Patterns.EMAIL_ADDRESS.matcher(sEmail).matches()) {
    Toast.makeText(this, "Email invalide.", Toast.LENGTH_SHORT).show();
    return;
}
```

---

## ▶️ Lancer l'application

1. Lance un émulateur via **AVD Manager** ou connecte un téléphone
2. Clique sur ▶️ **Run** (`Shift + F10`)
3. Remplis le formulaire → **ENVOYER** → vérifie le récap → **RETOUR**

---
## 📸 Aperçu de l'application

> Interface finale affichant le compteur et les deux boutons sur émulateur Android.

![Aperçu de l'application ](1.PNG)
![Aperçu de l'application ](2.PNG)

---

## ⚠️ Erreurs fréquentes

| Erreur | Solution |
|---|---|
| `Cannot resolve symbol 'AppCompatActivity'` | Vérifier que les imports sont présents dans le fichier Java |
| App crash sur **Envoyer** | Vérifier que `Screen2Activity` est déclarée dans le Manifest |
| Écran 2 vide | Vérifier que les clés `putExtra` et `getStringExtra` sont identiques |
| `Cannot resolve symbol` sur les IDs | Vérifier que les IDs XML et Java correspondent exactement |

---

*Lab réalisé avec Android Studio – Java – API 24+*s
