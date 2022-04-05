#### Basic
![1](https://user-images.githubusercontent.com/1418779/161825249-3257bf1f-c1a9-4981-9611-5612652f14c7.png)

```csharp
<CircleProgress Value="30" />
```
#### Color
![2](https://user-images.githubusercontent.com/1418779/161825380-938df677-7083-4c86-9eb6-a0c455f1af33.png)

```csharp
<CircleProgress Value="30" Color="Color.Primary" />
<CircleProgress Value="30" Color="Color.Dark" />
<CircleProgress Value="30" Color="Color.Info" />
<CircleProgress Value="30" Color="Color.Warning" />
<CircleProgress Value="30" Color="Color.Danger" />
<CircleProgress Value="30" Color="Color.Success" />
```
#### Size
![3](https://user-images.githubusercontent.com/1418779/161825567-340fb399-3c66-46e7-afd1-84d1cc1467f7.png)

```csharp
<CircleProgress Value="30" Size="Size.ExtraSmall" />
<CircleProgress Value="30" Size="Size.Small" />
<CircleProgress Value="30" Size="Size.Default" />
<CircleProgress Value="30" Size="Size.Medium" />
<CircleProgress Value="30" Size="Size.Large" />
<CircleProgress Value="30" Size="Size.ExtraLarge" />
```
#### Transform value
![4](https://user-images.githubusercontent.com/1418779/161825772-1fdf7e8e-b568-4e48-8ece-814371ad746d.png)

```csharp
<CircleProgress Value="30" ValueTransform="ValueTransform" />

@code {

    private string ValueTransform(double value )
    {
        return $"{value} %";
    }

}
```
#### Customize value
![5](https://user-images.githubusercontent.com/1418779/161826174-6f6f399c-e0a2-4ab2-b730-08f3627b10ab.png)

```csharp
<CircleProgress Value="30">
    <ValueContent>
        <Span TextOverflow="TextOverflow.NoWrap" TextColor="TextColor.Primary">
            <Icon Name="IconName.Info" TextColor="TextColor.Info"> @context
        </Span>
    </ValueContent>
</CircleProgress>
```