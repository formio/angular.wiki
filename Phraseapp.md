To get started using Phraseapp as an in-Context Editor for Angular 2+ applications extents the ([ngx-translate](https://github.com/ngx-translate/core) module with [ngx-translate-phraseapp](https://github.com/phrase/ngx-translate-phraseapp)

## Prerequisites
To get started please add the Require packages to your application:
```js
include: https://github.com/ngx-translate/core 
-- npm install @ngx-translate/core --save
include: https://github.com/phrase/ngx-translate-phraseapp
-- npm install ngx-translate-phraseapp --save
include: https://github.com/ngx-translate/http-loader 
-- npm install @ngx-translate/http-loader --save
```
## app.module.ts
import the following modules:

```ts
import { HttpClient } from '@angular/common/http';
import { HttpClientModule } from '@angular/common/http';
import { TranslateModule } from '@ngx-translate/core';
import { TranslateLoader } from '@ngx-translate/core';
import { TranslateCompiler } from '@ngx-translate/core';
import { TranslateHttpLoader } from '@ngx-translate/http-loader';
import { PhraseAppCompiler } from 'ngx-translate-phraseapp';
```

Next, create a factory to handle the return from the TranslateHttpLoader.

```ts
// AoT requires an exported function for factories
export function HttpLoaderFactory(http: HttpClient) {
    return new TranslateHttpLoader(http);
}
```

Import, the Translate Module and corresponding loaders. 

```ts
imports: [
    TranslateModule.forRoot({
      loader: {
        provide: TranslateLoader,
        useFactory: HttpLoaderFactory,
        deps: [HttpClient]
      },
      compiler: {
        provide: TranslateCompiler,
        useClass: PhraseAppCompiler
      }
    }),
  ],
```

## example.component.ts

import these modules to whichever component will handle the initialization of the Phraseapp in-context-editor

```js
import { createForm } from 'formiojs';
import { PhraseAppCompiler } from 'ngx-translate-phraseapp';
import { initializePhraseAppEditor } from 'ngx-translate-phraseapp';
import { TranslateService } from '@ngx-translate/core';
```
with all the configuration out the way simple create a standard Component that includes a Phraseapp Configuration. 

```js
@Component({
  selector: 'app-phraseapp',
  template: '<div id="Phraseapp"></div>',
})
export class ExampleComponent implements OnInit {
  phraseConfig: object;
  formDefinition: object;

  constructor(translate: TranslateService) {
    translate.setDefaultLang('en');

    this.phraseConfig = {
      projectId: '<YourProjectId>',
      phraseEnabled: true,
      prefix: '[[__',
      suffix: '__]]',
    };

    initializePhraseAppEditor(this.phraseConfig);
    this.formDefinition = {
      components: [{
        type: 'textfield',
        key: 'firstName',
        label: '[[__phrase_first_name_label__]]',
        placeholder: '[[__phrase_first_name_placeholder__]]',
        input: true
      }, {
        type: 'textfield',
        key: 'lastName',
        label: '[[__phrase_last_name_label__]]',
        placeholder: '[[__phrase_last_name_placeholder__]]',
        input: true
      }, {
        type: 'button',
        action: 'submit',
        label: '[[__phrase_submit__]]',
        theme: 'primary'
      }]
    };
  }

  ngOnInit() {
    createForm(document.getElementById('Phraseapp'), this.formDefinition, {
      readOnly: false,
    });
  }
}
```

Remember to update configuration with a <projectId> that matches the login credentials created at [Phraseapp.com](https://phraseapp.com/account/login). Once all locales and been defined and translated, disable the editor and download  the locales either from the Phraseapp website itself or via their CLI tool. Include them in the application and then simply utilizes the JSON output in conjunction with i18n. form more information regarding Phraseapp config please reference their [official documentation](https://phraseapp.com/docs/guides/in-context-editor/configure/). 
