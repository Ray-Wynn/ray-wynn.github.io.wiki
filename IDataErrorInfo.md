# IDataErrorInfo
[Link to IDataErrorInfo demonstration project repository](https://github.com/Ray-Wynn/Example-IDataErrorInfo)

**IDataErrorInfo** 
IDataErrorInfo provides the functionality to offer custom error information that a user interface can bind to. Implementing a single error reporting validation method that pre-exists **INotifyDataErrorInfo**

> _INotifyDataErrorInfo data entity classes support multiple error reporting, in addition to synchronous and asynchronous validation._

**IDataErrorInfo data**
The following class **DataProduct** implements the binding property interface **INotifyPopertyChanged** and the binding validation interface **IDataErrorInfo**

    public class DataProduct : INotifyPropertyChanged, IDataErrorInfo
    {     
### The property changed event INotifyPropertyChanged interface implementation.

This is boilerplate code written succinctly using compiler service [CallerMemberName] (declare **_using System.Runtime.CompilerServices;_**) and C# shorthand invocation of PropertyChanged event.

        public event PropertyChangedEventHandler? PropertyChanged;

        protected void OnPropertyChanged([CallerMemberName] string propertyName = "")
        {
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
        }        

### IDataErrorInfo interface implementation
**Error** 
Gets an error message indicating what is wrong with this object.

        public string Error => string.Empty;

**Validation by property name extension.**
Gets the error message for the property with the given name.

_Note the use of nameof() with property name rather than using the string representation. This allows property renaming without also having to rename string representations. eg. nameof(Fred) = "Fred"_

        public string this[string columnName]
        {
            get
            {
                string error = string.Empty;

                switch (columnName)
                {
                    case nameof(Product):
                        if (string.IsNullOrEmpty(Product))
                        {
                            error = "Product name required.";
                            break;
                        }
                        else
                        {
                            if(Product.Length < 3)
                            {
                                error = "Product name < 3 characters long.";
                            }
                        }
                        break;

                    case nameof(Stock):
                        if (Stock <= 0)
                        {
                            error = "Stock <= 0!";
                        }
                        break;
                }

                return error;
            }
        }        
> 

_**TIP**_ 

The following coding creates the private property values in a structure (named Inventory). This significantly simplifies the implementation of IEditableObject if required at a later date for minimal additional effort now.

Keeping the property names identical in the structure and property definitions aids clarity.

> _Avoid using **Item** for the structure name to avoid complier naming conflict._ 

        internal struct Inventory
        {
            internal string Product { get; set; }
            internal int Stock { get; set; }
        }

        Inventory current;

The Inventory object named current now contains the private values for use in the DataProduct property definitions.

        public string Product
        {
            get { return current.Product; }
            set
            {
                current.Product = value;
                OnPropertyChanged();                
            }
        }

        public int Stock
        {
            get { return current.Stock; }
            set
            {             
                current.Stock = value;
                OnPropertyChanged();             
            }
        }
##[IDataErrorInfo XAML](wiki/IDataErrorInfo-XAML)##