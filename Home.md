### Features
1. Supported on all jQuery compliant browsers.
2. Supports both DOM / JSON / XML / JqGrid data objects.
3. Feature to provide custom header to a column.
4. Feature to provide custom width to a column.
5. Feature to hide a column in exported excel sheet.
6. Feature to bind column with a datafield in data object.

### How to use
1. Add jQuery file in your solution.
2. Add jquery.btechco.excelexport.js plugin in your solution.
3. Add jquery.base64.js in your solution.
4. Enjoy.

### Supported Browsers
1. Chrome, supported in all versions
2. Firefox, supported in all versions
3. Internet Explorer, 9.0 and above
4. Opera, supported since 7.2
5. Safari, supported in all versions

###  Example
1. Create a container div,
```
    <div id="dvjson">
    </div>
```
2. Case where you want to populate the excel sheet with a local JSON object. Define your variable and set the dataset property of the plugin,
```
            var dataobj = [
                { id: 1, fname: "Mark", lname: "Otto", uname: "@mdo", dt: "1/1/2013" }
                , { id: 2, fname: "Jacob", lname: "Thornton", uname: "@fat", dt: "1-Jan-2013" }
                , { id: 3, fname: "Larry", lname: "the Bird", uname: "@twitter", dt: "2013/12/01" }
            ];

            $("#dvjson").btechco_excelexport({
                containerid: "dvjson"
                , datatype: $datatype.Json
                , dataset: dataobj
                , columns: [
                    { headertext: "S.No.", datatype: "number", datafield: "id", ishidden: false }
                    , { headertext: "First Name", datatype: "string", datafield: "fname", width: "100px" }
                    , { headertext: "Last Name", datatype: "string", datafield: "lname", ishidden: false, width: "100px" }
                    , { headertext: "Username", datatype: "string", datafield: "uname", ishidden: true }
                    , { headertext: "Date", datatype: "date", format: "xxxx,xx", datafield: "dt", ishidden: false, width: "150px" }
                ]
            });
```
3. 2. Case where you want to populate the excel sheet with a local XML object. Define your variable and set the dataset property of the plugin,
```
            var dataobj = "<root><row id='1' fname='Mark' lname='Otto' uname='@mdo'></row><row id='2' fname='Jacob' lname='Thornton' uname='@fat'></row><row id='3' fname='Larry' lname='the Bird' uname='@twitter'></row></root>";

            $("#dvxml").btechco_excelexport({
                containerid: "dvxml"
                , datatype: $datatype.Xml
                , dataset: dataobj
                , columns: [
                    { headertext: "S.No.", datatype: "string", datafield: "id", ishidden: false, width: "50px" }
                    , { headertext: "First Name", datatype: "string", datafield: "fname", ishidden: false, width: "50px" }
                    , { headertext: "Last Name", datatype: "string", datafield: "lname", ishidden: true, width: "50px" }
                    , { headertext: "Username", datatype: "string", datafield: "uname", ishidden: false, width: "50px" }
                ]
            });
```