# Angular Options

This project has been configured to be hosted as either:
1. GitHub Pages
2. A S3 bucket

# GitHub Pages
To host this project as a GitHub Pages website, follow the below steps:

### Update the `environment-github-pages.ts` file
The `environment-github-pages.ts` should be located under the `src/environments` folder
Replace all occurrences of `Angular-template` with the name of your GitHub repository

### Build the application 
To build the application, run the below command
```console
foo@bar:~$: npm install
foo@bar:~$: npm run build-prod-github-pages
```

This should create a `docs` folder with all the required files. Merge the file to the `master' branch

### Publish the application

Follow the instructions mentioned [here](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-your-github-pages-site-from-a-docs-folder-on-your-master-branch) to deploy the application to GitHub Pages. Please choose the `master` or `main` branch for step#4


