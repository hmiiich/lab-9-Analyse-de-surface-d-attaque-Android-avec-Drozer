Rapport d’audit Android – Application VulnerableApp
Auteur : HMICH Mohammed-Amine
Contexte : LAB 9 – Sécurité des applications mobiles (MLIAEdu)
Environnement : Émulateur Android 10 (Google Pixel 4) – Drozer + ADB

<img width="1544" height="642" alt="img1" src="https://github.com/user-attachments/assets/0119783b-f827-4f40-b86d-43fcea6caa59" />


1. Périmètre de l’analyse
Application cible : com.example.vulnerableapp (VulnerableApp.apk)

Outil principal : Drozer (console interactive)

Objectif : Cartographier les composants exposés et identifier les risques de sécurité.

2. Résultats de la cartographie (Drozer)
2.1 Composants exportés (sans restriction)
Composant	Type	Exported	Permission requise	Risque associé
LoginActivity	Activity	✅ True	null	Accès non autorisé
DataSyncService	Service	✅ True	null	Exécution à distance
BootReceiver	Broadcast	✅ True	null	Écoute d’événements système
UserDataProvider	Provider	✅ True	null (R/W)	Lecture/écriture libre
⚠️ Aucun permissionnement pour UserDataProvider (ReadPermission = null, WritePermission = null).

2.2 URIs accessibles (Content Provider)
bash
content://com.example.vulnerableapp.provider.userdata/
content://com.example.vulnerableapp.provider.userdata/users
Lecture : ✅ autorisée

Écriture : ✅ autorisée

→ Toute application ou composant malveillant peut lire/modifier les données exposées.

<img width="1244" height="492" alt="IMG2" src="https://github.com/user-attachments/assets/14c8e8de-dabb-4dc1-93e0-d98d10f1986d" />

3. Validation de l’environnement
Appareil détecté : emulator-5554 (Android 10)

Drozer agent installé avec succès

Forwarding ADB actif : tcp:31415

Console Drozer connectée à l’appareil

bash
adb devices
adb install drozer-agent.apk
adb install VulnerableApp.apk
adb forward tcp:31415 tcp:31415
4. Analyse des risques (synthétique)
Composant vulnérable	Impact potentiel	Niveau de risque
UserDataProvider (R/W libre)	Fuite / modification de données utilisateur	Critique
LoginActivity exportée	Contournement de l’authentification	Élevé
DataSyncService exporté	Exécution abusive / DoS	Moyen
BootReceiver exporté	Exécution persistante au démarrage	Moyen
5. Preuves collectées (Drozer)
app.package.list -f vulnerable → confirmation du package

<img width="1266" height="1078" alt="IMG3" src="https://github.com/user-attachments/assets/906e5b17-c1d7-4282-87b9-f4f0acdb3edf" />

app.provider.finduris → détection des URIs accessibles

app.provider.info → absence totale de permissions sur le provider

app.activity.info / app.service.info → activités/services exportés sans restriction

<img width="1266" height="1078" alt="IMG3" src="https://github.com/user-attachments/assets/d7c9e498-4333-4651-b69c-521cc75fa0af" />

6. Remédiation recommandée (OWASP MASVS)
✅ Ajouter android:permission sur chaque composant exporté

✅ Utiliser android:protectionLevel="signature" pour les données sensibles

✅ Interdire l’export (android:exported="false") si inutile

✅ Appliquer un android:readPermission / android:writePermission sur ContentProvider

7. Conclusion
L’application VulnerableApp présente une surface d’attaque très large :

Plusieurs composants exportés sans permission.

Un Content Provider accessible en lecture/écriture sans aucun contrôle.

🔴 Risque majeur : exfiltration / altération de données utilisateur par une application malveillante sur le même terminal.
