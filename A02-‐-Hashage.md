## 1. Bcrypt
L'utilisation de bcrypt a été intégrée afin de hasher et saler les mots de passe.

## 2. Bcryptjs
Bcrypt est un outil, mais sa version js permet d'être intégré au code.

1. **Importation**:

import bcrypt from "bcrypt";

Afin de hasher et saler on utilise bcrypt.hash

```hash :
const variablehashee = bcrypt.hash(variableahasher, 10);
```

10 étant la valeur du salage.

Comme le hashage et le salage ne donnent jamais le même résultat, on utilise compare pour vérifier que le mot de passe est bien authentique tel qu'il l'a hasher.

```Compare :
bcrypt.compare(variableacomparer, variableauthentique);
```