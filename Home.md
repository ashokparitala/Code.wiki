To create a dynamic table in Oracle ADF 12c where columns are determined at runtime, follow these steps:

### 1. **Managed Bean Setup**
Create a view-scoped managed bean to hold the dynamic data model and column definitions.

```java
import org.apache.myfaces.trinidad.model.CollectionModel;
import org.apache.myfaces.trinidad.model.ArrayListDataModel;
import javax.annotation.PostConstruct;
import javax.faces.bean.ManagedBean;
import javax.faces.bean.ViewScoped;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

@ManagedBean
@ViewScoped
public class DynamicTableBean {
    private CollectionModel dataModel;
    private List<ColumnModel> dynamicColumns;

    @PostConstruct
    public void init() {
        // Initialize dynamic columns
        dynamicColumns = new ArrayList<>();
        dynamicColumns.add(new ColumnModel("ID", "id"));
        dynamicColumns.add(new ColumnModel("Name", "name"));
        // Add more columns as needed

        // Initialize data (List of Maps)
        List<Map<String, Object>> data = new ArrayList<>();
        addRow(data, 1, "John");
        addRow(data, 2, "Jane");
        
        dataModel = new ArrayListDataModel(data);
    }

    private void addRow(List<Map<String, Object>> data, int id, String name) {
        Map<String, Object> row = new HashMap<>();
        row.put("id", id);
        row.put("name", name);
        data.add(row);
    }

    // Getters
    public CollectionModel getDataModel() { return dataModel; }
    public List<ColumnModel> getDynamicColumns() { return dynamicColumns; }
}
```

### 2. **Column Model Class**
Define a simple POJO to represent each column's metadata.

```java
public class ColumnModel {
    private String header;
    private String propertyKey;

    public ColumnModel(String header, String propertyKey) {
        this.header = header;
        this.propertyKey = propertyKey;
    }

    // Getters
    public String getHeader() { return header; }
    public String getPropertyKey() { return propertyKey; }
}
```

### 3. **JSF Page (`.jspx` or `.jsff`)**
Use the `<af:table>` component with `<af:columns>` to dynamically generate columns based on the `ColumnModel` list.

```xml
<af:table value="#{dynamicTableBean.dataModel}" var="row" rows="0">
    <af:columns value="#{dynamicTableBean.dynamicColumns}" var="column">
        <af:column headerText="#{column.header}">
            <af:outputText value="#{row[column.propertyKey]}"/>
        </af:column>
    </af:columns>
</af:table>
```

### Key Points:
- **Data Model**: The table's `value` is bound to a `CollectionModel` (wrapping a `List<Map<String, Object>>`), where each `Map` represents a row with dynamic keys.
- **Dynamic Columns**: The `<af:columns>` iterates over `dynamicColumns`, creating an `<af:column>` for each entry. The `var="column"` provides access to the current `ColumnModel`.
- **EL Expressions**: Use `#{row[column.propertyKey]}` to fetch the value from the row's `Map` using the current column's key.

### Customization Options:
- **Add Components**: Modify the column template to include other components (e.g., `<af:inputText>`, buttons) as needed.
- **Dynamic Updates**: To change columns at runtime, update `dynamicColumns` in the bean and refresh the table.
- **Sorting/Filtering**: Implement additional logic in the bean or use ADF features with a custom `CollectionModel`.

This approach dynamically renders columns without requiring fixed View Objects, leveraging ADF's stamping mechanism and Java collections.
