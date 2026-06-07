# Lab — Root Detection Bypass : Frida, Objection, Medusa & Magisk (Android)

**Auteur :** DOSSAH Yao Landry  
**Filière :** Génie CyberDéfense et Systèmes de Télécommunications Embarquées (GCDSTE)  
**Établissement :** ENSA Marrakech

---

## Contexte pédagogique

Ce laboratoire couvre la méthodologie complète de contournement des mécanismes de détection de root Android à travers quatre niveaux d'outillage : **Frida pur** (scripts JS), **Objection** (CLI automatisée), **Medusa** (modules d'instrumentation), et **Magisk** (masquage système). Les techniques ciblent les vérifications Java (Build.TAGS, File.exists, Runtime.exec, RootBeer) et les checks natifs C/C++ (syscalls open, access, stat).

> **Cadre éthique :** techniques appliquées uniquement sur des appareils et applications autorisés dans le cadre du cours.

---

## Environnement

| Composant | Détail |
|-----------|--------|
| OS hôte | Windows / Linux / macOS |
| Python | 3.8+ |
| Frida | `frida` + `frida-tools` (pip) |
| Objection | Dernière version (pipx ou pip) |
| Medusa | Clonage Git + `requirements.txt` |
| ADB | Android Platform Tools |
| Appareil | Android 8.0+ rooté, débogage USB activé |
| Application cible | `com.example.rootcheck` |

---

## Vue d'ensemble des approches

```
Détection de root (app Android)
        │
        ├── Couche Java
        │    ├── Build.TAGS          → cherche "test-keys"
        │    ├── File.exists()       → /system/xbin/su, busybox...
        │    ├── Runtime.exec()      → tente d'exécuter su
        │    └── RootBeer.isRooted() → lib tierce combinée
        │
        └── Couche native (C/C++)
             ├── open() / openat()   → accès aux chemins suspects
             ├── access() / stat()   → existence des fichiers su
             └── /proc/mounts        → partitions montées en rw

Bypass disponibles
        │
        ├── Frida pur        → bypass_root_basic.js + bypass_native.js
        ├── Objection        → android root disable
        ├── Medusa           → module root-bypass
        └── Magisk           → Zygisk + DenyList (masquage système)
```

---

## Étape 1 — Préparation de l'environnement

```bash
# Installation Frida
pip install --upgrade frida frida-tools

# Vérifications
python --version
frida --version
adb devices
```

**Résultat attendu :** `adb devices` affiche l'appareil avec l'état `device`. Si `unauthorized`, rebrancher et accepter la demande sur le téléphone.

---

## Étape 2 — Déploiement de frida-server

```bash
# Identifier l'architecture CPU
adb shell getprop ro.product.cpu.abi
# arm64-v8a (téléphones récents) / x86_64 (émulateurs)

# Pousser et lancer (version alignée avec frida --version côté PC)
adb push frida-server /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server
adb shell "nohup /data/local/tmp/frida-server -l 0.0.0.0 >/dev/null 2>&1 &"

# Optionnel
adb forward tcp:27042 tcp:27042

# Vérification
frida-ps -Uai
```

**Résultat observé :** `frida-ps -Uai` liste toutes les applications avec leurs PIDs. `com.example.rootcheck` est visible.

> La version de `frida-server` doit correspondre exactement à `frida --version` côté PC — toute divergence provoque une erreur de connexion.

---

## Étape 3 — Test d'injection basique

Avant les vrais scripts de bypass, valider que Frida s'injecte correctement avec `hello.js` :

```javascript
Java.perform(function () {
  console.log("[+] Script injecté : Java.perform OK");
});
```

```bash
frida -U -f com.example.rootcheck -l hello.js --no-pause
```

Si l'app crashe en `-f` (spawn), passer en attach :

```bash
# Lancer l'app manuellement, puis :
frida -U -n "NomDuProcessus" -l hello.js
```

---

## Étape 4 — Bypass Frida pur

### Couche Java — `bypass_root_basic.js`

Couvre Build.TAGS, RootBeer, File.exists et les quatre surcharges de Runtime.exec :

```bash
frida -U -f com.example.rootcheck -l bypass_root_basic.js --no-pause
```

**Logs observés :**
```
[+] Build.TAGS -> release-keys
[+] RootBeer.isRooted -> false
[+] File.exists bypass: /system/xbin/su
[+] File.exists bypass: /system/bin/busybox
[+] Blocked Runtime.exec: su
[+] Runtime.exec hooks installés
[+] Bypass Java installé
```

### Couche native — `bypass_native.js`

Intercepte `open`, `openat`, `access`, `stat`, `lstat` et retourne `-1` (ENOENT) sur les chemins suspects :

```bash
# Combiné Java + natif
frida -U -f com.example.rootcheck -l bypass_root_basic.js -l bypass_native.js --no-pause
```

**Découverte des chemins réellement consultés :**
```bash
frida-trace -U -i open -i access -i stat -i openat -i fopen -i readlink com.example.rootcheck
```

