# Data Validation
WPF provides several ways to detect and provide user notification of data error.
Which can be broken down into two categories: DataErrorInfo or Validation Rule.

## DataErrorInfo categories.
Implemented in data class

[**IDataErrorInfo**](wiki/IDataErrorInfo)
> Provides the functionality to offer custom error information that a user interface can bind to.

[**INotifyDataErrorInfo**](wiki/INotifyDataErrorInfo)
> Defines members that data entity classes can implement to provide custom synchronous and asynchronous validation support.
This interface enables data entity classes to implement custom validation rules and expose validation results asynchronously. This interface also supports custom error objects, multiple errors per property, cross-property errors, and entity-level errors. Cross-property errors are errors that affect multiple properties. You can associate these errors with one or all of the affected properties, or you can treat them as entity-level errors. Entity-level errors are errors that either affect multiple properties or affect the entire entity without affecting a particular property.

[**ValidationRule**](wiki/ValidationRule)
> Provides a way to create a custom rule in order to check the validity of user input.

