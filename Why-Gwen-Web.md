[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

## Why Gwen-web?

Because there is no need to develop any [page objects](https://gweninterpreter.wordpress.com/2014/08/27/page-objects-begone/) or content with a programmatic framework or graphical UI. With gwen-web you can instantly automate and interact with web pages by writing plain text features like this:
```gherkin
   Feature: Google search
   
  Scenario: Perform a google search
            
            This scenario calls the step definition defined in meta below to 
            perform a google search for "gwen-web". It then clicks the first 
            link in the returned results and checks the title and URL of the 
            page that is loaded.
            
      Given I do a google search for "gwen-web"
       When I click the first result
       Then the page title should contain "gwen-interpreter/gwen-web"
        And the current URL should be "https://github.com/gwen-interpreter/gwen-web"
```
..and an accompanying [meta feature](https://github.com/gwen-interpreter/gwen/wiki/Meta-Features) like this:
```gherkin
   Feature: Google meta
   
  @StepDef
  Scenario: I do a google search for "<query>"
            
            This is a custom step definition that accepts a query string as 
            input and performs a google search on it and checks for a returned 
            match. It is not immediately executed but rather loaded into 
            memory and executed only when referenced by the feature above.
             
      Given I navigate to "http://www.google.com"
        And the search field can be located by name "q"
       When I enter "$<query>" in the search field
       Then the page title should start with "$<query>"
        And the first match can be located by class name "r"
        And the first result can be located by tag name "a" in the first match
```
..instead of developing code like this:
```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.support.ui.ExpectedCondition;
import org.openqa.selenium.support.ui.WebDriverWait;

public class GoogleSearch  {
    /** 
     * Performs a google search and returns the first element in the results.
     * @param query the query string to search
     * @param driver the web driver
     */
    private static WebElement searchFor(String query, WebDriver driver) {
        driver.get("http://www.google.com");
        WebElement searchField = driver.findElement(By.name("q"));
        searchField.sendKeys(query);
        searchField.submit();
        new WebDriverWait(driver, 10).until(new ExpectedCondition<Boolean>() {
            public Boolean apply(WebDriver d) {
                return d.getTitle().startsWith(query);
            }
        });
        return driver.findElement(By.className("r")).findElement(By.tagName("a"));
    }
    /** 
     * Main method that creates a new web driver instance and calls the 
     * above method to perform a google search for "gwen-web" before clicking 
     * the first link in the results and checking the title and URL of the 
     * loaded page.
     * @param args command line arguments (not used)
     */
    public static void main(String[] args) {
        WebDriver driver = new FirefoxDriver();
        try {
            WebElement firstResult = searchFor("gwen-web", driver);
            firstResult.click();
            new WebDriverWait(driver, 10).until(new ExpectedCondition<Boolean>() {
                public Boolean apply(WebDriver d) {
                    return d.getTitle().contains("gwen-interpreter/gwen-web");
                }
            });
            String url = driver.getCurrentUrl(); 
            if (!url.equals("https://github.com/gwen-interpreter/gwen-web")) {
                throw new AssertionError("Unexepcted URL");
            }
        } finally {
            driver.quit();
        }
    }
}
```