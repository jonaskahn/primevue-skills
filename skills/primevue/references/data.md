# PrimeVue Data Components

## DataTable

### Basic

```vue
<DataTable :value="products" tableStyle="min-width: 50rem">
  <Column field="code" header="Code" />
  <Column field="name" header="Name" />
  <Column field="price" header="Price">
    <template #body="{ data }">{{ formatCurrency(data.price) }}</template>
  </Column>
  <Column header="Actions">
    <template #body="{ data }"><Button icon="pi pi-pencil" @click="edit(data)" /></template>
  </Column>
</DataTable>
```

### Sorting

```vue
<!-- Single column sort -->
<DataTable :value="rows" :sortField="sortField" :sortOrder="sortOrder" @sort="onSort">
  <Column field="name" header="Name" sortable />
</DataTable>

<!-- Multi-sort -->
<DataTable :value="rows" sortMode="multiple" :multiSortMeta="multiSort" @sort="onSort">
  <Column field="name" sortable /><Column field="age" sortable />
</DataTable>
```

### Filtering

```vue
<script setup>
import { FilterMatchMode } from '@primevue/core/api'
const filters = ref({
  global: { value: null, matchMode: FilterMatchMode.CONTAINS },
  name: { value: null, matchMode: FilterMatchMode.STARTS_WITH },
  status: { value: null, matchMode: FilterMatchMode.EQUALS }
})
</script>

<template>
  <DataTable :value="rows" v-model:filters="filters" filterDisplay="menu" :globalFilterFields="['name','email']">
    <template #header>
      <InputText v-model="filters['global'].value" placeholder="Search..." />
    </template>
    <Column field="name" header="Name" :showFilterMenu="false">
      <template #filter="{ filterModel, filterCallback }">
        <InputText v-model="filterModel.value" @input="filterCallback()" />
      </template>
    </Column>
  </DataTable>
</template>
```

`filterDisplay`: `menu` (popup) | `row` (inline row above data)

### Pagination

```vue
<DataTable :value="rows" paginator :rows="10" :rowsPerPageOptions="[5, 10, 25, 50]"
  paginatorTemplate="RowsPerPageDropdown FirstPageLink PrevPageLink CurrentPageReport NextPageLink LastPageLink"
  currentPageReportTemplate="{first} to {last} of {totalRecords}">
```

### Row Selection

```vue
<!-- Single -->
<DataTable v-model:selection="selectedRow" selectionMode="single" :value="rows">

<!-- Multiple -->
<DataTable v-model:selection="selectedRows" selectionMode="multiple" :value="rows">
  <Column selectionMode="multiple" headerStyle="width: 3rem" />
```

### Lazy Loading (server-side)

```vue
<DataTable :value="rows" lazy paginator :rows="10" :totalRecords="totalRecords"
  :loading="loading" @page="onPage" @sort="onSort" @filter="onFilter">
```

### Row Expansion

```vue
<DataTable :value="rows" v-model:expandedRows="expanded" dataKey="id">
  <Column expander style="width: 3rem" />
  <Column field="name" header="Name" />
  <template #expansion="{ data }">
    <div>Expanded content for {{ data.name }}</div>
  </template>
</DataTable>
```

### Editable Cells

```vue
<DataTable :value="rows" editMode="cell" @cell-edit-complete="onCellEdit">
  <Column field="name" header="Name">
    <template #editor="{ data, field }">
      <InputText v-model="data[field]" autofocus />
    </template>
  </Column>
</DataTable>
```

### Virtual Scroll

```vue
<DataTable :value="largeList" scrollable scrollHeight="400px"
  virtualScrollerOptions="{ itemSize: 46 }">
```

### Column Groups / Frozen Columns

```vue
<!-- Frozen column -->
<Column field="name" header="Name" frozen />

<!-- Column group (header spanning) -->
<ColumnGroup type="header">
  <Row><Column header="Name" :rowspan="2" /><Column header="Sales" :colspan="4" /></Row>
  <Row><Column header="Q1" /><Column header="Q2" /></Row>
</ColumnGroup>
```

## TreeTable

```vue
<TreeTable :value="nodes">
  <Column field="name" header="Name" expander />
  <Column field="size" header="Size" />
</TreeTable>
```

Nodes format: `{ key: '0', data: { name: 'Root' }, children: [{ key: '0-0', data: { name: 'Child' }, children: [] }] }`

## DataView

```vue
<DataView :value="products" layout="grid">
  <template #grid="{ items }">
    <div class="grid grid-cols-4 gap-4">
      <div v-for="item in items" :key="item.id">
        <Card>
          <template #content>{{ item.name }}</template>
        </Card>
      </div>
    </div>
  </template>
  <template #list="{ items }">
    <div v-for="item in items" :key="item.id">{{ item.name }}</div>
  </template>
</DataView>
```

## Paginator (standalone)

```vue
<Paginator :rows="10" :totalRecords="120" :rowsPerPageOptions="[10, 20, 30]"
  v-model:first="offset" @page="onPageChange" />
```

`first` = zero-based offset of first record.

## OrderList / PickList

```vue
<!-- Reorder single list -->
<OrderList v-model="items" dataKey="id">
  <template #item="{ item }">{{ item.name }}</template>
</OrderList>

<!-- Move between two lists -->
<PickList v-model="listsArray" dataKey="id">
  <template #item="{ item }">{{ item.name }}</template>
</PickList>
```
