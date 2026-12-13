1. Logiciels principaux à installer sur votre PC Windows

• [Python 3](https://www.python.org/download/releases/3.0/) (3.10 ou plus récent) : Indispensable pour exécuter votre serveur local serveur_miku.py (pensez à cocher « Add Python to PATH » lors de l'installation).

• [Ollama](https://ollama.com/) (avec le modèle qwen2.5:3b) : Le moteur d'intelligence artificielle local qui fait parler Miku et gère sa mémoire sans abonnement ni cloud.
	• Commande à lancer après installation : ollama pull qwen2.5:3b

	• (Optionnel) Variable d'environnement Windows OLLAMA_ORIGINS=* et OLLAMA_HOST=0.0.0.0 pour que votre téléphone puisse interroger Ollama sur votre réseau Wi-Fi local.

• Google Chrome (sur PC et sur Android) : Recommandé pour le rendu WebGL 3D fluide (Three.js), la synthèse vocale et la reconnaissance vocale continue (SpeechRecognition).

• [Node.js](https://nodejs.org/en) (LTS) : Nécessaire uniquement si vous installez l'outil playactor pour allumer et mettre en veille votre PlayStation 5 à distance.

2. Bibliothèques Python & Outils en ligne de commande (sur le PC)

Ouvrez une invite de commande (cmd) sur votre PC Windows et exécutez ces installations :

• Relais audio YouTube & Radio :
pip install yt-dlp

• Contrôle de la TV Samsung (WebSocket + Wake-on-LAN) :
pip install samsungtvws wakeonlan

• Contrôle de la PlayStation 5 (via Node.js / npm) :
npm install -g playactor
(Pensez à lancer une première fois playactor login dans cmd pour appairer votre PS5 en mode repos).


3. Fichiers locaux (ex: C:\mikubox\) créez le dossier et placez les fichiers suivants dedans :

• Votre avatar 3D : avatar.vrm (placé à la racine du dossier de serveur_miku.py).

• Les librairies 3D locales: three.min.js, GLTFLoader.js et three-vrm.min.js.

• Les fichiers générés automatiquement par serveur_miku.py :

	• memoire_miku.json (souvenirs et historique des conversations)

	• hue_config.json (adresse IP et clé d'appairage de votre pont Philips Hue)

	• whitelist.json (liste des logiciels Windows autorisés à être ouverts/fermés)

	• tv_token.txt (jeton d'autorisation de votre TV Samsung)

• Le serveur local qui va gèrer votre miku-box: miku_serveur.py 

Modifiez les lignes suivantes pour les lampes phillips, la ps5 et la tv samsung

Ajoutez l'IP de votre bridge phillips hue entre les " : HUE_BRIDGE_IP = "ADD YOUR HUE BRIDGE IP HERE (ex:192.168.1.11)"

Ajoutez l'IP de votre bridge tv samsung entre les " : TV_IP = "ADD YOUR SAMSUNG TV IP HERE (ex:192.168.1.11)"

Ajoutez l'adresse MAC de votre bridge tv samsung entre les " : TV_MAC = "ADD YOUR SAMSUNG TV MAC ADRESS HERE"

Ajoutez l'ID de votre PS5 entre les " : PS5_HOST_ID = "ADD YOUR PS5 ID HERE"


4. Réglage sur votre téléphone Android (pour le boîtier holographique)

• Google Chrome : Pour ouvrir la page via l'adresse locale de votre PC (ex. http://192.168.1.10:8080/).

• Autorisation du micro en réseau local (http://) : Dans Chrome Android, ouvrir chrome://flags, rechercher Insecure origins treated as secure, ajouter http://xxx.xxx.xxx.xxx:8080 (ex: http://192.168.1.10:8080/), passer sur Enabled et relancer Chrome pour que le micro fonctionne en continu sans HTTPS.
