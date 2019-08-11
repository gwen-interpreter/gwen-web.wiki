[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

Locator Level Timeouts
------------------------
As of gwen-web-2.19.0, support was added for specifying timeouts (implicit waits) for individual locators to allow the default or configured global timeout (`gwen.web.wait.seconds`) to be overridden. This is useful for cases where you may want to increase the locator timeout period for some web elements without impacting others. A web element that takes a long time to load for example can have a higher locator timeout  without slowing down the rest of your locators.

The following DSLs are introduced to support this:
  - `<element> can be located by <locator> "<expression>" with no wait`
  - `<element> can be located by <locator> "<expression>" with <timeoutPeriod> second timeout`
  - `<element> can be located by <locator> "<expression>" in <container> with no wait`
  - `<element> can be located by <locator> "<expression>" in <container> with <timeoutPeriod> second timeout`
  - `<step> for each <element> located by <locator> "<expression>" with no wait`
  - `<step> for each <element> located by <locator> "<expression>" with <timeoutPeriod> second timeout`
  - `<step> for each <element> located by <locator> "<expression>" in <container> with no wait`
  - `<step> for each <element> located by <locator> "<expression>" in <container> with <timeoutPeriod> second timeout`
  - ```
    <element> can be located with no wait by
      | locator 1  | expression 1  |
      | locator 2  | expression 2  |
      | locator .. | expression .. |
      | locator N  | expression N  |
    ```
    - Where
      - column 1 = id|name|tag name|css selector|xpath|class name|link text|partial link text|javascript
      - column 2 = the lookup expression literal
  - ```
     <element> can be located with <timeoutPeriod> second timeout by
      | locator 1  | expression 1  |
      | locator 2  | expression 2  |
      | locator .. | expression .. |
      | locator N  | expression N  |
    ```
    - Where
      - column 1 = id|name|tag name|css selector|xpath|class name|link text|partial link text|javascript
      - column 2 = the lookup expression literal

Existing locator DSL's are not impacted.

### Examples
```gherkin
# will cause lookup to fail immediately if username is not present on the page
And the username can be located by id "username" with no wait

# will cause lookup to fail if the username is not available on the page after waiting 20 seconds
And the username can be located by id "username" with 20 second timeout

# will cause lookup to fail if the username is not available on the page after configured wait time (default behaviour)
And the username can be located by id "username"
```