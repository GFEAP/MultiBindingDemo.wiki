# Welcome to the MultiBindingDemo wiki!

In this program we demonstrate how to use 
* MultiValueConverter 
* Multibinding
* RadioButtons binding to double fields, using ValueConverters with Parameters
* simple styles to set uniform values to a group of i.e. textboxes
* XAML to define constants
* ScaleTransform for different sections
in WPF.

Here we use 4 TextBox elements with individual bindings and a fifth TextBox with a 'composite' value originating from the textboxes above. A TextBlock demonstrates MultiBinding using a StringFormat implementation.
We combine many design patterns to make coding in teams effective; predominantly you will see MVVM and domain oriented projects. 
The MVVM in this example is kept simple; there is no distinct class for the model, it is all in the _VievModel_.
The MultiValueConverter takes an array of objects (assuming each element is a string) and concatenates the Elements using a ";" as a separator. Technically, it is a CSV, where the 'C' is not to be taken literally, we use a _semi-_colon.
The ConvertBack method makes use of the split function of class string and finally converts that Array of strings into an array of objects.
```csharp
public class CsvMultiValueConverter : IMultiValueConverter
    {
        /// <summary>
        /// 
        /// </summary>
        /// <param name="values"></param>
        /// <param name="targetType"></param>
        /// <param name="parameter"></param>
        /// <param name="culture"></param>
        /// <returns></returns>
        public object Convert(object[] values, Type targetType, object parameter, CultureInfo culture)
        {
            var s = string.Empty;
            // no foreach here, use index i to determine when to append ;
            for (int i = 0; i < values.Length; i++)
            {
                if (i > 0) s += ";";    //avoid dangling ; at the end of the string
                s += (string)values[i];
            }
            return s;
        }

        public object[] ConvertBack(object value, Type[] targetTypes, object parameter, CultureInfo culture)
        {
            var s = ((string)value).Split(';');
            return s.ToArray<object>();
        }
    }
```

Deploy the converter by refering to the namespace it resides in first. To do so, add the XAML Namespace in the Window, UserControl etc.:
```xaml
  xmlns:conv="clr-namespace:MultiBindingDemo.ConverterDomain"
```
then define a StaticResource
```xaml 
<conv:CsvMultiValueConverter x:Key="CsvConverter"/>
```
Now use the Converter in a MultiBinding arrangement. Note that only the Multibinding needs to be marked as `Mode=TwoWay` and `UpdateSourceTrigger = PropertyChanged`.
Text1, Text2, Text3, Text4 are properties in the viewmodel.
```xaml
<TextBox Grid.Row="5" Grid.Column="1">
    <TextBox.Text>
        <MultiBinding Mode="TwoWay" UpdateSourceTrigger="PropertyChanged"
              Converter="{StaticResource CsvConverter}">
              <Binding Path="Text1"/>
              <Binding Path="Text2"/>
              <Binding Path="Text3"/>
              <Binding Path="Text4"/>
        </MultiBinding>
    </TextBox.Text>
</TextBox>
````