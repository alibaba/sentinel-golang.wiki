# DataSource Extension
The overall workflow is the same as the Java version. Please see the architecture below:
![](https://user-images.githubusercontent.com/9434884/45406233-645e8380-b698-11e8-8199-0c917403238f.png)

This article focuses on the design of updating the property on the application side.

Data Model:
```go
package extension

import (
	"io"
)

// PropertyConvert is to convert source message to the specific properties.
type PropertyConvert func(src []byte) interface{}

// PropertyUpdate is to update the specific properties to downstream.
type PropertyUpdate func(data interface{}) error

// DataSourceHandler encapsulate the Converter and updater of property.
// converter convert the message to the specific property
// updater update the specific property to downstream.
type DataSourceHandler struct {
	Convert PropertyConvert
	Update  PropertyUpdate
}

func NewDataSourceHandler(convert PropertyConvert, update PropertyUpdate) *DataSourceHandler {
	return &DataSourceHandler{
		Convert: convert,
		Update:  update,
	}
}

// The generic interface to describe the datasource
// Each DataSource instance listen in one property type.
type DataSource interface {
	// Read original data from the data source.
	ReadSource() []byte
	// Initialize, init datasource and load initial rules
	// start listener
	Initialize()
	// Close the data source.
	io.Closer
}
```

the workflow of updating is as below:
![](https://img-blog.csdnimg.cn/20200302001548471.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3UwMTA4NTMyNjE=,size_16,color_FFFFFF,t_70)

1. Read dynamic datasource message;
2. iterate DataSourceHandler List to handle dynamic datasource message;
3. Call Convert function of DataSourceHandler to convert raw message to specific property;
4. Call Update function of DataSourceHandler to update specific property to downstream component.

Here is the DRAFT PR associated to this design.
[https://github.com/alibaba/sentinel-golang/pull/73/files](https://github.com/alibaba/sentinel-golang/pull/73/files)




