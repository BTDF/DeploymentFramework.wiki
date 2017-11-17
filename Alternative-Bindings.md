Wiki: [[Home]] > [[Tips and Tricks]]

# Requirements

The Alternative Bindings technique was first described by [Michael Stephenson](http://geekswithblogs.net/michaelstephenson/archive/2009/05/12/132052.aspx) in his testing series of blogs. 
On developer machines and lower test environments, it is often necessary to isolate dependencies from external systems using stubs. This stub may require some alterations to the bindings that go beyond just environment settings.  It could be that an entirely different adapter needs to be used.

# Solution
Add XmlPreprocess syntax as follows to the PortBindingsMaster.xml file

```
<!-- #ifdef _xml_preprocess -->
   ... rest of bindings file ....
<!-- #endif -->
<!-- #if GetProperty("Environment")=="Local Development" -->
   <TransportTypeData>...${Setting1}...</TransportTypeData>
<!-- #endif -->
<!-- #if GetProperty("Environment")!="Local Development" -->
   <TransportTypeData>...${Setting1}...</TransportTypeData>
<!-- #endif -->
<!-- #ifdef _xml_preprocess -->
   ... rest of bindings file ....
<!-- #endif -->
```

Note: I could not get this to work using #else syntax.  It would not substitute the ${MySetting2} tag.  Instead, I have used two #if statements. 

# Guidance
* Try to replace the minimum amount of configuration so that as much of the port bindings are included in your tests. e.g. Replace just the WCF Bindings in the TransportTypeData field rather than the whole send port.
* Instead of using alternative bindings for a pipeline (e.g. to remove a custom encoder), try using the "opt-in" pattern for a pipeline to include an IsEnabled property.  This pipeline component can then be disabled in development more easily a standard Environment Setting token, rather than introducing the technique above.
* Also see [[TransMock]] for an alternative approach to Alternative Bindings.  It should be said that this framework mocks out all the application receive locations and send ports.  As such, you are only testing routing rules not any of the send port or receive location settings.

# References
* Original Source: https://biztalkdeployment.codeplex.com/discussions/226299
* XmlPreprocessor: http://xmlpreprocess.sourceforge.net
* Alternative Bindings technique: http://geekswithblogs.net/michaelstephenson/archive/2009/05/12/132052.aspx.

