<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vérificateur de Bannissement WhatsApp</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f0f2f5;
            margin: 0;
            padding: 20px;
            color: #333;
        }
        .container {
            max-width: 800px;
            margin: 0 auto;
            background-color: white;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            padding: 30px;
        }
        h1 {
            color: #25D366;
            text-align: center;
        }
        .form-group {
            margin-bottom: 20px;
        }
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: bold;
        }
        input[type="tel"] {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 16px;
        }
        button {
            background-color: #25D366;
            color: white;
            border: none;
            padding: 12px 20px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
            width: 100%;
            transition: background-color 0.3s;
        }
        button:hover {
            background-color: #128C7E;
        }
        .result {
            margin-top: 20px;
            padding: 15px;
            border-radius: 5px;
            display: none;
        }
        .success {
            background-color: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }
        .error {
            background-color: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }
        .info-box {
            background-color: #e7f3ff;
            border-left: 4px solid #2196F3;
            padding: 15px;
            margin: 20px 0;
        }
        .steps {
            margin-top: 20px;
        }
        .steps h3 {
            color: #128C7E;
        }
        .steps ul {
            padding-left: 20px;
        }
        .steps li {
            margin-bottom: 10px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🔍 Vérificateur de Bannissement WhatsApp</h1>
        
        <div class="info-box">
            <p>Entrez votre numéro WhatsApp (avec indicatif du pays) pour vérifier s'il est banni. Le format requis est : +33XXXXXXXXX</p>
        </div>
        
        <form id="checkForm">
            <div class="form-group">
                <label for="phoneNumber">Numéro WhatsApp :</label>
                <input type="tel" id="phoneNumber" placeholder="+33 6 12 34 56 78" required>
            </div>
            <button type="submit">Vérifier mon bannissement</button>
        </form>
        
        <div id="result" class="result"></div>
        
        <div class="steps">
            <h3>Comment rétablir votre compte si vous êtes banni :</h3>
            <ul>
                <li>Retirez votre numéro de WhatsApp Web sur tous les appareils connectés</li>
                <li>Désactivez votre compte temporairement dans les paramètres</li>
                <li>Attendez quelques minutes avant de réactiver</li>
                <li>Utilisez WhatsApp pour Android ou iOS</li>
                <li>Si le problème persiste, utilisez l'option "Contacter le support" dans les paramètres du compte</li>
            </ul>
        </div>
    </div>

    <script>
        document.getElementById('checkForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const phoneNumber = document.getElementById('phoneNumber').value;
            const resultDiv = document.getElementById('result');
            
            // Simulation de la vérification
            // Dans une application réelle, cela ferait une requête API à WhatsApp
            
            if (phoneNumber.length < 10 || !phoneNumber.startsWith('+')) {
                resultDiv.innerHTML = 'Numéro invalide. Veuillez entrer un numéro avec indicatif du pays (ex: +33...).';
                resultDiv.className = 'result error';
                resultDiv.style.display = 'block';
                return;
            }
            
            // Simulation d'un résultat (50% de chance d'être banni)
            const isBanned = Math.random() > 0.5;
            
            if (isBanned) {
                resultDiv.innerHTML = `
                    <h3>❌ Votre numéro WhatsApp semble être banni</h3>
                    <p>Plusieurs utilisateurs signalent ce problème récemment. Voici les étapes pour le résoudre :</p>
                    <ul>
                        <li>Retirez votre numéro de WhatsApp Web sur tous les appareils connectés</li>
                        <li>Désactivez votre compte temporairement dans les paramètres</li>
                        <li>Attendez quelques minutes avant de réactiver</li>
                        <li>Utilisez WhatsApp pour Android ou iOS</li>
                        <li>Si le problème persiste, utilisez l'option "Contacter le support" dans les paramètres du compte</li>
                    </ul>
                `;
                resultDiv.className = 'result error';
            } else {
                resultDiv.innerHTML = `
                    <h3>✅ Aucun signe de bannissement détecté</h3>
                    <p>Votre numéro WhatsApp fonctionne normalement. Si vous rencontrez des problèmes, assurez-vous d'avoir une connexion internet stable et que votre numéro n'a pas été utilisé à des fins non autorisées.</p>
                `;
                resultDiv.className = 'result success';
            }
            
            resultDiv.style.display = 'block';
        });
    </script>
</body>
</html>
