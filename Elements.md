## Elements

Same element can be defined for all the platforms, i.e. same element definition
for iOS, android and computer Browser:
<pre>
UIElement element = E(byId(“your.Id”));
</pre>
But in most cases the elements are different for each platform. For those cases you can specify elements for specific platforms this way:

<pre>
UIElement element = E(byId(“your.Id”))  
                             .selenideElement(byXpath("//some""))  
                             .iOSElement(byCssSelector(".something""));  
</pre>

<a id="assertion2"></a>

### Element Action Methods

<pre>
element.given().when().then().and()
</pre>

<pre>
element.click()
</pre>

<pre>
element.sendKeys(String value)
</pre>

<pre>
element.setValueJs(String value)/setValueJs(String value, boolean clickBeforeSetValue)
</pre>

<pre>
element.getText()
</pre>

<pre>
element.getValue()
</pre>

<pre>
element.getAttribute("attribute")
</pre>

<pre>
element.scrollTo(). ( view() , click() , view(String JavaScript_Options_for_scrollIntoView_method) , 
customSwipeUp(int PixelGap, int numberOfSwipes) , customSwipeDown(int PixelGap, int numberOfSwipes),
 swipeLeft(int PixelGap, int startX, int startY) and swipeRigt(int PixelGap, int startX, int startY))
</pre>

<pre>
element.swipe(element)
</pre>

<pre>
element.swipeLeft()
</pre>

<pre>
element.swipeRight()
</pre>

<pre>
element.executeJsOverElement(String script)
</pre>

<pre>
element.executeJs(String var1, Object... var2);
</pre>

### Element Assertion methods

<pre>
element.(shouldBe()/shouldHave())    
                                (.not())
                                    .visible()
                                    .enabled()
                                    .Exists()
                                    .exactText("someText")/containText("")/containNoCaseSensitiveText("")
                                    .value("someValue")
                                    .attribute("attributeName").equalTo("value")
                                    .theAttribute("attribute")
</pre>

<pre>
element.waitFor(timeInteger)
                            .untilIs(Not)Visible()
                            .untilIs(Not)Enabled()
                            .until(Not)Exist()
                            .untilHas(Not)Text("someText")
                            .untilHas(Not)Value("someValue")
                            .untilHas(Not)Attribute("someAttribute")
</pre>