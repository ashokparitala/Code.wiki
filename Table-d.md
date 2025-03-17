To create a dynamic table in Oracle ADF 12c where **both columns and rows are determined at runtime**, follow these steps:

---

### 1. **Managed Bean Setup**
Define a view-scoped bean to generate dynamic columns and rows.  
*(Replace placeholder data with logic to fetch units/days from a service or database.)*

```java
import org.apache.myfaces.trinidad.model.CollectionModel;
import org.apache.myfaces.trinidad.model.ArrayListDataModel;
import javax.annotation.PostConstruct;
import javax.faces.bean.ManagedBean;
import javax.faces.bean.ViewScoped;
import java.util.*;

@ManagedBean
@ViewScoped
public class DynamicTableBean {
    private CollectionModel dataModel;
    private List<ColumnModel> dynamicColumns;

    @PostConstruct
    public void init() {
        // 1. Define dynamic columns (e.g., "Unit 1 AC", "Unit 2 AC"...)
        dynamicColumns = new ArrayList<>();
        dynamicColumns.add(new ColumnModel("Kalmagama", "dayLabel")); // Static first column (row header)
        
        // Add dynamic unit columns (replace with your data source)
        List<String> units = Arrays.asList("Unit 1 AC", "Unit 2 AC", "Unit 3 Non-AC", "Unit 4 Non-AC", "Unit 23");
        units.forEach(unit -> {
            String propertyKey = unit.replaceAll("\\s+", "").toLowerCase(); // e.g., "unit1ac"
            dynamicColumns.add(new ColumnModel(unit, propertyKey));
        });

        // 2. Generate row data (e.g., "Day 1", "Day 2"...)
        List<Map<String, Object>> data = new ArrayList<>();
        List<String> days = Arrays.asList("Day 1", "Day 2"); // Replace with your data source
        
        for (String day : days) {
            Map<String, Object> row = new HashMap<>();
            row.put("dayLabel", day); // First column value
            
            // Populate unit values (replace with your logic)
            units.forEach(unit -> {
                String propertyKey = unit.replaceAll("\\s+", "").toLowerCase();
                row.put(propertyKey, "Value for " + unit + " on " + day); // Sample data
            });
            
            data.add(row);
        }
        
        dataModel = new ArrayListDataModel(data);
    }

    // Getters
    public CollectionModel getDataModel() { return dataModel; }
    public List<ColumnModel> getDynamicColumns() { return dynamicColumns; }
}
```

---

### 2. **Column Model Class**
Define a simple POJO to store column metadata.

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

---

### 3. **JSF Page (`.jspx` or `.jsff`)**
Use `<af:table>` with `<af:columns>` to dynamically render columns and rows.

```xml
<af:table value="#{dynamicTableBean.dataModel}" var="row" rows="0">
    <af:columns value="#{dynamicTableBean.dynamicColumns}" var="column">
        <af:column headerText="#{column.header}">
            <af:outputText value="#{row[column.propertyKey]}"/>
        </af:column>
    </af:columns>
</af:table>
```

---

### Key Features:
- **Dynamic Columns**: The first column (`Kalmagama`) acts as a row header (e.g., "Day 1", "Day 2"), while subsequent columns are generated from a list of units.
- **Dynamic Rows**: Rows are created based on a list of days, with data populated for each unit.
- **Scalability**: Replace the hardcoded `units` and `days` lists with logic to fetch data from a database or service.

---

### Resulting Table Structure:
| Kalmagama | Unit 1 AC | Unit 2 AC | Unit 3 Non-AC | ... |
|-----------|-----------|-----------|----------------|-----|
| Day 1     | Value...  | Value...  | Value...       | ... |
| Day 2     | Value...  | Value...  | Value...       | ... |

---

### Customization Options:
- **Editable Cells**: Replace `<af:outputText>` with `<af:inputText>`.
- **Styling**: Add inline styles or CSS classes to columns/rows.
- **Data Updates**: Refresh the `dynamicColumns` and `data` lists in the bean to reflect runtime changes.