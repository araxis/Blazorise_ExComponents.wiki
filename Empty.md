#### Simple Empty
```csharp
<Empty/>

```
![1](https://user-images.githubusercontent.com/1418779/160627318-7b1c43ed-0bf0-4886-920a-43436e4078f4.png)

#### With custom image
```csharp
<Empty ImageSrc="images/emptybox.svg" ImageAlt="empty content"/>

```
![2](https://user-images.githubusercontent.com/1418779/160627641-8ee5ee14-da41-4222-9176-409f4f2c7a41.png)

#### Customize
```csharp
<Empty Border="Border.Is1" Margin="Margin.Is4" ImageSrc="images/emptybox.svg" ImageAlt="empty content">
    <DescriptionTemplate>
         <Span>Help <a href="">Description</a></Span>
    </DescriptionTemplate>
    <ChildContent>
        <Button Color="Color.Danger">Try again!</Button>
    </ChildContent>
     
</Empty>

```
![3](https://user-images.githubusercontent.com/1418779/160629023-ccc786c2-5103-4495-a33d-4282f4c8735a.png)