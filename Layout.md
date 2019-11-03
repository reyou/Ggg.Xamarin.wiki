### XAML
Xamarin.Forms elements are built using **Page**, **Layout**, and **View** classes.

## Pages

#### NavigationPage
hierarchical drilldown menus

#### TabbedPage
tab menus

#### MasterDetailPage
making navigation drawers

#### CarouselPage
scrolling image pages

#### ContentPage
base class for creating custom pages

## Layouts
The layout's Content and/or Children properties contain other layouts and views.
**Horizontal** and **vertical** alignment is set by the properties HorizontalOptions and
VerticalOptions. Rows, columns, and cells within a layout can be padded with space,
sized to expand to fill available space, or shrunk to fit their content.

![](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/layouts/absolute-layout-images/layouts.png#lightbox)

Xamarin.Forms layouts are derived from the View class, so everything contained in a page is actually **some form of a view**.

#### StackLayout
Stacks child views vertically or horizontally. StackLayouts are the simplest layouts in Xamarin.Forms, great for
easy pages and quick prototyping and wireframing.

#### FlexLayout
Wraps or stacks child views with justification, alignment, proportional growth, and ordering.
FlexLayouts are the newest and most easy-to-use while also being one of the most versatile layouts.

![](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/layouts/flex-layout-images/photowrapping-large.png#lightbox)

#### AbsoluteLayout
 Sets the child view’s location and size by using bounding rectangles or proportions to the overall layout.
 ![](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/layouts/absolute-layout-images/anchor-start.png)

#### RelativeLayout
Uses constraints that create relationships between the elements to define the location and size of child views.
RelativeLayout is useful for apps that must present well on widely varying resolutions, such as on phones and tablets.

RelativeLayout is **not optimized for speed**. Consider alternatives such as **Grid** or **FlexLayout**, particularly when building ViewCells. In these cases, try Grid instead.

RelativeLayouts are useful when the task is simple and precise coordinates are on hand.

![](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/layouts/relative-layout-images/flag.png)

#### Grid
• **Auto** sizes the dimension of a row or column to its **content**.  
• **Absolute** indicates a numeric dimension of the row or column. Using
XAML the `GridUnitType.Absolute` is implied by the use of a numeric value.
• **Star (*”) is the default setting**, which expands the dimension of a
row or column into the space that **remains after** Absolutes and Autos
have been allocated.

#### ScrollView

#### Frame
Draws a frame-like border around the container.
![](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/layouts/frame-images/frame-full.png#lightbox)

#### ContentView
The ContentView layout can act as a visual or virtual container class, like a custom control. ContentView is designed for reuse throughout your app. It’s also useful for providing quick padding or formatting around another view or layout.

##  Views
Views are controls, the visible and interactive elements on a page. These range from
the basic views like buttons, labels, and text boxes to the more advanced views like lists
and navigation. 

#### ListView

#### Button

#### DatePicker

#### TableView

### Example (MainPage.xaml)
```
<?xml version="1.0" encoding="utf-8" ?>
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:intro"
             x:Class="intro.MainPage">

    <StackLayout Padding="10,0">
        <Label Text="Hello, Xamarin.Forms!"
               FontSize="Large"
               VerticalOptions="CenterAndExpand"
               HorizontalOptions="Center" />
        <Button Text = "Click Me!"
                VerticalOptions="CenterAndExpand"
                HorizontalOptions="Center" />
        <Switch VerticalOptions="CenterAndExpand"
                HorizontalOptions="Center" />
        <Slider VerticalOptions="CenterAndExpand" />
    </StackLayout>
    <ContentPage.ToolbarItems>
        <ToolbarItem Text="edit" Order="Primary">
            <ToolbarItem.Icon>
                <OnPlatform x:TypeArguments="FileImageSource" />
            </ToolbarItem.Icon>
        </ToolbarItem>
        <ToolbarItem Text="search" Order="Primary">
            <ToolbarItem.Icon>
                <OnPlatform x:TypeArguments="FileImageSource" />
            </ToolbarItem.Icon>
        </ToolbarItem>
        <ToolbarItem Text="refresh" Order="Primary">
            <ToolbarItem.Icon>
                <OnPlatform x:TypeArguments="FileImageSource" />
            </ToolbarItem.Icon>
        </ToolbarItem>
        <ToolbarItem Text="explore" Order="Secondary" />
        <ToolbarItem Text="discover" Order="Secondary" />
        <ToolbarItem Text="evolve" Order="Secondary" />
    </ContentPage.ToolbarItems>
</ContentPage>
```