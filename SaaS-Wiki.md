# App
https://vision-saas-demo.wl.r.appspot.com/
# Demonstration
Before
<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/e16740bc-0fc7-4986-b7f8-df5dde5b4c33" />
After
<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/790fc413-bc6f-4787-ab92-4c09731dda0c" />


# explanation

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




# state of system