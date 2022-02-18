# Validation
## IDataErrorInfo
Provides the functionality to offer custom error information that a user interface can bind to.
[Example-IDataErrorInfo](https://github.com/Ray-Wynn/Example-IDataErrorInfo)
**IDataErrorInfo** is a single error reporting validation method that pre-exists **INotifyDataErrorInfo**

> _INotifyDataErrorInfo data entity classes support multiple error reporting, in addition to synchronous and asynchronous validation._

**IDataErrorInfo data**
The following class **DataProduct** implements the binding property interface **INotifyPopertyChanged** and the binding validation interface **IDataErrorInfo**

    public class DataProduct : INotifyPropertyChanged, IDataErrorInfo
    {     
Property binding interface  
        public event PropertyChangedEventHandler? PropertyChanged;

        protected void OnPropertyChanged([CallerMemberName] string propertyName = "")
        {
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
        }        

IDataErrorInfo Error property.

        public string Error => string.Empty;

IDataErrorInfo property validation extension.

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
        #endregion
> 
The following coding creates the private property values in a structure (Inventory), simplyfying IEditableObject implementation if required at a later date.

> _Do not use **Item** for the structure name to avoid complier name conflict._ 

        internal struct Inventory
        {
            internal string Product { get; set; }
            internal int Stock { get; set; }
        }

        Inventory current;

current Inventory object now contains the private instance for the properties.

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

