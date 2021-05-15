# Angular Hosting Options

This project has been configured to be hosted as either:
1. A GitHub Pages site
2. A static website in a S3 bucket

# GitHub Pages
To host this project as a GitHub Pages website, follow the below steps:

* Step 1: Update the `environment-github-pages.ts` file
The `environment-github-pages.ts` should be located under the `src/environments` folder
Replace all occurrences of `Angular-template` with the name of your GitHub repository

* Step 2: Build the application 
To build the application, run the below command

```console
foo@bar:~$: npm install
foo@bar:~$: npm run build-prod-github-pages
```

This should create a `docs` folder with all the required files. Commit the files in the `docs` folder and merge to the `master' branch

* Step 3: Publish the application

    Follow the instructions mentioned [here](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-your-github-pages-site-from-a-docs-folder-on-your-master-branch) to deploy the application to GitHub Pages. Please choose the `master` or `main` branch for step#4

# S3 Bucket
To host Angular as a static website on Amazon S3, please follow the below steps:
* [Step 1: Create a bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/HostingWebsiteOnS3Setup.html#step1-create-bucket-config-as-website)
* [Step 2: Edit Block Public Access settings](https://docs.aws.amazon.com/AmazonS3/latest/userguide/HostingWebsiteOnS3Setup.html#step3-edit-block-public-access)
* Step 3: Create the below two secrets in your GitHub repository
  * AWS_ACCESS_KEY_ID
  * AWS_SECRET_ACCESS_KEY

  Please reference [Official GitHub Secrets Documentation](https://docs.github.com/en/actions/reference/encrypted-secrets#creating-encrypted-secrets-for-a-repository) for guidance
* Step 4: Update the bucket policy with your S3 bucket name
The policy document can be located under the `.github/workflows` folder. Edit the `policy.json` file and replace line#12 with the name of your S3 bucket
* Step 5: Edit the `deploy.yml` file to update the S3 bucket each time you merge new code into the `master` or `main` branch
The `deploy.yml` file can be located under the  `.github/workflows` folder.  Edit lines 38 - 42 and replace `my-angular-template` with the name of your S3 bucket
* Step 6: Merge the code into the `master` or `main` branch by opening a new PR request. Once the PR request has been merged, the GitHub Actions workflow will launch and deploy the application to your S3 bucket

Your website should now be available at `http://{bucket-name}.s3-website-{aws-region}.amazonaws.com/`

# Configure Auth0
* Step 1: Please see [this document](https://www.todaystechnology.org/post/part-2-a-responsive-angular-app-with-openid-connect) on how to register the Angular application with Auth0
* Step 2: As per the above documentation, update the 
    * Allowed Callback URLs in Auth0 with : http://{bucket-name}.s3-website-{aws-region}.amazonaws.com/home
    * Allowed Logout URLs in Auth0 with:   http://{bucket-name}.s3-website-{aws-region}.amazonaws.com/landing
* Step 3: In your GitHub repo, make a copy of the `src/environments/environment-s3.ts` and update the 
    * redirectUri
    * logoutUrl
    * postLogoutRedirectUri
   with your new `app-url`
* Step 4: In the  `package.json`, modify or rename the `scripts build-prod-s3` script to use the new environment file created above. Use this script to create your optimized build bundle for production deployments

 
