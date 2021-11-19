## Form
- Install the form component with the following command:

   ```shell
   yarn add pxp-form
   ```

   ```shell
   npm install pxp-form
   ```
- We create a file where our component will be for example `src/modules/demo/pages/example/Customer.tsx`.

- We configure our form as follows:

```javascript
import PxpForm, { ConfigFormInterface } from 'pxp-form';

const config: ConfigFormInterface = {
  name: 'pxp form',
  attributes: {
    field1: {
      type: 'TextField',
      name: 'filed1',
      label: 'field 1',
      gridForm: {
        xs: 6,
        sm: 6,
      },
      variant: 'outlined',
    },
    field2: {
      type: 'TextField',
      name: 'filed1',
      label: 'field 2',
      gridForm: {
        xs: 6,
        sm: 6,
      },
      variant: 'outlined',
    },
    actionId: {
      type: 'AutoComplete',
      name: 'customerId',
      label: 'Customer',
      size: 'small',
      variant: 'outlined',
      helperText: 'Action ..',
      gridForm: { xs: 6, sm: 6 },
      options: [
        { value: 'Y', label: 'Yes' },
        { value: 'N', label: 'No' },
      ],
      store: {
        axios: {
          method: 'get',
          url: 'test-nd/customers/list',
          typeData: 'QUERY_STRING',
          data: {
            start: 0,
            limit: 10,
            sort: 'customer_id',
            dir: 'ASC',
          },
          headers: {},
        },
        dataReader: {
          dataRows: 'data',
        },
        filterConfig: {
          filterName: 'genericFilterFields',
          filterValue: 'genericFilterFields',
          parFilters: 'name',
        },
        load: true,
        minChars: 2,
        isSearchable: true,
        idDD: 'customer_id',
        descDD: 'name',
      },
      // variant: 'outlined'
    },
  },
  submit: {
    onSubmit: (states) => {
      console.log(states);
    },
  },
};

const form = () => {
  return (
    <div>
      <PxpForm config={config} />
    </div>
  );
};

export default form;
```
- Edite el archivo `src/modules/demo/pages/index.tsx`, agregue la siguiente sesión.

```javascript
  APP_CUSTOMER: {
    path: '/customer',
    component: lazy(() => import('./examples/Customer')),
  },
```

- Edite el archivo `src/index.tsx`, agregue la siguiente sesión.

```javascript
  {
    icon: 'add_shopping_cart',
    text: 'Form',
    type: 'leaf',
    children: [],
    component: 'APP_CUSTOMER',
  },
```

- Log off to view the form

   ```shell
   yarn start
   ```
