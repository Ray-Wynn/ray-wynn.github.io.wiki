# Validation
## IDataErrorInfo
Provides the functionality to offer custom error information that a user interface can bind to.
[Example-IDataErrorInfo](https://github.com/Ray-Wynn/Example-IDataErrorInfo)
**IDataErrorInfo** is a single error reporting validation method that pre-exists **INotifyDataErrorInfo**

> _INotifyDataErrorInfo data entity classes support multiple error reporting, in addition to synchronous and asynchronous validation._

**IDataErrorInfo data**
> 
The following coding creates the private property values in a structure (Inventory), simplyfying IEditableObject implementation if required at a later date.

> _Do not use **Item** for the structure name to avoid complier name conflict._ 

        internal struct Inventory
        {
            internal string Product { get; set; }
            internal int Stock { get; set; }
        }

        Inventory current;

The current Inventory object now contains the private instance of the properties.
_Implementing IObjectEditableObject interface is greatly simplified if required using this boiler plate construct._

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