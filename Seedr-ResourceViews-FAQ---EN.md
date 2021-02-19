# Resource Views
OK, so, resource views, or as I tend to call them, virtual resources :smile: The point of them is to provide you with a way to "select" only the fields you actually need from "original" resources. They do this by using GraphQL _fragments_ (which originally is a way to reuse often selected fields in queries) which they "apply" on the original resources.

For example, originally they would call something like 
```gql
radminStockIns(...) {
  id
  documentNumber
  additionalInformation
  ...
}
```

`radminStockIns` returns an array of StockIns, and it automatically returns every field that's on that object. But let's say, you don't need all that information, and you want just ID and the documentNumber. So you first define a fragment that contains the things you want to select (can be any nested value you want):
```gql
fragment StockInFragment on StockIn {
  id
  documentNumber
}
```
And our data provider then "applies" this on the original resource, which effectively turns into a query

```gql
radminStockIns(...) {
  id
  documentNumber
  __typeName
}
```
(Which also explains that the actual fragment _name_ isn't important and it's just for sake of clarity)

## How to use it
### 1. Define the resource view.
The resource view has following structure:
  ```ts
  <virtualResourceName>: {
     resource: <originalResourceName>,
     fragment: gql`
       fragment <fragmentName> on <originalResourceName> {
          fields
       }
     `
  }
  ```
  
or

  ```ts
  <virtual_resource_name>: {
     resource: <original_resource_name>,
     fragment: {
	one: gql`
	  fragment <fragmentName> on <originalResourceName> {
             fields
          }
	`,
	many: gql`
	  fragment <fragmentName> on <originalResourceName> {
             fields
          }
        `
     }
  }
  ```

**Important!** Include `id` field in every resource you query (they're usually Capitalized), this is mainly for GraphQL caching (but also it throws errors without it.. 😄 ).

### 2. Include the resource view in React Admin config
#### 2a. (old, current version):
Add it to `client/components/radmin/resourceViews.ts` in the same way `StockInVirtual` is added
#### 2a. ([new, not-added-yet version](https://gitlab.com/seedr/app/-/merge_requests/90)):
Add it to a new file into `client/components/radmin/resourceViews` folder, and import and use it in the `index.ts` there
#### 2b. Add it as a new `<Resource>` in React Admin
You can even assign `list` or `show` components to this new Resource (they will be used when navigating to `/VirtualResourceName` as usual, but are read-only, so no create/delete/edit)

### 3. Use it!
#### 3a. In a `dataProvider/useX` hooks
```ts
const { data } = dp.getList('MyVirtualResource', {
  pagination,
  sort,
  filter
}
```
#### 3b. As a normal resource
```tsx
<Resource name="MyVirtualResource" list={MyVirtualResourceList} />
//...
const MyVirtualResourceList = (props: any) => (
  <List {...props}>
    <Datagrid>
      <TextField source="something" />
    </Datagrid>
  </List>
)
```

Note that this uses `MyVirtualResource` name in the URL which might not be desirable. For that, you need the next one.
#### 3c. "Override" normal resource
```tsx
<Resource name="MyResource" list={MyResourceList} />
<Resource name="MyVirtualResource" />
//...
const MyResourceList = (props: any) => (
  <ResourceContextProvider value="MyVirtualResource">
    <List {...props} resource="MyVirtualResource">
      <Datagrid>
        <TextField source="something" />
      </Datagrid>
    </List>
  </ResourceContextProvider>
)
```
Same thing works with `<Show>` component. You need to use both `resource` on the `List` and the `ResourceContextProvider`, otherwise it doesn't work. This preserves the original URL `/MyResource`, but actually uses `MyVirtualResource`. 

### 4. Limitations you need to take care of
Due to how React Admin works with resources it is important to understand how to properly use these resources. Long story short:
1. If you are using single fragment for both _list_ and _detail_, you don't need to change anything
2. If you are using different fragments for _list_ and _detail_, you need to treat _EVERY_ field that is not common between those fragment, as potentially `undefined`! That means:
  - using it in any expressions
  - if it's an array then iterating, filtering, mapping over it etc.
  - accessing inner fields if it's an object etc.

Usually List shows a part of what Detail shows (so everything in List is in Detail, but not the other way around). Because of this, these limitations usually happen when navigating List -> Detail (then the fields are missing), but not other way around. If everything seems to load properly when switching List -> Detail and vice versa, you should be fine. 