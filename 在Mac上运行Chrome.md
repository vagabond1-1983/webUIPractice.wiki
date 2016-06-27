Installing ChromeDriver on Mac OSX
Refer：http://www.kenst.com/2015/03/installing-chromedriver-on-mac-osx/
The ChromeDriver Getting started guide wasn’t super helpful with it’s installation instructions, mainly because I was unfamiliar with including the ChromeDriver location in my PATH environment variable. Don’t get me wrong, I’ve updated PATH variables on Windows for years but never on a Mac. In my search for more helpful instructions I came up with a more helpful and longer install guide for ChromeDriver.

Download the ChromeDriver executable.
Either create your own PATH to a unique folder on your mac or copy the file to an existing PATH directory. To do this:
Open up Terminal
Run sudo nano /etc/paths
Enter your password
Go to the bottom of the file and enter the path you wish to add
My PATH looks like: /Users//Documents/WebDriver
Control-x to quit
Y to save
To double check, quit Terminal and relaunch it. Run echo $PATH. You should see your newly added path in the stream of other paths already there.
Finally, update your tests to run using ChromeDriver (include code snippet) and run your tests!
If your PATH isn’t set up correctly you get this helpful message:

Selenium::WebDriver::Error::WebDriverError: Unable to find the chromedriver executable. Please download the server from http://chromedriver.storage.googleapis.com/index.html and place it somewhere on your PATH. More info at http://code.google.com/p/selenium/wiki/ChromeDriver.