**Logs natifs :**
```
[+] Hooked open / openat / access / stat / lstat
[+] Blocked open on /system/bin/su
[+] Blocked access on /system/xbin/busybox
```

---

## Étape 5 — Bypass avec Objection

```bash
# Installation
pipx install objection

# Spawn (hooks injectés avant Application.onCreate)
objection -g com.example.rootcheck explore --startup-command "android root disable"

# Ou attach
objection -g com.example.rootcheck explore
# Dans la console :
android root disable
```

**Ce que fait `android root disable` :**
- Force `Build.TAGS` → `release-keys`
- Fait échouer `File.exists()` sur les chemins `su` / `busybox`
- Bloque `Runtime.exec("su")`, `which su`, `busybox`
- Patche RootBeer si présent

Pour les checks natifs agressifs, combiner avec `bypass_native.js` en parallèle.

---

## Étape 6 — Bypass avec Medusa

```bash
git clone <URL_depot_Medusa>
cd Medusa
pip install -r requirements.txt

# Spawn avec module root-bypass
python medusa.py --usb --spawn com.example.rootcheck --module root-bypass

# Ou attach
medusa --usb --attach "NomDuProcessus" --module root-bypass
```

En cas d'échec, revenir au Frida pur (Étape 4).

---

## Étape 7 — Magisk (masquage système)

Frida/Objection/Medusa opèrent à l'exécution (in-app). Magisk masque le root au niveau système via **Zygisk** et **DenyList** — nécessaire quand l'application vérifie via **Google Play Integrity / SafetyNet** ou des propriétés système profondes.

**Quand choisir Magisk :**
- Hooks Frida inefficaces ou détectés par l'app
- Vérification via Play Integrity (Device/Basic Integrity)
- Masquage global pour plusieurs applications simultanément

**Étapes clés :**
1. Rooter avec Magisk (boot patché), activer Zygisk
2. Configurer DenyList (inclure l'app cible + Play Services + Play Store)
3. Modules optionnels : Play Integrity Fix, Shamiko, MagiskHide Props Config
4. Vider les données Play Store/Services, redémarrer, tester

**Limite :** `Strong Integrity` (attestation matérielle) est non contournable sans vulnérabilité spécifique.

---

## Résultats de validation

| Vérification | Sans bypass | Avec bypass |
|-------------|-------------|-------------|
| `Build.TAGS` | `test-keys` → root détecté | `release-keys` → OK |
| `File.exists(/system/xbin/su)` | `true` → root détecté | `false` → OK |
| `RootBeer.isRooted()` | `true` → root détecté | `false` → OK |
| `Runtime.exec("su")` | succès → root détecté | bloqué → OK |
| `open(/system/bin/su)` natif | succès → root détecté | `-1` (ENOENT) → OK |
| Accès application | bloqué | débloqué |

---

## Quand utiliser quel outil

| Situation | Outil recommandé |
|-----------|-----------------|
| Checks Java standards | Objection `android root disable` |
| Checks natifs C/C++ | Frida + `bypass_native.js` |
| Classes obfusquées | Frida + `Java.enumerateLoadedClasses` |
| App détecte Frida | Attach (`-n`) + réduire hooks |
| Play Integrity / masquage global | Magisk + Zygisk + DenyList |

---

## Dépannage

| Problème | Solution |
|----------|----------|
| `frida: command not found` | Ajouter Scripts Python au PATH, réinstaller via `python -m pip install` |
| `unable to connect to remote frida-server` | Vérifier `adb shell ps \| grep frida`, aligner versions client/serveur |
| App crashe au spawn | Passer en attach (`-n`), injecter `hello.js` d'abord |
| Root encore détecté | Ajouter `bypass_native.js`, utiliser `frida-trace` pour identifier les chemins manquants |
| App détecte Frida | Utiliser attach, réduire les hooks, appliquer script anti-détection |
| Classes obfusquées | `Java.enumerateLoadedClasses` filtré par mot-clé |

---

## Points clés retenus

- Les couches Java et native sont indépendantes — un bypass incomplet qui ne couvre que Java laisse les syscalls C/C++ actifs.
- `--spawn` (`-f`) est indispensable quand les checks sont effectués dans `Application.onCreate()` ou des blocs statiques ; `--attach` (`-n`) est le fallback quand le spawn crashe.
- `frida-trace` est l'outil de découverte pour les checks natifs — il révèle les chemins exactement consultés par l'application et permet d'affiner la liste `SUS`.
- Objection couvre 80% des cas standards sans écrire de script ; Frida pur reste nécessaire pour les checks natifs et les classes obfusquées.
- Un bypass Frida reste détectable — une application qui vérifie la présence de frida-server résiste à toutes ces techniques sans contre-mesures supplémentaires.

---

*Lab réalisé dans le cadre du cours Sécurité des Applications Mobiles — ENSA Marrakech, Filière GCDSTE*
