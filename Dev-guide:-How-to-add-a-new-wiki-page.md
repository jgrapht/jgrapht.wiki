## Writing new wiki page and adding it to the left sidebar

The library has a custom wiki sidebar. This introduces additional steps to the process of writing new wiki pages. Specifically, you won't see the newly added wiki page immediately on the sidebar. To add it there, you need to:

* Create a wiki page.
* If you want to add this page to some category (Dev guide, Users, GSoC, etc.), you need to prepend the category name to the title of the page. The category name won't appear on the sidebar. For example, if you're adding your page to the **Dev guide** category, the title of your page should be **Dev guide: ${page_title}**.

After these steps you have two options:

* First option is to install [this utility program](https://github.com/adriantanasa/github-wiki-sidebar/wiki) to your desktop. After that, you have to clone the wiki repository (https://github.com/jgrapht/jgrapht.wiki.git) and run the utility program to regenerate the sidebar. Make sure you don't delete the JGraphT logo other wikis. To submit your changes, you have to push them to the wiki repository.
* Second option is to add the wiki page manually to the sidebar by using the GitHub UI and editing the Markdown file (which defines the sidebar). 


__Note:__ the approach of manually adding the link to the sidebar is currently preferable because of the redirect wiki pages. These redirect wiki pages are present in the wiki repository but aren't added to the sidebar. In the case you will regenerate the sidebar, they will be added and you'll need to remove them manually.