Now that you can render forms within your application, and mount resources, and setup authentication, the next thing you will want to do within a Data Management application is to view all of your submission data within a data grid display. This is done with the **Data Grid** component of this library, where you can display the results using the simple component code as follows.

```<formio-grid src="https://examples.form.io/example"></formio-grid>```

and it will render like the following.

![Alt text](https://monosnap.com/file/fV9GiDpNNPAM24YIi20fa3Rup5ctYX.png)

Installing
----------
To add the **Submission Table** to your project, you simply need to include it and add it to your module like so.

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

### Form Mode
The Grid can also be used to display a list of forms by placing the grid in "form" mode like so.

```
<formio-grid src="https://myproject.form.io" [gridType]="form"></formio-grid>
```

### Inputs
Here are a list of all inputs that the Grid module supports.

<table>
  <thead>
    <tr>
      <td>Property</td>
      <td>Type</td>
      <td>Description</td>
    </tr>
  </thead>
  <tr>
    <td>src</td>
    <td>String</td>
    <td>The API source of either the Project URL (for form grid modes) or the Form API url (for submission grid types)</td>
  </tr>
  <tr>
    <td>query</td>
    <td>Object</td>
    <td>The URL query object (key-value pairs) to provide to the API url that is used to load the records</td>
  </tr>
  <tr>
    <td>refresh</td>
    <td>EventEmitter</td>
    <td>Used to trigger the grid to refresh its records.</td>
  </tr>
  <tr>
    <td>gridType</td>
    <td>String</td>
    <td>Sets the grid type. Either "form" or "submission". Defaults to "submission" if none provided.</td>
  </tr>
  <tr>
    <td>components</td>
    <td>Object</td>
    <td>Allows you to provide your own custom GridHeader, GridRow, and GridFooter components to customize the behavior and UI of the grid.</td>
  </tr>
  <tr>
    <td>formio</td>
    <td>Formio</td>
    <td>A Formio instance that provides an interface if you do not wish to have it created dynamically with the "src" parameter.</td>
  </tr>
  <tr>
    <td>createText</td>
    <td>String</td>
    <td>The string to show for the "Create Form" text when displaying the grid in "form" mode.</td>
  </tr>
</table>

### Outputs
The following outputs are supported.

<table>
  <thead>
    <tr>
      <td>Property</td>
      <td>Description</td>
    </tr>
  </thead>
  <tr>
    <td>select</td>
    <td>Alias for "rowSelect". Called when the user has "selected" a row of the grid.</td>
  </tr>
  <tr>
    <td>rowSelect</td>
    <td>Called when the user has "selected" a row of the grid.</td>
  </tr>
  <tr>
    <td>rowAction</td>
    <td>Called when the user selects an "action" button within the row.</td>
  </tr>
  <tr>
    <td>createItem</td>
    <td>Called when someone clicks on the "create" button within the grid.</td>
  </tr>
  <tr>
    <td>error</td>
    <td>Called when an error occurs loading the grid.</td>
  </tr>
</table>