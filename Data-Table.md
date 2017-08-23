Now that you can render forms within your application, and mount resources, and setup authentication, the next thing you will want to do within a Data Management application is to view all of your submission data within a data grid display. This is done with the **Data Grid** component of this library, where you can display the results using the simple component code as follows.

```<formio-grid src="https://examples.form.io/example"></formio-grid>```

and it will render like the following.

![Alt text](https://monosnap.com/file/fV9GiDpNNPAM24YIi20fa3Rup5ctYX.png)

Installing
----------
To add the **DataGrid** to your project, you simply need to include it and add it to your module like so.

```ts
import { NgModule, Component } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { RouterModule, Routes } from '@angular/router';
import { MainComponent } from './main';
import { FormioGridModule } from 'angular-formio/grid';
import { AppConfig, AuthConfig, AuthService } from '../config';

export const routes: Routes = [
  {
    path: 'home',
    component: MainComponent
  },
  {
    path: '',
    redirectTo: '/home',
    pathMatch: 'full'
  },
  {
    path: '**',
    redirectTo: '/home',
    pathMatch: 'full'
  }
];

@NgModule({
  imports: [
    FormioGridModule,
    RouterModule.forRoot(routes)
  ],
  declarations: [
    MainComponent
  ],
  bootstrap: [
    MainComponent
  ]
})
export class AppModule {}
```

You can now render the submissions of a form using the following code.

```ts
@Component({
  template: '<formio-grid src="https://examples.form.io"><formio-grid>'
})
class MainComponent {}
```