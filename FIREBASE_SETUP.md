# Firebase setup

The app uses Firebase Authentication (SMS phone sign-in for the owner) and Cloud Firestore (live products and order records). A Firebase project and its web-app configuration must be supplied by the shop owner; credentials cannot be created from this repository.

## Configure the app

1. Create a Firebase project in the Firebase Console and register a Web app.
2. Copy `.env.example` to `.env` in this project folder and paste the Web app configuration values into it. Keep `.env` private and do not commit it.
3. In **Build > Firestore Database**, create a database. Choose a location close to the shop.
4. In **Build > Authentication > Sign-in method**, enable **Phone**. Add the deployed site domain under Authentication **Settings > Authorized domains**. Configure SMS testing numbers during development if needed.
5. Install the Firebase CLI, sign in, select the project, and publish the included rules:

   ```sh
   npm install
   npm install --global firebase-tools
   firebase login
   firebase use --add
   firebase deploy --only firestore:rules
   ```

6. Run `npm run dev`. Sign in to `/admin` using the shop owner's phone number, then add products in the stock screen. Orders are stored in Firestore and can be reviewed and updated at `/admin/orders`.

The Firestore rules authorize the owner by the phone number in `firestore.rules`. If that number changes, update it there and update `ADMIN_PHONE` and `ADMIN_AUTH_PHONE` in `src/constants.js` together. The phone number and Firebase web config are client-visible; access control must stay in Firestore rules and Firebase Authentication, not in client-side secrets.

## Collections

- `products`: public read, owner-only create/update/delete. Add products through the admin stock screen.
- `orders`: customer-created order documents, owner-only read/update/delete. The customer checkout opens a WhatsApp draft and saves an order record; the customer still needs to send the draft in WhatsApp.