# App
https://vision-saas-demo.wl.r.appspot.com/
# Demonstration
Before
<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/e16740bc-0fc7-4986-b7f8-df5dde5b4c33" />
After
<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/790fc413-bc6f-4787-ab92-4c09731dda0c" />


# explanation
### Server Setup

**1. importa package need**

```
const express = require('express');
const app = express();
const port = process.env.PORT || 8080;
app.listen(port);
```
uses Node.js + Express to create a basic web server, Google App Engine automatically uses this port to run the app.

**2. Serving the Frontend**
```
app.use(express.static('public'));
```
We serve public/index.html as the upload page:

This allows users to access the upload form through the browser.

**3. Uploading image**

To handle uploads, We use Multer with memoryStorage().
That means the uploaded image is stored in memory instead of being saved as an actual file.
```
app.post("/upload", upload.single("pic"), ...)
```
receives the uploaded file from HTML form.

**4. Vision API setup**

Checks whether I’m running on my own computer or in App Engine:
```
let client;
if (process.env.GOOGLE_CLOUD_PROJECT) {
    client = new vision.ImageAnnotatorClient();
} else {
    client = new vision.ImageAnnotatorClient({
        keyFilename: path.join(__dirname, "vision-saas-key.json")
    });
}
```

**5. Sending the image to the Vision API**

Inside the upload route, we take the uploaded image buffer and call:
```
client.labelDetection(imageBuffer)
```
The Vision API returns a list of labels and each label has a confidence score.

**6. Showing the results**

To show the uploaded image back to the user, we convert the image to Base64 and put it directly inside an <img> tag.
Then we build a simple HTML page that shows the result 

### How we deployed to Google App Engine (GAE)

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

# state of system

**WORKING**