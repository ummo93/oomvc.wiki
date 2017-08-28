Welcome to the OOMVC wiki!

For starting with OOMVC, you need to create your Main class and extend his used "Application" class:

```typescript
import { Application } from "oomvc";
import { Server } from "http";
import mainCtrl from './controller/MainCtrl';
 
class MainServer extends Application {
 
    public port = process.env.PORT || 5000;
    public staticPath = "./public";
    public controllers = [
        mainCtrl
    ];
 
    public start(instance: Server) {
        instance.listen(this.port, () => {
            console.log('%d Server start at port ' + this.port, process.pid);
        });
    }
}
 
export default new MainServer().init();
```

We have redefined "port" field to 5000 (if we haven't do it, port has been 3000) and staticPath to "./public" folder.
We have import class "MainCtrl" and include it to "controllers" field for bind his to Application core.

Controller code: 

```typescript
import { Controller } from "oomvc";
import { Response } from "oomvc/lib/Response";
import { Request } from "oomvc/lib/Request";
 
class MainCtrl extends Controller {
 
    public viewPath = "./src/views/"; // Redefining view path. Defaults = "./src/views/"
    public partialsPath = "./src/views/inc/"; // Redefine path to handlebars partials. Defaults = "./src/views/"

     @Controller.get("/hello/:name")
     private getUser(req: Request, res: Response) {
         res.send(`Hello ${req.params.get("name")}!`, 200);
     }
     
    @Controller.get("/")
    private getMainPage(req: Request, res: Response): void {
        let data = {
            "name": "Alan",
            "cook": req.cookies["Test"],
            "hometown": "Somewhere, TX",
            "kids": [
                { "name": "Jimmy", "age": "14" },
                { "name": "Sally", "age": "10" }
            ]
        };
        res.cookie("Test", "12356");
        this.render("index", data).then(template => {
            res.send(template, 200);
        }).catch(error => {
            res.send(error, 404);
        });
    }
}
 
export default new MainCtrl().init();
```

Controller which extends MainCtrl class has .render() method for rendering views.
P/S: "/hello/:name" :name - url parameter. If method which decorated with this url getting a request, you can extract this parameter: req.params.get("name"). (If request was "/hello/alex" we takes "name"="alex")