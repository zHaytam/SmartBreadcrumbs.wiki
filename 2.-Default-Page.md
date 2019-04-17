When using SmartBreadcrumbs, you must have a single default page annotated with `DefaultBreadcrumb`.  
This will act as your default page and will always be rendered on the breadcrumbs (first item).

**Razor Page**
```cs
[DefaultBreadcrumb("My Home Page")]
public class IndexModel : PageModel
{
   ...
}
```

**MVC Action**
```cs
[DefaultBreadcrumb("My Home Page")]
public IActionResult Index()
{
   ...
}
```