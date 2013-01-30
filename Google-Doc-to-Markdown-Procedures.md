- Google doc --> Save as --> odt

![](https://www.evernote.com/shard/s159/sh/976a8296-8bea-4500-a577-42e18bb0c585/d4eb79acaa61bb0e097cad26f737fa4a/res/623e2eee-04a5-4d67-b346-2dd406b8195e/skitch.png)

- In libreoffice, take away the OSM logo, chapter name and all comments. _This makes a clean(er) html for markdown conversion._

For example: 

![](https://www.evernote.com/shard/s159/sh/14f7aa94-1206-4d6a-a6f1-c5adfe1d40a3/d0e7477ad8e6d29962598c7a5c365dcd/res/98be0946-89f3-44ba-be2e-97f94095c3d0/skitch.png)

- In libreoffice, save the odt as html(writer). 

![](https://www.evernote.com/shard/s159/sh/faca59bd-3508-480b-8b9b-f92235812a78/13d5edd9facd2a5145591866c79feb11/res/8613d993-ef8b-4e85-8f75-66e431a3dd70/skitch.png)

This will produce 1) YOURFILE.html and 2) all the pictures (although renamed)

![](https://www.evernote.com/shard/s159/sh/12e24f27-5395-4781-9d75-643a08ee7d73/16a6587f37a7a84e722e4b8e81f07cd4/res/60f498eb-03a8-416b-a790-23df830798e9/skitch.png)

- Run pandoc in commandline `pandoc -f html -t markdown YOURFILE.html -o YOURFILE.md` This will produce a markdown file in the same directory.

- Clean up according to the [MD post guidelines](https://github.com/hotosm/learnosm/wiki/Markdown-post-guidelines)