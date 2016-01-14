[![Gwen logo](https://github.com/gwen-interpreter/gwen/wiki/img/gwen-attractor.png)](https://github.com/gwen-interpreter/gwen/wiki/The-Gwen-Logo)

> [Wiki](Home) ▸ [[Gwen Web]] ▸ [[Supported DSL New]] 

Supported DSL
-------------

All feature files must conform to the [Gherkin standard for feature files](https://github.com/cucumber/cucumber/wiki/Feature-Introduction).

The following steps are supported. Each one must be prefixed by one of the keyword literals: `Given`, `When`, `Then`, `And`, or `But`.
> [Wiki](Home) ▸ [[Gwen Web]] ▸ [[Supported DSL New]] **Page**

## Page
<a name="page_i_am_on_the" href="Supported-DSL-New#page_i_am_on_the">#</a> I am on the &quot;&lt;page&gt;&quot;

| Description | Parameters |
| ----------- | ---------- |
| Extracts and binds a value by regex from an element, attribute, or property setting into an attribute |`<element|attribute|property>` = the element, attribute, or property setting to extract the value from, `<expression>` = the extractor expression, `<attribute>` = the attribute to store the captured value into |

`<page>` = the name of the page to put in scope


> [Wiki](Home) ▸ [[Gwen Web]] ▸ [[Supported DSL New]] **Element**
> [Wiki](Home) ▸ [[Gwen Web]] ▸ [[Supported DSL New]] **Property Setting**
> [Wiki](Home) ▸ [[Gwen Web]] ▸ [[Supported DSL New]] **Attribute**
> [Wiki](Home) ▸ [[Gwen Web]] ▸ [[Supported DSL New]] **Waiting**
> [Wiki](Home) ▸ [[Gwen Web]] ▸ [[Supported DSL New]] **Entering Fields**
> [Wiki](Home) ▸ [[Gwen Web]] ▸ [[Supported DSL New]] **Selecting Fields**
> [Wiki](Home) ▸ [[Gwen Web]] ▸ [[Supported DSL New]] **Special**