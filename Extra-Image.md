#### Basic
![1](https://user-images.githubusercontent.com/1418779/161826487-9b8c5753-6424-4ec0-9b9b-41f4c9030bf6.png)

```csharp
<ExImage ImgSrc="images/2.jpg" />
```
#### Text Overlay Color & Size
![2](https://user-images.githubusercontent.com/1418779/161826871-a87cdaa9-b2ab-4bd9-af88-0f8d8f92ed4b.png)

```csharp
<ExImage ImgSrc="images/i1.jpg" Text="Overlay text" />
<ExImage ImgSrc="images/i1.jpg" Text="Overlay text" TextColor="TextColor.Danger" />
<ExImage ImgSrc="images/i1.jpg" Text="Overlay text" TextColor="TextColor.Warning" TextSize="HeadingSize.Is6" />
```
#### Text Position
![3](https://user-images.githubusercontent.com/1418779/161827056-ed2d6a36-6745-40ae-8491-89aadb458bfa.png)

```csharp
<ExImage ImgSrc="images/i1.jpg" Text="Test" ContentPosition="ContentPosition.TopCenter" />
<ExImage ImgSrc="images/i1.jpg" Text="Test" ContentPosition="ContentPosition.LeftCenter" />
<ExImage ImgSrc="images/i1.jpg" Text="Test" ContentPosition="ContentPosition.Center" />
<ExImage ImgSrc="images/i1.jpg" Text="Test" ContentPosition="ContentPosition.RightCenter" />
<ExImage ImgSrc="images/i1.jpg" Text="Test" ContentPosition="ContentPosition.BottomCenter" />
```
#### Text background & Opacity
![4](https://user-images.githubusercontent.com/1418779/161827917-30ffe2e7-e27b-4979-bbe1-e787b319f734.png)

```csharp
<ExImage ImgSrc="images/profile.jpg" ContentBackground="Background.Warning" Text="Overlay text" ContentPosition="ContentPosition.Bottom" />
<ExImage ImgSrc="images/profile.jpg" ContentBackground="Background.Warning" ContentOpacity=".5" Text="Overlay text" ContentPosition="ContentPosition.Bottom" />
```
#### Customize
![5](https://user-images.githubusercontent.com/1418779/161828340-ae6f0c6d-1dbf-45f4-8aac-bba7bd1de52f.png)

```csharp
<ExImage ImgSrc="images/i1.jpg" ContentPosition="ContentPosition.BottomCenter">
    <ChildContent>
        <Div Padding="Padding.Is2"
             Style="background-color:#d9d310; background-color:rgba(233, 237, 42, 0.78);">
            <Field>
                <FieldLabel>Email address</FieldLabel>
                <TextEdit Placeholder="Enter email">
            </Field>
        </Div>
    </ChildContent>
</ExImage>
```