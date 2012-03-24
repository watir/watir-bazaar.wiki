Please add/correct as necessary.  -/\/\ark

***
# Who is using what?

###Convio
* Using [Eucalyptus](http://www.eucalyptus.com/) to spin up VMs
* [Jenkins](http://jenkins-ci.org/) to drive - each feature set is a separate Jenkin's job
* Running nightly
* Aaron Percy is planning to give presentation on Saturday

###Grange
- Executes cucumber's dry-run functionality to populate a database table
- Workers monitor the database table, pull jobs when they are available and fire up cucumber

###HomeAway
* [RVM](http://beginrescueend.com/)
* [hydra](https://github.com/ngauthier/hydra)
* [selenium-grid](http://selenium-grid.seleniumhq.org/)
* [TeamCity](http://www.jetbrains.com/teamcity/)

***
### We migrated into a discussion of load testing software

[Watirgrid](http://watirgrid.com) is a load testing platform, more like [Jmeter](http://jmeter.apache.org/).

[Performance Testing Guidance for Web Applications](http://msdn.microsoft.com/en-us/library/bb924375.aspx) by the Microsoft Patterns & Practices Group was highly recommended.

Jmeter is the only open source tool that anyone in the group had used.  Mark and Hugh both used it 4-5 years ago.

***
Mark Anderson mentioned some commercial performance testing software.  I can't remember why, but here is the list:

* [Neustar Webmetrics](http://www.webmetrics.com/) actually uses a version of watir for scripting
* [Compuware Gomez](http://gomez.com)
* [Keynote Systems](http://keynote.com)
