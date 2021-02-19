# Resource Views
OK, takže, resource views, anebo jak já jim rád říkám, virtuální resourcy :smile: Jejich pointa je dát nám možnost jak "vybrat" jen námi potřebované proměnné z "originální" resourcy. Dělají to pomocí GraphQL _fragmentů_ (které jsou původně způsob jak znovu použít běžně vybírané proměnné v dotazech), které jsou "použité" na původní resourcy.

Například normálně by se zavolal dotaz podobný tomuto
```gql
radminStockIns(...) {
  id
  documentNumber
  additionalInformation
  ...
}
```

`radminStockIns` vrací pole StockInů a automaticky vybere všechny proměnné v daném objektu. Ale řekněme že je všechny nepotřebuješ, že chceš jenom ID a documentNumber. Takže nejprve definuješ fragment, který obsahuje to co chceš zobrazit (včetně libovolných vnořených hodnot):
```gql
fragment StockInFragment on StockIn {
  id
  documentNumber
}
```
Náš data provider potom aplikuje tenhle fragment na originální resource, čímž se z toho stane dotaz

```gql
radminStockIns(...) {
  id
  documentNumber
  __typeName
}
```
(Což taky vysvětluje, že ten _název_ fragmentu není důležitý a je tam spíše pro vysvětlení kódu)

## Jak to použít
### 1. Definuj resource view
Resource view má následující tvar:
  ```ts
  <názevVirtuálníResourcy>: {
     resource: <názevOriginálníResourcy>,
     fragment: gql`
       fragment <názevFragmentu> on <názevOriginálníResourcy> {
          <pole>
       }
     `
  }
  ```
  
nebo

  ```ts
  <názevVirtuálníResourcy>: {
     resource: <názevOriginálníResourcy>,
     fragment: {
	one: gql`
	  fragment <fragmentName> on <názevOriginálníResourcy> {
             <pole>
          }
	`,
	many: gql`
	  fragment <fragmentName> on <názevOriginálníResourcy> {
             <pole>
          }
        `
     }
  }
  ```

**Důležité!** Musíš zahrnout proměnnou `id` v každé resource kterou používáš (obvykle začínají VelkýmPísmenem), to je převážně kvůli GraphQL cachování (ale taky protože to bez toho spadne 😄 )

### 2. Použij resource view v nastavení React Adminu
#### 2a. (stará, současná verze):
Přidej ho do `client/components/radmin/resourceViews.ts` stejným způsobem jako tam je `StockInVirtual`
#### 2a. ([nová, zatím nemergnutá verze](https://gitlab.com/seedr/app/-/merge_requests/90)):
Přidej ho do nového souboru do složky `client/components/radmin/resourceViews` a importuj a použij ho v `index.ts` v té složce
#### 2b. Přidej ho jako novou `<Resource>` v React Adminu
Můžeš jí dokonce přiřadit `list` nebo `show` komponenty (budou použity při navigování na `/NázevVirtuálníResource` jako obvykle, ale jsou jen pro čtení, takže žádný create/delete/edit)

### 3. Použij ji!
#### 3a. V `dataProvider/useX` hooku
```ts
const { data } = dp.getList('MyVirtualResource', {
  pagination,
  sort,
  filter
}
```
#### 3b. Jako normální resource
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

Podotýkám že tohle používá `MyVirtualResource` v URL, což nemusí být žádoucí. V tom případě potřebuješ následující přístup.
#### 3c. "Přepiš" normální resource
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
Stejně to funguje s `<Show>` komponentou. Musíš použít obojí `resource` na `Listu` i ten `ResourceContextProvider`, jinak to nefunguje. Tohle zachová originální URL `/MyResource`, ale ve skutečnosti použije `MyVirtualResource`. 

### 4. Omezení s kterými musíš počítat
Kvůli toho, jak React Admin pracuje s resourcemi je důležité vědět jak je správně použít. V kostce:
1. Když používáš jeden fragment pro oba pohledy (_list_ i _detail_), nemusíš měnit nic
2. Když používáš různé fragmenty pro _list_ a _detail_, musíš počítat s faktem, že _KAŽDÉ_ pole, které ty fragmenty nemají _společné_, může potenciálně být `undefined`! To znamená:
  - používání v jakýchkoli výrazech/příkazech
  - pokud je to pole, tak iterování, filtrování, mapování atd.
  - pokud je to objekt, tak přístup k proměnným atd.

Obvykle List ukazuje část z toho co ukazuje Detail (takže všechno v Listu je v Detailu, ale ne naopak). Kvůli toho se tyhle omezení nejčastěji projeví když navigujeme z Listu -> Detail (pak ty pole chybí), ale ne naopak. Pokud všechno vypadá že funguje když měníme z Listu -> Detail a naopak (+ F5 na obou z nich), tak je všechno asi v pohodě.