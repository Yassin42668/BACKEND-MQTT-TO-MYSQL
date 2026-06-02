# Backend MQTT → MySQL — Épreuve E5

Programme C++ qui fait le pont entre le broker MQTT Mosquitto et la base de données MySQL.

**Flux du projet :**

```
Capteurs → M5Stack → MQTT (Mosquitto) → Backend C++ → MySQL → Dashboard PHP
```

Le backend :
1. Se connecte au broker MQTT Mosquitto
2. S'abonne à tous les topics de la salle serveur
3. Reçoit les messages des capteurs
4. Les insère automatiquement dans MySQL

---

## ⚠️ Tout ce qu'il faut ADAPTER

Avant de compiler, voici **toutes** les valeurs à modifier selon ton environnement.

### Dans `config.h`

| Paramètre | Valeur par défaut | À adapter avec |
|---|---|---|
| `MQTT_HOST` | `"localhost"` | `localhost` si broker local, sinon l'IP du serveur |
| `MQTT_PORT` | `1883` | Reste `1883` sauf indication contraire |
| `MQTT_USER` | `"yassin"` | Le nom créé avec `mosquitto_passwd` |
| `MQTT_PASSWORD` | `"tonmotdepasse"` | Ton mot de passe MQTT |
| `MQTT_TOPIC` | `"salle_serveur/#"` | Le préfixe utilisé par le M5Stack + `/#` |
| `DB_HOST` | `"localhost"` | `localhost` en général |
| `DB_USER` | `"mqtt_user"` | **Demander au coéquipier BDD** |
| `DB_PASSWORD` | `"mqtt_password"` | **Demander au coéquipier BDD** |
| `DB_NAME` | `"salle_serveur"` | **Demander au coéquipier BDD** |

### Dans `backend.cpp`

| Endroit | Ce qui est codé en dur | À adapter si... |
|---|---|---|
| Requête SQL | `capteur1` | Ton M5Stack utilise un autre nom de capteur |
| Requête SQL | colonnes `capteur, topic, valeur` | La table de ton coéquipier BDD a d'autres colonnes |
| Nom de la table | `mesures` | La table s'appelle autrement |

> ⚠️ **Le point le plus important :** les colonnes de la requête `INSERT` (`capteur`, `topic`, `valeur`) doivent **correspondre exactement** à la table créée par ton coéquipier BDD. Si sa table a des colonnes `temperature`, `humidite`, `co2` séparées, il faudra adapter la requête.

### Le topic selon le synoptique

| Synoptique | Capteurs | `MQTT_TOPIC` recommandé |
|---|---|---|
| **1** | RFID + relai | `"salle_serveur/#"` |
| **2** | ENV4 + SCD040 (temp, humidité, pression, CO₂) | `"salle_serveur/#"` |
| **3** | ENV4 + Radar LD2410 (temp, humidité, pression, présence) | `"salle_serveur/#"` |

> Le wildcard `#` capte tout, donc il fonctionne pour les trois synoptiques. Adapte juste le **préfixe** (`salle_serveur`, `salle`, etc.) selon ce que publie le M5Stack.

---

## Installation des dépendances

```bash
sudo apt update
sudo apt install g++ make libmosquitto-dev libmysqlclient-dev -y
```

---

## Fichier 1 — `config.h`

```cpp
// ═══════════════════════════════════════════════════════════════
// config.h - Configuration du backend MQTT
// À adapter selon ton environnement
// ═══════════════════════════════════════════════════════════════

#ifndef CONFIG_H
#define CONFIG_H

// ─────────────────────────────────────────
// Configuration MQTT
// ─────────────────────────────────────────

#define MQTT_HOST       "localhost"       // IP ou hostname du broker
#define MQTT_PORT       1883              // Port MQTT (1883 = non chiffré)
#define MQTT_USER       "yassin"          // Utilisateur créé avec mosquitto_passwd
#define MQTT_PASSWORD   "tonmotdepasse"   // Mot de passe MQTT
#define MQTT_TOPIC      "salle_serveur/#" // Topic à écouter

// ─────────────────────────────────────────
// Configuration MySQL
// ─────────────────────────────────────────

#define DB_HOST         "localhost"       // Serveur MySQL
#define DB_USER         "mqtt_user"       // Utilisateur MySQL
#define DB_PASSWORD     "mqtt_password"   // Mot de passe MySQL
#define DB_NAME         "salle_serveur"   // Nom de la base de données

#endif
```

