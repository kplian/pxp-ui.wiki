Build a custom wizard, in a sequence of steps.

### Usage
Import the component in the place you want to use, the component path is `./src/_pxp/components/Wizard/Wizard`,  and example:
```jsx
    import ListPxpData from '../../_pxp/components/ListPxp/ListPxpData';
    import Wizard from '../../_pxp/components/Wizard/Wizard';
    import WizardStep from '../../_pxp/components/Wizard/WizardStep';
```

Define a configuration variable:
```jsx
    <Wizard complete={ complete } orientation="vertical">
                <WizardStep title="Create Person" valid={ true } onNext={ nextStep1 } icon="person">
                    <ExampleFormW ref={ref1} setValid={setValid1}/>
                </WizardStep>
                <WizardStep title="Create User" valid={ true } onNext={ nextStep2 } icon={<FileIcon/>}>
                    <ExampleTable/>
                </WizardStep>
                <WizardStep title="Assing Role" valid={ true } onNext={ nextStep3 } icon={'security'}>
                    <ExampleList/>
                </WizardStep>
                <WizardStep title="Step 4" valid={ true } onNext={ nextStep3 } icon="vpn_lock">
                    <h1><div className="Container" dangerouslySetInnerHTML={{__html: 
                        '<div><strong>blablabla<strong><p>another blbla</p/></div>'}}></div></h1>
                </WizardStep>
            </Wizard>
```

Define the `config` variable as props in the `ListPxpData` component:
```jsx
    <ListPxpData config={config}/>
```
<!-- ![Demo](./demo.jpg) -->
### Demo
[<img src="./demo.jpg" width="300"/>](image.jpg)
### Props
The following props are accepted:
#### config
Component configuration object

#### Config Options
Options property could be given to component as `config` property. You can change behaviour of list.

| Field                      | Type                   | Default       | Description                                                                       |
|:---------------------------|:-----------------------|:--------------|:----------------------------------------------------------------------------------|
| showActions           | boolean                 | true              | Flag to show or hide actions                      |
| showDetail          | boolean                 | true              | Flag to show or hide panel of details               |
| showSearch         | boolean                 | false              | Flag to show float search button             |
| showFilter         | boolean                 | true              | Flag to show filters panel             |
| columns             | object      |          | It needs to have the `primary`, `secondary` and `tertiary` and `detail` properties, or the `render` and `detailRender` properties for it to work.   |



This prop previously was called "option", but has since been renamed.
If you provide "option" as a prop, it will be used unless "options" is also passed.


### Example
A working example can be found in the example directory `./src/_pxp/components/ExampleList.js`. 

