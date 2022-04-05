#### Basic
![1](https://user-images.githubusercontent.com/1418779/161823714-50e30403-917e-48de-8f88-c475bf0e9b3c.png)

```csharp
<Chip Src="images/profile.jpg" Text="ExComponent" />
```
#### Color
![2](https://user-images.githubusercontent.com/1418779/161823961-57c96247-3b85-4f63-90cf-c526486cc393.png)

```Color
<Chip Src="images/profile.jpg" Text="ExComponent" Color="Color.Primary" />
<Chip Src="images/profile.jpg" Text="ExComponent" Color="Color.Secondary" />
<Chip Src="images/profile.jpg" Text="ExComponent" Color="Color.Info" />
<Chip Src="images/profile.jpg" Text="ExComponent" Color="Color.Success" />
<Chip Src="images/profile.jpg" Text="ExComponent" Color="Color.Warning" />
<Chip Src="images/profile.jpg" Text="ExComponent" Color="Color.Danger" />
```
#### TextColor
![3](https://user-images.githubusercontent.com/1418779/161824237-aed8e518-6032-4cb4-b7da-18712b92a18f.png)

```csharp
<Chip Src="images/profile.jpg" Text="ExComponent" TextColor="TextColor.Default" />
<Chip Src="images/profile.jpg" Text="ExComponent" TextColor="TextColor.Secondary" />
<Chip Src="images/profile.jpg" Text="ExComponent" TextColor="TextColor.Success" />
<Chip Src="images/profile.jpg" Text="ExComponent" TextColor="TextColor.Warning" />
<Chip Src="images/profile.jpg" Text="ExComponent" TextColor="TextColor.Danger" />
<Chip Src="images/profile.jpg" Text="ExComponent" TextColor="TextColor.Black50" />
```
#### Size
![4](https://user-images.githubusercontent.com/1418779/161824531-25dfdea7-c694-4123-89da-6932d897b854.png)
```csharp
<Chip Src="images/profile.jpg" Text="ExComponent" Size="Size.ExtraSmall" />
<Chip Src="images/profile.jpg" Text="ExComponent" Size="Size.Small" />
<Chip Src="images/profile.jpg" Text="ExComponent" Size="Size.Default" />
<Chip Src="images/profile.jpg" Text="ExComponent" Size="Size.Medium" />
<Chip Src="images/profile.jpg" Text="ExComponent" Size="Size.Large" />
<Chip Src="images/profile.jpg" Text="ExComponent" Size="Size.ExtraLarge" />
```
#### Closable
![5](https://user-images.githubusercontent.com/1418779/161824818-77a0124b-2a2c-4cb1-ac49-bc5ba08feb3a.png)
```csharp
<Chip Src="images/profile.jpg" Text="ExComponent" Size="Size.ExtraSmall" Closable="true" OnClosed="OnClosed" />

@code {

    [Inject] INotificationService NotificationService { get; set; }

    private Task OnClosed()
    {
        return NotificationService.Success( "Chip is closed.", "😀" );
    }

}
```

