
#### Basic
![1](https://user-images.githubusercontent.com/1418779/161828694-40c4299b-48b9-45bd-ae72-c8bd1616654c.png)
```csharp
<ExDivider />
<ExDivider Color="Color.Success" />
<ExDivider Color="Color.Info" />
<ExDivider Color="Color.Warning" />
<ExDivider Color="Color.Danger" />
```
#### Title
![2](https://user-images.githubusercontent.com/1418779/161828875-1368d20b-b335-4fdf-bb58-c3388e1fade4.png)
```csharp
<ExDivider Title="Title" />
<ExDivider Title="Title" Color="Color.Primary" />
<ExDivider Title="Title" Color="Color.Success" />
<ExDivider Title="Title" Color="Color.Info" />
<ExDivider Title="Title" Color="Color.Warning" />
<ExDivider Title="Title" Color="Color.Danger" />
```
#### Customize all parts' colors
![3](https://user-images.githubusercontent.com/1418779/161829075-8fd9a75d-6570-40e6-8b3b-efd6ff4f722e.png)
```csharp
<ExDivider Title="Title" TitleBackground="Background.Danger"   TitleColor="TextColor.White" LinesColor="Background.Primary" />
<ExDivider Title="Title" TitleBackground="Background.Info"     TitleColor="TextColor.White" LinesColor="Background.Warning" />
<ExDivider Title="Title" TitleBackground="Background.Warning"  TitleColor="TextColor.White" LinesColor="Background.Success" />
<ExDivider Title="Title" TitleBackground="Background.Success"  TitleColor="TextColor.White" LinesColor="Background.Danger" />
<ExDivider Title="Title" TitleBackground="Background.Secondary" TitleColor="TextColor.White" LinesColor="Background.Info" />
```
#### Size
![4](https://user-images.githubusercontent.com/1418779/161829222-8d8ef6ee-abb7-4cf0-b619-be2dff886169.png)
```csharp
<ExDivider Title="Title" Color="Color.Primary" Size="Size.ExtraSmall" />
<ExDivider Title="Title" Color="Color.Success" Size="Size.Small" />
<ExDivider Title="Title" Color="Color.Info"   Size="Size.Default" />
<ExDivider Title="Title" Color="Color.Warning" Size="Size.Medium" />
<ExDivider Title="Title" Color="Color.Danger" Size="Size.Large" />
<ExDivider Title="Title" Color="Color.Primary" Size="Size.ExtraLarge" />
```
#### Position
![5](https://user-images.githubusercontent.com/1418779/161829420-e4a7c0e6-16b4-44f3-bf31-66c5f17915fa.png)
```csharp
<ExDivider Title="Title" TitleAlignment="TextAlignment.Start" />
<ExDivider Title="Title" Color="Color.Primary" TitleAlignment="TextAlignment.Center" />
<ExDivider Title="Title" Color="Color.Success" TitleAlignment="TextAlignment.End" />
```
#### Custom Title
![6](https://user-images.githubusercontent.com/1418779/161829606-88f523d9-32c4-430a-b704-0ab5ea1b0d89.png)
```csharp
<ExDivider Color="Color.Danger">
    <Icon Name="IconName.Circle" TextColor="TextColor.Primary" IconSize="IconSize.ExtraSmall"></Icon>
    <Icon Name="IconName.Circle" TextColor="TextColor.Info"   IconSize="IconSize.Small"></Icon>
    <Icon Name="IconName.Circle" TextColor="TextColor.Warning" IconSize="IconSize.Default"></Icon>
    <Icon Name="IconName.Circle" TextColor="TextColor.Success" IconSize="IconSize.Large"></Icon>
    <Icon Name="IconName.Circle" TextColor="TextColor.Warning" IconSize="IconSize.Default"></Icon>
    <Icon Name="IconName.Circle" TextColor="TextColor.Info"   IconSize="IconSize.Small"></Icon>
    <Icon Name="IconName.Circle" TextColor="TextColor.Primary" IconSize="IconSize.ExtraSmall"></Icon>
</ExDivider
```
