### selenium-webdriver fully supported and maintained
* Ruby: yes
* Python: yes
* PHP: no

### High level API for element access
* Ruby: yes with watir-webdriver
* Python: no roll your own DSL from Se-webdriver "toolbox" API
* PHP: no

### Page Objects institutional support
* Ruby: yes with page-object gem (supports both Se "toolbox" syntax and also Watir syntax)
* Python: no roll your own Page Objects, see http://pragprog.com/magazines/2010-08/page-objects-in-python
* PHP: no

### Behavior Driven Development
* Ruby: yes with RSpec, RSpec Book is 2 years old
* Python: no and RSpec-like behavior is impossible to implement in Python because of constraints on metaprogramming, ref: stackoverflow
* PHP: no

### Support mobile emulators via Page Objects
* Ruby: yes with https://github.com/alisterscott/webdriver-user-agent
* Python: maybe, roll your own via homegrown Page Object
* PHP: no

### Jenkins/CI integration
* Ruby: yes with rake
* Python: no
* PHP: no
