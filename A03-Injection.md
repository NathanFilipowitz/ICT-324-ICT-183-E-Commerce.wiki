## 1. XSS
La sécurité XSS est protégée via `react-router-dom` où la méthode `useSearchParams()` qui appelle `searchParams.get()` lit l'entrée utilisateur par du texte littéral et traduit la caractère spéciaux. 
Par exemple: 
- `'` -> `%27`
- `<` -> `&lt;`
- `>` -> `&gt;`

Et donc le script ne peut être exécuté

## 2. SQL Injection
La protection contre l'injection SQL à été effectuée grâce au [[requêtes paramétrées de bun](https://bun.com/docs/runtime/sqlite)](https://bun.com/docs/runtime/sqlite). Nous avons utilisé la méthode query():
```javascript
const query = db.query("SELECT * FROM foo WHERE bar = $bar").all({ $bar: "bar" });
```
La méthode `get()` de bun permet de limiter la recherche à une ligne quand il est nécessaire (remplace `LIMIT 1` de SQL).