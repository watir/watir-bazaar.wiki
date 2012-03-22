These changes to hooks.rb fix a timing problem we were seeing on Windows.

<pre>
Before do
  profile = Selenium::WebDriver::Firefox::Profile.new
  profile.native_events = false

  @browser = Watir::Browser.new :firefox, :profile => profile
end
</pre>

***

The [data_magic gem](http://rubygems.org/gems/data_magic) allows you to store test data in yaml files