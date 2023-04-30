## Get permissions

First you will need to request Editor permissions on [Sanity Studio](https://clearviction.sanity.studio/desk) from the Tech Foundations. They will send you a confirmation email via your Clearviction google account.

## Login

When you login you should be directed to the main page and it should look like this:

<img src="https://res.cloudinary.com/eleni/image/upload/v1679424747/7c2847d1fb6441027a51cfc9b7a4a54f_h0dtvt.png" alt=""  width="800" />

## View, edit, and create

Click on `Calculator Page` to view a full list of pages:

<img src="https://res.cloudinary.com/eleni/image/upload/v1679424944/9d1988851600f33e39acb0a574d7267c_tl0mq7.png" alt=""  width="200" />

### To **EDIT** a page:

* Find the page by its name, the naming convention is detailed on the main page, as well as in the Figma design file.
* When you click to open it, there are many fields that can be edited. It is important to understand that any changes that are published will be immediately deployed live to the website, so work carefully.

<img src="https://res.cloudinary.com/eleni/image/upload/v1679425086/7393b595d6b2f67764f74a0ce42508f3_fzwyf2.png" alt=""  height="700" />

* Make sure you toggle any of the page flags that match up, as they are used to display certain things in the UI:

<img src="https://res.cloudinary.com/eleni/image/upload/v1679425203/3643fd3e3d5f22bc8e5a506e2d00a7d5_sffczg.png" alt=""  width="600" />

* **CHOICES** are another important factor! If you click to add or edit the choices, make sure you put the proper display text, and make sure to link the choice to the page on the calculator that choice should bring the user to next.

### To **ADD** a page, click the button, and it will bring up a blank page.

<img src="https://res.cloudinary.com/eleni/image/upload/v1679425957/2981bef152eac72c888a50e407e0903a_vfaszu.png" width="300" />

* Fill out all the information and link any choices.

### A note on images

Images cannot be drag/dropped from Google Drive.
You will need to download them to your local environment from the drive, and then you can drag to upload

## Publish changes

Once your changes to a page are ready to be published, click the green Publish button:

<img src="https://res.cloudinary.com/eleni/image/upload/v1679425194/32a0ad452e653f07d909919d6dc9026b_qd2gll.png" width="500" />

## Check your work

1. Visit `https://review.clearviction.org` to check your changes. 
> Note: changes will take about 5 minutes to deploy and apply to the review site.

## Request review

- **Current guidance:** ask a developer in Tech Foundations, who are the permitted reviewers for Github repository changes, to review your work
- If changes are accepted, developers will run a `CURL` command, which will hit a webhook and trigger a redeploy of the production site