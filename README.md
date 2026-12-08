# Budget du foyer

Application de budget mensuel pour un couple : revenus, charges fixes, dépenses, épargne et **reste pour profiter**, par personne et pour le foyer. Hébergée sur GitHub Pages, données synchronisées via Supabase (gratuit).

## Mise en place (environ 10 minutes)

### 1. Supabase
1. Créez un compte sur https://supabase.com puis **New project** (région : Europe, par ex. Paris ou Francfort). Notez le mot de passe de la base.
2. Menu **SQL Editor** → **New query** → collez tout le contenu de `supabase.sql` → **Run**.
3. Menu **Project Settings → API** : copiez la **Project URL** et la clé **anon public**.

### 2. Le code
Dans `index.html`, en haut du dernier `<script>`, remplissez :
```js
const SUPABASE_URL = 'https://xxxx.supabase.co';
const SUPABASE_ANON_KEY = 'eyJ...';
```
La clé « anon » peut être publique : la sécurité est assurée par les règles (RLS) du fichier SQL, chacun ne voit que son propre budget. Ne mettez **jamais** la clé `service_role` dans ce fichier.

### 3. GitHub Pages
1. Poussez `index.html` (et ce README) dans votre dépôt.
2. **Settings → Pages** → Source : *Deploy from a branch* → `main` / `root` → Save.
3. L'adresse sera `https://<compte>.github.io/<depot>/`.

### 4. Lien de confirmation des e-mails
Dans Supabase, **Authentication → URL Configuration** :
- **Site URL** : votre adresse GitHub Pages ;
- **Redirect URLs** : ajoutez la même adresse.

(Pour aller plus vite, vous pouvez aussi désactiver la confirmation : **Authentication → Sign In / Providers → Email → Confirm email** sur off.)

## Utilisation à deux
1. Vous créez votre compte, puis **Créer notre budget**.
2. Dans **Réglages**, copiez le **code du budget** et envoyez-le à votre conjointe.
3. Elle crée son compte, choisit **Rejoindre un budget** et colle le code.
4. Vous voyez et modifiez désormais le même budget, en direct, sur tous vos appareils.

Astuce : sur téléphone, « Ajouter à l'écran d'accueil » depuis le navigateur pour l'ouvrir comme une app.
