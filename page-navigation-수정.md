- totalPages 2
- totalElements 17
- currentPage 1
- pageSize 10


```
statusUpdate

data-ax5grid-page="status"

{
    return"<span>{{fromRowIndex}} - {{toRowIndex}} of {{totalElements}}{{#dataRowCount}} 
       
       ({{dataRowCount}}){{/dataRowCount}}</span>"
}
```

```js
var statusUpdate = function statusUpdate() {

        //console.log(this.page);

        var fromRowIndex = this.page.currentPage * this.page.pageSize;
        var toRowIndex = fromRowIndex + this.page.pageSize;
        var totalElements = (this.page && this.page.totalElements) ? this.page.totalElements : this.xvar.dataRowCount;

        //var fromRowIndex = this.xvar.paintStartRowIndex;
        //var toRowIndex = this.xvar.paintStartRowIndex + this.xvar.paintRowCount - 1;
        //var totalElements = this.xvar.dataRowCount;
        if (toRowIndex > totalElements) {
            toRowIndex = totalElements;
        }

        //console.log("toRowIndex: " + toRowIndex);
        //console.log("this.xvar.dataRealRowCount: " + this.xvar.dataRealRowCount);

        this.$["page"]["status"].html(GRID.tmpl.get("page_status", {
            fromRowIndex: U.number(fromRowIndex + 1, { "money": true }),
            toRowIndex: U.number(toRowIndex, { "money": true }),
            totalElements: U.number(totalElements, { "money": true }),
            dataRowCount: totalElements !== this.xvar.dataRealRowCount ? U.number(this.xvar.dataRealRowCount, { "money": true }) : false
        }));
    };
```