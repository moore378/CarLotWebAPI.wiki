A framework for building web APIs in .NET that can be accessed from any HTTP-aware client.

Windows Communication Foundation (WCF) is a full-fledged framework for creating .NET-based service that can communicate with a wide range of clients.

Use Web API when you need to create a basic CRUD Rest based web service.  For anything more complicated, use WCF.

Creating the Web API Project
In VS -> New Project -> ASP.NET Web Application (.NET Framework)

![](https://www.evernote.com/client/web#?an=true&n=6ae7c30b-fa69-fdcd-dafa-b3d069109409&)

There is scaffolding in Web API


Routing
Default routing is configured in the App_Start folder in WebApiConfig.cs. This file is called from Global.asax.cs file.
```
public static class WebApiConfig 
{
    public static void Register(HttpConfiguration config)
    {
        // Web API configuration and services
        // Web API routes
        config.MapHttpAttributeRoutes();
        config.Routes.MapHttpRoute(
            name: "DefaultApi",
            routeTemplate: "api/{controller}/{id}",
            defaults: new { id = RouteParameter.Optional }
        );
    }
}
```

Attribute Routing
Two action methods have been added to the Controller. Each method indicates the http verb to be used by the method as well as the route needed to access the method.  NOTE: ASP.NET Core needs the http verb in the attribute while prior to Web API 2.2, using the verb name as the method name was indication enough for the system to know how to use the method.
```
[RoutePrefix("api/Inventory")] 
public class InventoryController : ApiController 
{
    [HttpGet, Route("")]
    public IEnumerable<string> Get()
    {
        return new string[] {"value1", "value2"};
    }

    // GET api/values/5
    [HttpGet, Route("{id}")]
    public string Get(int id)
    {
        return id.ToString();
    } 
}
```

Changing the Start Page
Web API is a headless service; meaning there is no user interface. You can configure the project to so nothing on startup or wait for a request from an external application. Another option is to start a specific route.  The following image show a specific route is specified calling the associated method (Get()) which can be viewed in a browser.


Web API Action Results
A Web API action method can return one of four items:
- Void: Returns an HTTP 204 (no content)
- HttpResponseMessage: Converts directly into a standard HTTP response
- IHttpActionResult: Creates an HTTP response for return
- Some other type: Writes a serialized return value along with an HTTP OK (200)

Use IHttpActionResult to return and HTTP standard result/response. This type of response will encompass the standard HTTP result but can also include a payload. 

```
[HttpGet, Route("{id}", Name = "DisplayRoute")] 
[ResponseType(typeof(Inventory))] 
public async Task<IHttpActionResult> GetInventory(int id) 
{
    Inventory inventory = _repo.GetOne(id);
    if (inventory == null)
    {
        return NotFound();
    }
    return Ok(Mapper.Map<Inventory, Inventory>(inventory)); 
}
```
HTTP Status Codes


Minimum Status Codes to use:
200    OK    "It Worked!"
400    Bad Request    "You did bad"
500    Internal Error    "We did bad"
