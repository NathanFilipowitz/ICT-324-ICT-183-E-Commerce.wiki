## 1. SQL
Nous avons utilisé la requête SQL suivante:
```SQL
SELECT * FROM commands WHERE id = $orderId AND clients_id = $clientId`
```
pour vérifier si l'utilisateur à un lien à la commande recherchée.

## 2. Jason Web Token (JWT)
Nous avons implémenté une vérification de l'utilisateur avec un JWT pour authentifier son identité via serveur avec le package `jasonwebtoken` à l'aide d'un [Tuto Authentification](https://wawasensei.dev/tuto/tuto-authentification-refresh-json-web-token-en-nodejs-avec-express):

1. **Génération**:

variable `user`:

```json
{
  id: 1,
  name: "John Doe",
  username: "john.d"
}
```

création du token avec clé secrète:

```javascript
jwt.sign(user, process.env.ACCESS_TOKEN_SECRET, {expiresIn: '1h'});
```
2. **Stockage**:
```javascript
localStorage.setItem("JWT", data.token);
```
3. **Envoi**:
```javascript
fetch(`/api/order/${id}`, {  
    method: 'GET',  
    headers: {  
        'Content-Type': 'application/json',  
        'Authorization': `Bearer ${clientToken}`  
    }  
})
```
4. **Contrôle de l'expiration**
- token reçu:
```json
{
  id: 1,
  name: 'Alice Smith',
  username: 'alice.s',
  iat: 1774858337,
  exp: 1774861937
}
```
- check expiration:
```javascript
Date.now() >= exp * 1000
```
5. **Vérification**
```javascript
jwt.verify(token, process.env.ACCESS_TOKEN_SECRET);
```
6. **Récupération**
```javascript
localStorage.getItem("JWT");
```
7. **Lecture**:
Avec `jwt-decode`
```javascript
const { id, name, username } = jwtDecode(token);
```