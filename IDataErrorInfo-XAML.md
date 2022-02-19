The final stage in implementing IDataErrorInfo is to configure the data bindings and apply styles and templates to present the errors as desired.


    <Window x:Class="Example_IDataErrorInfo.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:Example_IDataErrorInfo"
        mc:Ignorable="d"
        d:DataContext="{d:DesignInstance local:DataProducts}"
        Title="IDataErrorInfo" SizeToContent="WidthAndHeight">

    <!-- Code derived from https://kmatyaszek.github.io/wpf%20validation/2019/03/06/wpf-validation-using-idataerrorinfo.html -->

    <Window.Resources>
**TextBox style**        
* A simple style that adds a tool tip containing the validation error message, triggered by Validation.HasError.

        <Style x:Key="Example-TextBoxValidationError" TargetType="{x:Type TextBox}">
            <Style.Triggers>
                <Trigger Property="Validation.HasError" Value="true">
                    <Setter Property="ToolTip" Value="{Binding RelativeSource={x:Static RelativeSource.Self}, Path=(Validation.Errors)/ErrorContent}"/>
                </Trigger>
            </Style.Triggers>
        </Style>
        
**DataGrid RowValidationErrorTemplate**, defines apperance in RowHeader column (left most DataGrid column).  
* Binds the ToolTip to the validation ErrorContent message.
* Displays a yellow exclamation mark in a red circle. 

        <ControlTemplate x:Key="Example-RowValidationErrorTemplate">
            <!-- Tooltip single error reported -->
            <Grid Margin="0,-2,0,-2" ToolTip="{Binding RelativeSource={RelativeSource FindAncestor, AncestorType={x:Type DataGridRow}}, Path=(Validation.Errors)/ErrorContent}">
                <Ellipse StrokeThickness="0" Fill="Red" Width="{TemplateBinding FontSize}" Height="{TemplateBinding FontSize}" />
                <TextBlock Text="!" FontSize="{TemplateBinding FontSize}" FontWeight="Bold" Foreground="Yellow" HorizontalAlignment="Center" VerticalAlignment="Center" />
            </Grid>
        </ControlTemplate>

        <!-- DataGrid.RowDetailsTemplate
                Display validation error in RowDetails when row is selected. -->

**DataGrid RowDetailsTemplate**, defines apperance of selected row's details containing the error message.
* Binds the ErrorContent to a TextBlock displayed in the RowDetails of the DataGridRow using a Red Foreground.

        <DataTemplate x:Key="ShowValidationErrorInTextBlock">
            <TextBlock Text="{Binding RelativeSource={RelativeSource FindAncestor, AncestorType={x:Type DataGridRow}}, Path=(Validation.Errors)/ErrorContent}" 
                       Foreground="Red" Padding="4,0,4,2"/>
        </DataTemplate>
    </Window.Resources>

**Validation.Error event**

Occurs when the bound element runs into a validation error, but only for bindings with the NotifyOnValidationError value set to true.
**NOTE** Validation error events bubble up the logical tree until handled. This allows a parent control to receive validation error events from child control bindings, as in this example.

    <Grid Margin="4" Validation.Error="Validation_Error">
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="auto"/>
            <ColumnDefinition Width="auto"/>
            <ColumnDefinition Width="auto"/>
        </Grid.ColumnDefinitions>

        <Grid.RowDefinitions>
            <RowDefinition Height="auto"/>
            <RowDefinition Height="auto"/>
            <RowDefinition Height="auto"/>
            <RowDefinition Height="auto"/>
            <RowDefinition Height="auto"/>
            <RowDefinition Height="auto"/>
            <RowDefinition Height="auto"/>
        </Grid.RowDefinitions>

        <TextBlock Grid.Column="0" Grid.ColumnSpan="2" Grid.Row="0" Text="Example IDataErrorInfo" FontWeight="Bold" HorizontalAlignment="Center"/>
        <!-- Products -->        
        <TextBlock Grid.Column="0" Grid.ColumnSpan="2" Grid.Row="1" Text="Products" FontWeight="Bold" HorizontalAlignment="Center"/>

Implement our example DataGrid implementing validation.
* Setting ItemsSource="{Binding}" is shorthand for binding to the first valid DataContext found in the logical tree.
* Assign RowValidationErrorTemplate & RowDetailsTemplate.

        <DataGrid Name="DataGridProducts" Grid.Column="0" Grid.ColumnSpan="2" Grid.Row="2" AutoGenerateColumns="False" CanUserAddRows="True" ItemsSource="{Binding}" 
                  RowValidationErrorTemplate="{StaticResource Example-RowValidationErrorTemplate}"
                  RowDetailsTemplate="{StaticResource ShowValidationErrorInTextBlock}">

Here we start creating the columns for each data property to be displayed in the DataGrid, setting the folowing for each bound property.
* Binding Path
> Property name to bind control to

