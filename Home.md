# Validation
## IDataErrorInfo
Provides the functionality to offer custom error information that a user interface can bind to.
[Example-IDataErrorInfo](https://github.com/Ray-Wynn/Example-IDataErrorInfo)
**IDataErrorInfo** is a single error reporting validation method that pre-exists **INotifyDataErrorInfo**
: data entity classes can implement to provide custom synchronous and asynchronous validation and support of 
multiple errors reporting.

**IDataErrorInfo data**

The following coding creates the private values for the class properties in structure Inventory 
: do not use **Item** as a structure name to avoid complier name conflicts. 
If IEditableObject interface is required this 'boilerplate' style of data property coding simplifies coding.

        internal struct Inventory
        {
            internal string Product { get; set; }
            internal int Stock { get; set; }
        }

        Inventory current;

**_current property represents the private backing field_**

`       public string Product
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
    }`