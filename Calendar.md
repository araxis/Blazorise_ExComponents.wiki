#### Simple Calendar
```csharp
<Calendar @bind-Date="_dateTime"/>
@code
{
   DateTime _dateTime =DateTime.Now;
}
```
![1](https://user-images.githubusercontent.com/1418779/160418826-3886d448-30b8-426e-a51e-ced560661c98.png)

#### Simple Calendar RenderToday=false
```csharp
<Calendar @bind-Date="_dateTime" RenderToday="false"/>
@code
{
   DateTime _dateTime =DateTime.Now;
}
```
![2](https://user-images.githubusercontent.com/1418779/160419161-4ec9058c-8a6a-452a-9de3-52c914167195.png)

#### Customise Function
```csharp
<Calendar @bind-Date="_dateTime" RenderToday="false" GetItemConfigMethod="GetItemConfigMethod" />
@code
{
   DateTime _dateTime =DateTime.Now;
   private DateItemConfig GetItemConfigMethod(DateTime arg1, DateItemConfig arg2)
   {
     if(arg1.Day is > 12 and < 15)
        return arg2 with{BackgroundColor = "red"};
     return arg2;
   }
}
```
![3](https://user-images.githubusercontent.com/1418779/160428472-9b6db5a8-1b62-4dd6-a8d3-b19675c23533.png)
