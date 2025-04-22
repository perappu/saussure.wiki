## Deploying Your Own Copy of Saussure

I have a convenient "Deploy with Vercel" button in the README! Use that to deploy your own site, or fork and host your own with Cloudflare Workers or Netlify. Saussure runs on SvelteKit with the auto-adapter, and requires serverless functions in order to operate.

You may wish to change the line `const url = github.createAuthorizationURL(state, ['public_repo']);` in `src/routes/login/github/+server.ts`. By default, `public_repo` scope only allows for access to public repositories. You can change it to `repo` if you want to allow access to private ones.

Hosting Saussure requires you to create an [OAuth App](https://github.com/settings/developers) in your developer settings, either in GitHub or Forgejo/Gitea. Configure these environment variables as needed:

```
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
FORGEJO_CLIENT_ID=
FORGEJO_CLIENT_SECRET=
```

## Creating Your Own Template

Saussure is theoretically agnostic when it comes to which SSG is supported. All you need to do is select "Custom" and configure your directories/layout locations accordingly.

Currently, these are the rendering engines supported for layouts:

* Markdown (.md)
* Nunjucks (.njk)
* Liquid (.liquid)
* Handlebars (.hbs)

Your SSG must be able to parse markdown files with HTML, as that is how Saussure stores its data. 

Characters and literature are named by index, eg. 1.md, 2.md, etc. Images are stored according to filename + '.md' extension.

This is the format followed for character MD files:

```
---
name: [Name]
tags: 'command,separated'
folder: [Folder Name]
[arbitrary fields]
---

[content]
```

The format for images:
```
---
character: [Filename for the character, such as 1.md or 2.md]
file: [Direct filename of the image with no path]
title: [Title]
tags: 'comma,separated'
[arbitrary fields]
---
[description]
```

And literature:
```
---
character: [Filename for the character, such as 1.md or 2.md]
title: [Title]
tags: 'comma,separated'
---
[content]
```

## S3 Support

If you wish to use S3 for image hosting, you must self-host your own copy of Saussure.