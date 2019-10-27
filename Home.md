### notes
Static `Application.Current` property references the current application object anywhere in your app.
Ise the `Properties dictionary` for disk persistence in these methods when an app is backgrounded. 

Xaml **does not allow** code or conditional expressions such as **for, while, do, and loop** inside the Xml document.

Adding a **namespace** in XAML is equivalent to the **using directive** in C# and makes a C# namespace available to the XAML document, allowing any of the **classes** in that namespace to be used as elements in the XAML. XAML itself is added as a namespace to a ContentPage like this:
```
<ContentPage xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
x:Class="FormsExample.ContentPageExample"/>
```
### Markup Extensions 
Markup extensions extend the basic XML syntax, are backed by code, and can perform specific tasks. You can use the attribute or element syntax to specify a markup extension. To distinguish a markup extension from a string literal, use curly braces when using the attribute syntax such as `{x:Static Color.Maroon}`.
```
<BoxView Color="{x:Static Color.Maroon}" WidthRequest="150"
HeightRequest="150"/>
```
```
<BoxView WidthRequest="150" HeightRequest="150">
<BoxView.Color>
<x:Static>Color.Lime</x:Static>
</BoxView.Color>
</BoxView>
```


