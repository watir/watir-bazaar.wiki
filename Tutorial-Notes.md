These changes to hooks.rb fix a timing problem we were seeing on Windows.

<pre>
Before do
  profile = Selenium::WebDriver::Firefox::Profile.new
  profile.native_events = false

  @browser = Watir::Browser.new :firefox, :profile => profile
end
</pre>