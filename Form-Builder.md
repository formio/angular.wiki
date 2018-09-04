The Form Builder component is able to render a Form Builder into your application using the following syntax.

```html
<form-builder [form]="{
  components: []
}"></form-builder>
```

This is able to render the following form builder into your application.

![Alt text](https://monosnap.com/image/vw6vCCb7zrLM3SNsu6rUtDeOfppJ4B.png)

### Inputs
The following inputs are accepted.

<table>
    <thead>
        <tr>
        <th>Name</th>
        <th>Type</th>
        <th>Description</th>
        </tr>
    </thead>
    <tr>
        <td>form</td>
        <td>Object</td>
        <td>The default form object to start out with in the form builder interface.</td>
    </tr>
    <tr>
        <td>options</td>
        <td>FormioOptions</td>
        <td>The Options that will be passed to the FormBuilder class in the core renderer.</td>
    </tr>
</table>

### Outputs
The following outputs are accepted.

<table>
    <thead>
        <tr>
        <th>Name</th>
        <th>Description</th>
        </tr>
    </thead>
    <tr>
        <td>change</td>
        <td>Tells you when the form builder values have changed.</td>
    </tr>
</table>

### Example
The following will render a form builder into your application and also show all of the schema of the form as it is built.

```html
<form-builder [form]="form" (change)="onChange($event)"></form-builder>
<div class="well jsonviewer">
  <pre id="json"><code class="language-json" #json></code></pre>
</div>
```

```js
@Component({
  ...
  ...
})
export class BuilderComponent {
  @ViewChild('json') jsonElement?: ElementRef;
  public form: Object = {
    components: []
  };

  onChange(event) {
    this.jsonElement.nativeElement.innerHTML = '';
    this.jsonElement.nativeElement.appendChild(document.createTextNode(JSON.stringify(event.form, null, 4)));
  }
}
```