# Instrumentation Dynamique avec Frida
**Objectif :** Installer Frida, déployer `frida-server` sur un émulateur Android AVD, et réaliser des injections de scripts JavaScript dans des processus Android.

##  1. Installation et Configuration

### Preuves d'installation
Vérification des versions des outils sur le poste de travail et détection de l'appareil via ADB :
* **Frida CLI** : version 17.9.1
* **Module Python Frida** : version 17.9.1
* <img width="1749" height="324" alt="image" src="https://github.com/user-attachments/assets/7d67017c-185f-4044-a065-38b5e09d13e1" />

* **Appareil cible** : `emulator-5554` (Pixel 6 API 36)
<img width="798" height="1129" alt="image" src="https://github.com/user-attachments/assets/f8805d1a-f193-4b11-9868-cd7738f6f542" />
* **Identifier l'architecture de ton Pixel 6 (Émulateur)**
* <img width="1616" height="186" alt="image" src="https://github.com/user-attachments/assets/465702ae-e048-47fc-ab5f-057a0a2b841c" />

### Déploiement du serveur
### Preuve 2 : Déploiement
 Cette étape confirme que le serveur Frida est correctement déployé et fonctionnel sur l'appareil Android

Vérification du processus frida-server sur l'appareil
adb shell ps | findstr frida
<img width="1317" height="64" alt="image" src="https://github.com/user-attachments/assets/8dcedb55-a09b-4ba2-80e9-4b817c864b56" />

 Liste des applications installées et de leurs identifiants
frida-ps -Uai
<img width="1308" height="874" alt="image" src="https://github.com/user-attachments/assets/80743308-d7e1-4014-ab4a-52aa91d6aafc" />

---

## 2. Injection et Instrumentation

### Hooking Java (Script hello.js)
Test d'injection dans l'application **Settings** pour valider l'accès au runtime Java.
* **Résultat** : `[+] Frida Java.perform OK` affiché en console.
<img width="1746" height="457" alt="image" src="https://github.com/user-attachments/assets/1ea7bb60-83b3-4bc4-bac1-65463f3dcfb8" />

### Hooking Natif (Script hello_native.js)
Analyse de la bibliothèque `libc.so` pour intercepter la fonction réseau `recv`.
* **Adresse trouvée** : `0x7de1410a3480`.
* **Action** : Déclenchement d'un log lors de chaque appel à `recv`.
<img width="1828" height="520" alt="image" src="https://github.com/user-attachments/assets/0239ea05-a923-464d-b206-3f611ee651b6" />

---

## 🔧 4. Dépannage (Troubleshooting)

**Problème rencontré :**
Sur l'émulateur AVD API 36, l'arrêt du serveur via `pkill` ne simule pas une panne durable.

**Diagnostic :**
Le processus `install_server` agit comme un superviseur et relance `frida-server` automatiquement en moins d'une seconde après chaque arrêt. La commande `adb shell ps | findstr frida` a permis de confirmer la persistance du processus malgré les tentatives de coupure.
 <img width="1471" height="747" alt="image" src="https://github.com/user-attachments/assets/0cc56738-dada-4367-9555-58b1cddeef60" />
<img width="1564" height="133" alt="image" src="https://github.com/user-attachments/assets/58937af7-b5b7-4aee-942a-612f00d250a2" />

---

##  Conclusion
* L'installation du client Frida 17.9.1 sur Windows avec Python 3.14 s'est déroulée sans problème. Le déploiement de frida-server sur l'émulateur Pixel 6 API 36 a été effectué via ADB, avec les permissions root et la redirection des ports 27042/27043.
Les deux types d'injection ont été validés : l'instrumentation Java avec Java.perform() qui a affiché [+] Frida Java.perform OK, et le hook natif avec Interceptor.attach() qui a localisé la fonction recv dans libc.so à l'adresse 0x7de1410a3480.


---
*essaidi sara *
*Date : Avril 2024*
