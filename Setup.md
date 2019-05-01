### Setup
For testing purposes it is easiest to create a fake page and point that page to your local computer
1. Create a Facebook page
2. Pull Facebook repo
3. Decide which version of MLSB platform you are going to use (production, development or local host)
4. Point the Facebook bot towards the platform and set other environment variables
5. Start the Facebook bot locally
6. Follow the steps [here](https://www.datacamp.com/community/tutorials/facebook-chatbot-python-deploy) for setting up bot

### Environment Variables
These can be a bit tricky to setup. Essentially need a MLSB platform of some sort and their credentials (ADMIN, PASSWORD, PLATFORM). For these I would just use the development branch or create your own branch on heroku. See [MLSB Docker](https://github.com/fras2560/mlsb-platform/wiki/Initial-Setup-with-Docker) or [MLSB local](https://github.com/fras2560/mlsb-platform/wiki/Initial-Setup-with-No-Docker)

* ADMIN: the admin user name for the MLSB platform
* PASSWORD: the admin password for the MLSB platform
* PLATFORM: the URL to the MLSB platform to use
* PAGE_ACCESS_TOKEN: a token created by Facebook
* VERIFY_TOKEN: a token to verify to facebook
* MONGODB_URI: the URI to the mongo db for storage


### Source
https://www.datacamp.com/community/tutorials/facebook-chatbot-python-deploy

