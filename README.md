<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Spotted</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-color: #f9f9f9;
            --surface-color: #ffffff;
            --input-bg: #efefef;
            --border-color: #e0e0e0;
            --text-main: #222222;
            --text-muted: #777777;
            --btn-bg: #222222;
            --btn-text: #ffffff;
            --heart-red: #d92626;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            line-height: 1.5;
            padding-bottom: 60px;
        }

        /* Header centré */
        header {
            background-color: var(--surface-color);
            border-bottom: 1px solid var(--border-color);
            padding: 20px 24px 16px;
            position: sticky;
            top: 0;
            z-index: 100;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 12px;
        }

        .logo {
            font-family: "The Seasons", "Cormorant Garamond", Georgia, serif;
            font-size: 3rem;
            font-weight: 700;
            color: #000000;
            letter-spacing: 0.5px;
            line-height: 1;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo .heart {
            color: var(--heart-red);
            font-size: 2.2rem;
            line-height: 1;
        }

        .user-controls {
            display: flex;
            gap: 12px;
            align-items: center;
            flex-wrap: wrap;
            justify-content: center;
        }

        .lang-switch {
            display: inline-flex;
            border: 1px solid var(--border-color);
            border-radius: 8px;
            overflow: hidden;
            background: var(--surface-color);
        }

        .lang-btn {
            border-radius: 0;
            padding: 5px 10px;
            font-size: 0.8rem;
            background: transparent;
            color: var(--text-muted);
        }

        .lang-btn.active {
            background: #000000;
            color: #ffffff;
        }

        /* Conteneur principal et vue dédiée création de compte */
        main {
            max-width: 680px;
            margin: 36px auto;
            padding: 0 20px;
        }

        .account-page {
            display: none;
            max-width: 460px;
            margin: 36px auto;
            padding: 24px;
            background: var(--surface-color);
            border: 1px solid var(--border-color);
            border-radius: 14px;
        }

        .account-page-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 16px;
            gap: 8px;
        }

        .account-page-header h2 {
            font-size: 1.2rem;
        }

        /* Zone de dépôt de message */
        .composer-box {
            background-color: var(--input-bg);
            border-radius: 16px;
            padding: 16px 20px;
            margin-bottom: 24px;
            display: flex;
            flex-direction: column;
            gap: 12px;
            border: 1px solid transparent;
            transition: border-color 0.2s;
        }

        .composer-box:focus-within {
            border-color: #cccccc;
        }

        .composer-box textarea {
            width: 100%;
            background: transparent;
            border: none;
            resize: none;
            outline: none;
            font-size: 1rem;
            color: var(--text-main);
            min-height: 80px;
        }

        .meta-row {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
            align-items: center;
            border-top: 1px solid #e2e2e2;
            padding-top: 10px;
        }

        .meta-row input,
        .meta-row select {
            background: #ffffff;
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 0.9rem;
            outline: none;
            color: var(--text-main);
        }

        .meta-row input[type="number"] {
            width: 115px;
        }

        .meta-row select {
            min-width: 160px;
        }

        .location-row {
            display: flex;
            gap: 8px;
            align-items: center;
            border-top: 1px solid #e2e2e2;
            padding-top: 10px;
        }

        .location-row input {
            flex: 1;
            background: #ffffff;
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 0.9rem;
            outline: none;
            color: var(--text-main);
        }

        .anon-row {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 0.88rem;
            color: var(--text-main);
        }

        .composer-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;
        }

        .composer-status {
            display: flex;
            align-items: center;
            gap: 10px;
            flex-wrap: wrap;
        }

        .composer-hint {
            font-size: 0.85rem;
            color: var(--text-muted);
        }

        .inline-account-btn {
            padding: 5px 12px;
            font-size: 0.82rem;
        }

        /* Barre de filtres par géolocalisation */
        .filter-bar {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
            margin-bottom: 24px;
            align-items: center;
        }

        .filter-label {
            font-size: 0.85rem;
            color: var(--text-muted);
            margin-right: 4px;
        }

        .filter-chip {
            background: var(--surface-color);
            border: 1px solid var(--border-color);
            color: var(--text-main);
            padding: 6px 14px;
            border-radius: 20px;
            font-size: 0.85rem;
            cursor: pointer;
            transition: all 0.2s;
        }

        .filter-chip:hover {
            border-color: #999999;
        }

        .filter-chip.active {
            background: #000000;
            color: #ffffff;
            border-color: #000000;
        }

        /* Boutons */
        button {
            cursor: pointer;
            border: none;
            border-radius: 8px;
            padding: 8px 16px;
            font-size: 0.9rem;
            font-weight: 500;
            transition: opacity 0.2s, background-color 0.2s;
        }

        button:hover {
            opacity: 0.85;
        }

        .btn-primary {
            background-color: var(--btn-bg);
            color: var(--btn-text);
        }

        .btn-outline {
            background-color: transparent;
            border: 1px solid var(--border-color);
            color: var(--text-main);
        }

        .btn-text {
            background: transparent;
            color: var(--text-muted);
            padding: 4px 8px;
            font-size: 0.85rem;
        }

        .btn-text:hover {
            color: var(--text-main);
            background-color: var(--input-bg);
        }

        /* Fil des messages */
        .feed {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .city-group-header {
            font-size: 0.95rem;
            font-weight: 700;
            color: #000000;
            margin-top: 10px;
            margin-bottom: -8px;
            padding-bottom: 6px;
            border-bottom: 1px solid var(--border-color);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .post-card {
            background-color: var(--surface-color);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            padding: 20px;
        }

        .post-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 8px;
            gap: 8px;
            flex-wrap: wrap;
        }

        .post-author {
            font-size: 0.85rem;
            font-weight: 600;
            color: var(--text-muted);
        }

        .post-meta-badges {
            display: flex;
            gap: 6px;
            align-items: center;
            flex-wrap: wrap;
        }

        .post-badge {
            font-size: 0.78rem;
            color: var(--text-muted);
            background: var(--input-bg);
            padding: 3px 9px;
            border-radius: 12px;
        }

        .post-content {
            font-size: 1.05rem;
            margin-bottom: 14px;
            white-space: pre-wrap;
        }

        .post-actions {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
            align-items: center;
            border-top: 1px solid var(--input-bg);
            padding-top: 12px;
        }

        .replies-section {
            margin-top: 12px;
            padding-top: 10px;
            border-top: 1px dashed var(--border-color);
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .reply-item {
            background: var(--bg-color);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 0.88rem;
        }

        .reply-meta {
            font-size: 0.76rem;
            color: var(--text-muted);
            font-weight: 600;
            margin-bottom: 2px;
        }

        /* Modales */
        .modal-overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.3);
            justify-content: center;
            align-items: center;
            z-index: 200;
        }

        .modal {
            background: var(--surface-color);
            width: 90%;
            max-width: 460px;
            border-radius: 14px;
            padding: 24px;
            border: 1px solid var(--border-color);
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 16px;
        }

        .modal-header h2 {
            font-size: 1.2rem;
        }

        .form-group {
            margin-bottom: 14px;
        }

        .form-group label {
            display: block;
            font-size: 0.85rem;
            color: var(--text-muted);
            margin-bottom: 4px;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 10px 12px;
            background: var(--input-bg);
            border: 1px solid transparent;
            border-radius: 8px;
            outline: none;
            font-size: 0.95rem;
        }

        .verification-box {
            background: var(--input-bg);
            padding: 12px;
            border-radius: 8px;
            font-size: 0.85rem;
            margin-bottom: 14px;
            color: var(--text-main);
        }

        /* Espace messagerie privée */
        .inbox-list {
            max-height: 260px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 10px;
            margin-bottom: 16px;
        }

        .dm-item {
            background: var(--input-bg);
            padding: 10px 12px;
            border-radius: 8px;
            font-size: 0.9rem;
        }

        .dm-meta {
            font-size: 0.75rem;
            color: var(--text-muted);
            margin-bottom: 4px;
            font-weight: 600;
        }

        .empty-state {
            text-align: center;
            color: var(--text-muted);
            font-size: 0.9rem;
            padding: 20px 0;
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">Spotted <span class="heart">♥</span></div>
        <div class="user-controls" id="userControls">
            <!-- Rempli par JS -->
        </div>
        <div class="lang-switch" aria-label="Language switch">
            <button class="lang-btn" id="langBtnFr" type="button" onclick="setLanguage('fr')">FR</button>
            <button class="lang-btn" id="langBtnEn" type="button" onclick="setLanguage('en')">EN</button>
        </div>
    </header>

    <!-- Vue dédiée à la création de compte et à l'activation par code -->
    <section class="account-page" id="accountPage">
        <div class="account-page-header">
            <h2 id="accountPageTitle">Créer un compte</h2>
            <button class="btn-text" id="backToFeedBtn" type="button" onclick="showFeedPage()">Retour aux messages</button>
        </div>

        <div id="registrationStep">
            <p id="accountPageDesc" style="font-size: 0.85rem; color: var(--text-muted); margin-bottom: 16px;">
                Compte sans page personnelle. Renseignez votre prénom, votre nom, votre date de naissance et votre adresse e-mail pour recevoir un code de vérification.
            </p>
            <div class="form-group">
                <label id="firstNameLabel">Prénom</label>
                <input type="text" id="firstNameInput" placeholder="Ex: Camille">
            </div>
            <div class="form-group">
                <label id="lastNameLabel">Nom</label>
                <input type="text" id="lastNameInput" placeholder="Ex: Laurent">
            </div>
            <div class="form-group">
                <label id="birthDateLabel">Date de naissance</label>
                <input type="date" id="birthDateInput">
            </div>
            <div class="form-group">
                <label id="emailLabel">Adresse e-mail</label>
                <input type="email" id="emailInput" placeholder="exemple@domaine.com">
            </div>
            <button class="btn-primary" id="sendVerificationBtn" type="button" style="width: 100%;" onclick="sendVerificationEmail()">Envoyer le mail de vérification</button>
        </div>

        <div id="verificationStep" style="display: none;">
            <div class="verification-box" id="verificationNotice">
                <!-- Rempli par JS -->
            </div>
            <div class="form-group">
                <label id="verificationCodeLabel">Code de vérification reçu par e-mail</label>
                <input type="text" id="verificationCodeInput" maxlength="6" placeholder="Ex: 123456">
            </div>
            <button class="btn-primary" id="activateAccountBtn" type="button" style="width: 100%;" onclick="verifyAccount()">Activer le compte</button>
        </div>
    </section>

    <main id="feedPage">
        <!-- Rectangle gris épuré pour écrire un message -->
        <div class="composer-box">
            <textarea id="postInput" placeholder="Écrivez un message ou une attention pour quelqu'un..."></textarea>

            <div class="meta-row">
                <input type="number" id="ageInput" min="1" max="120" placeholder="Âge *" required>
                <select id="genderInput" required>
                    <option value="" id="genderPlaceholder">Genre *</option>
                    <option value="Femme" id="genderFemale">Femme</option>
                    <option value="Homme" id="genderMale">Homme</option>
                    <option value="Non binaire" id="genderNonBinary">Non binaire</option>
                    <option value="Autre" id="genderOther">Autre</option>
                </select>
            </div>

            <div class="location-row">
                <input type="text" id="locationInput" placeholder="Lieu (ex : Lower East Side, New York)">
                <button class="btn-outline" id="locateBtn" type="button" onclick="detectLocation()">Localiser</button>
            </div>

            <div class="anon-row">
                <input type="checkbox" id="anonymousPostCheckbox" checked>
                <label for="anonymousPostCheckbox" id="anonPostLabel">Rester anonyme publiquement (prénom et nom masqués)</label>
            </div>

            <div class="composer-footer">
                <div class="composer-status">
                    <span class="composer-hint" id="composerHint">Un compte vérifié est requis pour publier ou répondre.</span>
                    <button class="btn-outline inline-account-btn" id="composerAccountBtn" type="button" onclick="openRegistrationPage()">Créer un compte</button>
                </div>
                <button class="btn-primary" id="publishBtn" type="button" onclick="publishPost()">Publier</button>
            </div>
        </div>

        <!-- Filtres / Groupement par ville -->
        <div class="filter-bar" id="filterBar">
            <!-- Rempli par JS -->
        </div>

        <!-- Fil des messages regroupés par ville -->
        <div class="feed" id="feed">
            <!-- Rempli par JS -->
        </div>
    </main>

    <!-- Modale Répondre publiquement à un message -->
    <div class="modal-overlay" id="replyModal">
        <div class="modal">
            <div class="modal-header">
                <h2 id="replyModalTitle">Répondre au message</h2>
                <button class="btn-text" id="closeReplyModalBtn" type="button" onclick="closeModal('replyModal')">Fermer</button>
            </div>
            <div class="form-group">
                <label id="replyInputLabel">Votre réponse</label>
                <textarea id="replyInput" rows="3" placeholder="Écrivez votre réponse..."></textarea>
            </div>
            <div class="form-group anon-row">
                <input type="checkbox" id="revealReplyIdentityCheckbox">
                <label for="revealReplyIdentityCheckbox" id="revealReplyIdentityLabel">Lever l'anonymat (afficher mon prénom et mon nom)</label>
            </div>
            <button class="btn-primary" id="submitReplyBtn" type="button" style="width: 100%;" onclick="submitReply()">Publier la réponse</button>
        </div>
    </div>

    <!-- Modale Envoyer un Message Privé à l'auteur -->
    <div class="modal-overlay" id="sendDmModal">
        <div class="modal">
            <div class="modal-header">
                <h2 id="dmRecipientTitle">Message privé à l'auteur</h2>
                <button class="btn-text" id="closeDmModalBtn" type="button" onclick="closeModal('sendDmModal')">Fermer</button>
            </div>
            <div class="form-group">
                <label id="dmInputLabel">Votre message privé dans l'espace messagerie</label>
                <textarea id="dmInput" rows="4" placeholder="Écrivez votre message privé à l'auteur..."></textarea>
            </div>
            <div class="form-group anon-row">
                <input type="checkbox" id="revealDmIdentityCheckbox">
                <label for="revealDmIdentityCheckbox" id="revealDmIdentityLabel">Lever l'anonymat (afficher mon prénom et mon nom à l'auteur)</label>
            </div>
            <button class="btn-primary" id="sendDmBtn" type="button" style="width: 100%;" onclick="sendPrivateMessage()">Envoyer en messagerie privée</button>
        </div>
    </div>

    <!-- Modale Espace Messagerie Privée -->
    <div class="modal-overlay" id="inboxModal">
        <div class="modal">
            <div class="modal-header">
                <h2 id="inboxModalTitle">Espace messagerie privée</h2>
                <button class="btn-text" id="closeInboxModalBtn" type="button" onclick="closeModal('inboxModal')">Fermer</button>
            </div>
            <div class="inbox-list" id="inboxList">
                <!-- Rempli par JS -->
            </div>
        </div>
    </div>

    <script>
        const TRANSLATIONS = {
            fr: {
                pageTitle: "Spotted",
                createAccount: "Créer un compte",
                backToFeed: "Retour aux messages",
                accountDesc: "Compte sans page personnelle. Renseignez votre prénom, votre nom, votre date de naissance et votre adresse e-mail pour recevoir un code de vérification.",
                firstNameLabel: "Prénom",
                firstNamePlaceholder: "Ex: Camille",
                lastNameLabel: "Nom",
                lastNamePlaceholder: "Ex: Laurent",
                birthDateLabel: "Date de naissance",
                emailLabel: "Adresse e-mail",
                emailPlaceholder: "exemple@domaine.com",
                sendVerification: "Envoyer le mail de vérification",
                verificationCodeLabel: "Code de vérification reçu par e-mail",
                verificationCodePlaceholder: "Ex: 123456",
                activateAccount: "Activer le compte",
                verificationNotice: (email, code) => `Un e-mail de vérification a été préparé pour <strong>${escapeHtml(email)}</strong>.<br>Code de vérification (simulation locale sans serveur e-mail) : <strong>${escapeHtml(code)}</strong>`,
                invalidAccountForm: "Veuillez renseigner votre prénom, votre nom, votre date de naissance et une adresse e-mail valide.",
                invalidCode: "Le code de vérification est incorrect.",
                accountActivated: "Votre compte est vérifié et activé.",
                verifiedAccountPrefix: "Compte vérifié",
                inboxBtn: (count) => `Messagerie (${count})`,
                logoutBtn: "Déconnexion",
                composerHintVerified: "Compte vérifié : vous pouvez publier, répondre et envoyer des messages privés.",
                composerHintGuest: "Un compte vérifié est requis pour publier ou répondre.",
                postPlaceholder: "Écrivez un message ou une attention pour quelqu'un...",
                agePlaceholder: "Âge *",
                genderPlaceholder: "Genre *",
                genderFemale: "Femme",
                genderMale: "Homme",
                genderNonBinary: "Non binaire",
                genderOther: "Autre",
                locationPlaceholder: "Lieu (ex : Lower East Side, New York)",
                locateBtn: "Localiser",
                anonPostLabel: "Rester anonyme publiquement (prénom et nom masqués)",
                publishBtn: "Publier",
                geoLabel: "Géolocalisation :",
                allCities: (count) => `Toutes (${count})`,
                noPostsForZone: "Aucun message pour cette zone.",
                messageSingular: "message",
                messagePlural: "messages",
                anonymous: "Anonyme",
                unspecified: "Non précisé",
                yearsOld: (age) => `${age} ans`,
                likeBtn: (count) => `J'aime (${count})`,
                dislikeBtn: (count) => `J'aime pas (${count})`,
                replyBtn: (count) => `Répondre (${count})`,
                dmBtn: "Message privé à l'auteur",
                replyModalTitle: "Répondre au message",
                closeBtn: "Fermer",
                replyInputLabel: "Votre réponse",
                replyPlaceholder: "Écrivez votre réponse...",
                revealReplyIdentityLabel: "Lever l'anonymat (afficher mon prénom et mon nom)",
                submitReplyBtn: "Publier la réponse",
                dmModalTitle: (label) => `Message privé à ${label}`,
                anonymousAuthorLabel: "l'auteur (anonyme)",
                dmInputLabel: "Votre message privé dans l'espace messagerie",
                dmPlaceholder: "Écrivez votre message privé à l'auteur...",
                revealDmIdentityLabel: "Lever l'anonymat (afficher mon prénom et mon nom à l'auteur)",
                sendDmBtn: "Envoyer en messagerie privée",
                inboxModalTitle: "Espace messagerie privée",
                emptyInbox: "Aucun message privé pour le moment.",
                dmSentAlert: "Message privé envoyé dans l'espace messagerie.",
                receivedFrom: (sender) => `Reçu de ${sender}`,
                sentTo: (recipient, sender) => `Envoyé à ${recipient} (en tant que ${sender})`,
                missingPostText: "Veuillez écrire un message avant de publier.",
                missingAge: "Veuillez indiquer un âge valide (obligatoire).",
                missingGender: "Veuillez sélectionner un genre (obligatoire).",
                geoNotSupported: "La géolocalisation n'est pas prise en charge par ce navigateur.",
                searchingLocation: "Recherche de la position...",
                detectedLocation: "Position détectée",
                geoFetchError: "Impossible de récupérer le nom de la ville. Vous pouvez la saisir manuellement.",
                geoDenied: "Autorisation de localisation refusée. Vous pouvez saisir une ville manuellement.",
                seedPosts: [
                    {
                        id: 1,
                        authorId: "demo_user_1",
                        author: "Anonyme",
                        realAuthor: "Alex Martin",
                        age: 22,
                        gender: "Non binaire",
                        text: "À la personne qui lit toujours près de la fenêtre de la bibliothèque le mardi matin, ton sourire illumine toute la pièce.",
                        location: "Lower East Side, New York",
                        city: "New York",
                        likes: 4,
                        dislikes: 0,
                        replies: []
                    },
                    {
                        id: 2,
                        authorId: "demo_user_2",
                        author: "Anonyme",
                        realAuthor: "Camille Laurent",
                        age: 24,
                        gender: "Femme",
                        text: "Merci au musicien dans le parc hier après-midi, c'était un moment magnifique.",
                        location: "Le Marais, Paris",
                        city: "Paris",
                        likes: 7,
                        dislikes: 0,
                        replies: []
                    }
                ]
            },
            en: {
                pageTitle: "Spotted",
                createAccount: "Create an account",
                backToFeed: "Back to posts",
                accountDesc: "Simple account with no personal profile page. Enter your first name, last name, date of birth, and email address to receive a verification code.",
                firstNameLabel: "First name",
                firstNamePlaceholder: "e.g. Camille",
                lastNameLabel: "Last name",
                lastNamePlaceholder: "e.g. Laurent",
                birthDateLabel: "Date of birth",
                emailLabel: "Email address",
                emailPlaceholder: "name@example.com",
                sendVerification: "Send verification email",
                verificationCodeLabel: "Verification code sent by email",
                verificationCodePlaceholder: "e.g. 123456",
                activateAccount: "Activate account",
                verificationNotice: (email, code) => `A verification email has been prepared for <strong>${escapeHtml(email)}</strong>.<br>Verification code (local simulation without an email server): <strong>${escapeHtml(code)}</strong>`,
                invalidAccountForm: "Please enter your first name, last name, date of birth, and a valid email address.",
                invalidCode: "The verification code is incorrect.",
                accountActivated: "Your account is verified and active.",
                verifiedAccountPrefix: "Verified account",
                inboxBtn: (count) => `Messages (${count})`,
                logoutBtn: "Log out",
                composerHintVerified: "Verified account: you can post, reply, and send private messages.",
                composerHintGuest: "A verified account is required to post or reply.",
                postPlaceholder: "Write a message or a kind note for someone...",
                agePlaceholder: "Age *",
                genderPlaceholder: "Gender *",
                genderFemale: "Woman",
                genderMale: "Man",
                genderNonBinary: "Non-binary",
                genderOther: "Other",
                locationPlaceholder: "Location (e.g. Lower East Side, New York)",
                locateBtn: "Locate",
                anonPostLabel: "Stay publicly anonymous (first and last name hidden)",
                publishBtn: "Publish",
                geoLabel: "Location:",
                allCities: (count) => `All (${count})`,
                noPostsForZone: "No posts in this area.",
                messageSingular: "post",
                messagePlural: "posts",
                anonymous: "Anonymous",
                unspecified: "Unspecified",
                yearsOld: (age) => `${age} yrs`,
                likeBtn: (count) => `Like (${count})`,
                dislikeBtn: (count) => `Dislike (${count})`,
                replyBtn: (count) => `Reply (${count})`,
                dmBtn: "Private message to author",
                replyModalTitle: "Reply to post",
                closeBtn: "Close",
                replyInputLabel: "Your reply",
                replyPlaceholder: "Write your reply...",
                revealReplyIdentityLabel: "Reveal identity (show my first and last name)",
                submitReplyBtn: "Post reply",
                dmModalTitle: (label) => `Private message to ${label}`,
                anonymousAuthorLabel: "the author (anonymous)",
                dmInputLabel: "Your private message in the messaging space",
                dmPlaceholder: "Write your private message to the author...",
                revealDmIdentityLabel: "Reveal identity (show my first and last name to the author)",
                sendDmBtn: "Send private message",
                inboxModalTitle: "Private messaging space",
                emptyInbox: "No private messages yet.",
                dmSentAlert: "Private message sent in the messaging space.",
                receivedFrom: (sender) => `Received from ${sender}`,
                sentTo: (recipient, sender) => `Sent to ${recipient} (as ${sender})`,
                missingPostText: "Please write a message before publishing.",
                missingAge: "Please enter a valid age (required).",
                missingGender: "Please select a gender (required).",
                geoNotSupported: "Geolocation is not supported by this browser.",
                searchingLocation: "Finding location...",
                detectedLocation: "Detected location",
                geoFetchError: "Unable to fetch the city name. You can enter it manually.",
                geoDenied: "Location permission denied. You can enter a city manually.",
                seedPosts: [
                    {
                        id: 1,
                        authorId: "demo_user_1",
                        author: "Anonymous",
                        realAuthor: "Alex Martin",
                        age: 22,
                        gender: "Non-binary",
                        text: "To the person reading near the library window on Tuesday mornings, your smile brightens the whole room.",
                        location: "Lower East Side, New York",
                        city: "New York",
                        likes: 4,
                        dislikes: 0,
                        replies: []
                    },
                    {
                        id: 2,
                        authorId: "demo_user_2",
                        author: "Anonymous",
                        realAuthor: "Camille Laurent",
                        age: 24,
                        gender: "Woman",
                        text: "Thank you to the musician in the park yesterday afternoon, it was a lovely moment.",
                        location: "Le Marais, Paris",
                        city: "Paris",
                        likes: 7,
                        dislikes: 0,
                        replies: []
                    }
                ]
            }
        };

        let currentLang = localStorage.getItem('spotted_lang') === 'en' ? 'en' : 'fr';

        function t(key, ...args) {
            const dict = TRANSLATIONS[currentLang] || TRANSLATIONS.fr;
            const val = dict[key];
            return typeof val === 'function' ? val(...args) : val;
        }

        // --- Données initiales et Stockage local ---
        let currentUser = JSON.parse(localStorage.getItem('spotted_user')) || null;
        let pendingRegistration = null;

        const storedPosts = JSON.parse(localStorage.getItem('spotted_posts'));
        let posts = Array.isArray(storedPosts) ? storedPosts : TRANSLATIONS[currentLang].seedPosts;

        let messages = JSON.parse(localStorage.getItem('spotted_messages')) || [];
        let activePostIdForReply = null;
        let activeRecipient = null;
        let selectedCity = 'Toutes';

        function setLanguage(lang) {
            currentLang = lang === 'en' ? 'en' : 'fr';
            localStorage.setItem('spotted_lang', currentLang);
            document.documentElement.lang = currentLang;
            applyStaticTranslations();
            renderHeader();
            renderFilterBar();
            renderFeed();
        }

        function applyStaticTranslations() {
            document.title = t('pageTitle');
            document.getElementById('langBtnFr').classList.toggle('active', currentLang === 'fr');
            document.getElementById('langBtnEn').classList.toggle('active', currentLang === 'en');

            document.getElementById('accountPageTitle').textContent = t('createAccount');
            document.getElementById('backToFeedBtn').textContent = t('backToFeed');
            document.getElementById('accountPageDesc').textContent = t('accountDesc');
            document.getElementById('firstNameLabel').textContent = t('firstNameLabel');
            document.getElementById('firstNameInput').placeholder = t('firstNamePlaceholder');
            document.getElementById('lastNameLabel').textContent = t('lastNameLabel');
            document.getElementById('lastNameInput').placeholder = t('lastNamePlaceholder');
            document.getElementById('birthDateLabel').textContent = t('birthDateLabel');
            document.getElementById('emailLabel').textContent = t('emailLabel');
            document.getElementById('emailInput').placeholder = t('emailPlaceholder');
            document.getElementById('sendVerificationBtn').textContent = t('sendVerification');
            document.getElementById('verificationCodeLabel').textContent = t('verificationCodeLabel');
            document.getElementById('verificationCodeInput').placeholder = t('verificationCodePlaceholder');
            document.getElementById('activateAccountBtn').textContent = t('activateAccount');

            if (pendingRegistration) {
                document.getElementById('verificationNotice').innerHTML = t('verificationNotice', pendingRegistration.email, pendingRegistration.code);
            }

            document.getElementById('postInput').placeholder = t('postPlaceholder');
            document.getElementById('ageInput').placeholder = t('agePlaceholder');
            document.getElementById('genderPlaceholder').textContent = t('genderPlaceholder');
            document.getElementById('genderFemale').textContent = t('genderFemale');
            document.getElementById('genderMale').textContent = t('genderMale');
            document.getElementById('genderNonBinary').textContent = t('genderNonBinary');
            document.getElementById('genderOther').textContent = t('genderOther');
            document.getElementById('locationInput').placeholder = t('locationPlaceholder');
            document.getElementById('locateBtn').textContent = t('locateBtn');
            document.getElementById('anonPostLabel').textContent = t('anonPostLabel');
            document.getElementById('composerAccountBtn').textContent = t('createAccount');
            document.getElementById('publishBtn').textContent = t('publishBtn');

            document.getElementById('replyModalTitle').textContent = t('replyModalTitle');
            document.getElementById('closeReplyModalBtn').textContent = t('closeBtn');
            document.getElementById('replyInputLabel').textContent = t('replyInputLabel');
            document.getElementById('replyInput').placeholder = t('replyPlaceholder');
            document.getElementById('revealReplyIdentityLabel').textContent = t('revealReplyIdentityLabel');
            document.getElementById('submitReplyBtn').textContent = t('submitReplyBtn');

            document.getElementById('closeDmModalBtn').textContent = t('closeBtn');
            document.getElementById('dmInputLabel').textContent = t('dmInputLabel');
            document.getElementById('dmInput').placeholder = t('dmPlaceholder');
            document.getElementById('revealDmIdentityLabel').textContent = t('revealDmIdentityLabel');
            document.getElementById('sendDmBtn').textContent = t('sendDmBtn');

            if (activeRecipient) {
                const titleLabel = activeRecipient.label === "Anonyme" || activeRecipient.label === "Anonymous"
                    ? t('anonymousAuthorLabel')
                    : activeRecipient.label;
                document.getElementById('dmRecipientTitle').textContent = t('dmModalTitle', titleLabel);
            }

            document.getElementById('inboxModalTitle').textContent = t('inboxModalTitle');
            document.getElementById('closeInboxModalBtn').textContent = t('closeBtn');
        }

        // --- Navigation entre la vue création de compte et le fil ---
        function openRegistrationPage() {
            pendingRegistration = null;
            document.getElementById('registrationStep').style.display = 'block';
            document.getElementById('verificationStep').style.display = 'none';
            document.getElementById('verificationCodeInput').value = '';
            document.getElementById('feedPage').style.display = 'none';
            document.getElementById('accountPage').style.display = 'block';
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function showFeedPage() {
            document.getElementById('accountPage').style.display = 'none';
            document.getElementById('feedPage').style.display = 'block';
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // --- Extraction de la ville pour le regroupement ---
        function extractCity(rawLocation) {
            if (!rawLocation || !rawLocation.trim()) return t('unspecified');
            const cleaned = rawLocation.trim();
            const lower = cleaned.toLowerCase();

            const knownCities = [
                { match: ["new york", "nyc", "manhattan", "brooklyn", "lower east side", "soho", "queens", "bronx"], city: "New York" },
                { match: ["paris", "montmartre", "marais", "belleville", "bastille"], city: "Paris" },
                { match: ["genève", "geneva", "carouge", "eaux-vives"], city: currentLang === 'en' ? "Geneva" : "Genève" },
                { match: ["lyon", "bellecour", "croix-rousse"], city: "Lyon" },
                { match: ["londres", "london", "shoreditch", "camden"], city: currentLang === 'en' ? "London" : "Londres" }
            ];

            for (const entry of knownCities) {
                if (entry.match.some(keyword => lower.includes(keyword))) {
                    return entry.city;
                }
            }

            if (cleaned.includes(',')) {
                const parts = cleaned.split(',').map(p => p.trim()).filter(Boolean);
                return parts[parts.length - 1];
            }

            return cleaned;
        }

        // --- Géolocalisation automatique via le navigateur ---
        function detectLocation() {
            const locInput = document.getElementById('locationInput');
            if (!navigator.geolocation) {
                alert(t('geoNotSupported'));
                return;
            }
            locInput.value = t('searchingLocation');
            navigator.geolocation.getCurrentPosition(
                async (position) => {
                    try {
                        const { latitude, longitude } = position.coords;
                        const response = await fetch(
                            `https://nominatim.openstreetmap.org/reverse?format=json&lat=${latitude}&lon=${longitude}`
                        );
                        const data = await response.json();
                        const addr = data.address || {};
                        const neighbourhood = addr.neighbourhood || addr.suburb || addr.quarter || "";
                        const city = addr.city || addr.town || addr.village || addr.state || "";
                        locInput.value = [neighbourhood, city].filter(Boolean).join(", ") || t('detectedLocation');
                    } catch (e) {
                        locInput.value = "";
                        alert(t('geoFetchError'));
                    }
                },
                () => {
                    locInput.value = "";
                    alert(t('geoDenied'));
                }
            );
        }

        // --- Initialisation ---
        function init() {
            document.documentElement.lang = currentLang;
            applyStaticTranslations();
            renderHeader();
            renderFilterBar();
            renderFeed();
        }

        function saveData() {
            localStorage.setItem('spotted_posts', JSON.stringify(posts));
            localStorage.setItem('spotted_messages', JSON.stringify(messages));
            if (currentUser) {
                localStorage.setItem('spotted_user', JSON.stringify(currentUser));
            }
        }

        function hasVerifiedAccount() {
            return Boolean(currentUser && currentUser.verified && currentUser.id);
        }

        // --- Gestion du compte et vérification par e-mail ---
        function sendVerificationEmail() {
            const firstName = document.getElementById('firstNameInput').value.trim();
            const lastName = document.getElementById('lastNameInput').value.trim();
            const birthDate = document.getElementById('birthDateInput').value;
            const email = document.getElementById('emailInput').value.trim();

            if (!firstName || !lastName || !birthDate || !email || !email.includes('@')) {
                alert(t('invalidAccountForm'));
                return;
            }

            const code = String(Math.floor(100000 + Math.random() * 900000));
            pendingRegistration = {
                firstName,
                lastName,
                birthDate,
                email,
                code,
                verified: false
            };

            document.getElementById('registrationStep').style.display = 'none';
            document.getElementById('verificationStep').style.display = 'block';
            document.getElementById('verificationNotice').innerHTML = t('verificationNotice', email, code);
        }

        function verifyAccount() {
            const enteredCode = document.getElementById('verificationCodeInput').value.trim();
            if (!pendingRegistration) return;

            if (enteredCode !== pendingRegistration.code) {
                alert(t('invalidCode'));
                return;
            }

            currentUser = {
                id: "user_" + Date.now(),
                firstName: pendingRegistration.firstName,
                lastName: pendingRegistration.lastName,
                birthDate: pendingRegistration.birthDate,
                email: pendingRegistration.email,
                verified: true
            };
            pendingRegistration = null;

            saveData();
            showFeedPage();
            renderHeader();
            alert(t('accountActivated'));
        }

        function renderHeader() {
            const controls = document.getElementById('userControls');
            const hint = document.getElementById('composerHint');
            const composerAccountBtn = document.getElementById('composerAccountBtn');

            if (hasVerifiedAccount()) {
                const inboxCount = messages.filter(m => m.toId === currentUser.id || m.fromId === currentUser.id).length;
                controls.innerHTML = `
                    <span style="font-size: 0.9rem; font-weight: 500;">${escapeHtml(t('verifiedAccountPrefix'))} : ${escapeHtml(currentUser.firstName)} ${escapeHtml(currentUser.lastName)}</span>
                    <button class="btn-outline" type="button" onclick="openInbox()">${escapeHtml(t('inboxBtn', inboxCount))}</button>
                    <button class="btn-text" type="button" onclick="logout()">${escapeHtml(t('logoutBtn'))}</button>
                `;
                hint.textContent = t('composerHintVerified');
                composerAccountBtn.style.display = 'none';
            } else {
                controls.innerHTML = `
                    <button class="btn-primary" type="button" onclick="openRegistrationPage()">${escapeHtml(t('createAccount'))}</button>
                `;
                hint.textContent = t('composerHintGuest');
                composerAccountBtn.textContent = t('createAccount');
                composerAccountBtn.style.display = 'inline-block';
            }
        }

        function logout() {
            currentUser = null;
            localStorage.removeItem('spotted_user');
            showFeedPage();
            renderHeader();
        }

        // --- Publications ---
        function publishPost() {
            if (!hasVerifiedAccount()) {
                openRegistrationPage();
                return;
            }

            const input = document.getElementById('postInput');
            const ageInput = document.getElementById('ageInput');
            const genderInput = document.getElementById('genderInput');
            const locInput = document.getElementById('locationInput');
            const anonCheckbox = document.getElementById('anonymousPostCheckbox');

            const text = input.value.trim();
            const age = parseInt(ageInput.value, 10);
            const gender = genderInput.value;

            if (!text) {
                alert(t('missingPostText'));
                return;
            }
            if (!age || age < 1 || age > 120) {
                alert(t('missingAge'));
                return;
            }
            if (!gender) {
                alert(t('missingGender'));
                return;
            }

            const fullName = `${currentUser.firstName} ${currentUser.lastName}`;
            const displayAuthor = anonCheckbox.checked ? t('anonymous') : fullName;
            const rawLocation = locInput.value.trim() || t('unspecified');
            const city = extractCity(rawLocation);

            const newPost = {
                id: Date.now(),
                authorId: currentUser.id,
                author: displayAuthor,
                realAuthor: fullName,
                age: age,
                gender: gender,
                text: text,
                location: rawLocation,
                city: city,
                likes: 0,
                dislikes: 0,
                replies: []
            };

            posts.unshift(newPost);
            input.value = '';
            ageInput.value = '';
            genderInput.value = '';
            locInput.value = '';
            anonCheckbox.checked = true;
            saveData();
            renderFilterBar();
            renderFeed();
        }

        function vote(id, type) {
            if (!hasVerifiedAccount()) {
                openRegistrationPage();
                return;
            }
            const post = posts.find(p => p.id === id);
            if (!post) return;
            if (type === 'like') post.likes++;
            if (type === 'dislike') post.dislikes++;
            saveData();
            renderFeed();
        }

        // --- Réponses publiques ---
        function openReplyModal(postId) {
            if (!hasVerifiedAccount()) {
                openRegistrationPage();
                return;
            }
            activePostIdForReply = postId;
            document.getElementById('replyInput').value = '';
            document.getElementById('revealReplyIdentityCheckbox').checked = false;
            document.getElementById('replyModalTitle').textContent = t('replyModalTitle');
            openModal('replyModal');
        }

        function submitReply() {
            if (!hasVerifiedAccount()) {
                openRegistrationPage();
                return;
            }
            const text = document.getElementById('replyInput').value.trim();
            const revealIdentity = document.getElementById('revealReplyIdentityCheckbox').checked;
            if (!text || activePostIdForReply === null) return;

            const post = posts.find(p => p.id === activePostIdForReply);
            if (!post) return;

            if (!Array.isArray(post.replies)) {
                post.replies = [];
            }

            const fullName = `${currentUser.firstName} ${currentUser.lastName}`;
            post.replies.push({
                id: Date.now(),
                authorId: currentUser.id,
                author: revealIdentity ? fullName : t('anonymous'),
                text: text
            });

            saveData();
            closeModal('replyModal');
            renderFeed();
        }

        // --- Filtres et affichage regroupé par ville ---
        function setCityFilter(city) {
            selectedCity = city;
            renderFilterBar();
            renderFeed();
        }

        function renderFilterBar() {
            const filterBar = document.getElementById('filterBar');
            const counts = {};
            posts.forEach(p => {
                const city = p.city || extractCity(p.location);
                counts[city] = (counts[city] || 0) + 1;
            });

            const cities = Object.keys(counts).sort();
            let html = `<span class="filter-label">${escapeHtml(t('geoLabel'))}</span>`;
            html += `<button class="filter-chip ${selectedCity === 'Toutes' ? 'active' : ''}" type="button" onclick="setCityFilter('Toutes')">${escapeHtml(t('allCities', posts.length))}</button>`;

            cities.forEach(city => {
                const activeClass = selectedCity === city ? 'active' : '';
                html += `<button class="filter-chip ${activeClass}" type="button" onclick="setCityFilter('${escapeHtml(city)}')">${escapeHtml(city)} (${counts[city]})</button>`;
            });

            filterBar.innerHTML = html;
        }

        function renderFeed() {
            const feed = document.getElementById('feed');
            const filteredPosts = selectedCity === 'Toutes'
                ? posts
                : posts.filter(p => (p.city || extractCity(p.location)) === selectedCity);

            if (filteredPosts.length === 0) {
                feed.innerHTML = `<div class="empty-state">${escapeHtml(t('noPostsForZone'))}</div>`;
                return;
            }

            const grouped = {};
            filteredPosts.forEach(post => {
                const city = post.city || extractCity(post.location);
                if (!grouped[city]) grouped[city] = [];
                grouped[city].push(post);
            });

            let html = '';
            Object.keys(grouped).sort().forEach(city => {
                const countLabel = grouped[city].length > 1 ? t('messagePlural') : t('messageSingular');
                html += `<div class="city-group-header"><span>${escapeHtml(city)}</span><span>${grouped[city].length} ${escapeHtml(countLabel)}</span></div>`;
                html += grouped[city].map(post => {
                    const targetId = post.authorId || post.realAuthor || post.author;
                    const repliesList = Array.isArray(post.replies) ? post.replies : [];
                    const repliesHtml = repliesList.length > 0
                        ? `<div class="replies-section">${repliesList.map(r => `
                            <div class="reply-item">
                                <div class="reply-meta">${escapeHtml(r.author)}</div>
                                <div>${escapeHtml(r.text)}</div>
                            </div>
                        `).join('')}</div>`
                        : '';

                    return `
                        <article class="post-card">
                            <div class="post-header">
                                <div class="post-author">${escapeHtml(post.author)}</div>
                                <div class="post-meta-badges">
                                    <span class="post-badge">${escapeHtml(t('yearsOld', post.age))}</span>
                                    <span class="post-badge">${escapeHtml(post.gender)}</span>
                                    <span class="post-location">${escapeHtml(post.location || city)}</span>
                                </div>
                            </div>
                            <div class="post-content">${escapeHtml(post.text)}</div>
                            <div class="post-actions">
                                <button class="btn-text" type="button" onclick="vote(${post.id}, 'like')">${escapeHtml(t('likeBtn', post.likes))}</button>
                                <button class="btn-text" type="button" onclick="vote(${post.id}, 'dislike')">${escapeHtml(t('dislikeBtn', post.dislikes))}</button>
                                <button class="btn-text" type="button" onclick="openReplyModal(${post.id})">${escapeHtml(t('replyBtn', repliesList.length))}</button>
                                <button class="btn-outline" type="button" onclick="openSendDm('${escapeHtml(String(targetId))}', '${escapeHtml(post.author)}')">${escapeHtml(t('dmBtn'))}</button>
                            </div>
                            ${repliesHtml}
                        </article>
                    `;
                }).join('');
            });

            feed.innerHTML = html;
        }

        // --- Espace messagerie privée avec anonymat optionnel ---
        function openSendDm(recipientId, displayAuthorLabel) {
            if (!hasVerifiedAccount()) {
                openRegistrationPage();
                return;
            }
            activeRecipient = {
                id: recipientId,
                label: displayAuthorLabel
            };
            const titleLabel = displayAuthorLabel === "Anonyme" || displayAuthorLabel === "Anonymous"
                ? t('anonymousAuthorLabel')
                : displayAuthorLabel;
            document.getElementById('dmRecipientTitle').textContent = t('dmModalTitle', titleLabel);
            document.getElementById('dmInput').value = '';
            document.getElementById('revealDmIdentityCheckbox').checked = false;
            openModal('sendDmModal');
        }

        function sendPrivateMessage() {
            if (!hasVerifiedAccount()) {
                openRegistrationPage();
                return;
            }
            const text = document.getElementById('dmInput').value.trim();
            const revealIdentity = document.getElementById('revealDmIdentityCheckbox').checked;
            if (!text || !activeRecipient) return;

            const fullName = `${currentUser.firstName} ${currentUser.lastName}`;
            const senderLabel = revealIdentity ? fullName : t('anonymous');

            messages.unshift({
                id: Date.now(),
                fromId: currentUser.id,
                fromDisplay: senderLabel,
                fromRealName: fullName,
                toId: activeRecipient.id,
                toDisplay: activeRecipient.label,
                text: text
            });

            saveData();
            closeModal('sendDmModal');
            renderHeader();
            alert(t('dmSentAlert'));
        }

        function openInbox() {
            if (!hasVerifiedAccount()) {
                openRegistrationPage();
                return;
            }
            const userMessages = messages.filter(m => m.toId === currentUser.id || m.fromId === currentUser.id);
            const list = document.getElementById('inboxList');

            if (userMessages.length === 0) {
                list.innerHTML = `<div class="empty-state">${escapeHtml(t('emptyInbox'))}</div>`;
            } else {
                list.innerHTML = userMessages.map(m => {
                    const isReceived = m.toId === currentUser.id;
                    const label = isReceived
                        ? t('receivedFrom', escapeHtml(m.fromDisplay || t('anonymous')))
                        : t('sentTo', escapeHtml(m.toDisplay || t('anonymousAuthorLabel')), escapeHtml(m.fromDisplay || t('anonymous')));
                    return `
                        <div class="dm-item">
                            <div class="dm-meta">${label}</div>
                            <div>${escapeHtml(m.text)}</div>
                        </div>
                    `;
                }).join('');
            }
            openModal('inboxModal');
        }

        // --- Utilitaires ---
        function openModal(id) {
            document.getElementById(id).style.display = 'flex';
        }

        function closeModal(id) {
            document.getElementById(id).style.display = 'none';
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, "&")
                .replace(/</g, "<")
                .replace(/>/g, ">")
                .replace(/"/g, """)
                .replace(/'/g, "'");
        }

        init();
    </script>
</body>
</html>
