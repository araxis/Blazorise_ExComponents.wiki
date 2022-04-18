#### Basic
![1](https://user-images.githubusercontent.com/1418779/163774193-256aa708-836e-49fd-9629-50c6015448fd.png)

```csharp
<ToggleButton Text="Yes" ToggledText="No" />
<ToggleButton Text="Yes" ToggledText="No" Icon="IconName.Add" ToggledIcon="IconName.Remove" />
```
#### Button Color
![2](https://user-images.githubusercontent.com/1418779/163774334-0cf72085-c91d-438e-97f0-21f27a50b418.png)

```csharp
<ToggleButton Color="Color.Default"  Text="Yes" ToggledText="No" />
<ToggleButton Color="Color.Secondary" Text="Yes" ToggledText="No" />
<ToggleButton Color="Color.Info"     Text="Yes" ToggledText="No" />
<ToggleButton Color="Color.Success"  Text="Yes" ToggledText="No" />
<ToggleButton Color="Color.Warning"  Text="Yes" ToggledText="No" />
<ToggleButton Color="Color.Danger"   Text="Yes" ToggledText="No" />

<ToggleButton Color="Color.Default"  Icon="IconName.Add" ToggledIcon="IconName.Remove" />
<ToggleButton Color="Color.Secondary" Icon="IconName.Add" ToggledIcon="IconName.Remove" />
<ToggleButton Color="Color.Info"     Icon="IconName.Add" ToggledIcon="IconName.Remove" />
<ToggleButton Color="Color.Success"  Icon="IconName.Add" ToggledIcon="IconName.Remove" />
<ToggleButton Color="Color.Warning"  Icon="IconName.Add" ToggledIcon="IconName.Remove" />
<ToggleButton Color="Color.Danger"   Icon="IconName.Add" ToggledIcon="IconName.Remove" />
```
#### Size
![3](https://user-images.githubusercontent.com/1418779/163774512-58176536-215b-4886-ad5c-c2c536cd264e.png)

```csharp
<ToggleButton Size="Size.ExtraSmall" Text="Yes" ToggledText="No" />
<ToggleButton Size="Size.Small"     Text="Yes" ToggledText="No" />
<ToggleButton Size="Size.Default"   Text="Yes" ToggledText="No" />
<ToggleButton Size="Size.Medium"    Text="Yes" ToggledText="No" />
<ToggleButton Size="Size.Large"     Text="Yes" ToggledText="No" />
<ToggleButton Size="Size.ExtraLarge" Text="Yes" ToggledText="No" />

<ToggleButton Size="Size.ExtraSmall" Icon="IconName.Add" ToggledIcon="IconName.Remove" />
<ToggleButton Size="Size.Small"     Icon="IconName.Add" ToggledIcon="IconName.Remove" />
<ToggleButton Size="Size.Default"   Icon="IconName.Add" ToggledIcon="IconName.Remove" />
<ToggleButton Size="Size.Medium"    Icon="IconName.Add" ToggledIcon="IconName.Remove" />
<ToggleButton Size="Size.Large"     Icon="IconName.Add" ToggledIcon="IconName.Remove" />
<ToggleButton Size="Size.ExtraLarge" Icon="IconName.Add" ToggledIcon="IconName.Remove" />
```
#### Disable Focus
```csharp
<ToggleButton Focusable="false" Color="Color.Primary" Text="Yes" ToggledText="No" />
<ToggleButton Focusable="false" Color="Color.Primary" Icon="IconName.Add" ToggledIcon="IconName.Remove" />
```
#### Toggle Colors
![4](https://user-images.githubusercontent.com/1418779/163774863-9c16a590-09a4-49b1-a919-f632c4be1141.png)

```csharp
<ToggleButton Text="Yes" ToggledText="No" Color="Color.Primary" ToggledColor="Color.Warning" />
<ToggleButton Text="Yes" ToggledText="No" TextColor="TextColor.Default" ToggledTextColor="TextColor.Danger" />
<ToggleButton Icon="IconName.Add" ToggledIcon="IconName.Remove" IconColor="TextColor.Default" ToggledIconColor="TextColor.Danger" />
```
#### Two-way binding
```csharp
<Switch @bind-Checked="_toggled">Toggled</Switch>
<ToggleButton @bind-Toggled="_toggled" Text="Yes" ToggledText="No" />
<ToggleButton @bind-Toggled="_toggled" Icon="IconName.Add" ToggledIcon="IconName.Remove" />

@code {

    bool _toggled;  

}
```
#### Manual event binding
```csharp
<Switch @bind-Checked="_toggled">Toggled</Switch>
<ToggleButton Toggled="_toggled" ToggledChanged="OnToggleChanged" Text="Yes" ToggledText="No" />
<ToggleButton Toggled="_toggled" ToggledChanged="OnToggleChanged" Icon="IconName.Add" ToggledIcon="IconName.Remove" />

@code {
    bool _toggled;

    private void OnToggleChanged(bool toggled)
    {
        _toggled = toggled;
    }
}
```