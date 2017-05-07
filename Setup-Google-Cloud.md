#### Setup Google Cloud Account (Only one per group)
Create a Google Cloud account using your Columbia account at [https://cloud.google.com/](https://cloud.google.com/)
> Author's note: Easier to get academic credits, etc. if linked to you columbia.edu account.

Create a new project, say COMS4156.  The name does not really matter.  They will give you a cute name from your project name, e.g. "astute-anagram-165723".

#### Setup Google Cloud App Engine
Navigate to [https://cloud.google.com/appengine/](https://cloud.google.com/appengine/) and then select "View my console."

You may want to follow their "My First App Tutorial."  It will help you understand how app engine works.

Follow the guidelines from [Google](https://cloud.google.com/appengine/docs/standard/python/getting-started/python-standard-env) and [QuickStart](https://cloud.google.com/appengine/docs/standard/python/quickstart).

    gcloud init

Google will have you sign into your Google account.  Use the one that you signed up for Google Cloud with.

We've setup the configuration files: `app.yaml` and `appengine_config.py`.  If you do more advanced functionality, you may need to change `app.yaml` and Google's docs are good at describing the various settings.  `appengine_config.py` just tells App Engine where to look for libraries.  Speaking of which...

#### Add other users to the project (Optional)
**TODO**

#### Configure ImHere for your project
models/model.py
config.py

#### Download your certificates
**Move Oauth Here?**
**Download cred.json**

#### Deploy the Application
You'll need to install the libraries again to put them in the right place for App Engine (`lib/`).  `env/lib` has these files plus many more.  This will only need to be run initially and then whenever a new module is added.

    pip install -t lib -r requirements.txt

Now deploy the application to App Engine.

    gcloud app deploy

Verify that it is deployed by 

    gcloud app browse

We strongly recommend that you browse the App Engine docs to get a feel for what is happening under the hood.

