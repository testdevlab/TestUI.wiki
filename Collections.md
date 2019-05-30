## Collections

<!-- copy pasted from elements? -->
Elements can be defined as a unique for all the different platforms, i.e. same element definition
for iOS, android and computer Browser:
<pre>
UICollection collection = EE(byId(“your.Id”));
</pre>

<!-- copy pasted from elements? -->
But in most cases the collections are different in each case which means you can use a definition per platform
like this:

<pre>
UICollection collection = EE(byId(“your.Id”))  
                                .selenideCollection(byXpath("//some""))  
                                .iOSCollection(byCssSelector(".something""));  
</pre>


### Collection Action Methods

<pre>
collection.get(index)
</pre>

<pre>
collection.first()
</pre>

<pre>
collection.findByVisible()
</pre>

<pre>
collection.findByVisible()
</pre>

<pre>
collection.findByEnabled()
</pre>

<pre>
collection.findByExist()
</pre>

<pre>
collection.findByText("some text")
</pre>

### Collection Assertion methods

<!-- Why text in code format? -->
<!-- Also difficult to understand this sentence -->
<pre>
Once you specify which element form the collection you have the same methods than in the
element section above
</pre>
