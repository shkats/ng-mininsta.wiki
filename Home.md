### Welcome to the ng-mininsta wiki!

This Angular project displays a list of heroes and hero details. You can you use this application as a shell for displaying any images and detailed information from a rest web api and expand/modify this app.

Development stages used for this app:
* Create a new project using gitbash: `ng build ng-mininsta`
* Create new components for: user, navigation, like, home, elements, elements-detail:  `ng generate component user`
* Modify the components html and css for your needs.
* Enable routing, there are a few ways to do it. In my app the routing is done in the app.module.ts file.
* Include routing  `<router-outlet></router-outlet>` in the app.component.html file. 
* Create a service to get a JSON from rest web api: `ng generate service elements`. View elements.service.ts
* Import your service and get data in your elements component: `elements.components.ts`
* Transfer data between pages. There are a few ways to do this. 
            `<a [routerLink]="['element']" [queryParams]='{id: element.id, hero_name:element.hero_name, name: element.first_name, lname:element.last_name, age:element.age, image:element.picture}'>More Details...</a>`
* For testing or learning purposes you can use [github JSON](https://my-json-server.typicode.com/typicode/demo) to generate JSON for your app. Just clone it and change the db file to the JSON you need.

[https://shkats.github.io/ng-mininsta/](https://shkats.github.io/ng-mininsta/)