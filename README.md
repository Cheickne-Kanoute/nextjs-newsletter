# Newsletter Next.js 15

Une application moderne de newsletter construite avec **Next.js 15**, **Tailwind CSS** et **Mailchimp**.

## 🚀 Caractéristiques

- **Interface Moderne** : Design épuré utilisant **DaisyUI**.
- **Réactif** : Entièrement compatible avec les mobiles et tablettes.
- **Intégration Mailchimp** : Gestion directe des abonnés via l'API Marketing de Mailchimp.
- **Notifications en temps réel** : Utilisation de `react-toastify` pour des retours utilisateurs fluides.
- **TypeSafe** : Développé entièrement avec **TypeScript**.

## 🛠️ Stack Technique

- **Framework** : [Next.js 15](https://nextjs.org/) (App Router)
- **Style** : [Tailwind CSS](https://tailwindcss.com/) & [DaisyUI](https://daisyui.com/)
- **Gestion Email** : [@mailchimp/mailchimp_marketing](https://mailchimp.com/developer/marketing/api/)
- **Notifications** : [React Toastify](https://fkhadra.github.io/react-toastify/introduction/)

## ⚙️ Configuration

Pour faire fonctionner ce projet, vous devez configurer les variables d'environnement suivantes dans un fichier `.env.local` :

```env
MAILCHIMP_API_KEY=votre_cle_api
MAILCHIMP_API_SERVER=votre_serveur (ex: us21)
MAILCHIMP_AUDIENCE_ID=votre_id_audience
```

## 📦 Installation

1. Clonez le dépôt :
   ```bash
   git clone <url-du-depot>
   ```

2. Installez les dépendances :
   ```bash
   pnpm install
   # ou
   npm install
   ```

3. Lancez le serveur de développement :
   ```bash
   pnpm dev
   # ou
   npm run dev
   ```

4. Ouvrez [http://localhost:3000](http://localhost:3000) dans votre navigateur.

## 📄 API

Le projet inclut une route API (`/api/subscribe`) qui gère l'inscription des nouveaux membres à votre liste Mailchimp de manière sécurisée côté serveur.
