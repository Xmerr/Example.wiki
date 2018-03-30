## Create Project

To start, create a new project in Visual Studios. The project should be C# for web and the type is named **"ASP.NET Web Application"**.

On the next page the template you should use is MVC. On the same page change the authentication method to **"No Authentication"** (It's just easier for this example).

## Clean Project

Once the project has been created it will have a lot of stuff we don't care about. Navigate to the **_~/Controllers/HomeController.cs_** and remove the two actions that are not Index. The **_~/Controllers/HomeController.cs_** should looks like this:

```c#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace Example.Controllers
{
	public class HomeController : Controller
	{
		public ActionResult Index()
		{
			return View();
		}
	}
}
```

Delete the **_~/Views/Home/About.cshtml_** and the **_~/Views/Home/Index.cshtml_** as we will not be using these either. 

Open **_~/Views/Home/Index.cshtml_** and delete everything on the file (but keep the file).

Replace the contents of **_~/Views/Shared/Layout.cshtml_** with:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Example Title</title>
</head>
<body>
    <div id="content"></div>
    @RenderBody()
</body>
</html>
```

there are many other files we could remove to minimize the project, but we won't be worrying about those as they are not going to affect us at all.

From this point, the project should run and display a blank page.

My copy of the project (at this point in time) can be found on commit [9f105fac95dce76c4accdb94efb91300e9d03632](https://github.com/Xmerr/Example/commit/9f105fac95dce76c4accdb94efb91300e9d03632)