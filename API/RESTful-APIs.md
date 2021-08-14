To allow programmatic access to the functionality provided by DataSpread we introduce RESTful APIs for DataSpread. 
These APIs abstract the backend functionality of DataSpread and be used to build an interface for DataSpread. 
We currently support the following set of API. 

### [Cells](Cell-Object)

- **[<code>GET</code> Get Cells](Get-Cells)**
- **[<code>PUT</code> Put Cells](Put-Cells)**
- **[<code>PUT</code> Insert Rows](Insert-Rows)**
- **[<code>DELETE</code> Delete Rows](Delete-Rows)**
- **[<code>PUT</code> Insert Columns](Insert-Columns)**
- **[<code>DELETE</code> Delete Columns](Delete-Columns)**

### [Books](Book-Object)

- **[<code>GET</code> Get Books](Get-Books)**
- **[<code>POST</code> Add Book](Add-Book)**
- **[<code>DELETE</code> Delete Book](Delete-Book)**
- **[<code>PUT</code> Change Book Name](Change-Book-Name)**

### [Sheets](Sheet-Object)

- **[<code>GET</code> Get Sheets](Get-Sheets)**
- **[<code>POST</code> Add Sheet](Add-Sheet)**
- **[<code>POST</code> Copy Sheet](Copy-Sheet)**
- **[<code>DELETE</code> Delete Sheet](Delete-Sheet)**
- **[<code>PUT</code> Change Sheet Name](Change-Sheet-Name)**
- **[<code>PUT</code> Move Sheet](Move-Sheet)**
- **[<code>PUT</code> Clear Sheet](Clear-Sheet)**

### [Tables](Table-Object)

- **[<code>POST</code> Create Table](Create-Table)**
- **[<code>POST</code> Link Table](Link-Table)**
- **[<code>POST</code> Reference Table](Reference-Table)**
- **[<code>POST</code> Unlink Table](Unlink-Table)**
- **[<code>DELETE</code> Drop Table](Drop-Table)**
- **[<code>PUT</code> Reorder Table](Reorder-Table)**
- **[<code>PUT</code> Filter Table](Filter-Table)**
- **[<code>GET</code> Get Tables](Get-Tables)**
- **[<code>DELETE</code> Delete Table Row](Delete-Table-Row)**
- **[<code>DELETE</code> Delete Table Column](Delete-Table-Column)**
- **[<code>POST</code> Insert Table Row](Insert-Table-Row)**
- **[<code>POST</code> Insert Table Column](Insert-Table-Column)**
- **[<code>PUT</code> Change Table Column Name](Change-Table-Column-Name)**
- **[<code>PUT</code> Change Table Column Type](Change-Table-Column-Type)**
- **[<code>PUT</code> Update Table Cells](Update-Table-Cells)**

### [Format](Format)

- **[<code>PUT</code> Change Format](Change-Format)**

### [Authorization](Authorization)

- **[<code>POST</code> Add User](Add-User)**
- **[<code>POST</code> Add Share Book](Add-Share-Book)**

### [Two Way Communication](Two-Way-Communication)

### TODOs

* Push formula updates from the back-end using event.
* Overall Error Handling.
* Camal Case.
