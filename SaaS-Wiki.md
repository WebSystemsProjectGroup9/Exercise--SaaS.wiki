# App
https://vision-saas-demo.wl.r.appspot.com/
# Demonstration
Before
<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/e16740bc-0fc7-4986-b7f8-df5dde5b4c33" />
After
<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/790fc413-bc6f-4787-ab92-4c09731dda0c" />


# explanation

```
const express = require('express');
const app = express();
const port = process.env.PORT || 8080;
app.listen(port);
```
uses Node.js + Express to create a basic web server, Google App Engine automatically uses this port to run the app.

```
app.use(express.static('public'));
```
We serve public/index.html as the upload page and allows users to access the upload form through the browser.

```
upload.single('image')
```

1. Server Setup

server.js uses Node.js + Express to create a basic web server:

const express = require('express');
const app = express();
const port = process.env.PORT || 8080;
app.listen(port);


Google App Engine automatically uses this port to run the app.

2. Serving the Frontend

We serve public/index.html as the upload page:

app.use(express.static('public'));


This allows users to access the upload form through the browser.

3. Uploading an Image

We use multer to handle the uploaded file:

upload.single('image')


The image file is saved temporarily on the server and then sent to the Vision API.

4. Calling Google Cloud Vision API

The Vision client is created inside server.js:

const vision = require('@google-cloud/vision');
const client = new vision.ImageAnnotatorClient();


We analyze the uploaded image using:

const [result] = await client.labelDetection(req.file.path);


The API returns labels detected in the image.















```
npm i multer @google-cloud/vision
```
This step installs two packages:

multer: allows the server to receive uploaded images.

@google-cloud/vision: allows the server to use Google’s Vision API for image recognition

```
runtime: nodejs20
```
app.yaml
gcloud config set project vision-saas-demo

```
gcloud services enable appengine.googleapis.com cloudbuild.googleapis.com
$PN = gcloud projects describe saas-477822 --format="value(projectNumber)"
gcloud projects add-iam-policy-binding saas-477822 `
  --member="serviceAccount:$PN@cloudbuild.gserviceaccount.com" `
  --role="roles/appengine.deployer"

gcloud projects add-iam-policy-binding saas-477822 `
  --member="serviceAccount:$PN@cloudbuild.gserviceaccount.com" `
  --role="roles/storage.admin"

gcloud iam service-accounts add-iam-policy-binding saas-477822@appspot.gserviceaccount.com `
  --member="serviceAccount:$PN@cloudbuild.gserviceaccount.com" `
  --role="roles/iam.serviceAccountUser"

```

```

gcloud app deploy
gcloud app browse

```

### 8. How we deployed to Google App Engine (GAE)

**Create GCP project and enable APIs**

1. Created a project.

2. Enabled App Engine and chose a region.

3. Enabled Cloud Vision API.

4. Fixed IAM permissions for the App Engine default service account so that Cloud Build and storage work.

**Create app.yaml**
In the project root we added:

```
runtime: nodejs20
instance_class: F1
env_variables:
  NODE_ENV: "production"
```

This tells App Engine to use the Node.js 20 standard environment.

**Configure package.json**
We added a start script so GAE knows how to run the app:
```
"scripts": {
  "start": "node server.js"
}
```

**Deploy with gcloud**
From the project folder, we ran:
```
gcloud config set project <project-id>
gcloud app deploy
```

**App Engine uploaded the code**

Ran npm install
Started node server.js
Used the default service account for Vision API authentication

**Access the app**
Once deployment finished, the app was available at:

https://vision-saas-demo.wl.r.appspot.com/


This URL is what we use for the “app” link and demonstration screenshots.





# state of system