#### Basic
![1](https://user-images.githubusercontent.com/1418779/163775490-3ec7780c-fd7b-4c1b-b782-cd1490396441.png)

```csharp
<Note Title="Note" Description="Importantant information"></Note>
```
#### Color
![2](https://user-images.githubusercontent.com/1418779/163775678-dbfb0d18-080f-44e6-8c5c-acd2b0e6f886.png)

```csharp
<Note Title="Note" Description="Importantant information" Color="Color.Info" />
<Note Title="Note" Description="Importantant information" Color="Color.Success" />
<Note Title="Note" Description="Importantant information" Color="Color.Warning" />
<Note Title="Note" Description="Importantant information" Color="Color.Danger" />
<Note Title="Note" Description="Importantant information" Color="Color.Dark" />
```
#### Border
![3](https://user-images.githubusercontent.com/1418779/163775827-053f9975-a416-4c6e-836d-e1733a49bb5d.png)

```csharp
<Note Title="Note" Description="Importantant information" NoteBorder="NoteBorder.Start"></Note>
<Note Title="Note" Description="Importantant information" NoteBorder="NoteBorder.Top"></Note>
<Note Title="Note" Description="Importantant information" NoteBorder="NoteBorder.End"></Note>
<Note Title="Note" Description="Importantant information" NoteBorder="NoteBorder.Bottom"></Note>
```
#### With Custom content
![4](https://user-images.githubusercontent.com/1418779/163776011-c31d4657-83d0-4882-b1af-c974918109e4.png)

```csharp
<Note Title="Note">
    <Div>
        <Paragraph>This is Custom Content</Paragraph>
        <Button Color="Color.Primary">Ok</Button>
        <Button Color="Color.Warning">Cancel</Button>
    </Div>
</Note>
```
#### Close Button
![5](https://user-images.githubusercontent.com/1418779/163776132-0d824a08-5b5f-4ae9-861e-d19293061841.png)

```csharp
<Note Title="Note" Description="Importantant information" CloseButton></Note>
```
#### Visible binding

```csharp
<Note Title="Note" Description="Importantant information" @bind-Visible="visible"></Note>

@code {
    bool visible=true;

```