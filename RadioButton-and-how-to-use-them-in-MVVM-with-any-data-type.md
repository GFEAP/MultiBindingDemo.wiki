RadioButtons let users set an option by selecting 1 of n RadioButtons belonging to the same group.
One thing that can trip you when using many of such groups is the distinct naming of each group.

Here the catch is writing a ValueConverter employing converter parameters. Create one such converter for each data type you with to bind to a group of RadioButtons. 
In our example we wish to let the user select the scale factor for parts the GUI by clicking on a RadioButton assigned to the desired factor. The factor is of type `double`.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.Windows.Data;

namespace MultiBindingDemo.ConverterDomain
{
    public class RadioButtonConverter : IValueConverter
    {
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            if (EqualityComparer<double>.Default.Equals((double)value,(double)parameter))
            {
                return true;
            }
            else
            {
                return false;
            }
        }

        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            if (value is bool b && b == true)
                return parameter;
            else
                return Binding.DoNothing;
        }
    }
}
```

Now, with that converter we can set up a group of RadioNuttons each refering to a double constant. Note that the GroupBox around the RadioButtons only has one visual child, we need a StackPanel to contain the RadioButtons.
```xaml
<GroupBox Header="ScaleFactor">
    <StackPanel Orientation="Horizontal">
        <RadioButton BorderBrush="Blue" Content="100%" GroupName="ScaleFactorGroup" IsChecked="{Binding ScaleFactor, Converter={StaticResource RadioButtonConverter}, ConverterParameter={StaticResource Scale1}}" FontWeight="Bold"  Margin="0,0,10,0"/>
        <RadioButton BorderBrush="Green" Content="200%" GroupName="ScaleFactorGroup" IsChecked="{Binding ScaleFactor, Converter={StaticResource RadioButtonConverter}, ConverterParameter={StaticResource Scale2}}" Margin="0,0,10,0"/>
        <RadioButton BorderBrush="Red" Content="300%" GroupName="ScaleFactorGroup" IsChecked="{Binding ScaleFactor, Converter={StaticResource RadioButtonConverter}, ConverterParameter={StaticResource Scale3}}"/>
    </StackPanel>
</GroupBox>
```
Defining constants in XAML requires little effort, only one namespace does the trick:
`xmlns:System="clr-namespace:System;assembly=mscorlib"`
mscorlib is a base class in c#, short für M**ulti-language Standard Common Object Runtime Library**.

Now we define constants in a Resources section of the FrameworkElement in scope.

```csharp 
 <System:Double x:Key="Scale1">1.0</System:Double>
        <System:Double x:Key="Scale2">2.0</System:Double>
        <System:Double x:Key="Scale3">3.0</System:Double>
```
The equivalent in code-behind woul be:
```csharp
private const double Scale1 = 1.0d;
private const double Scale2 = 2.0d;
private const double Scale1 = 3.0d;
```

