ceci est une brève explication pour chacun des points de terminaison d'authentification.

# Route public

### POST api/auth/registre:
Permet aux nouveaux utilisateurs de s'inscrire sur l'application, en fournissant les détails nécessaires tels que le nom, l'adresse e-mail et rôle et téléphone le mot de passe. La vérification de l'e-mail est requise lors de l'inscription pour garantir la propriété de l'e-mail fourni.

### POST api/auth/login:
Permet aux utilisateurs de se connecter à leurs comptes en fournissant un e-mail et un mot de passe valides. Une fois la connexion réussie, l'application génère un token Web JSON (JWT) pour l'authentification.

### POST api/auth/logout:
Permet aux utilisateurs de se déconnecter de leur compte.

