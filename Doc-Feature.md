## Objective: Create a way to navigate between Different Rhizi Docs

**Definitions:**
* A Rhizi Doc is collection of nodes and edges.
* A Doc has a creation date,
* A Doc has a user who created it
* A Doc has collaborators who can edit it
* a Doc may have permissions for who can view and/or edit it

### Suggested UI Pattern for navigation: Hub and Spoke
Hub and spoke is a pattern when you have a central hub with links to all the destinations (spokes) and on each destination there is usually one link to go back to the hub / complete task.

http://time-tripper.com/uipatterns/Hub_and_Spoke
http://quince.infragistics.com/Patterns/Hub%20and%20Spoke.aspx
http://www.lukew.com/ff/entry.asp?1146

reasons for choosing Hub and Spoke:
* It fits an immersive experience, the kind we would like our users to have while editing a Doc
* Its leaves a lot of screen real estate while editing a doc (just a button to go back to the hub)
* each doc will probably be edited discretely and no cross linking with other docs will be required

some examples of modern web apps with this pattern:

**Parse**
![parse dashboard](http://dl.dropboxusercontent.com/s/ic3p0dpmpmdwahw/Parse-dashboard.jpg)  

**Trello**
![trello boards](http://dl.dropboxusercontent.com/s/s2uondj1niekbng/trello-boards.jpg)

**Google Drive**
![Google Drive](http://dl.dropboxusercontent.com/s/gi77u83j9g18d5w/Google-drive-docs.jpg)


**Here's a quick first draft for the Rhizi Docs dashboard. It is by no means polished:**

![rhizi docs draft](http://dl.dropboxusercontent.com/s/mcm5fbe4586o04o/Rhizi_Dashboard_001.jpg)

[the image on Dropbox](https://www.dropbox.com/s/mcm5fbe4586o04o/Rhizi_Dashboard_001.jpg?dl=0)

In this sketch we have a dashboard/hub with all documents. every doc is represented by a card with a thumbnail of the graph, the doc name, and for now - the time elapsed since it was modified.

more random thoughts:
* for when there are a lot of docs we could add a dropdown of a list of docs from the top bar, like on Trello and Parse.
* there could be a search field for finding docs

Ideas from Dor:
* How about considering organising the files themselves in a Rhizi-doc?
* I think that you "personal" graph is going to be a key component to the workflow, so might consider that being the central hub for everything else.
* We should definitely define our product before deciding on this.