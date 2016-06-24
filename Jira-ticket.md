Jira TIcket from Issue specification
====================================

* Status: proposal
* Estimate: ?
* Milestone: [here](https://github.com/schubergphilis/Seccubus_v2/milestones/Create%20a%20Jira%20ticket%20from%20an%20issue)

Front end
---------
On the front end I want to be able to click a button on the issue edit/create screen that will create a ticket in Jira for me.
If there is a ticket already I want the message to be updated and a comment to be added saying that we updated the message.
If you click the button to create the ticket, a list of projects should pop up (unless there is only one in the list)

Back end
--------
* Config file needs to include JIRA API data (key, url, etc)
* COnfig file needs to include a list of projects that pop up when you create a ticket
* COnfig needs to include issue type for jira