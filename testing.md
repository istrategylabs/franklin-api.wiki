
###ngrok: 

1. Install [ngrok](https://ngrok.com/)
1. Start `franklin-api` (See Installation above)
1. From the ngrok install location, run `ngrok http <my-ip>:[port-for-franklin]`
1. ngrok will tell you the endpoint you can hit
1. You're endpoint will be something like `http://b551e0ad.ngrok.io/deployed`
1. You'll know it's working as ngrok will log http status codes for every request
1. Test it by dropping the url in any web browser on any computer. The response and ngrok server logs should record a rejected GET request on an endpoint that only accepts POST.
1. Bonus: You can also do the above for [franklin-build](https://github.com/istrategylabs/franklin-build), and use the ngrok endpoint as your `BUILDER_URL` and `API_BASE_URL` in your `.env`. Do this before starting `franklin-api`. ngrok can manage both endpoints at the same time. You could also point your local `franklin-api` to your test environment for `franklin-build`. Thus, you'll be working with production ready code while you prototype your changes here. 

### Configure Github Social Signin
1. Create a personal application for testing github's api. [github settings](https://github.com/settings/applications)
1. The callback URL should look something like `http://192.168.99.100:5000/complete/github`
1. Make sure there is no trailing slash on the callback URL
1. Set the `SOCIAL_AUTH_GITHUB_KEY` and `SOCIAL_AUTH_GITHUB_SECRET` in your config above

### Obtain a Github OAuth Token
1. Log into Github
1. Navigate to `Settings --> Personal Access Tokens --> Generate New Token`
1. Use the default permissions.
1. You will need to save the token as you will not be able to read it again. (regenerating it is easy though)

### Login/Create account with the api using Github oAuth creds above
1. All regular api calls will require the `access_token` in the header to 
   succeed. After calling your first endpoint, you should observe that your 
   github user is in the database and properly linked to the social auth model.

### Register one of your projects
1. The project may optionally have a `.franklin` file in it's root (see above)
1. You will make a POST call the api registration endpoint. e.g. `http://192.168.99.100:5000/register/`
1. Header: `Authorization` -> `Bearer <access_token>`
1. Body:

  ```
  {
    "name": "my_project",
    "github_id": 123456,
    "owner": {
        "name": "istrategylabs",
        "github_id": 607333
    }
  }
  ```
1. create a superuser by running `docker-compose run web python manage.py createsuperuser`
1. Log into the admin at `http://192.168.99.100:5000/admin/`
1. Confirm that your test project is there with all relevant info
1. Log into github and navigate to: `settings > Webhooks & services`
1. Confirm that a webhook has been created and has a green check mark next to it
1. You may need to delete the webhook periodically for testing purposes

### Debugging Github Webhooks:
1. These steps are useful for rapidly testing the deployment endpoint without actually pushing code.
1. Start at the url for your test project's repo (e.g. `https://github.com/istrategylabs/franklin-api`)
1. Go to `settings > Webhooks & services > Add webhook`
1. The url should be the url supplied by `ngrok` above, ending with our endpoint /deployed
1. Leave all other defaults unless you've enabled security on the endpoint.

### What a github Webhook looks like:
- If you are testing the api with a tool like [postman](https://www.getpostman.com/), you will want to properly replicate the important payload information the api receives from Github.
- To save time, you can import a Postman collection here. [![Run in Postman](https://run.pstmn.io/button.svg)](https://www.getpostman.com/run-collection/4f41ec773c7740573b1a) . (Current as of 03/14/2016 - Pi Day!)
- For debugging the Github api, you can import a Postman collection here. [![Run in Postman](https://run.pstmn.io/button.svg)](https://www.getpostman.com/run-collection/ac07c50df48e2a078d19) (Current as of 03/14/2016)
- Headers: "X-Github-Event": "push" and "Content-Type": "application/json"
- Body: 

  ```
  {
    "head_commit": {
      "id": "218d7af49c73e8654ea18356e3c6283b3c8d701a"
    },
    "repository": {
      "full_name": "istrategylabs/franklin-build"
    }
  }
  ```
