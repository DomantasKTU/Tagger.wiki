The frontent is compiled in to index.html, index.css and index.js.

The database is created on demand by the server, according to the DATABASE_URL variable in .env file.

Images are stored in the IMAGE_STORAGE_DIR defined directory. The directory is constructed at runtime if needed.

The python server serves clients the webpage content and API.

The deployment diagram below illustrates what kind of artifacts are needed/created by this software.

<img width="665" height="438" alt="Deployment" src="https://github.com/user-attachments/assets/527d9028-08aa-4c7c-929b-cb24fa5f1248" />