* UpdateSourceTrigger
> Default 
The default UpdateSourceTrigger value of the binding target property. The default value for most dependency properties is PropertyChanged, while the Text property has a default value of LostFocus.
> Explicit 
Updates the binding source only when you call the UpdateSource() method.
> LostFocus
Updates the binding source whenever the binding target element loses focus.
> PropertyChanged
Updates the binding source immediately whenever the binding target property changes.

* ValidatesOnDataErrors
Validation error raised in response to errors detected in IDataErrorInfo
* ValidatesOnExceptions
Validation error raised in response to exception. 
> A Validation error can still be raised even when ValidatesOnExceptions = False. 
For example a TextBox bound to an **_int_** will raise an exception if text input cannot be converted to **_int_**.

> If ValidatesOnExceptions = True, error message = "Input string not in the correct format".
> If ValidatesOnExceptions = False error message = "Value could not be converted".

* NotifyOnValidationError

If the NotifyOnValidationError property of the Binding is set to true, then the binding engine raises the Validation.Error attached event on the object.

            <DataGrid.Columns>
                <!-- Product -->
                <DataGridTemplateColumn  Header="Product" MinWidth="100" Width="auto">
                    <DataGridTemplateColumn.CellTemplate>
                        <DataTemplate>
                            <TextBox Text="{Binding Path=Product, UpdateSourceTrigger=PropertyChanged, ValidatesOnDataErrors=True, NotifyOnValidationError=True}" 
                                     Style="{StaticResource Example-TextBoxValidationError}"/>
                        </DataTemplate>
                    </DataGridTemplateColumn.CellTemplate>
                </DataGridTemplateColumn>
                <!-- Stock -->
                <DataGridTemplateColumn  Header="Stock" MinWidth="100" Width="auto">
                    <DataGridTemplateColumn.CellTemplate >
                        <DataTemplate>
                            <!-- 
                                UpdateSourceTrigger         Gets or sets a value that determines the timing of binding source updates.
                                ValidatesOnDataErrors       Gets or sets a value that indicates whether to include the DataErrorValidationRule.
                                NotifyOnValidationError     Gets or sets a value that indicates whether to raise the Error attached event on the bound object.
                            -->
                            <TextBox Text="{Binding Path=Stock, UpdateSourceTrigger=PropertyChanged, ValidatesOnDataErrors=True, NotifyOnValidationError=True}" 
                                     Style="{StaticResource Example-TextBoxValidationError}"/>
                        </DataTemplate>
                    </DataGridTemplateColumn.CellTemplate>
                </DataGridTemplateColumn>
            </DataGrid.Columns>
        </DataGrid>

        <!-- TextBox implementations -->
        <TextBlock Grid.Column="0" Grid.ColumnSpan="2" Grid.Row="3" Text="Product Selection" FontWeight="Bold" HorizontalAlignment="Center"/>
        <!-- Product -->
        <TextBlock Grid.Column="0" Grid.Row="4" Text="Product" FontWeight="Bold" HorizontalAlignment="Right" Margin="0,0,4,0"/>
        <TextBox Grid.Column="1" Grid.ColumnSpan="2" Grid.Row="4" Style="{StaticResource Example-TextBoxValidationError}" 
                 Text="{Binding SelectedItem.Product, ElementName=DataGridProducts, UpdateSourceTrigger=PropertyChanged, ValidatesOnDataErrors=True}"/>
        <!-- Stock -->
        <TextBlock Grid.Column="0" Grid.Row="5" Text="Stock" FontWeight="Bold" HorizontalAlignment="Right" Margin="0,0,4,0"/>
        <TextBox Grid.Column="1" Grid.ColumnSpan="2" Grid.Row="5" Style="{StaticResource Example-TextBoxValidationError}"
                 Text="{Binding SelectedItem.Stock, ElementName=DataGridProducts, UpdateSourceTrigger=PropertyChanged, ValidatesOnDataErrors=True}"/>
        <!-- ValidationError -->
        <TextBlock Grid.Column="0" Grid.Row="6" Text="Validation.Error event" FontWeight="Bold" HorizontalAlignment="Right" Margin="0,0,4,0"/>
        <!-- ValidationError -->
        <TextBlock Grid.Column="0" Grid.Row="6" Text="Validation.Error event" FontWeight="Bold" HorizontalAlignment="Right" Margin="0,0,4,0"/>
        <ListBox x:Name="ValidationErrorListBox" Grid.Column="1" Grid.ColumnSpan="2" Grid.Row="6" Foreground="Blue" Margin="0,0,4,0"/>

        <!-- Provide a raw DataGrid view of the data -->
        <TextBlock Grid.Column="2" Grid.Row="1" Text="Data Raw View" FontWeight="Bold" HorizontalAlignment="Center"/>
        <DataGrid x:Name="RawViewDataGrid" Grid.Column="2" Grid.Row="2" ItemsSource="{Binding}"/>
    </Grid>
</Window>