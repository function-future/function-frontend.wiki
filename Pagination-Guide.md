# How to use pagination component

This component auto renders total page based on the data provided by api response.

Steps:

1. import BasePagination component on your page

```
import BasePagination from '@/components/BasePagination'
```
```
components: {
    BasePagination
}
```

2. add paging data, this data will be used in the api url
```
data () {
    return {
      paging: {
        page: 0,
        size: 10,
        totalRecords: 0
      }
    }
  }
```

3. create 3 methods to change page
```
loadPage (page) {
      this.paging.page = page
      this.initPage() //this method contains the api call
},
loadPreviousPage () {
  this.paging.page = this.paging.page - 1
  this.initPage()
},
loadNextPage () {
  this.paging.page = this.paging.page + 1
  this.initPage()
}
```

4. Initialize the component in the .vue
```
<BasePagination :paging="paging"
                @loadPage="loadPage"
                @previousPage="loadPreviousPage"
                @nextPage="loadNextPage">
</BasePagination>
```