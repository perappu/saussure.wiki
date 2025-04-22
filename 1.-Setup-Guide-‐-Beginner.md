Saussure is a tool meant to be used in two parts -- the tool itself and the data.

It is a content management system, or CMS. This means it's a tool focused on managing external content -- in this case, files that hold data regarding your characters.

Your actual data is a series of Markdown files within what is called a "static site generator", or SSG. These files are compiled by a piece of software to create static .html files that can be hosted any number of places.

Saussure can be used completely free. There are _tons_ of places that host static html for free -- some of these include Vercel, Netlify, GitHub Pages, Cloudflare Pages, Neocities, and more. I will cover some of these options in this guide.

***

## Creating the Data Repository

Start by creating your own GitHub account, if you don't have one already. Next, go to [this repository](https://github.com/perappu/saussure-11ty) and click "Fork" in the top right.
![image](https://github.com/user-attachments/assets/d4a343de-6b4f-48bb-a576-84c203efe1af)

Call it whatever you'd like, but pick something logical and easy to remember. Make sure you check **public** repository.

## Hosting the Repository

I prefer Vercel for my hosting, so that's the option I'll be using for this guide. Please view the section on alternative platforms if you would like to use something else.

First, you'll need to create an account on [Vercel](https://vercel.com). Check "Hobby" plan, and put in your name (it doesn't have to be your real one).
![image](https://github.com/user-attachments/assets/d30c9f4d-be78-4584-a362-e10e5a406a7c)

Two factor authentication is required by Vercel, so you will then need to put in your phone number. Don't worry, it's safe!

Select "GitHub" for your git provider. Authorize your GitHub account and click continue.

After paging through those screens, you'll then be taken to this page. Click the "Install" button.
![image](https://github.com/user-attachments/assets/6fc4d936-150a-4ce6-a435-e8263e6cfbf7)

Click "Install" again on the popup that appears.
![image](https://github.com/user-attachments/assets/01f4e009-ab6b-413b-9590-d8caa238d546)

You should see the repository you just created appear. Click "Import."
![image](https://github.com/user-attachments/assets/594bc994-8dcb-4d66-a830-7cb66b319643)

You don't need to change anything in this window. Just make sure it shows "Eleventy" in the framework preset. Click "Deploy."
![image](https://github.com/user-attachments/assets/1b2f5da7-7a01-473c-bf36-1aef54c349bd)

It may take some time to load. Be patient!

You'll eventually be taken to this page. Congratulations! Your character storage website is live. :)
Scroll down, and click "Continue to Dashboard".
![image](https://github.com/user-attachments/assets/fb56d1c8-ff27-4cf3-aea3-e6ffdab37a2c)

You should then be taken to this page. The highlighted text is the domain name of your live website. Click it, and you'll be taken to your empty website!
![image](https://github.com/user-attachments/assets/e8f5a077-9824-4c2a-af59-e64a06109e4a)

### OPTIONAL: Changing the Domain Name
**If you would like to change the domain name,** select "settings" in the top navigation.
![image](https://github.com/user-attachments/assets/f8a19826-5bdb-497d-87e2-5e3468707fcb)

Click "Domains" on the right hand side.
![image](https://github.com/user-attachments/assets/cdaa5ef0-ef96-4d19-ba1e-8706c54e7e52)

Click "Edit" next to the current domain name.
![image](https://github.com/user-attachments/assets/40ac612f-f78f-4d4e-bb76-d1fdfc01a747)

Change the text in the highlighted field to whatever you'd like. Don't change any other settings.
![image](https://github.com/user-attachments/assets/92a28891-fe95-47be-a6e5-bfd6c100dc87)

Click "Add".
![image](https://github.com/user-attachments/assets/2457bfe2-614d-4f72-b8cb-baf658a0437b)

And you're done! Your site is now accessible at the new domain. If you would like to have a non-Vercel domain, you'll need to purchase your own, which is beyond the scope of this beginner guide.

## Connecting to Saussure

Since we're using GitHub, we don't need to host our own instance of Saussure.

Go to [https://saussure.vercel.app](https://saussure.vercel.app) and click "Sign In With GitHub".

Much like you did with Vercel earlier, click "Authorize".
![image](https://github.com/user-attachments/assets/bebb76a4-3161-4a7c-989a-949bfb851ed4)

You should be redirected. If not, click "Sign In With GitHub" again.

Now, click "Settings" in the top right. Your UI may look slightly different, as this is an early version of Saussure.
![image](https://github.com/user-attachments/assets/1222a5e1-6fc9-433c-846d-0a3658b8ab1d)

Most fields should be pre-filled. If not, click the dropdown and select "11ty" so that the fields populate.

Next, we will be filling in the empty fields below.
![image](https://github.com/user-attachments/assets/433ffb25-e4fc-4e44-9aad-d9dea07f3ae1)

**Repo Name:** The name of the repository you set up in step 1 (in our example, `saussure-test`).
**Owner Name:** The username of your GitHub account.
**Branch:** Enter `main`.
**Media Path:** Enter `static`.

It should look something like this when fully filled in:
![image](https://github.com/user-attachments/assets/16c7cd48-37ed-4903-b697-5da6ec0d1ff1)

Your site is now connected to Saussure!

## Entering Data

Start by creating a new character. Click the "Character" tab and then "Add New Character".

If you're coming from Toyhouse, most of the fields are self-explanatory. The difference is that you have a WYSIWYG ("what you see is what you get") editor available for the description. 

"Fields" are custom fields where you can put anything you'd like, such as your character's age, pronouns, height, etc. The default repo is not equipped to handle any custom fields out of the box -- see the section on Editing the Template to make custom fields appear on your site.

Here is an example filled out:
![image](https://github.com/user-attachments/assets/a39662e0-bde1-4e82-9ea3-b9e751363fe7)

Click "Save" and you will be brought back to the characters page. You may have to click "Refresh List" a few times until your new file appears.

It may take a minute to deploy, but go back to your live website. 
Click on the "Characters" tab. You should now see your character!
![image](https://github.com/user-attachments/assets/68e414a4-4e3b-45f4-8615-d462fe948460)

Editing images and literature is very similar, and (depending on your version of the template) will appear on the linked character's page.

You're all done! Pat yourself on the back, and go forth adding your characters 🥇

At this point, you may want to edit the template to add custom fields or your own styling.
