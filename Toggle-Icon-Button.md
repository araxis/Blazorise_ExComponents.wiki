#### Icon & Toggled Icon
```csharp
<ToggleIconButton Icon="IconName.Add" ToggledIcon="IconName.Delete" @bind-Value="_value"/>
@code
{
    bool _value = true;
}
```
![3](https://user-images.githubusercontent.com/1418779/160407448-5b100998-51fd-4ec2-8967-d727e3671d32.png)

#### Icon Color & Toggled Icon Color
```csharp
<ToggleIconButton Color="TextColor.Success" ToggledColor="TextColor.Danger" 
                  Icon="IconName.Add" ToggledIcon="IconName.Delete" @bind-Value="_value"/>
@code
{
    bool _value = true;
}
```
![4](https://user-images.githubusercontent.com/1418779/160409485-aaa96e48-8ca2-40a8-8452-49e61f263e6d.png)

