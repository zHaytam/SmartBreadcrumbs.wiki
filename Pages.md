Whenever you have a page that you want to include in your breadcrumbs, you'll have to annotate it with the `Breadcrumb` attribute.  

## Use the default page as the parent

If your page is a child of the default page, all you need to do is specify the tilte:

**Razor Page**
```cs
[Breadcrumb("About Me")]
public class AboutModel : PageModel
{
   ...
}
```

**MVC Action**
```cs
[Breadcrumb("About Me")]
public IActionResult About()
{
   ...
}
```

## Use a Razor page as the parent

If your page is a child of a Razor Page, you'll have to specify it in the `FromPage` property:

**Razor Page**
```cs
[Breadcrumb("Contact Me", FromPage = typeof(AboutModel))]
public class ContactModel : PageModel
{
   ...
}
```

**MVC Action**
```cs
[Breadcrumb("Contact Me", FromPage = typeof(AboutModel))]
public IActionResult Contact()
{
   ...
}
```

## Use an MVC action as the parent

If your page is a child of an MVC page, you'll have to specify it in the `FromAction` and `FromController` properties:

**Razor Page**
```cs
[Breadcrumb("Contact Me", FromAction = "Contact", FromController = typeof(HomeController))]
public class ContactModel : PageModel
{
   ...
}
```

**MVC Action**
```cs
[Breadcrumb("Contact Me", FromAction = "Contact", FromController = typeof(HomeController))]
public IActionResult Contact()
{
   ...
}
```

If the `FromPage` is in the same Controller as the action you're annotating, you can avoid specifying the `FromController` property, as SmartBreadcrumbs can infer it from the class type:

```cs
public class HomeController()
{

	[DefaultBreadcrumb("My Home Page")]
	public IActionResult Index()
	{
		return View();
	}

	[DefaultBreadcrumb("About Me")]
	public IActionResult About()
	{
		return View();
	}

	// Here, the HomeController will be used as the FromController
	[DefaultBreadcrumb("Contact Me", FromAction = "About")]
	public IActionResult Contact()
	{
		return View();
	}

}
```