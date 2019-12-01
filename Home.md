# Welcome to the XamlHasErrorsAttached wiki!

## Using example:

* Connect

`xmlns:i="http://schemas.microsoft.com/expression/2010/interactivity"`

`xmlns:xamlErrorsExtension="clr-namespace:XamlHasErrorsAttached;assembly=XamlHasErrorsAttached"`

* Root behavior

`<i:Interaction.Behaviors>`

`    <xamlErrorsExtension:HasErrorsInitBehavior/>`

`</i:Interaction.Behaviors>`

* Textbox with validation

`<TextBox Grid.Row="0" Text="{Binding NumberThree, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged, NotifyOnValidationError=True}"/>`

* Button with IsEnabled binding

`<Button Grid.Row="1" IsEnabled="{Binding (xamlErrorsExtension:HasErrorsAttached.HasErrors), RelativeSource={RelativeSource FindAncestor, AncestorType={x:Type Grid}}, Converter={StaticResource InverseBoolean}}">`

`    <TextBlock Text="ok"/>`

`</Button>`