The Form Manager is a complete Form Manager application that can be embedded within your own application. This includes all of the routes and business logic for the following.
 
 - Creating forms (Form Building)
 - Listing forms
 - Editing forms
 - Deleting forms
 - Filling out forms
 - Viewing submissions
 - Editing submissions
 - Deleting submissions.

This manager application can be added to your application using the following declarations.

```js
import { NgModule } from '@angular/core';
import { RouterModule } from '@angular/router';
import { FormManagerModule, FormManagerService, FormManagerConfig } from 'angular-formio/manager';

@NgModule({
  imports: [
    RouterModule.forRoot([
      {
        path: 'forms',
        loadChildren: () => FormManagerModule.forChild()
      }
    ])
  ],
  providers: [
    FormManagerService,
    {provide: FormManagerConfig, useValue: {
      tag: 'common'
    }},
  ]
})
export class MyModule {}
```

Notice we provide no only the lazy loaded ***FormManagerModule***, but we also need to provide the ***FormManagerService*** along with the ***FormManagerConfig*** which we can provide our own value to determine which tag we use for the form manager filters.

### Overriding pages
Within the Form Manager, all of the pages can be overridden and replaced with an extended version of your own. This allows you to provide your own UI around some of the pages within the Form Builder. Overriding a page simply requires that you create a component that extends one of the Base components, and then register it within the ```forChild``` method when you mount the module. For example, lets say you wish to change the Form Index page. You can provide the following code.

***formindex.component.ts***
```js
import { Component } from '@angular/core';
import { FormManagerIndexComponent } from 'angular-formio/manager';

@Component({
  templateUrl: './formindex.component.html'
})
export class DemoFormManagerIndexComponent extends FormManagerIndexComponent {}
```

***formindex.component.html***
```html
<h3>My own custom heading here!</h3>
<formio-grid
  [formio]="service.formio"
  [gridType]="'form'"
  [query]="{tags: config.tag, type: 'form'}"
  (rowAction)="onAction($event)"
  (rowSelect)="onSelect($event)"
  [createText]="'Create Form'"
  (createItem)="onCreateItem()"
></formio-grid>
```

```js
import { NgModule } from '@angular/core';
import { RouterModule } from '@angular/router';
import { FormManagerModule, FormManagerService, FormManagerConfig } from 'angular-formio/manager';
import { DemoFormManagerIndexComponent } from './formindex.component';

@NgModule({
  imports: [
    RouterModule.forRoot([
      {
        path: 'forms',
        loadChildren: () => FormManagerModule.forChild({
          formIndex: DemoFormManagerIndexComponent
        })
      }
    ])
  ]
})
export class MyModule {}
```

Here is a list of all of the components that can be overridden in the way described above.

<table>
  <thead>
    <tr>
      <th>Key</th>
      <th>Base Component</th>
      <th>Description</th>
    </tr>
  </thead>
  <tr>
    <td>formIndex</td>
    <td>FormManagerIndexComponent</td>
    <td>The form index page which shows the list of forms.</td>
  </tr>
  <tr>
    <td>formCreate</td>
    <td>FormManagerEditComponent</td>
    <td>The form create page when you are building a new form.</td>
  </tr>
  <tr>
    <td>form</td>
    <td>FormManagerFormComponent</td>
    <td>The abstract form view that provides the navigation around a Form view, edit, and delete.</td>
  </tr>
  <tr>
    <td>formView</td>
    <td>FormManagerViewComponent</td>
    <td>The form view page when you are viewing a single form. This could also be consider the "Submission" create page.</td>
  </tr>
  <tr>
    <td>formEdit</td>
    <td>FormManagerEditComponent</td>
    <td>The page when you are editing an existing form.</td>
  </tr>
  <tr>
    <td>formDelete</td>
    <td>FormManagerDeleteComponent</td>
    <td>The page when you are deleting a form.</td>
  </tr>
  <tr>
    <td>submissionIndex</td>
    <td>SubmissionIndexComponent</td>
    <td>The submission index page which shows a list of all submissions in the form.</td>
  </tr>
  <tr>
    <td>submission</td>
    <td>SubmissionComponent</td>
    <td>The submission abstract view which provides navigation ui around the view, edit, and delete pages for a submission.</td>
  </tr>
  <tr>
    <td>submissionView</td>
    <td>SubmissionViewComponent</td>
    <td>The submission view page which shows the submission.</td>
  </tr>
  <tr>
    <td>submissionEdit</td>
    <td>SubmissionEditComponent</td>
    <td>The submission edit page which shows when the submission is being edited.</td>
  </tr>
  <tr>
    <td>submissionDelete</td>
    <td>SubmissionDeleteComponent</td>
    <td>The submission delete page shown when you are deleting a submission.</td>
  </tr>
</table>