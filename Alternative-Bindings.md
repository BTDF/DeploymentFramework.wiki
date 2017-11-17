[[Home]] > [[Tips and Tricks]]

## Requirements

The Alternative Bindings technique was first described by [Michael Stephenson](http://geekswithblogs.net/michaelstephenson/archive/2009/05/12/132052.aspx) in his testing series of blogs. 
On developer machines and lower test environments, it is often necessary to isolate dependencies from external systems using stubs. This stub may require some alterations to the bindings that go beyond just environment settings.  It could be that an entirely different adapter needs to be used.

## Solution
In the SettingsFileGenerator.xml spread sheet add a new row called (for example) UseAlternativeBindings.  In each environment column enter the word True or False.

Then add XmlPreprocess syntax as follows to the PortBindingsMaster.xml file

```
... rest of bindings file ....
<!-- #if GetProperty("UseAlternativeBindings")=="True" -->
<AlternativeReceiveLocation>${MySetting1}</AlternativeReceiveLocation>
<!-- #endif -->
<!-- #if GetProperty("UseAlternativeBindings")=="False" -->
<StandardReceiveLocation>${MySetting2}</StandardReceiveLocation>
<!-- #endif -->
... rest of bindings file ....
```

Note: I could not get this to work using #else syntax.  It would not substitute the ${MySetting2} tag.  Instead, I have used two #if statements. 

## References
* Original Source: https://biztalkdeployment.codeplex.com/discussions/226299
* XmlPreprocessor: http://xmlpreprocess.sourceforge.net
* Alternative Bindings technique: http://geekswithblogs.net/michaelstephenson/archive/2009/05/12/132052.aspx.

