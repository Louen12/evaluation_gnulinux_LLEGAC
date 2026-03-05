# How-to - Application web avec Caddy, PM2 et fail2ban

## Objectif

Mettre en place une petite application web qui :

-   expose `/login` pour l'authentification
-   protège `/private`
-   fonctionne avec **Node.js + Express**
-   est exécutée par **PM2**
-   est exposée via **Caddy** en reverse proxy
-   détecte une activité suspecte sur `/login` et bannit l'IP avec
    **fail2ban**

Lorsque l'utilisateur est authentifié, l'endpoint `/private` doit
afficher :

    Accès au contenu privé autorisé

> Les identifiants sont volontairement stockés directement dans le
> code.\
> L'objectif est uniquement de démontrer la configuration serveur.

------------------------------------------------------------------------

# Hypothèses

Machine Debian neuve :

-   utilisateur `user`
-   membre du groupe `sudo`
-   `nftables` installé et actif

------------------------------------------------------------------------

# 1. Installation des dépendances

Installation des outils nécessaires : - **Node.js** pour
exécuter l'application - **PM2** pour gérer le processus Node -
**Caddy** pour servir de reverse proxy - **fail2ban** pour détecter les
tentatives de connexion suspectes

``` bash
sudo apt update
sudo apt install -y curl ca-certificates gnupg fail2ban caddy
```

Installation de Node.js :

``` bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

Installation de PM2 :

``` bash
sudo npm install -g pm2
```

Activation des services :

``` bash
sudo systemctl enable --now fail2ban
sudo systemctl enable --now caddy
```

------------------------------------------------------------------------

# 2. Déploiement de l'application Express

Créer une application web minimale avec deux routes :

-   `/login`
-   `/private`

Création du dossier :

``` bash
sudo mkdir -p /opt/authapp
sudo chown -R user:user /opt/authapp
cd /opt/authapp
```

------------------------------------------------------------------------

## 2.1 package.json

Créer le fichier :

``` bash
nano package.json
```

Contenu :

``` json
{
  "name": "authapp",
  "version": "1.0.0",
  "private": true,
  "type": "commonjs",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.19.2"
  }
}
```

Installer les dépendances :

``` bash
npm install
```

------------------------------------------------------------------------

## 2.2 serveur Express

Créer le fichier :

``` bash
nano server.js
```

``` javascript
const express = require("express")
const fs = require("fs")

const app = express()
app.use(express.urlencoded({extended:false}))

const USERS = {
  paul: "paul2026",
  linux: "linux123"
}

const COOKIE_NAME = "auth"
const COOKIE_VALUE = "ok"

const LOG_FILE = "/var/log/authapp.log"

function getClientIp(req){
  const xff = req.headers["x-forwarded-for"]
  if(xff) return xff.split(",")[0].trim()
  return req.socket.remoteAddress
}

function logFailedLogin(ip,user){
  const line = `FAILED_LOGIN ip=${ip} user=${user} time=${new Date().toISOString()}\n`
  fs.appendFileSync(LOG_FILE,line)
}

function isAuth(req){
  const cookie=req.headers.cookie||""
  return cookie.includes(`${COOKIE_NAME}=${COOKIE_VALUE}`)
}

app.get("/",(req,res)=>{
  res.send("OK")
})

app.get("/login",(req,res)=>{
res.send(`
<h1>Login</h1>
<form method="POST" action="/login">
<input name="username"/>
<input name="password" type="password"/>
<button>Connexion</button>
</form>
`)
})

app.post("/login",(req,res)=>{

const {username,password}=req.body
const ip=getClientIp(req)

if(!USERS[username]||USERS[username]!==password){
logFailedLogin(ip,username)
return res.status(401).send("Unauthorized")
}

res.setHeader("Set-Cookie",`${COOKIE_NAME}=${COOKIE_VALUE}; Path=/; HttpOnly`)
res.redirect("/private")

})

app.get("/private",(req,res)=>{

if(!isAuth(req)){
return res.status(401).send("Unauthorized")
}

res.send("Accès au contenu privé autorisé")

})

app.listen(3000,"127.0.0.1",()=>{
console.log("app running")
})
```

------------------------------------------------------------------------

## 2.3 configuration PM2

Créer le fichier :

``` bash
nano ecosystem.config.cjs
```

``` javascript
module.exports={
 apps:[{
  name:"authapp",
  script:"server.js",
  env:{
   NODE_ENV:"production"
  }
 }]
}
```

Création du fichier de log utilisé par fail2ban :

``` bash
sudo touch /var/log/authapp.log
sudo chown user:adm /var/log/authapp.log
sudo chmod 640 /var/log/authapp.log
```

Démarrage de l'application :

``` bash
pm2 start ecosystem.config.cjs
pm2 save
```

Activation au démarrage :

``` bash
pm2 startup systemd -u user --hp /home/user
```

Test :

``` bash
curl http://127.0.0.1:3000/login
```

------------------------------------------------------------------------

# 3. Configuration du reverse proxy Caddy

Caddy va exposer l'application sur le port **80** et rediriger les
requêtes vers le serveur Node.js.

Modifier :

``` bash
sudo nano /etc/caddy/Caddyfile
```

Contenu :

    :80 {
     reverse_proxy 127.0.0.1:3000
    }

Recharger la configuration :

``` bash
sudo systemctl reload caddy
```

Test :

``` bash
curl http://localhost/login
```

------------------------------------------------------------------------

# 4. Configuration de fail2ban

fail2ban surveille un fichier de log et bannit automatiquement les IP
qui correspondent à un motif.

Ici : plusieurs échecs sur `/login`.

------------------------------------------------------------------------

## 4.1 filtre fail2ban

``` bash
sudo nano /etc/fail2ban/filter.d/authapp.conf
```

    [Definition]
    failregex = ^FAILED_LOGIN ip=<HOST> user=.* time=.*$
    ignoreregex =

------------------------------------------------------------------------

## 4.2 jail fail2ban

``` bash
sudo nano /etc/fail2ban/jail.d/authapp.local
```

    [authapp]
    enabled = true
    filter = authapp
    logpath = /var/log/authapp.log

    maxretry = 5
    findtime = 100
    bantime = 1000

    banaction = nftables-multiport
    port = http,https

Redémarrer fail2ban :

``` bash
sudo systemctl restart fail2ban
```

Vérification :

``` bash
sudo fail2ban-client status
sudo fail2ban-client status authapp
```

------------------------------------------------------------------------

# 5. Tests

## Connexion valide

    curl -i -c cookie.txt -X POST -d "username=paul&password=paul2026" http://localhost/login

Puis :

    curl -b cookie.txt http://localhost/private

Résultat attendu :

    Accès au contenu privé autorisé

------------------------------------------------------------------------

## Accès sans authentification

    curl http://localhost/private

Résultat :

    401 Unauthorized

------------------------------------------------------------------------

# 6. Test du bannissement

Simuler plusieurs échecs :

``` bash
for i in {1..6}
do
curl -X POST -d "username=paul&password=wrong" http://localhost/login
done
```

Vérifier :

``` bash
sudo fail2ban-client status authapp
```

Une IP doit apparaître dans **Banned IP list**.

------------------------------------------------------------------------

# 7. Dépannage

Logs application :

    tail -n 50 /var/log/authapp.log

Logs Caddy :

    sudo journalctl -u caddy -n 50

Logs fail2ban :

    sudo journalctl -u fail2ban -n 50

Redémarrer l'application :

    pm2 restart authapp
