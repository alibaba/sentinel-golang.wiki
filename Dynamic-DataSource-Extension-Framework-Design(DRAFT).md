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

func NewDataSourceHandlePair(convert DataConverter, updater UpdateProperty) *DataSourceHandlePair {
	return &DataSourceHandlePair{
		Converter: convert,
		Updater:   updater,
	}
}

// The generic interface to describe the datasource
// Each DataSource instance listen in one property type.
type DataSource interface {
	// Read original data from the data source.
	ReadSource() interface{}
	// Load data source as the target type.
	LoadConfig()
	// Initialize, init datasource and load initial rules
	// start listener
	Initialize()
	// Close the data source.
	io.Closer
}

```

the workflow of updating is as below:
![](https://img-blog.csdnimg.cn/20200229000115780.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3UwMTA4NTMyNjE=,size_16,color_FFFFFF,t_70)

1. Read dynamic datasource message;
2. iterate PropertyHandlePair List to handle dynamic datasource message;
3. Call Converter of PropertyHandlePair func to convert raw message to specific property;
4. Call Updater of PropertyHandlePair func to update specific property to downstream component.
