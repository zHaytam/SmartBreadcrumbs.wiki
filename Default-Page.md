When using SmartBreadcrumbs, you must have a single default page annotated with `DefaultBreadcrumb`.  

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