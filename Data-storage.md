# Google Firebase database options

Since the project is using Firebase for authentication it makes sense to investigate the database options Google provides.

There are two database types available within Firebase - Realtime and Firestore.

https://firebase.google.com/docs/database/rtdb-vs-firestore?authuser=0&hl=en

The (original) realtime database returns a single JSON object representing all of the data, this is suitable for small / simple datasets. The new alternative is the cloud Firestore. This segments data into documents.