---

## Fichier 2 — `backend.cpp`

```cpp
#include <mosquitto.h>
#include <mysql/mysql.h>
#include <iostream>
#include <string>
#include <cstring>
#include "config.h"

// Variable globale pour la connexion MySQL
MYSQL *global_mysql_conn = NULL;

// ═══════════════════════════════════════════════════════════════
// Callback appelé quand on se connecte au broker MQTT
// ═══════════════════════════════════════════════════════════════
void on_connect(struct mosquitto *mosq, void *userdata, int rc) {
    if (rc == 0) {
        std::cout << "[MQTT] Connecté au broker Mosquitto" << std::endl;
        std::cout << "[MQTT] Abonnement au topic: " << MQTT_TOPIC << std::endl;
        mosquitto_subscribe(mosq, NULL, MQTT_TOPIC, 0);
    } else {
        std::cerr << "[MQTT] Erreur de connexion, code: " << rc << std::endl;
    }
}

// ═══════════════════════════════════════════════════════════════
// Callback appelé quand on reçoit un message MQTT
// ═══════════════════════════════════════════════════════════════
void on_message(struct mosquitto *mosq, void *userdata,
                const struct mosquitto_message *msg) {

    if (msg == NULL) return;

    // Récupérer le topic et la valeur
    std::string topic(msg->topic);
    std::string value((char*)msg->payload, msg->payloadlen);

    std::cout << "[MQTT] Message reçu" << std::endl;
    std::cout << "  Topic: " << topic << std::endl;
    std::cout << "  Valeur: " << value << std::endl;

    // ─────────────────────────────────────────
    // Insérer en MySQL
    // ─────────────────────────────────────────
    if (global_mysql_conn == NULL) {
        std::cerr << "[MySQL] Connexion MySQL non disponible" << std::endl;
        return;
    }

    // Échapper les caractères spéciaux pour SQL
    char escaped_topic[500];
    char escaped_value[500];
    mysql_real_escape_string(global_mysql_conn, escaped_topic,
                             topic.c_str(), topic.length());
    mysql_real_escape_string(global_mysql_conn, escaped_value,
                             value.c_str(), value.length());

    // ⚠️ À ADAPTER : les colonnes (capteur, topic, valeur) et le nom de la
    // table (mesures) doivent correspondre à la table de ton coéquipier BDD
    std::string query = "INSERT INTO mesures (capteur, topic, valeur) VALUES ('capteur1', '";
    query += escaped_topic;
    query += "', '";
    query += escaped_value;
    query += "')";

    // Exécuter la requête
    if (mysql_query(global_mysql_conn, query.c_str()) != 0) {
        std::cerr << "[MySQL] Erreur insertion: " << mysql_error(global_mysql_conn) << std::endl;
    } else {
        std::cout << "[MySQL] Donnée insérée en base" << std::endl;
    }
}

// ═══════════════════════════════════════════════════════════════
// Callback appelé quand on se déconnecte du broker
// ═══════════════════════════════════════════════════════════════
void on_disconnect(struct mosquitto *mosq, void *userdata, int rc) {
    if (rc != 0) {
        std::cerr << "[MQTT] Déconnexion inattendue, code: " << rc << std::endl;
    } else {
        std::cout << "[MQTT] Déconnecté du broker" << std::endl;
    }
}

// ═══════════════════════════════════════════════════════════════
// FONCTION PRINCIPALE
// ═══════════════════════════════════════════════════════════════
int main() {

    std::cout << "=============================================" << std::endl;
    std::cout << "Backend MQTT -> MySQL" << std::endl;
    std::cout << "=============================================" << std::endl << std::endl;

    // ─────────────────────────────────────────
    // 1. SE CONNECTER À MYSQL
    // ─────────────────────────────────────────

    std::cout << "[MySQL] Connexion à " << DB_HOST << "..." << std::endl;

    global_mysql_conn = mysql_init(NULL);

    if (global_mysql_conn == NULL) {
        std::cerr << "[MySQL] Erreur initialisation" << std::endl;
        return 1;
    }

    if (!mysql_real_connect(global_mysql_conn,
                            DB_HOST,
                            DB_USER,
                            DB_PASSWORD,
                            DB_NAME,
                            0, NULL, 0)) {
        std::cerr << "[MySQL] Erreur connexion: " << mysql_error(global_mysql_conn) << std::endl;
        mysql_close(global_mysql_conn);
        return 1;
    }

    std::cout << "[MySQL] Connecté à la base: " << DB_NAME << std::endl << std::endl;

    // ─────────────────────────────────────────
    // 2. INITIALISER MOSQUITTO
    // ─────────────────────────────────────────

    std::cout << "[MQTT] Initialisation de Mosquitto..." << std::endl;

    mosquitto_lib_init();

    struct mosquitto *mosq = mosquitto_new(NULL, true, NULL);

    if (mosq == NULL) {
        std::cerr << "[MQTT] Erreur création mosquitto" << std::endl;
        mysql_close(global_mysql_conn);
        return 1;
    }

    // Définir les callbacks
    mosquitto_connect_callback_set(mosq, on_connect);
    mosquitto_message_callback_set(mosq, on_message);
    mosquitto_disconnect_callback_set(mosq, on_disconnect);

    // Définir l'authentification
    mosquitto_username_pw_set(mosq, MQTT_USER, MQTT_PASSWORD);

    std::cout << "[MQTT] Connexion à " << MQTT_HOST << ":" << MQTT_PORT << "..." << std::endl;

    // Se connecter au broker
    int rc = mosquitto_connect(mosq, MQTT_HOST, MQTT_PORT, 60);

    if (rc != MOSQ_ERR_SUCCESS) {
        std::cerr << "[MQTT] Erreur connexion: " << mosquitto_strerror(rc) << std::endl;
        mosquitto_destroy(mosq);
        mosquitto_lib_cleanup();
        mysql_close(global_mysql_conn);
        return 1;
    }

    std::cout << "[MQTT] Connecté au broker Mosquitto" << std::endl << std::endl;

    // ─────────────────────────────────────────
    // 3. BOUCLE INFINIE - ÉCOUTER LES MESSAGES
    // ─────────────────────────────────────────

    std::cout << "=============================================" << std::endl;
    std::cout << "Backend prêt - En attente de messages..." << std::endl;
    std::cout << "=============================================" << std::endl << std::endl;

    // Boucle infinie qui traite les messages MQTT
    // -1 = pas de timeout, 1 = max 1 packet par itération
    rc = mosquitto_loop_forever(mosq, -1, 1);

    if (rc != MOSQ_ERR_SUCCESS) {
        std::cerr << "[MQTT] Erreur boucle: " << mosquitto_strerror(rc) << std::endl;
    }

    // ─────────────────────────────────────────
    // 4. NETTOYAGE (jamais atteint en boucle infinie)
    // ─────────────────────────────────────────

    mosquitto_destroy(mosq);
    mosquitto_lib_cleanup();
    mysql_close(global_mysql_conn);

    return 0;
}
```

