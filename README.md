# Poudlard-L-cole-de-Sorcellerie-
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Poudlard - Accueil</title>
    <style>
        body { font-family: Arial, sans-serif; background-color: #f5f5f5; margin: 0; padding: 0; }
        header { background-color: #222; color: white; padding: 20px; text-align: center; }
        nav a { color: white; margin: 0 10px; text-decoration: none; }
        main { padding: 20px; max-width: 800px; margin: auto; background-color: white; }
        form { display: flex; flex-direction: column; max-width: 300px; margin: auto; }
        input { margin: 5px 0; padding: 10px; }
        button { padding: 10px; background-color: #444; color: white; border: none; cursor: pointer; }
        button:hover { background-color: #666; }
    </style>
</head>
<body>
    <header>
        <h1>Bienvenue à Poudlard</h1>
        <nav>
            <a href="#">Accueil</a>
            <a href="#inscription">Inscription</a>
        </nav>
    </header>
    <main>
        <section>
            <h2>Bienvenue dans l'école de magie</h2>
            <p>Rejoignez-nous pour vivre une aventure magique en ligne, inspirée de l'univers de Poudlard.</p>
        </section>
        <section id="inscription">
            <h2>Inscription</h2>
            <form>
                <input type="text" placeholder="Nom d'utilisateur" required>
                <input type="email" placeholder="Email" required>
                <input type="password" placeholder="Mot de passe" required>
                <button type="submit">S'inscrire</button>
            </form>
        </section>
    </main>
</body>
</html>
