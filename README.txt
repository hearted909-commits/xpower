Project: xpower-fbe60

A) Firebase Console (one time)
 1. Build > Realtime Database > Rules  -> paste database.rules.json -> Publish
 2. Build > Authentication > Sign-in method > Anonymous > Enable
 3. Build > Storage > Get started (needs Blaze plan: pay-as-you-go with a free quota)
    -> choose a location -> then Storage > Rules -> paste storage.rules -> Publish
    (If the bucket name shown in Storage differs from xpower-fbe60.firebasestorage.app,
     update storageBucket at the top of index.html.)

B) GitHub
 1. Upload all files (including the hidden .github folder) to your repo.
 2. firebase init hosting:github   (creates the FIREBASE_SERVICE_ACCOUNT secret)
 3. push to main -> auto deploy -> https://xpower-fbe60.web.app

C) First run
 - Open the site on the device that holds the existing data, log in once:
   old local attachments are uploaded to the cloud automatically in the background.

D) Update (Dec 2026)
 - Attachments: if Firebase Storage is not enabled, files are uploaded to Realtime Database
   automatically (path files/), so they open on all devices. Max 25MB per file.
   Old attachments that exist only on the original device are uploaded when that device logs in.
 - Voice notes inside "Add note".
 - WhatsApp task message: choose any employee from a list.
 - Fit-to-screen: automatic zoom + manual (- / % / +) control at bottom-left.
