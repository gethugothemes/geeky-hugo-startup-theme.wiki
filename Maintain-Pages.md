### Maintain pages

There are two types of pages in Hugo theme. `list page` and `single page`. The list page is kind of a landing page (i.e. `about page`). And the single page is called the inner page of a product or a post (i.e. `blog single page`). We need to define the structure or markup of every page. 

 * `create a new page` is very easy, it works with the command line. Hugo provides a `new` command to create a new page. For example, if you run `hugo new blog/new-post.md`, it will create a new post for you.

 * `duplicate an existing page` is simple as creating a page. If you want to make a copy of `about page`, then you need to duplicate the about page from the content folder. Then change the name of your new page name (i.e. `privacy-policy.md`). Update your content into `privacy-policy.md` file. Now you have your content ready, it's time to duplicate the structure or the markup for this new page. Go to `layouts/_default` directory and also duplicate a file here, in our stage, it's `about.html`. And give the same name that you give the content folder (i.e. `privacy-policy.html`). Now you have successfully duplicate a page.

---