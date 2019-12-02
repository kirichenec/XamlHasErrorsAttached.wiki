# Welcome to the XamlHasErrorsAttached wiki!

## Using example

* Connect

```xaml
xmlns:i="http://schemas.microsoft.com/expression/2010/interactivity"
xmlns:xamlErrorsExtension="clr-namespace:XamlHasErrorsAttached;assembly=XamlHasErrorsAttached"
```

* Resousces

```xaml
<xamlErrorsExtension:InverseBooleanConverter x:Key="InverseBoolean"/>
```

* Root behavior

```xaml
<Grid Grid.Row="0"
      Background="#FFFFBFBF">
      <!--Optional: xamlErrorsExtension:HasErrorsAttached.HasErrors="{Binding SomeHasErrorsProperty}"-->
    <i:Interaction.Behaviors>
        <xamlErrorsExtension:HasErrorsInitBehavior/>
    </i:Interaction.Behaviors>
...
```

* Textbox with validation inside root

```xaml
<TextBox Grid.Row="0" Text="{Binding NumberThree, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged, NotifyOnValidationError=True}"/>
```

* Button with IsEnabled binding inside root

```xaml
<Button Grid.Row="1" IsEnabled="{Binding (xamlErrorsExtension:HasErrorsAttached.HasErrors), RelativeSource={RelativeSource FindAncestor, AncestorType={x:Type Grid}}, Converter={StaticResource InverseBoolean}}">
    <TextBlock Text="ok"/>
</Button>
```