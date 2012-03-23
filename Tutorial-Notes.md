These changes to hooks.rb fix a timing problem we were seeing on Windows.

<pre>
Before do
  profile = Selenium::WebDriver::Firefox::Profile.new
  profile.native_events = false

  @browser = Watir::Browser.new :firefox, :profile => profile
end
</pre>

Note from Alister - better to open and close browser only once IMO

<pre>
profile = Selenium::WebDriver::Firefox::Profile.new
profile.native_events = false
browser = Watir::Browser.new :firefox, :profile => profile
Before do
  @browser = browser
end

at_exit do
  @browser.close
end
</pre>

***

The [data_magic gem](http://rubygems.org/gems/data_magic) allows you to store test data in yaml files