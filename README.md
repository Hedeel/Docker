#Code Pour le fichier Dockerfile
# Image de base : PHP + Apache
FROM php:7.4-apache
# Installation de l’extension mysqli (pour connecter PHP à MySQL)
RUN docker-php-ext-install mysqli
# Copie des fichiers locaux dans le dossier web du conteneur
COPY . /var/www/html/
# Expose le port 80 (Apache écoute sur ce port dans le conteneur)
EXPOSE 80
#code pour le fichier index.php
<?php
// ----------------------------------------------
// Paramètres de connexion MySQL
// ----------------------------------------------
$servername = "mydb"; // Nom du conteneur MySQL (accessible via le réseau
Docker)
$username = "root"; // Nom d'utilisateur MySQL
$password = "root"; // Mot de passe MySQL
$dbname = "testdb"; // Nom de la base de données
// --------------------------------------------------------
// Connexion au serveur MySQL via mysqli
// --------------------------------------------------------
$conn = new mysqli($servername, $username, $password, $dbname);
// Vérifie la connexion
if ($conn->connect_error) {
die("❌ Échec de la connexion : " . $conn->connect_error);
}
// --------------------------------------------------------
// Exécution d’une requête SELECT simple
// --------------------------------------------------------
$result = $conn->query("SELECT * FROM users");
// Affichage des résultats dans le navigateur
echo "<h2>👋 Liste des utilisateurs enregistrés</h2>";
while ($row = $result->fetch_assoc()) {
echo "<p>🆔 ID : {$row['id']} | 👤 Nom : {$row['name']}</p>";
}
// Ferme la connexion
$conn->close();
?>
# code pour le fichier init.sql
CREATE DATABASE IF NOT EXISTS testdb;
USE testdb;
CREATE TABLE users (
id INT AUTO_INCREMENT PRIMARY KEY,
name VARCHAR(100)
);
INSERT INTO users (name) VALUES ('Ali'), ('Sara'), ('Omar');

— Création du réseau Docker
sudo docker network create webnet

— Lancer le conteneur MySQL
sudo docker run -d --name mydb --network webnet -e MYSQL_ROOT_PASSWORD=root
-v $(pwd)/init.sql:/docker-entrypoint-initdb.d/init.sql mysql:5.7

# Construction de l’image à partir du Dockerfile
sudo docker build -t myphpapp .

Ouvre ton navigateur sur :
http://localhost:8080
On devrai voir :
👋 Liste des utilisateurs enregistrés
🆔 ID : 1 | 👤 Nom : Ali
🆔 ID : 2 | 👤 Nom : Sara
🆔 ID : 3 | 👤 Nom : Omar
