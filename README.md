# MailTodo

PWA installable (Windows, macOS, Linux, Android, iOS) : lit ta boîte Outlook et crée une to-do list.

## 1. Héberger (HTTPS obligatoire pour l'installation)
Gratuit : GitHub Pages, Cloudflare Pages ou Netlify (glisser-déposer le dossier). En local : `python3 -m http.server 8080` puis http://localhost:8080.

## 2. Installer
- Chrome / Edge : bouton « Installer » de l'app ou icône dans la barre d'adresse.
- Android : menu ⋮ → Installer l'application.
- iPhone / iPad : Partager → Sur l'écran d'accueil.

## 3. Connecter Outlook (une fois)
1. portal.azure.com → Microsoft Entra ID → Inscriptions d'applications → Nouvelle inscription.
2. Comptes pris en charge : « Comptes dans un annuaire d'organisation et comptes Microsoft personnels ».
3. URI de redirection : plateforme « Application monopage (SPA) », valeur = l'URL exacte de l'app (affichée dans ⚙︎ Réglages).
4. Autorisations API (Microsoft Graph, déléguées) : `Mail.Read`, `User.Read`.
5. Copier l'« ID d'application (client) » dans ⚙︎ Réglages.

## 4. Extraction par IA (optionnel)
Sans clé, chaque mail non lu devient une tâche « Traiter : objet ». Avec une clé Anthropic ou OpenRouter, l'IA ne garde que les mails demandant une action, avec priorité et échéance. La clé reste dans le navigateur.


