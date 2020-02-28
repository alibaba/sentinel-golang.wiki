# DataSource Extension
The overall workflow is the same as the Java version. Please see the architecture below:
![](https://user-images.githubusercontent.com/9434884/45406233-645e8380-b698-11e8-8199-0c917403238f.png)

This article focuses on the design of updating the property on the application side.

Data Model:
```go
// DataConverter is to convert source message to the specific properties.
type DataConverter func(source interface{}) interface{}

// update the dynamic property to destination component
// data: Configuration data from dynamic data sources
type UpdateProperty func(data interface{}) error

// For a datasource message;
// converter convert the message to the specific property
// updater update the specific property to downstream.
type PropertyHandlePair struct {
	// the property after converting by converter
	Property interface{}
	Converter DataConverter
	Updater UpdateProperty
}
```

the workflow of updating is as below:
![](http://processon.com/chart_image/5cf8abeee4b00d2a1abc5852.png)

1. Read dynamic datasource message;
2. iterate PropertyHandlePair List to handle dynamic datasource message;
3. Call Converter of PropertyHandlePair func to convert raw message to specific property;
4. Call Updater of PropertyHandlePair func to update specific property to downstream component.
