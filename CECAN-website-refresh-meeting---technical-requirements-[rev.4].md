## Clarifications

* This document refers only to the requirements that are related to the technical part, not editorial ones. It was explained that many of the points raised on https://docs.google.com/spreadsheets/d/1SCCjSC6t-j0QNTnv9507ws9SRgV0phBOBd93d6g0Hvo/edit#gid=1379744164 are actually depending on the content rather than on the technical side.
* We went through the comments at https://docs.google.com/spreadsheets/d/1SCCjSC6t-j0QNTnv9507ws9SRgV0phBOBd93d6g0Hvo/edit#gid=1379744164 , but some of these were discarded and new requirements arose. This document reflects the latest version of these requirements (technical ones)

## Technical requirements

1. Create a clone of the current site and place it into dusty (dev). The development and new contents will be available in this site, and the database will be dumped into the production site (prod). The editorial team will be responsible to keep synchronised the changes between the prod and dev which are carried out during the development period.
2. The current theme will be changed. The idea of hiring a themer to design a custom one was discarded. Instead, David will submit a list of Drupal themes (free or premium) which satisfy the requirements (e.g. responsive, using bootstrap, etc.) to all the team. David will carry out the tweaking, reconfigure the templates, etc. but not mayor changes in the new theme will be done.
3. The current "About Cecan" entry in the menu will point to who-are-we instead. A landing page will be created, as a static page. This will also require to refactor the urls for SEO purposes. The current Mission and Related Centres nodes will be unpublished.
4. The current news entry in the menu will disappear. The current view will be maintained, but only accessible through a new block which will be present all around the site with the latest news (similar to the current one on blog post, but with an extra option)
5. Videos will remain, but the template will change to include a padding after the title. The design with 2 columns will remain, but the size of the thumbnail will be smaller.
[?] Should this be kept in the main menu? Which title? 
6. The events content type will remain as it is, but the views will be changed. Instead of two views with a list of forthcoming and past events, there will be a single landing page with the block of current events by default, and a link (ideally a tab) for the previous events.
7. Join us will be renamed to "Fellowships", this includes refactoring the urls for SEO purposes. The static contents from the landing page will be removed.
8. Blog content type will be updated to include a new field "category". Categories are open for editors. The landing page of the blogs will include a new block displaying these categories sorted alphabetically to filter by them. This will require also templates for the taxonomy formatting. 
9. Case studies. A new content type will be created for the case studies. The content type will have a body, thumbnail and title. The details about the size of the thumbnail will be asked to the editorial team during the development. Case studies will be included in the main menu, linking to a landing page with a block presenting a 3 columns grid linking to each of the case studies.
10. The resources page will remain being a static one, editors will change the order. It was encourage to use the "Publication files" field to upload the document, instead of hosting them in third party services
[?] The following formats are currently supported: pdf ppt odp txt xlsx.  Do we need any other formats to be supported?
11. Homepage. The menu entry will be removed from the main menu, as well as the slideshow. The rest of contents will be edited from the editorial team (this is currently a static page)
12. Blocks: remove the Facebook block. Set the news block.
[?] Should we display Twitter + News + Blog Post blocks only in the homepage or everywhere. I don't recall what we decided at the end.
13. Analytics: done, to be budgeted
14. Maintenance (core and contrib): done, to be budgeted
15. Configure the site to use HTTPS, using a https://letsencrypt.org/ certificate

## Workflow and timing
* Nigel agreed to start with the development after the 18th September (after David will submit the last changes of his PhD :-)
* David will prepare a budget that day and send it for approval
* First task will be to clone the site and offer a list of themes to choose
* Development and new contents will be carried out afterwards
* Once everything is ready in dev, the database and code will be pushed into the current CECAN site (prod)

***


## Pete's feedback (to incorporate)

` Hey, `

`Good to see you - v thorough notes!`

`On 5,10, 12:`

    `5 - I think the videos are types of resource/output - they should be easily reachable from the menu (not hidden in one page) - I think either it has it’s own menu button, or is on a drop down menu from resources/outputs.`
    `10 - That should be fine, maybe could add word files?`
    `12 - I think every page (they keep the sense of CECAN being a hive of activity with lots of outside interest), but I know Nigel was less convinced.`


`Others`

    `7 - yes - but I think the static text will need to be changed (editorial)`


`Pete`

