#### Basic
![1](https://user-images.githubusercontent.com/1418779/161825249-3257bf1f-c1a9-4981-9611-5612652f14c7.png)

```csharp
<CircleProgress Value="30" />
```
#### Multiple segments
![6](https://user-images.githubusercontent.com/1418779/163780995-5b10b900-2b8e-4e2d-a446-3e20839eb3ab.png)

```csharp
<CircleProgress Value="64">
    <Range From="0" To="30" Color="Color.Danger"></Range>
    <Range From="30" To="50" Color="Color.Warning"></Range>
    <Range From="50" To="70" Color="Color.Info"></Range>
</CircleProgress>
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
#### Max value
progress ring angle is calculated by translating Value from (0 to MaxValue) to (0 to 360).
By default, MaxValue is set to 100.

![7](https://user-images.githubusercontent.com/1418779/163781281-eb6f75ca-832c-4f50-9fe4-9ce46fec2eea.png)

```csharp
<CircleProgress Value="197" MaxValue="360" />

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