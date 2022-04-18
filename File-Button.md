
![1](https://user-images.githubusercontent.com/1418779/163778197-a92f37e1-d5a9-4cf7-9001-455ec5ecb9a5.png)

#### Single file
```csharp
<FileButton Color="Color.Primary" Changed="OnChanged">Upload</FileButton>

@code {

    private Task OnChanged(FileChangedEventArgs e)
    {
        return Task.CompletedTask;
    }

}
```
#### Multiple files
```csharp
<FileButton Color="Color.Primary" Changed="OnChanged" Multiple>Upload</FileButton>

@code {

    private Task OnChanged(FileChangedEventArgs e)
    {
        //var files = e.Files;
        return Task.CompletedTask;
    }
```
#### Limiting to certain file types
```csharp
<FileButton Color="Color.Primary" Changed="OnChanged" Filter="image/jpeg, image/png, image/gif">Upload</FileButton>

@code {

    private Task OnChanged(FileChangedEventArgs e)
    {
        return Task.CompletedTask;
    }

}
```
#### Events
```csharp
<FileButton Color="Color.Primary" Changed="OnChanged" Progressed="OnProgressed"
                                   Written="OnWritten" Started="OnStarted" Ended="OnEnded">
    Upload
</FileButton>

@code {

        private Task OnChanged(FileChangedEventArgs e)
        {
        return Task.CompletedTask;
        }

        private Task OnProgressed(FileProgressedEventArgs e)
        {
        return Task.CompletedTask;
        }

        private Task OnWritten(FileWrittenEventArgs e)
        {
        return Task.CompletedTask;
        }

        private Task OnStarted(FileStartedEventArgs e)
        {
        return Task.CompletedTask;
        }

        private Task OnEnded(FileEndedEventArgs e)
        {
        return Task.CompletedTask;
        }

}

```
