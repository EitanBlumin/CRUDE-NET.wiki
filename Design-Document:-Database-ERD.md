# portal.DataView

Each record in this table represents a single data model / component, with a single underlying database source (either a table/view or a stored procedure).

Fields:

- ViewId (Auto Increment, Primary Key)
- Title (String, used as page title)
- Description (String, rich free-text displayed on the main component page)
- Entity (User's object name for the database object. For example: "contact". Default value = "item")
- Entities (Plural for entity. Default value = "items")
- DBConnectionString (String, a connection string identifier name as configured in web.config's list of connection strings)
- DBTable (Name of driving table for the component)
- DBPKColumn (Name of the primary key column used as record identifier)
- DBUserColumn (In multiple-users environment, specify the column name of the “author column” designating the specific user author of the record. Default is NULL which means the feature is disabled for this component)
- DBOrderBy (List of column names to include in the default "order by" SQL clause)
- DBWhere (SQL where clause to limit the dataset manipulated, must use the alias "T" for the driving table)
- SPSource (Name of the stored procedure for paging search results. Replaces DBTable as source. Expected parameters: @SQLwhere, @SQLorderby, @PageSize, @PageNumber, @UserId)
- SPDelete (Name of the stored procedure for deleting records. Expected parameters: @ItemID, @UserId).
- SPModify (Name of the stored procedure for updating or inserting records. Expected parameters: @ItemID (null if inserting), @Field1, @Field2, ... one parameter per each editable field, ordered).
- DataTableDefaultPageSize (sets the default number of records per page. ignored if pagination is disabled)
- DataTablePagingStyle (sets how pagination buttons would look like, as listed below. ignored if pagination is disabled):
    - First, Previous, Next and Last buttons, plus page numbers
    - Previous and Next buttons, plus page numbers
    - Previous and Next buttons only
    - Page number buttons only
    - First, Previous, Next and Last buttons
    - First and Last buttons, plus page numbers
- DataTableActionButtonStyle (sets how the action buttons of the component would look like, as listed below):
    - Buttons - Icon and Text
    - Buttons - Icon Only
    - Buttons - Text Only
    - Hyperlink - Icon and Text
    - Hyperlink - Icon Only
    - Hyperlink - Text Only
- Flags (a bitwise field for various component toggles, as listed below):
    - Allow Edit
    - Allow Add
    - Allow Delete
    - Allow Clone
    - Enable Items List
    - Enable Server-Side Search
    - Enable Quick-Search	(toggles whether to allow quick free-text search on the table)
    - Show Info	(toggles an info bar indicating how many rows out of what total are currently being showed)
    - Column Footers	(toggles whether to show column headers at the bottom of the table as well)
    - Sortable Columns (toggles whether to allow users to dynamically sort columns)
    - Pagination (toggles whether to split records into pages based on page size)
    - Page Size Selection	(toggles whether to allow users to select how many rows per page)
    - Client-Side State Save	(toggles saving a cookie in the client browser with the quick-search and paging info, which would be restored upon next visit to page)


# portal.DataViewField

The data view fields represent fields on the screen, and database columns at once. It is the most used element and the element with the most attributes. Database columns hidden to the user (like the primary key of the driving table) are not declared.

Fields:

- FieldID (Auto Increment, Primary Key)
- ViewID (Foreign Key to portal.DataView)
- FieldLabel (the field title visible to users)
- DBColumn (Database source column (SQL name) for the field)
- DBColumnImage (Optional database column (SQL name) containing the filename of the image to display for this field)
- DBColumnGlyph (Optional database column (SQL name) containing the CSS class name to use as a glyph for this field)
- FieldOrder (number representing the order in which this field will be displayed)
- FieldType (The type of the field as described in more details in [field types](#). Possible values as listed below):
    - boolean (yes/no)
    - integer
    - decimal
    - text
    - textarea
    - date
    - datetime
    - time
    - file (SQL binary field which users can upload/download files into)
    - email
    - phone
    - password
    - formula (computed SQL formula, must be read-only)
    - html (Rich Text Format)
    - image path
    - dropdown (list of values)
    - multi-selection dropdown (list of values)
    - url
- FieldDefault (Default value for the field displayed while creating a new record)
- FieldFormat (for fields of type boolean, date, decimal, or integer. Examples: "$'#,##0.00", "YYYY-MM-DD")
- FieldMaxLength (Maximum number of characters allowed for the field)

TBA