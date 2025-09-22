# redirection-250-listes-citoyennes

<!DOCTYPE html>
<html>
<head>
    <title>Envoyer le message</title>
    <style>
        .platform-button {
            padding: 10px 20px;
            margin: 10px;
            font-size: 16px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <h1>Choisissez une plateforme pour envoyer le message :</h1>
    <p>Message type : "Bonjour, voici le message que je souhaite vous partager !"</p>

    <button class="platform-button" onclick="sendToWhatsApp()">WhatsApp</button>
    <button class="platform-button" onclick="sendToSMS()">SMS</button>

    <script>
        function sendToWhatsApp() {
            const phoneNumber = prompt("Entrez le numéro de téléphone (format international, ex: +33612345678) :");
            if (phoneNumber) {
                const message = encodeURIComponent("Bonjour, voici le message que je souhaite vous partager !");
                window.location.href = `https://wa.me/${phoneNumber}?text=${message}`;
            }
        }

        function sendToSMS() {
            const phoneNumber = prompt("Entrez le numéro de téléphone (format international, ex: +33612345678) :");
            if (phoneNumber) {
                const message = encodeURIComponent("Bonjour, voici le message que je souhaite vous partager !");
                window.location.href = `sms:${phoneNumber}?body=${message}`;
            }
        }
    </script>
</body>
</html>
