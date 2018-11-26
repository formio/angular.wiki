The Form Manager is a complete Form Manager application that can be embedded within your own application. This includes all of the routes and business logic for the following.
 
 - Creating forms (Form Building)
 - Listing forms
 - Editing forms
 - Deleting forms
 - Filling out forms
 - Viewing submissions
 - Editing submissions
 - Deleting submissions.

This manager application can be added to your application by first creating a new FormManager module within your application.

```
ng g module form
```

Now, within the generated file, we can add the configurations for this manager as follows.

***src/app/form/form.module.ts***
```js
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RouterModule } from '@angular/router';
import { FormioGrid } from 'angular-formio/grid';
import { FormManagerModule, FormManagerRoutes, FormManagerService, FormManagerConfig } from 'angular-formio/manager';
import { IndexComponent } from './index/index.component';

@NgModule({
  imports: [
    CommonModule,
    FormioGrid,
    FormManagerModule,
    RouterModule.forChild(FormManagerRoutes())
  ],
  declarations: [],
  providers: [
    FormManagerService,
    {provide: FormManagerConfig, useValue: {
      tag: 'common'
    }}
  ]
})
export class FormModule { }
```
Notice we need to provide the ***FormManagerService*** along with the ***FormManagerConfig*** which we can provide our own value to determine which tag we use for the form manager filters.

### Configurations
There are a few configurations that can be introduced to the Form Manager that will enable the following special features to the Form Manager

#### Submission Drafts
This feature enables the ability for end users to have their form submissions saved as they are filling them out, so that they can leave and return and the submission picks up where they left off.

```js
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RouterModule } from '@angular/router';
import { FormioGrid } from 'angular-formio/grid';
import { FormManagerModule, FormManagerRoutes, FormManagerService, FormManagerConfig } from 'angular-formio/manager';
import { IndexComponent } from './index/index.component';

@NgModule({
  imports: [
    CommonModule,
    FormioGrid,
    FormManagerModule,
    RouterModule.forChild(FormManagerRoutes())
  ],
  declarations: [],
  providers: [
    FormManagerService,
    {provide: FormManagerConfig, useValue: {
      tag: 'common',
      saveDraft: true
    }}
  ]
})
export class FormModule { }
```

#### Enable Form Search
This feature will enable a search capability within the form list view so that you can easily search the forms within the list.

```js
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RouterModule } from '@angular/router';
import { FormioGrid } from 'angular-formio/grid';
import { FormManagerModule, FormManagerRoutes, FormManagerService, FormManagerConfig } from 'angular-formio/manager';
import { IndexComponent } from './index/index.component';

@NgModule({
  imports: [
    CommonModule,
    FormioGrid,
    FormManagerModule,
    RouterModule.forChild(FormManagerRoutes())
  ],
  declarations: [],
  providers: [
    FormManagerService,
    {provide: FormManagerConfig, useValue: {
      tag: 'common',
      includeSearch: true
    }}
  ]
})
export class FormModule { }
```

### Mounting the Form Manager
Now that we have a module, we can mount this form manager within our application using the following lazy loaded route configuration.

```js
import { NgModule } from '@angular/core';
import { RouterModule } from '@angular/router';

@NgModule({
  imports: [
    RouterModule.forRoot([
      {
        path: 'form',
        loadChildren: './form/form.module#FormModule'
      }
    ])
  ]
})
export class MyModule {}
```

### Overriding pages
Within the Form Manager, all of the pages can be overridden and replaced with an extended version of your own. This allows you to provide your own UI around some of the pages within the Form Builder. For example, lets say you wish to change the Form Index page. You can provide the following code.

```
ng g component form/index
```

***app/src/form/index/index.component.ts***
```js
import { Component } from '@angular/core';
import { FormManagerIndexComponent } from 'angular-formio/manager';
@Component({
  templateUrl: './index.component.html'
})
export class IndexComponent extends FormManagerIndexComponent {}
```

***index.component.html***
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

***src/app/form/form.module.ts***
```js
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RouterModule } from '@angular/router';
import { FormioGrid } from 'angular-formio/grid';
import { FormManagerModule, FormManagerRoutes, FormManagerService, FormManagerConfig } from 'angular-formio/manager';
import { IndexComponent } from './index/index.component';

@NgModule({
  imports: [
    CommonModule,
    FormioGrid,
    FormManagerModule,
    RouterModule.forChild(FormManagerRoutes({
      formIndex: IndexComponent
    }))
  ],
  declarations: [
    IndexComponent
  ],
  providers: [
    FormManagerService,
    {provide: FormManagerConfig, useValue: {
      tag: 'common'
    }}
  ]
})
export class FormModule { }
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

### Working example
For a working example of how this works, please check out the [Angular Demo Application](https://github.com/formio/angular-demo)