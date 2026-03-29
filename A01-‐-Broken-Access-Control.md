## 1. SQL
Nous avons utilisé la requête SQL suivante:
```SQL
SELECT * FROM commands WHERE id = $orderId AND clients_id = $clientId`
```
pour vérifier si l'utilisateur à un lien à la commande recherchée.

## 2. Jason Web Token (JWT)
Nous avons implémenté une vérification de l'utilisateur avec un JWT pour authentifier son identité via serveur avec le package: `jasonwebtoken` comme ceci:

1. **Génération**:

variable `user`:

```json
{
  id: 1,
  name: "John Doe",
  username: "john.d",
  password: "john123",
}
```

création token avec clé secrète et expiration:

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
4. **Lecture**:
```javascript
localStorage.getItem("JWT");
```