---

## Fichier 3 — `Makefile`

```makefile
# ═══════════════════════════════════════════════════════════════
# Makefile - Compilation du backend MQTT
# Utilisation : make
# ═══════════════════════════════════════════════════════════════

CXX       = g++
CXXFLAGS  = -Wall -Wextra -std=c++11
LDFLAGS   = -lmosquitto -lmysqlclient

TARGET    = backend
SOURCES   = backend.cpp
OBJECTS   = $(SOURCES:.cpp=.o)

all: $(TARGET)

$(TARGET): $(OBJECTS)
	$(CXX) $(CXXFLAGS) -o $@ $^ $(LDFLAGS)
	@echo "Compilation réussie: $(TARGET)"

%.o: %.cpp
	$(CXX) $(CXXFLAGS) -c $< -o $@

clean:
	rm -f $(OBJECTS) $(TARGET)
	@echo "Fichiers supprimés"

rebuild: clean all

run: $(TARGET)
	./$(TARGET)

.PHONY: all clean rebuild run
```

> ⚠️ **Attention :** dans un Makefile, l'indentation doit être une **tabulation**, pas des espaces. Si tu copies-colles depuis GitHub, vérifie que les lignes sous les cibles commencent bien par une tab.

---

## Utilisation

### 1. Adapter la configuration

