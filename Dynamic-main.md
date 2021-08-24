# Dynamic main

1. You must have a controller and an entity working for more information you can see in the link:

- To have an entity:

    https://github.com/kplian/pxp-nd/wiki/Entity

- To have a controllers

    https://github.com/kplian/pxp-nd/wiki/My-controller

2. Now you must create the grid for your menu to have the components, in `src/pages/demos` with the name `Product.tsx`

```
import React from 'react';
import Table from '@pxp-ui/components/Table';

const Product = () => {
  const config = {
    idStore: 'productId',
    dataReader: {
      dataRows: 'data',
      total: 'count',
    },
    columns: {
      name: {
        type: 'TextField',
        label: 'name',
        gridForm: {
          xs: 12,
          sm: 6,
          md: 4,
          lg: 2,
        },
        variant: 'standard',
      },
      description: {
        type: 'TextField',
        label: 'description',
        gridForm: {
          xs: 12,
          sm: 6,
          md: 4,
          lg: 2,
        },
        variant: 'standard',
      },
    },
    getDataTable: {
      url: 'shop/products/list',
      method: 'GET',
      params: {
        start: 0,
        limit: 10,
        sort: 'productId',
        dir: 'ASC',
      },
      load: true,
    },
    actionsTableCell: {
      buttonDel: true,
      buttonEdit: true,
    },
    buttonNew: true,
    onSubmit: {
      urlAdd: 'shop/products/add',
      urlEdit: 'shop/products/edit',
    },
    urlDelete: 'shop/products/delete',
  };
  return <Table dataConfig={config} />;
};

export default Product;
```
This configuration will make you have a `pxp/commponets` component and the component is *table*

Now you can use this component

![image](https://user-images.githubusercontent.com/82528422/130513997-47ae6f01-85f1-4682-8963-4325078b17b1.png)


![image](https://user-images.githubusercontent.com/82528422/130514142-a8dd8bed-fb35-4ffe-96d3-6fd1dfe91f20.png)

This component that is related to the controller and the entity can add more data.