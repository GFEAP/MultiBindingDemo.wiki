If "reverse" conversion is not a requirement, multiple values can be bound to one TextBox, TextBlock etc. using  StringFormat. Note that curly brackets need escaping, thus a preceding "**{}**" 
```csharp
 <TextBlock Grid.Row="5" Grid.Column="2" Background="LightBlue">
    <TextBlock.Text>
        <MultiBinding StringFormat="{}{0}-{1}-{2}-{3}">
            <Binding Path="Text1"/>
            <Binding Path="Text2"/>
            <Binding Path="Text3"/>
            <Binding Path="Text4"/>
         </MultiBinding>
    </TextBlock.Text>
</TextBlock>
```