```bash
nano config.h
```

### 2. Compiler

```bash
make
```

Ou manuellement :

```bash
g++ -o backend backend.cpp -lmosquitto -lmysqlclient
```

### 3. Lancer

```bash
./backend
```

Tu verras :

```
=============================================
Backend MQTT -> MySQL
=============================================

[MySQL] Connexion à localhost...
[MySQL] Connecté à la base: salle_serveur

[MQTT] Initialisation de Mosquitto...
[MQTT] Connexion à localhost:1883...
[MQTT] Connecté au broker Mosquitto

=============================================
Backend prêt - En attente de messages...
=============================================
```

### 4. Tester (dans un autre terminal)

```bash
mosquitto_pub -h localhost -t "salle_serveur/capteur1/temperature" -m "22.5" -u yassin -P tonmotdepasse
```

### 5. Vérifier en base

```bash
mysql -u mqtt_user -p salle_serveur
```

```sql
SELECT * FROM mesures;
```

---

## Commandes Makefile utiles

| Commande | Rôle |
|---|---|
| `make` | Compiler |
| `make clean` | Supprimer les fichiers compilés |
| `make rebuild` | Nettoyer et recompiler |
| `make run` | Compiler et lancer |

---

## Dépannage

| Erreur | Cause | Solution |
|---|---|---|
| `Connection refused: not authorised` | Mauvais user/password MQTT | Vérifier `config.h` |
| `Can't connect to MySQL server` | MySQL arrêté ou mauvais identifiant | `sudo systemctl start mysql` |
| `cannot find -lmosquitto` | Lib MQTT manquante | `sudo apt install libmosquitto-dev -y` |
| `cannot find -lmysqlclient` | Lib MySQL manquante | `sudo apt install libmysqlclient-dev -y` |
| `Unknown column` en SQL | Colonnes du code ≠ colonnes de la table | Adapter la requête INSERT dans `backend.cpp` |
| Pas de données en base | Backend pas lancé, ou table absente | Vérifier `./backend` tourne + la table existe |

---

## Structure du code

```
main()
  ├── Connexion MySQL
  ├── Initialisation MQTT + callbacks
  ├── Connexion au broker
  ├── Boucle infinie mosquitto_loop_forever()
  │     └── Message reçu → on_message()
  │           └── INSERT en MySQL
  └── Nettoyage (jamais atteint)
```

---

## ⚠️ Note honnête sur l'épreuve

Ce code est une **base fonctionnelle** que tu peux utiliser pour t'entraîner. Mais le jour J :

- Le prof fournira **peut-être** son propre code C++ (à adapter, pas à coder).
- La **structure de la table MySQL** sera définie par ton coéquipier BDD — il faudra adapter la requête `INSERT` en conséquence.
- Le **format des messages** (texte simple comme `22.5`, ou JSON comme `{"temp":22.5}`) dépendra du code du M5Stack. Si c'est du JSON, il faudra parser le payload avant l'insertion.

**Avant l'épreuve, confirme avec ton prof :**
1. Le code C++ est fourni ou à coder ?
2. Quelle est la structure exacte de la table MySQL ?
3. Le M5Stack envoie du texte simple ou du JSON ?
