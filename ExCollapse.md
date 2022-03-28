
```csharp
<ExCollapse Title="ExCollapse" @bind-Expand="_expand" >
    <ChildContent>
        <Span>Content</Span>
    </ChildContent>
    <CloseHeaderContent>
        <Span TextColor="TextColor.Danger">Closed Header Content</Span>
    </CloseHeaderContent>
</ExCollapse>
<Switch @bind-Checked="_expand">Toggle</Switch>
@code
{
    bool _expand = true;
}

``` 
#### Expand=false
![1](https://user-images.githubusercontent.com/1418779/160403100-a15885b6-9a1f-4587-a263-4c340ce43f92.png)
#### Expand=true
![2](https://user-images.githubusercontent.com/1418779/160403367-64ad6def-6c61-40f1-90b8-7bd8664d9227.png)
